# Knitdown

Draw a colorwork or lace chart and get written row-by-row knitting instructions, stitch counts and yarn estimates.

**Live site:** https://vadym-rogynskyi.github.io/knitdown-charts/

![Screenshot of Knitdown](cover.jpg)

## What it does

- Chart editor with eight stitches and four yarn colors
- Written pattern generated live, right side and wrong side
- Fabric preview drawn as real knit stitches
- Yarn length estimate from your gauge
- Row tracker for knitting along

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
