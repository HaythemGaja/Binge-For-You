# Binge-For-You

A single-page movie and TV recommendation app. Pick 1 to 3 seed titles you
love, and the page trains a small on-device model (genre, theme, and
cast/crew weights) to rank a personalized feed. It also has feed filters,
mood sliders, Explore charts, Watch Later and Watched lists, model retrain
and decay, and JSON backup export/restore under Settings.

There is no build step, package manifest, or test suite. The whole app is
`index.html`: markup, styles, and one inline script.

## Run it

An internet connection is required at runtime. The page loads Tailwind CSS
and Phosphor Icons from CDNs and fetches all titles, posters, credits, and
recommendations from the TMDB API in the browser.

Serve the folder with any static file server, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. Any static host works too, including
GitHub Pages: `index.html` sits at the repo root and references no local
files besides itself.

## TMDB API key

Calls to TMDB authenticate with a v3 API key held in the `TMDB_API_KEY`
constant near the top of the inline script in `index.html`. A key embedded
in a static page is visible to every visitor by design, so treat the
embedded key as public: replace it with your own key before redistributing
this app, and restrict your key by HTTP referrer in the TMDB dashboard.
Keeping a key secret requires a small server-side proxy, which this static
app does not have.

This product uses the TMDB API but is not endorsed or certified by TMDB.

## Data and backups

Everything is stored locally in the browser under the `localStorage` key
`bingeForYouState`. The only network destinations are the two CDNs above
and TMDB (`api.themoviedb.org` for API calls, `image.tmdb.org` for
posters); search text and list actions are sent to TMDB as part of those
requests, and nothing else is collected or sent anywhere.

Settings → Export Backup downloads `BingeForYou_Backup_<date>.json`
containing your seeds, lists, weights, and full interaction history.
Treat that file as private personal data and never commit it to a
repository; the pattern is covered by `.gitignore`. Restore Backup reads
the same format back.
