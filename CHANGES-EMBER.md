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

---

# Second pass — fresh eyes (appended)

Repo re-read in full after the first pass: `index.html` (now 1,234 lines),
`README.md`, and the first-pass section above. The first-pass fixes were not
redone; each was spot-checked instead (escaping, `NaN` guard, dedup,
onboarding baseline pages 1 and 2, dead TF-IDF absence — see Tests). A final
audit of every `innerHTML` assignment in the patched file found only static
strings, the numeric filter count, the numeric seed index, and values passed
through `escapeHtml`, so no new XSS sink was found. No redesign, no new
feature, and no layout or content change was made beyond the fixes below.
Nothing was committed or pushed, and no emulator was started.

## Fixes applied in `index.html` (second pass)

1. **Explore chart tabs could show the wrong chart (fixed).** `loadExplore`
   had the same stale-response race the first pass fixed for search and
   details credits, but no guard for itself: clicking two chart tabs quickly
   let the slower earlier response overwrite `exploreData` and the grid of
   the tab the user actually picked, and a stale completion hid the loader
   early. Responses, the error message, and the loader hide now apply only
   when the finished request is still the current explore type.

2. **Saved items and weight values were still trusted one level down
   (fixed).** The first pass coerced top-level field types in `loadState`,
   but an item inside `seedItems`, `watched`, `watchLater`, `rawApiData`, or
   `interactionHistory` could still be missing `genres`, hold a non-string
   `id`, or carry non-string genre entries — then `contentBasedScore`,
   `renderFeed`, and `openDetails` threw on `.forEach`/`.includes`. Weight
   values were likewise unchecked: a stored `"abc"` weight poisoned every
   score to `NaN`, a numeric `sourceMap` value crashed `source.includes(...)`
   during scoring, and a string `modelVersion` became `NaN` on the next
   retrain increment. `loadState` now drops malformed items, strips
   non-string genre entries, keeps only finite numeric weights, keeps only
   string `sourceMap` values and string id-set entries, and resets a
   non-numeric `modelVersion` to 1. Because backup import reloads through
   `loadState`, imported files get the same sanitization.

3. **`extractThemes` crashed on non-string descriptions (fixed).** It guarded
   only falsy input, so a truthy non-string `description` (for example a
   number in an imported or stored item) threw on `.toLowerCase()`. It now
   returns `[]` for any non-string input.

4. **One failing endpoint discarded good baseline results (fixed).**
   `fetchBaselineContent`, `injectFreshContent`, and `fetchWorksByPerson`
   mapped `data[0].results` / `data[1].results` unguarded, so API error JSON
   without a `results` array threw and threw away the valid endpoint's items
   too (the first pass had guarded only `loadExplore`). All three now fall
   back to an empty array per endpoint.

5. **`refreshFeedOnly` built a CSS selector from the item id (fixed).** It
   interpolated the id into `[data-id="..."]`; an id containing a quote (only
   possible from imported or stored items, which are validated as strings,
   not as safe identifiers) made `querySelector` throw and aborted
   `addToWatchLater` / `markWatchedAndTrain` mid-action. Cards are now found
   by scanning `data-id` values, so any string id is safe.

6. **Export could silently export stale state (fixed).** `exportData` read
   `localStorage` directly. When a save had failed on quota (the case the
   first-pass quota alert tells the user to recover from by exporting), the
   export contained the older stored state, or the "No data to export yet"
   alert when nothing had ever saved, even though fresh in-memory state
   existed. Export now serializes the same in-memory fields `saveState`
   writes.

7. **File input stayed populated after a read error (fixed).** `importData`
   cleared the input on the load path (first pass) but not on `reader.onerror`,
   so re-picking the same file after a failed read fired no `change` event.
   The error path now clears it too.

8. **Wipe left paging and explore leftovers behind (fixed).** `resetProfile`
   cleared the stored state and lists but kept `renderedIds`, `currentPage`,
   `visibleCount`, `exploreData`, and the loading flags. The next session in
   the same tab could resume paging from a stale page number or show
   pre-wipe explore results on the Explore tab. All are now reset.

9. **TMDB ids were interpolated into URLs unencoded (fixed).** The first pass
   noted this and left it, since it is not script injection. `rawId` now goes
   through `encodeURIComponent` at all three fetch sites (details credits,
   training credits, recommendations), as does `personId` in
   `fetchWorksByPerson`, so a malformed stored id cannot reshape the request
   path.

10. **`normalizeItem` assumed a numeric `vote_average` (fixed).** A truthy
    non-numeric value threw on `.toFixed(1)` and cost the caller its whole
    batch. The vote is now parsed with `parseFloat` and non-finite values
    fall back to `"0.0"`.

