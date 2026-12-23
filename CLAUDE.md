# CLAUDE.md

Context for working on this repo.

## What this is

`index.html` is the whole app: one self-contained page (inline CSS, SVG and plain JS, no build step, no dependencies besides Google Fonts). Keep it that way: no bundler, no frameworks, no remote images.

It is published in two places, which must stay identical:

1. **GitHub Pages**, from `main` at the repo root: https://ammrlhkm.github.io/madinah-guide/
2. **The owner's claude.ai artifact** "Madinah Ziyarah guide", slug `73f79f6d-51e5-49bb-a94e-abb7afe83708`, shared with the organization.

After changing `index.html`: syntax-check, commit, push, then republish the artifact from the file (`publish_files` with the live `base_version` and `shared_live: "org"`). Update the `<meta name="claude:search">` description when features change; keep it under 600 characters.

## Installable app (GitHub Pages only)

`manifest.webmanifest`, `icons/` (drawn from `icons/icon.svg` with ImageMagick) and `sw.js` make the GitHub Pages copy installable and usable offline. The service worker registers only on `*.github.io`; the claude.ai sandbox refuses service workers. `sw.js` serves from cache and refreshes in the background, so a new version shows on the second load. Bump `CACHE` in `sw.js` only when the list of core files changes. When republishing the artifact, send these files along with `index.html` so the copies stay identical.

## Layout of index.html

Search for these comment markers:

- `/* Masjid map: traced ...` defines the gate-map data and drawing: `GP` (gate positions), `GR` (gate names, sides, notes), `WOMEN`, `OP` (outer 300-series gates), `lms` (tappable landmarks, including the old-mosque detail items) and `map.innerHTML` (the gate-map SVG).
- `/* ================= geography` covers the city map: `P(lat,lon)` projection, `places`, terrain and roads.
- `/* Haram at city scale` draws the mosque on the city map from the same gate-map geometry.
- `/* ================= map engine` handles pan and zoom (`Engine`). There is one map: `CE` drives `#city`, and the gate map is a `<g id="map">` placed inside it at its true position (`U2C`, `SX`, `SY`, mounted in `#haramArt`). `ME` is a thin adapter that converts gate-map units to city units for `focus`/`target`/`fly`. `updCity` sets the detail levels by view width in 10 m units: `#map.z1` at `MZ` (60) shows gates and labels and switches the sheet to the mosque (`mview`), `.z2` at `MO` (34) shows the outer 300-series gates, `.zoomed` at `MD` (12) shows the `.hi` old-mosque layer and hides `.lo`. Gate and outer-gate markers sit in counter-scaled `.gs` groups so they keep a steady size on screen.
- `/* ---------- sheet` and `sheet renderers` hold the bottom sheet (`renderHome`, `pickGate`, `pickPlace`, `showLM`, `showOut`, `insideHTML`).
- `/* ---------- illustrations` contains the SVG scene helpers (`frame`, `palm`, `minaret`, `dome`, `arches`, `umbrella`, `ground`, `ART`).
- `/* ---------- mosque history` holds `ERAS` (11 eras with footprint, qibla line, minbar and mihrab markers and notes), `ERA_ART`, `drawEra`, `showEra`. The sheet is in `mode==='hist'` while it's open.
- `/* ---------- rituals` has the duas in `DU` (`ar`, `tr`, `en`, `ms`, `ref`, optional `long` and `nolong`) and the sections in `R`. The Malay toggle is `body.ms-on`, stored in localStorage key `mz-ms`.

## Coordinates

- **Gate map units (U):** the official courtyard map, rotated north-up, roughly 1 unit ≈ 0.9 m. The building runs X 162.5–621.9 and Y 154.8–464.4, with the old-mosque section protruding at X 339–444, Y 411–464.
- **U to lat/lon:** `U2L(X,Y) = [24.46996-(Y-154.8)/309.6*0.00263, 39.60911+(X-162.5)/459.4*0.00412]`. This was fitted to the OpenStreetMap mosque outline and agrees with it closely.
- **City map units:** `P(lat,lon)`, where 1 unit = 10 m. `MU(X,Y)` converts gate-map units to city units.
- **OpenStreetMap ways:** mosque `461699097`, al-Baqi `65541621`. Their simplified outlines are stored as `BLDLL` and `BAQILL`.

## Checking changes

There is no test suite. Before publishing:

- Syntax-check the scripts:
  `node -e "const s=require('fs').readFileSync('index.html','utf8');for(const x of s.matchAll(/<script>([\s\S]*?)<\/script>/g))new Function(x[1]);console.log('ok')"`
- To eyeball a map, extract the SVG-building code, eval it in node with small stubs for `$`/`document`, write the SVG and rasterise it with ImageMagick (`convert`). ImageMagick ignores `fill-opacity`, `light-dark()` and CSS variables, so solid fills in those renders are expected.
- Test layout at phone size in a browser (for example headless Chromium through Playwright at 412×860), not only by rendering the map: check the header is at the top, the tabs at the bottom and `window.scrollY` stays 0. Map renders miss page-level bugs such as a stray closing tag.
- If no browser can be run, say so when reporting.

## Colours and lines

- Don't use CSS `light-dark()`: older iPhones don't support it. Every themed colour is a variable defined three times near the top of the first `<style>`: in `:root`, in `@media (prefers-color-scheme:dark)`, and in `:root[data-theme=dark]`. Add new ones to all three blocks.
- Map labels and fills that must stay readable in dark mode use the named variables `--lg`, `--br`, `--pk`, `--rd`, `--umb`, `--umbs`, `--p1`, `--p2`, `--p3`, `--bldc` and `--grill`, not fixed hex colours.
- Gate-map strokes use `vector-effect: non-scaling-stroke`, so `stroke-width` is in screen pixels at every zoom. Dash patterns are unified in CSS. Historic or approximate outlines are dashed brown (`--br`); real structures are solid.

## Content rules

- Religious content must carry sources. Mark scholars' wording as not hadith, and mark approximate positions and dates as approximate. Don't invent hadith numbers; if unsure, cite the collection without a number or say it is uncertain.
- Malay translations are the assistant's own, checked against the Arabic and English; the page says so.
- Pictures are drawn SVG illustrations, captioned "Illustration". Remote images don't load inside the claude.ai artifact.
- The page names the owner's hotel (Grand Plaza Al Madina); the owner knows the GitHub copy is public.
