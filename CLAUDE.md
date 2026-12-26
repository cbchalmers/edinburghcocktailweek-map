# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

An unofficial interactive map of Edinburgh Cocktail Week 2026: the bars on the £6 Signature and £9 Prestige cocktail lists, plus the Cocktail Village. It's a static site with no build step and no package manager. Its address is https://ecw-map.cbchalmers.workers.dev on Cloudflare Workers, and each push to `main` deploys to production.

The repo is public at https://github.com/cbchalmers/edinburghcocktailweek-map. Its GitHub description, website link and topics are set with `gh repo edit`, not in files. Everything committed is public, so keep secrets, personal paths and local tooling config out of it; the local `.claude/` folder is excluded via `.git/info/exclude`.

## Commands

```bash
python3 -m http.server 4173 -d public   # run locally; fetch() of data/*.json needs HTTP, not file://
python3.14 scripts/update_venues.py        # re-scrape ECW pages + geocode new addresses → public/data/venues.json
python3.14 scripts/build_basemap.py        # re-fetch OSM via Overpass → public/data/basemap.json (rarely needed)
```

The scripts use only the Python standard library and run on Python 3.14; on macOS, plain `python3` can be Apple's 3.9, which no longer gets security fixes. There are no tests, linter or build. Check changes in a browser at both desktop and phone widths (~375px).

## Architecture

The whole app is `public/index.html`: inline CSS, then one inline module script (`type="module"`) wrapped in an async IIFE. The IIFE loads `data/venues.json` and shows the list straight away; `startMap()` adds the map once `data/basemap.json` and the map library arrive. The map is MapLibre GL JS 6.23.1, loaded with a dynamic `import()` from jsDelivr; it loads its own worker file from there. The version is pinned in two places in `index.html` (the `modulepreload` link and the `MAPLIBRE` constant), which must match. v6 needs WebGL2. `public/` is served as-is.

**Hosting**: `wrangler.jsonc` configures an assets-only Cloudflare Worker (no script), deployed from GitHub by Workers Builds with `npx wrangler deploy`. Its `name` must match the Worker's name in the dashboard, or builds fail. Response headers are in `public/_headers`. The old `edinburghcocktailweek-map.vercel.app` address redirects here from a Vercel project that isn't connected to this repo; deleting that project ends the redirect. Saved bars are in `localStorage`, so they don't carry over to a new address.

MapLibre replaced Leaflet + leaflet-rotate because that plugin made the canvas basemap drift away from the pins while zooming and rotating. MapLibre zoom levels are one lower than Leaflet's for the same scale.

**Venue data** (`venues.json`): `{updated, village, venues}`. `venues` is an array of `{id, tier, price, name, address, area, lat, lng, hours?, cocktails:[{name, ingredients, tags, photo}]}`, where `tier` is `signature` (£6) or `prestige` (£9). One venue can have several cocktails; for example, The Raging Bull has three. Tags are `VE`/`AC`/`DF`/`NA`; DF means "dogs welcome", not dairy-free, so the page always shows tags in words (`FEATS`), never as codes. `village` holds the Cocktail Village text, its pop-up bars, its street food, its position and a dated `schedule` ({start, end, week}) for "open now"; the script warns if ECW's village hours text changes, because that schedule is hard-coded. If the text is missing, as it is once the festival ends, the script warns and keeps the hours already in `venues.json`.

**Photos**: `photo` is ECW's Squarespace CDN URL for that cocktail's picture, scraped from the image that precedes each block on the ECW page. The page requests sizes with `?format=300w` (list) and `?format=500w` (popup). Images are hotlinked, not committed, because they're ECW's. `fix_photo_swaps()` swaps photos back when ECW shows them against the wrong bar (it did for Bar 1819 ↔ Metro).

**Opening hours**: `hours` is `{text, week, source, url, checked, official, note}`. `text` is OpenStreetMap `opening_hours` syntax. `week` is 7 lists (Mon..Sun) of `[open, close]` minutes, with close > 1440 for after midnight, or null if `parse_opening_hours()` can't handle the text (the page then shows the text instead of a status). Sources in priority order: `scripts/hours_manual.json` (keyed by venue id, researched from bars' own websites), then the `opening_hours` tag of the matching OSM place (fetched via Overpass, matched by name within 150 m). Anyone can edit OSM, so OSM text that `parse_opening_hours()` can't handle is left out unless it's been copied into `hours_manual.json` with `source_type: "osm"`, which keeps the OpenStreetMap credit. The refresh prints old and new hours for each bar whose hours changed; read them before pushing. The page computes open/closed in Europe/London time (`hoursStatus()`), so it's right wherever the viewer is. The `AREAS` constant in `index.html` fixes area order and colours, and its names must match the area strings that `update_venues.py` writes.