11. **Details image became the literal URL `null` (fixed).** `openDetails`
    assigned `item.image` unconditionally, so an item with no image (possible
    from stored lists) requested a poster path of `null`. The `src` attribute
    is now removed when there is no image and set when there is.

12. **Active feed tab kept the inactive text colour class (fixed).**
    `setPhase` resets every nav button to a class list containing
    `text-zinc-400`, then the Matches and Explore branches remove that class
    when activating their tab but the feed branches (For You, Movies, TV)
    only added `text-white`, leaving both classes on the active tab. The
    feed branches now remove `text-zinc-400` like the others. No screenshot
    was taken; this is verified at the class level only.

13. **Icon-only buttons had no accessible name (fixed).** The header search,
    filters, mood-slider, and settings buttons, the filters, search-back,
    vibes, settings, and details close buttons, the seed-remove button, and
    the search-result add button were icon-only with no label. Each now has
    an `aria-label`. The Explore card image also gained the same
    `alt` text the feed and matches cards already had. These attributes do
    not change visible layout or content.

CRLF line endings in `index.html` were preserved again (0 bare LF after the
edits). `README.md` is untouched. Nothing was removed in this pass.

## Found but not fixed, with mechanism

- **TMDB API key embedded in the page, and unpinned CDN scripts without SRI:**
  unchanged from the first pass, for the same reasons (a static page with no
  server must call TMDB from the browser; pinning is a dependency change).
  Restated, not redone.
- **Saved state grows without bound:** unchanged from the first pass. The
  load-time sanitization in fix 2 bounds the shape of stored data, not its
  size, and pruning remains a product decision.
- **Feed reshuffle from scoring jitter, diluted theme cosine, last-writer
  `sourceMap` bonus, and unfiltered infinite-scroll page check:** all
  unchanged from the first pass and restated here only so this section is
  complete on its own. Pagination was again left alone because it needs a
  real scrolling browser to exercise.
- **`removeFromLists` reverses training with the rate stored at train time.**
  After a retrain, weights were recomputed with the retrain's own learning
  rate, but removal subtracts each history entry's original stored `rate`,
  so the reversal no longer matches the weights actually applied and can
  leave a residue (including for seeds, whose retrain bonus is added from
  `seedItems` separately). A correct fix means recomputing weights from the
  remaining history on removal instead of subtracting — a behaviour change
  to ranking that was not smuggled into this pass.
- **Retrain counts seeds twice.** Onboarding trains each seed through
  `markWatchedAndTrain` (history entry plus genre/theme weights), and
  `retrainModel` then applies both the history entries and a separate seed
  bonus (`+6` genre / `+3` theme) for the same titles. Whether seeds should
  weigh extra is a product decision; left as-is and disclosed.
- **`crewWeights` are built but never read by scoring.** Credits training
  accumulates crew weights and triggers `fetchWorksByPerson` at weight 2,
  and the resulting items score through the `sourceMap` bonus, so the
  feature works; the stored weights themselves feed no score.
- **`saveState` collapses every phase to `foryou` or `onboarding`.** Reloads
  therefore always land on the feed or onboarding, never back on Explore,
  Matches, Movies, or TV. Pre-existing behaviour; changing it alters restore
  behaviour and was left alone.
- **A baseline fetch in flight can make retrain skip its refresh.**
  `fetchBaselineContent` returns immediately while `isLoading` is set (for
  example by `injectFreshContent` on load), so retrainModel's sequential
  baseline fetches can silently no-op and retrain proceeds on existing data.
  Harmless but silent; left alone.
- **Restated small items, unchanged:** pinch zoom disabled by the viewport
  meta; vibe sliders apply on `change`; the details image markup still
  starts with an empty `src` before the first set (fix 11 covers the
  null-image case at open time); the learning-indicator timer can hide
  early when actions overlap; `modelVersion` is stored but never branched
  on.

## Tests and verification (exact results)

There is still no test harness, build system, or package manifest in this
repo, so none was added to the tree. Verification used a throwaway Node
harness outside the tree (`/tmp/probe2.js`) that loads the patched inline
script in a VM with stubbed DOM, `localStorage`, `fetch`, `Blob`,
`IntersectionObserver`, and `FileReader`, then drives the real `app` object.

