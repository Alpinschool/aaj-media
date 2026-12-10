# AAJ media mirror (Alpinschool/aaj-media)

Photographs for the Persian translations of *American Alpine Journal* 2026 Climbs & Expeditions articles published on [kavehrs.com](https://www.kavehrs.com/aaj/).

## Rights

Translations on kavehrs.com are published with the permission of the rights holders as stated by the site owner. Original texts and photographs © American Alpine Club / respective authors. No additional license is claimed or invented here. Caption and photographer credits for each article live in that article’s `CREDITS.txt` and in the corresponding post on kavehrs.com.

## Layout

```
<date>-<slug>/<file>.jpg
<date>-<slug>/CREDITS.txt
manifest.json
.nojekyll
README.md
```

Example path once GitHub Pages is enabled from `main` / root:

`https://alpinschool.github.io/aaj-media/2026-10-01-aaj-sir-duk-west-shoulder/aaj-13201217320-1760729454.jpg`

kavehrs.com reads the public base from `_data/aaj_media_host.yml` (single line to change if the repo name or host differs). Intended repo name: `Alpinschool/aaj-media` (configurable).

## Optimization

Web images only (no `_originals`). Re-encoded as progressive JPEG, max width ≈ 1600px, quality ≈ 82. See `manifest.json` for per-file width/height/size/sha256.

## GitHub Pages

Enable Pages from branch `main`, folder `/` (root). `.nojekyll` is included so all paths are served as-is.