**Venue ids** are a slug of name + postcode, with `-prestige` added for Prestige bars. They're the keys for saved bars in `localStorage`, so they must stay stable across data refreshes; the script refuses to write duplicate ids. Saved ids that aren't in the data are kept in `localStorage` but not shown, in case the bar returns.

**Filtering is per cocktail.** At load time each cocktail gets `spirits`, `styles` and `has.{egg,dairy}` from the regexes in `SPIRITS`, `STYLES` and `AVOID`, which run over the cocktail's name plus ingredients. `cocktailMatches(c)` applies the spirit, style, "leave out" and feature filters. A venue is shown if any of its cocktails matches, and in the list and popup the cocktails that don't match say so in words and have a faded photo. Don't fade the text: it fails contrast. Tier, area, saved and search filters apply to the venue as a whole. Search text goes through `searchable()`, which ignores case, accents and apostrophes and treats "whiskey" as "whisky".

**Scraper** (`scripts/update_venues.py`): turns each ECW page into plain text lines and parses them as a fixed pattern of name, address, cocktail, ingredients, then an optional tag line. Area headings and legend lines are skipped. The Prestige page has no areas, so each Prestige bar takes the area of the nearest Signature bar. The source pages have typos, which are handled by `ADDRESS_FIXES`, `PREFER_NOMINATIM` and the `AD`→`AC` tag fix. `scripts/geocache.json` (address → `[lat, lng]`) is checked first; only new addresses are geocoded. New addresses use the Nominatim result when it's within 250 m of the postcodes.io postcode centroid, and the centroid otherwise. Before saving anything, `check_rows()` stops if a listing was misread or a photo isn't a plain address on ECW's image host, and `check_against_current()` lists what changed and stops on a drop of more than 10% in bars, cocktails, hours, photos or tags; `--accept-changes` overrides that check only. `venues.json` has one bar per line, so Git diffs show which bars changed. To move a pin by hand, edit the cache and re-run. After a refresh, check new or moved pins on the map.

**Basemap** (`basemap.json`): there are no map tiles. The streets, parks, water, rail and sea are OSM geometry simplified with Douglas-Peucker. Coordinates are delta-encoded integers (lat/lng × 1e5); `decode()` in the page turns them into GeoJSON `[lng, lat]`. The sea polygon is made by joining coastline ways, starting from the easternmost one, and closing the shape to the north. `setupBase()` adds each layer as a GeoJSON source plus fill or line layer once the style has loaded. `labels` holds `[name, lat, lng, rank, angle]`; there's one symbol layer per rank, each with its own `minzoom`, with `text-rotate` set to the angle and `text-rotation-alignment: map`.

**Map text** needs glyph PBFs. They're self-hosted in `public/fonts/<fontstack>/<range>.pbf`, taken from OpenFreeMap's Noto Sans. Only ranges 0-255 and 8192-8447 are present. If a name ever needs other characters, add that range or MapLibre will log 404s and skip those glyphs.

**Pins** are `maplibregl.Marker`s with our own HTML element (`makeMarker()`), so the CSS pins and 32px tap targets are unchanged. Bars with identical coordinates are drawn `PIN_GAP` (16 m) apart, using `v.pin`; distances use the real `v.lat`/`v.lng`. MapLibre moves them in its render loop, so they stay locked to the map. Pins have `tabIndex = -1`, because the list opens every bar too. There's one shared `popup`, filled by `openPopupFor(id)`. `fitPopup()` then pans the map until the whole popup shows, and `--pop-max` caps its height to the map's, because on phones the map is shorter than a full popup. The south edge of `EDINBURGH` (`maxBounds`) is loose so this also works for the southernmost bars. **Bar names** are the `venue-names` symbol layer at zoom ≥ `NAME_ZOOM` (15), with `text-variable-anchor` left/right and `symbol-sort-key` priority (active, then saved, then Prestige). An invisible `pin-blockers` icon layer sits above it, so MapLibre's collision detection keeps names off the pins.

**Theming**: all colours are CSS custom properties on `:root`, redefined for `prefers-color-scheme: dark` and for `[data-theme]`. Map layers can't use CSS variables, so `styleBase()` reads them with `getComputedStyle` and calls `setPaintProperty`; it runs again when the theme changes. Any new map colour needs to be added there as well as in the CSS. `--ctrl-filter` inverts MapLibre's built-in control icons in dark mode. A `forced-colors` block keeps pins, dots, pressed filters and the selected bar visible in Windows contrast themes, and turns that filter off because MapLibre supplies its own icons there.

**Load order**: nothing from another server may block the page. The script adds MapLibre's stylesheet itself, before our `<style>` so our rules win, and the Google Fonts link stays `media="print"` until it has loaded. The list renders from `venues.json` alone, with "Loading map…" in the map's place. `startMap()` then creates everything that needs MapLibre (map, popups, controls, pins) and catches up with any selection, filter or location from the meantime. Until then `map`, `popup` and `hoverTip` are `null` and `markers` is empty. `setupBase()` runs on the map's `load` event, which MapLibre holds back while the tab is hidden. Anything that touches sources or layers (`styleBase`, `updateNames`, the accuracy circle) checks `baseReady` first.

