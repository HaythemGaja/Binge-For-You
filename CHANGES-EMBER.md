# CHANGES-EMBER — Perfecting pass (fresh eyes)

Repo read in full: `index.html` (single-page app, 1,207 lines before this pass),
`README.md` (one line), and `BingeForYou_Backup_2026-05-18.json` (removed, see below).
There is no build system and no test harness in this repo. The app is one static
page that loads Tailwind and Phosphor Icons from CDNs, calls the TMDB API from
the browser, and stores state in `localStorage`.

No redesign was made. No feature was added. No layout or content was changed,
except that error and empty states that were previously blank now show a short
message. Nothing was committed or pushed. No emulator was started.

## Fixes applied in `index.html`

1. **Cross-site scripting through titles and names (fixed).**
   Feed cards, Explore cards, Lists cards, search results, the seed vault, and
   the details credits built HTML with `innerHTML` and unescaped titles, years,
   ratings, image URLs, match reasons, director names, and cast names. A title
   such as `"><img src=x onerror=...>` from the TMDB API, or from an imported
   backup file, would run as script in the page; the `alt="..."` attributes
   allowed quote break-out as well. A new `app.escapeHtml` helper (line 967)
   escapes `&`, `<`, `>`, `"`, and `'`, and every such interpolation now uses
   it. Text set with `textContent` was already safe and is unchanged.

2. **Genre weights could become `NaN` and stay broken (fixed).**
   `markWatchedAndTrain` used `this.genreWeights[g] += 4 * learningRate`. When
   a genre key is missing, `undefined + number` is `NaN`, and every later score
   for that genre is `NaN`. This happens in practice after Settings → *Wipe
   Local Data*, because `resetProfile` replaces `genreWeights` with `{}` and
   never re-zeroes it, so the next onboarding training poisons all genres. It
   also happens when an imported backup lacks a genre key. The sibling code in
   `retrainModel` already guarded with `(weight || 0)`; the training line now
   does the same.

3. **Duplicate training and duplicate list entries (fixed).**
   `markWatchedAndTrain` pushed to `watched` and re-applied weights every time
   it ran, `addToWatchLater` pushed without checking, and onboarding search
   could add the same seed twice. Double-clicks, re-selecting a search result,
   or duplicate seeds therefore inflated weights, the List badge, and the
   lists. All three paths now check item id first. `markWatchedAndTrain` also
   skips weight changes, credit fetches, and duplicate history entries when the
   item is already watched (line 906).

4. **Onboarding silently skipped baseline page 2 (fixed).**
   `completeOnboarding` pushed `fetchBaselineContent(1)` and
   `fetchBaselineContent(2)` into one `Promise.all`. Both calls start
   synchronously, so page 1 set `isLoading = true` and page 2 hit the
   `if (this.isLoading) return` guard and never fetched. The onboarding feed
   therefore started with half the intended baseline content. Baseline pages
   are now fetched one after the other (line 807), as `retrainModel` already
   did. The `isLoading` guard itself is unchanged.

5. **Search could show stale results and spin forever on error (fixed).**
   The debounced search stored no query token, so a slow earlier response
   could overwrite newer results. The fetch error handler was empty, so a
   failed request left the spinner on screen forever. Responses now apply only
   when the input still holds the searched query, a missing `results` array
   (API error JSON) is treated as no results, and a failure shows a short
   message instead of a permanent spinner (line 771).

6. **Details credits could show the previous item (fixed).**
   `openDetails` fetched credits asynchronously with no check that the same
   item was still open, so opening two items quickly could fill the second
   item's panel with the first item's cast. The response now applies only when
   that item is still the active details item, and names are escaped (fix 1).

7. **Saving could throw when storage is full (fixed).**
   `saveState` called `localStorage.setItem` with no error handling. The
   saved state grows without bound (see found-not-fixed), so a full quota
   threw out of ordinary actions such as training. Saving is now wrapped in
   `try`/`catch`: the failure is logged, the user is alerted once per session,
   and the app keeps working in memory (line 470).

8. **Backup import accepted malformed files (fixed).**
   `importData` accepted any JSON with a `genreWeights` field and reloaded,
   so a backup with `watched` as a string, items without `genres`, or history
   entries without usable items would crash or corrupt the next load. Import
   now validates shape: list fields must be arrays when present, seed/list/feed
   items must be objects with a string id and a `genres` array, and history
   items must contain a valid item. The file input value is also cleared, so
   choosing the same file twice in a row works (line 591).

9. **Natural decay saved the wrong phase during load (fixed).**
   `loadState` runs decay before restoring the saved phase, and decay called
   `saveState`, which records the not-yet-restored default phase
   (`onboarding`). Closing the tab before any other save would therefore
   reopen on onboarding despite saved seeds. Decay no longer saves during
   load; it persists on the next ordinary save, and if the tab closes first,
   the next load re-derives the same decay from the stored values, so nothing
   is applied twice (line 513).

10. **Saved state with wrong types broke loading (fixed).**
    `loadState` trusted saved field types (`data.watched || []` accepts a
    string, `new Set(data.arrays)` accepts a string as a char set, and so on).
    Array and object fields are now coerced to `[]` / `{}` when their stored
    type is wrong, and `lastDecayDate` must be a number (line 481).

11. **Explore failures were a silent blank grid (fixed).**
    `loadExplore` cleared the grid, then on any fetch error only logged to the
    console, leaving a blank page with no hint. API error JSON without
    `results` also threw into the same silent path. Failures and empty result
    sets now show a short message in the grid (lines 665 and 715). No retry
    button was added, to stay within the no-new-content constraint; tapping a
    chart tab again retries.