- `node --check` on the extracted inline script: **pass**.
- Probe run (final, only run): **68 pass, 0 fail, exit 0.** The 68 assertions
  are all executed (the harness contains exactly 68 assertion calls and no
  loops over them). Coverage: first-pass regressions (escaping, `NaN` guard
  from empty weights, watched dedup with weights applied once, onboarding
  fetching baseline pages 1 and 2, dead TF-IDF absence); second-pass pins —
  `extractThemes` on number and null input; `normalizeItem` rating fallback
  and rounding; `loadState` sanitization (17 assertions: item dropping,
  genre-entry stripping, weight dropping and numeric-string coercion,
  `sourceMap` and id-set filtering, `modelVersion` reset); baseline,
  fresh-content, and person-works fetches keeping the valid endpoint when
  the other returns error JSON; the explore stale-response race (current
  data kept, loader state correct); `refreshFeedOnly` with a quote-bearing
  id (no throw, card faded and removed); export from memory with empty
  storage; import read-error input clearing; reset paging and explore
  leftovers; `rawId` encoding at credits and recommendations call sites;
  details image set and removed cases; active-tab class state; and source
  pins for the new `aria-label` attributes, the three card `alt` texts, and
  the three `encodeURIComponent(item.rawId)` sites.

Build result, plainly: **there is no build to run.** The repo has no package
manifest, bundler, or test command; the page runs directly from `index.html`
with CDN scripts. Nothing was faked: no browser was opened, no emulator was
started, and the live TMDB API and CDNs were not contacted (all network in
verification was stubbed).

## Unverified, plainly

- Visual layout, mobile rendering, and real-browser behaviour were **not**
  exercised. There is no screenshot or browser evidence for this pass; the
  active-tab colour fix (fix 12) and the new `aria-label` attributes are
  verified only at the DOM and source level.
- Live TMDB responses, including whether the embedded key is currently valid
  and how error JSON behaves in production, were **not** tested.
- CDN availability and the Tailwind runtime were **not** tested.
- Real scrolling (`IntersectionObserver` paging), real file picking, and
  real `localStorage` quotas were tested only through stubs with equivalent
  logic, not against browser implementations.
- Screen-reader behaviour of the new labels was not tested with assistive
  technology; only their presence in the markup is pinned.

---

# Third pass — targeted: clean-checkout buildability, README accuracy, security (appended)

Themes only, per the Dec 15 plan: clean-checkout buildability, README
accuracy, and security (API keys, exported components, backup rules).
Pass 1+2 fixes were spot-checked, not redone. `index.html` was re-read in
full (1,234 lines) and is **unchanged by this pass**: no code defect in
these themes cleared the bar (see found-but-not-fixed). The two fixes are
documentation and ignore rules. Nothing was committed or pushed, no
emulator was started, and no live TMDB or CDN request was made.

## Fixes applied

1. **`README.md` rewritten (was 15 bytes: the title only).** A clean
   checkout gave a new user no way to know how to run the app, that an
   internet connection and two CDNs are required at runtime, that the
   TMDB key embedded in the page is shared and replaceable, or that a
   backup export is private personal data. The README now states, all
   verified against the code: no build step exists and the app is the
   single `index.html`; serve the folder statically (example
   `python3 -m http.server 8000`) or use any static host/GitHub Pages;
   the `TMDB_API_KEY` constant near the top of the inline script is the
   replacement point for one's own key, with referrer restriction
   advised; data lives in `localStorage` under `bingeForYouState` and
   the only network destinations are the Tailwind and Phosphor CDNs and
   TMDB; and Export Backup files must never be committed. The original
   title line is kept. No app behaviour changed.

