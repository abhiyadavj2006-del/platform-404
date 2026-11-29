# Platform 404 — The Last Train Home

A 404 Hackathon (hax.baby) entry. One unforgettable 404 page, served with a true
HTTP 404 for any missing route.

**World:** Haunted — "The Lost Wing".
**Concept:** "Platform 404: The Last Train Home" — a deserted midnight railway
platform. One gentle ghost, the Station Master in a lavender uniform. One exit:
the last train home. No jump scares, no blood, nothing gory. Keep it kind.

## Files

| File | What it is |
| --- | --- |
| `404.html` | The main experience. Single self-contained file (inline CSS + JS). |
| `index.html` | The home page ("Station Concourse"). Returns 200. |
| `README.md` | This file. |
| `STORY.md` | The short project story for the submission form. |

## Stack

Plain HTML, CSS and JavaScript. No build step, no framework, no external
images, fonts or scripts. Everything — the ghost, the train, the lever — is
hand-made with inline SVG and CSS. Total size of all four files is ~25 KB (the two pages together are ~21 KB).

## Run locally

```bash
cd platform-404
python3 -m http.server 8000
```

Then open http://localhost:8000/ for the home page and
http://localhost:8000/404.html for the 404 experience.

(You can also just open `index.html` directly in a browser, but the local
server is the honest test: it serves the files over HTTP like GitHub Pages
does. Note that `python3 -m http.server` returns its own generic 404 page
for missing routes — it does **not** serve a custom `404.html`. The custom
404 behaviour below only happens on GitHub Pages.)

## How 404 routing works on GitHub Pages

GitHub Pages serves the repo's `404.html` for any missing route, with a real
HTTP 404 status code. So once this repo is published:

- `/` → `index.html` (200)
- `/anything-that-does-not-exist` → `404.html` (404)
- `/deep/lost/page` → `404.html` (404)

Verify after publishing:

```bash
curl -I https://abhiyadavj2006-del.github.io/platform-404/this-does-not-exist
curl -I https://abhiyadavj2006-del.github.io/platform-404/deep/lost/page
```

Both should answer `HTTP/2 404`. The page itself must stay at `404.html`
in the repo root — that filename is what GitHub Pages looks for.

## The interaction

The visitor pulls a **signal lever** (a real `<button>`, keyboard-operable:
Tab to it, Enter/Space to pull). The signal turns green, the ghost train
slides into the platform on a CSS animation, and a ticket stub appears with
the hidden message:

> "You were never lost — only early. The last train always comes home."

Visitors who prefer reduced motion get the train and ticket instantly, with
no animation (`prefers-reduced-motion` is respected).

## The escape route

A "← Back to Home" link to `/` sits at the top of the 404 page, the
timetable's final stop ("HOME — the last train") also links to `/`, and the
ticket stub has a "Board the last train →" link to `/`. Someone who skips
the interaction still knows what broke and how to leave — in a fresh tab
with zero history.

No sound anywhere. No trackers.

## AI disclosure

Built with help from **Muse** (planning, code and copy). No other AI tools
were used.

## Credits

No third-party assets were used. The ghost, the train, the timetable and the
lever are all original, hand-made for this entry. Palette: museum black
`#0b0b14`, lavender ghost `#cbb3ff`, moon violet `#8a6fd6`, candle paper
`#f3ead8`.
