# Golf In The Numbers

Static site for the Golf In The Numbers YouTube channel. GitHub Pages serves it at [golf.sportsinthenumbers.com](https://golf.sportsinthenumbers.com). Built the same way as the [Football In the Numbers site](https://github.com/secretdevlab/nfl-sportsinthenumbers-site): `scripts/build.py` writes plain HTML from `data/videos.json`, and the generated files are committed.

Data sources for the videos: ESPN golf (tournament fields, leaderboards, results) and the Official World Golf Ranking (OWGR).

## Placeholders to fill in

| What | Where | Until then |
| --- | --- | --- |
| Google Analytics 4 measurement ID | `GA_MEASUREMENT_ID` in `scripts/build.py` (currently `G-XXXXXXXXXX`) | no analytics snippet is written |

The YouTube channel is set in `data/videos.json`: id `UC5Bw3epZnOQ9EZyzsdVxO_A`, url `https://www.youtube.com/@golfinthenumbers`, and a subscribe url with `?sub_confirmation=1`. The header, home page, About page, and footer link to it.

After any change, run `python3 scripts/build.py` and commit the result.

## Brand

`assets/logo.png` is the wordmark with the black background removed. The About page shows it. `assets/mark.png` is the ball-and-bars symbol cut from that logo; the header uses it instead of the typeset "G" badge, because the full wordmark does not read at header size. `assets/banner.jpg` (1920×1080) is the home page hero. `assets/og.jpg` (1200×630) is the wordmark on black. `assets/favicon-32.png`, `assets/apple-touch-icon.png`, and `favicon.ico` are the header symbol.

## Colours

Accent `#6AE132`, sampled from the lower fill of the lime "NUMBERS" letters. `--accent-text` is `#80EA39` and `--accent-hot` is `#94F33F`, lighter stops on that same letter gradient. Translucent greens use `rgba(106, 225, 50, ...)`.

## Add a video

Same rules as the Football site. Confirm the upload is public, then add an object to the front of the `videos` array in `data/videos.json` (newest first). Copy figures only from that video's stats lock. Do not round, update, or fill in a number that is not in the lock. Every stat needs a `lockQuote` (an exact snippet from the lock containing every number in the label and value) and a source. Optionally check against the lock files:

```bash
python3 scripts/check_stats.py /path/to/lock/files
```

Then rebuild:

```bash
python3 scripts/build.py
```

A video object:

```json
{
  "id": "VIDEO_ID",
  "slug": "short-kebab-title",
  "title": "Exact public title",
  "date": "YYYY-MM-DD",
  "format": "short",
  "statsLock": "stats_lock_file.txt",
  "summary": "A few sentences. Only locked figures.",
  "description": "Meta description. Only locked figures.",
  "highlights": [
    {"value": "FROM THE LOCK", "label": "Label", "detail": "Only locked context"}
  ],
  "stats": [
    {
      "group": "Group",
      "items": [
        {
          "label": "Label",
          "value": "Figure copied from the lock",
          "lockQuote": "exact substring of the lock file",
          "sources": [{"name": "ESPN", "url": "https://..."}]
        }
      ]
    }
  ]
}
```

`format` is `short` or `long`. No videos are listed yet; none have been published.

## Local preview

```bash
python3 -m http.server 8080
```

Open `http://127.0.0.1:8080/`.

## Pages hosting

`CNAME` contains `golf.sportsinthenumbers.com`. `.nojekyll` is present so GitHub Pages serves the files as they are. In the repo settings set Pages to deploy from the `main` branch, root folder. DNS: a `CNAME` record, host `golf`, value `secretdevlab.github.io`.

Headings use [Barlow](https://github.com/jpt/barlow), licensed under the SIL Open Font License. See `assets/fonts/OFL.txt`.