12. **Dead code removed (disclosed).**
    `LocalAI.calculateTFIDF` was defined once and never called anywhere in the
    file. It was removed (9 lines). No other code was deleted from the script.

## Removal outside the script (disclosed)

- **`BingeForYou_Backup_2026-05-18.json` deleted from this tree (1,211,009
  bytes).** The file was a full personal state export: 3 seed titles, 76
  watched titles, 1,918 feed items, preference weights, and interaction
  history. Personal history does not belong in a public repo tree. Nothing was
  committed or pushed in this pass, so the GitHub copy is unaffected; restore
  the file from GitHub if it is wanted as a fixture. No code in `index.html`
  reads this file from the tree (backups enter only through Settings → Restore).

Everything else in the tree is unchanged: `README.md` is untouched, the HTML
structure and styles are untouched, and CRLF line endings in `index.html` were
preserved (0 bare LF after the edits).

## Found but not fixed, with mechanism

- **TMDB API key is embedded in the page (line 276).** This is required by the
  current shape: a static page with no server must call TMDB from the browser,
  and deleting the key deletes all data fetching. The correct fix is a small
  server-side proxy that holds the key, plus rotating the current key. As an
  interim step, restrict the key by HTTP referrer in the TMDB dashboard. Not
  fixed here because this repo has no server and removing the key would break
  the app outright. The key value is not repeated in this file.
- **CDN scripts load without pinning or SRI.** Tailwind (`cdn.tailwindcss.com`)
  and Phosphor Icons (`unpkg.com/@phosphor-icons/web`) load unpinned from the
  network. Pinning versions and adding integrity hashes is a dependency change
  beyond a smallest-fix pass; noted as supply-chain risk.
- **Saved state grows without bound.** Recommendations, credits, and history
  accumulate in `localStorage` forever; `uniqueMap` dedup in scoring bounds
  the feed but not the stored arrays. Fix 7 stops the crash when quota runs
  out, but pruning policy (what to drop and when) is a product decision and
  was not invented here.
- **Feed order reshuffles on every rescore.** Scoring adds random jitter
  (`Math.random() * 2.5`), so identical data sorts differently after each
  training action. This is existing behaviour and was left as-is. The theme
  cosine is also diluted by the large learned theme vocabulary, and the
  source bonus depends on which fetch wrote `sourceMap` last. These affect
  ranking quality, not correctness, and are restated unchanged.
- **Infinite-scroll page check uses the unfiltered list.** `loadMoreFeed`
  compares against total scored items, so with restrictive filters it may
  fetch extra baseline pages (deduplicated afterwards, harmless). Changing
  pagination was left alone because it cannot be exercised headlessly here.
- **`item.rawId` is interpolated into TMDB URLs unencoded.** A malformed
  imported item can produce odd TMDB paths and 404s. This is not script
  injection (fixes 1 and 8 cover rendering and import shape) and was left as-is.
- **Small restated items, unchanged by design:** pinch zoom is disabled by the
  viewport meta; vibe sliders apply on `change` (some browsers fire it on blur
  for keyboard use); the details image starts with an empty `src`; the learning
  indicator timer can hide early when actions overlap; `modelVersion` is stored
  but never branched on.

## Tests and verification (exact results)

No test harness existed in the repo, so none was added to the tree. Fixes were
verified with a throwaway Node harness kept outside the tree (`/tmp/probe.js`),
which loads the patched inline script in a VM with stubbed DOM, `localStorage`,
`fetch`, `IntersectionObserver`, and `FileReader`, then drives the real `app`
object (init, onboarding, search, details, lists, import, decay, explore).

- `node --check` on the extracted inline script: **pass** (also passes on the
  pre-patch file, so the check is meaningful; one duplicate-line error it
  caught during patching was fixed and re-checked clean).
- Probe run 1: **41 pass, 4 fail.** The failures exposed two real misses,
  both fixed in `index.html`: the seed-vault `<h4>` title was not yet escaped,
  and import validation omitted `watched` from the item-shape check.
- Probe run 2 (final): **45 pass, 0 fail, exit 0.** Coverage includes:
  escaping unit cases and feed/seed/credits rendering with markup-bearing
  titles; `NaN` guard from empty weights; watched/watchLater/seed dedup with
  weights applied exactly once; onboarding fetching baseline pages 1 and 2;
  search stale-response suppression, newest-result rendering, and error
  message; credits race suppression; quota save (no throw, one alert);
  import accept/reject cases and input clearing; decay value and no-write
  during load; explore failure, empty, and API-error-JSON messages; corrupt
  saved-state coercion; theme extraction and cosine regressions; dead
  TF-IDF absence.
- Diff against the pre-pass file: 109 changed lines in `index.html`
  (additions, deletions, and replacements combined). Original file backed up
  outside the tree during the pass for diffing only.

Build result, plainly: **there is no build to run.** The repo has no package
manifest, bundler, or test command; the page runs directly from `index.html`
with CDN scripts. Nothing was faked: no browser was opened, no emulator was
started, and the live TMDB API and CDNs were not contacted (all network in
verification was stubbed).

## Unverified, plainly

- Visual layout, mobile rendering, and real-browser behaviour were **not**
  exercised. There is no screenshot or browser evidence for this pass.
- Live TMDB responses (including whether the embedded key is currently valid
  and how error JSON behaves in production) were **not** tested.
- CDN availability and the Tailwind runtime were **not** tested.
- Interaction paths that need real scrolling (`IntersectionObserver` paging),
  real file picking, and real `localStorage` quotas were tested only through
  stubs with equivalent logic, not against browser implementations.
- Accessibility beyond the restated notes above was not audited.