2. **`.gitignore` added with `BingeForYou_Backup_*.json`.** Settings →
   Export Backup downloads exactly that dated filename (line 598), and
   the first pass found a 1.2 MB file of that name sitting in this tree
   (personal seeds, watched list, feed items, and history; deleted
   then). No ignore rule existed to stop a recurrence if an export is
   downloaded into the repo folder and committed. The pattern was
   pinned behaviourally in a throwaway git repo: both
   `BingeForYou_Backup_2026-05-18.json` (the deleted file's name) and a
   current-date name are ignored, while an unrelated `keep.json` is
   not. Nothing else is ignored.

## Checked in these themes, no fix cleared the bar

- **Clean-checkout buildability: no defect found.** The runtime needs
  only `index.html` itself. Every `src`/`href` is an absolute `https://`
  CDN URL or generated at runtime (TMDB API/images); there are no local
  file references and no root-absolute paths, so serving from a subpath
  (e.g. a GitHub Pages project site) is safe by inspection. The page has
  no favicon link, so browsers fall back to the default `/favicon.ico`
  request; harmless and left alone. Evidence is under Tests below.
- **TMDB API key embedded (found, not fixed; mechanism re-verified).**
  One definition (`const TMDB_API_KEY`, line 276; 32-hex v3-format key,
  value not repeated here) feeds 26 `api_key=` query-parameter sites
  across the fetch calls (trending, discover, search, credits,
  recommendations, baseline). It is not persisted or exported:
  `saveState` and `exportData` write identical named field lists with no
  key field, and `loadState` reads named fields only, so a crafted
  backup can neither set the key nor extract it. There is no
  `Authorization`/Bearer usage. Removing the key still breaks the
  serverless app outright; the correct fix remains an owner-side proxy
  plus key rotation, with referrer restriction as the interim step.
  Restated from passes 1–2 with fresh evidence, not redone.
- **Exported-component surface: none found.** This repo has no Android
  manifest or server. Grep-verified absences in the inline script: no
  `postMessage` listener, no `URLSearchParams` or `location` parsing,
  no `eval`, no `document.write`. The top-level `const app` and its
  inline `onclick` handlers are reachable only by same-origin scripts
  already on the page; no cross-origin invocation surface exists. The
  backup file input already restricts to `.json` and is validated on
  import (passes 1–2).
- **CDN scripts unpinned, no SRI (found, not fixed).** Unchanged from
  passes 1–2, with one sharper point: `cdn.tailwindcss.com` is the
  Tailwind Play runtime JIT, so an integrity hash cannot pin it; the
  correct fix is built CSS, which adds a build step and is a dependency
  decision, not a smallest fix. Pinning the Phosphor script on unpkg is
  possible in principle but cannot be verified here without contacting
  the live CDN and a browser, and a wrong pin breaks every icon.
- **Oversized crafted backup gets a misleading alert (noted, not
  fixed).** In `importData`, the `localStorage.setItem` sits inside the
  same `try` as JSON parsing, so a valid-but-oversized file alerts
  "Invalid backup file" instead of a quota message. No crash and no
  partial import (reload happens only after a successful store), and a
  real export fits the quota by construction, so the precondition is a
  crafted file. Message-only; left alone.
- **Backup file in tree: still absent.** Verified: the tree contained
  only `index.html`, `README.md`, and this file before this pass's
  edits, and no `*.json` file at all. The first pass's deletion holds.

## Tests and verification (exact results)

There is still no build system, test harness, or package manifest in
this repo, so there was no build or test command to run; none was added
to the tree. Verification used throwaway checks outside the tree:

- `node --check` on the extracted inline script (71,047 bytes): **pass**.
- Clean-checkout serve test: the three tree files were copied to
  `/tmp/bfy-clean` before this pass's edits and served with
  `python3 -m http.server 18741`. `GET /index.html` returned **HTTP 200,
  97,013 bytes**, and `cmp` confirmed the served bytes are identical to
  the tree copy. `GET /README.md` returned 200 (the pre-rewrite copy).
  The server was terminated after the test.
- `html.parser` structural parse of `index.html`: **0 mismatched tags**,
  no unclosed tags at EOF.
- Source scans: exactly **4 external hosts** (`cdn.tailwindcss.com`,
  `unpkg.com`, `api.themoviedb.org`, `image.tmdb.org`); **26**
  `api_key=` sites; **1** `TMDB_API_KEY` definition; **0** plaintext
  `http://` URLs and **0** protocol-relative URLs; the key identifier
  is absent from both the `saveState` and `exportData` field lists; a
  private-key/token pattern scan (private-key headers, `AKIA`, `ghp_`,
  `AIza`) found no hits — the TMDB constant is the only credential in
  the tree.
- `.gitignore` pin (throwaway git repo): `git check-ignore` lists both
  dated backup names from the pattern on line 3 and does not list
  `keep.json`; `git status` agrees.
- `index.html` untouched: tree and clean-copy SHA-256 prefixes match
  (`1747d152afa4acdc`…), CRLF preserved (1,234 CRLF lines, 0 bare LF).

Nothing was removed in this pass. `index.html` is byte-identical to its
pre-pass state; `README.md` content was replaced (title kept) and
`.gitignore` is new.

## Unverified, plainly

- No browser was opened. Visual layout, Tailwind/Phosphor runtime
  behaviour, and real-browser execution of the inline script were **not**
  exercised; the serve test proves HTTP delivery only.
- Live TMDB responses, including whether the embedded key is currently
  valid, and live CDN availability were **not** tested; no external
  network call was made in this pass.
- `file://` opening was not tested. The README recommends serving over
  HTTP; whether every feature works from `file://` in each browser is
  unverified rather than claimed either way.
- Out-of-theme areas (scoring quality, accessibility, mobile layout)
  were not re-audited in this targeted pass.