**Without the map**: only `venues.json` is essential. If the library, its stylesheet or the basemap fails or takes over 15 seconds, or there's no WebGL2, `showNoMap()` sets `mapFailed`, `.app` gets `no-map`, a note replaces the map, and each list entry gets its own directions link. Code that touches `map`, `popup` or `markers` must allow for this.

**Festival over**: after `village.schedule.end` (Edinburgh date), `showFinished()` shows a note in the header with the next dates from `NEXT_FESTIVAL` in `index.html`. For a new year, update that constant, the hard-coded schedule and expected hours text in `update_venues.py`, and the "2026" wording in the page.

**Map extras**: rotation is native: two-finger twist, right-drag or Ctrl+drag. The compass is part of `NavigationControl`. The locate and maximise buttons are small custom controls built by `buttonControl()`. Maximise is CSS-only (`.app.map-max`) followed by `map.resize()`, because iPhones don't support the Fullscreen API for elements. Areas in the list start folded each visit (`openAreas`) and open automatically when any filter or search is on, or when a pin in that area is selected.

**Interaction state**: `state` holds the filters and the sort order (`area` or `near`). Within a filter group the logic is OR for tiers, areas, spirits and styles, and AND for "leave out" and features. `render()` rebuilds both the list and the marker layer, puts keyboard focus back where it was (`keepListFocus()`), and refits the map unless it's called with `{refit: false}`. `markers` is a `Map` keyed by venue id, plus `"village"` for the Cocktail Village pin, which ignores filters. `select(id)` keeps the list and map in sync: it highlights the active pin, scrolls the list (not when the whole page scrolls), and opens the popup after `flyTo`. With `{focus: true}`, for a bar the visitor chose, keyboard focus moves into the popup, which is a `dialog`. Escape or the close button closes it, and `closedPopup()` returns focus to the row or pin it came from. In a row, the real control is the `.open-bar` button around the bar's name; the row's own click handler is a bigger target for mouse and touch. Saved bars are stored in `localStorage` under `ecw-saved` as venue ids. The page converts older saves, stored as positions in the Signature list, to ids on load.

**Location**: "Nearest to me" and the locate control call `navigator.geolocation.watchPosition`. This needs HTTPS or localhost. On the first fix the list switches to distance order. After that it re-sorts each time you move more than 30 m, without moving the map. If an update fails after a first fix, it keeps watching, and pressing either button starts afresh (`locFailing`). It stops if permission is refused or there was never a fix. The 5-minute timer updates only the opening statuses (`refreshStatuses()`), not the whole list. Walking time is the straight-line distance × 1.3 at 80 m per minute.

## iOS constraints (learned the hard way)

- Pins are HTML markers with a 32px tap target. In the Leaflet days, small SVG circles (and one SVG renderer per pin) caused hard-to-tap pins and memory-related tab reloads on iOS Safari, so don't turn them into tiny vector shapes.
- `overscroll-behavior: none` on `html, body` prevents pull-to-refresh while panning the map; keep it. What scrolls depends on the window, and `scroller()` in the script returns it:
  - Tall windows: only `.list` scrolls (`html, body` have `overflow: hidden`).
  - ≤760px wide and ≤900px high, which is most phones: the whole page scrolls, with the map and the bar above the list sticky. Fixed panes left as little as 30px for the list. `--stick` is the height of what's stuck above the list. Map height uses `svh`, so it doesn't change as Safari's bars hide.
  - Wider but ≤700px high: `.rail` scrolls.
  - "↑ Top" appears when the header has scrolled away.
- `#map` turns off user-select, the touch callout and the tap highlight, because a long press used to select the whole map.
- Hover tooltips are bound only when `(hover: hover)` matches.
- The Saved toggle lives in the always-visible sort bar, not in the collapsible filters. Before this, people on phones couldn't find where saved bars went.
- On phones (≤760px), `.rail` is `display: contents`, so the header, map and list become rows of the `.app` grid, or of a flex column when the page scrolls.

## Content conventions

- Keep the "unofficial" wording.
- Keep the link back to edinburghcocktailweek.co.uk.
- Keep the OpenStreetMap attribution (ODbL).

## Licensing

The code is MIT (`LICENSE`, © Chris Chalmers). The MIT licence doesn't cover the data, and the README's Licence section says so; keep that distinction if the data or licence changes:
- The bar and cocktail listings in `public/data/venues.json` and `scripts/geocache.json` come from Edinburgh Cocktail Week.
- `public/data/basemap.json` is derived from OpenStreetMap and is under the ODbL.
