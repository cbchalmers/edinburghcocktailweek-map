# Edinburgh Cocktail Week Map

An interactive map of every bar in [Edinburgh Cocktail Week](https://www.edinburghcocktailweek.co.uk):
the £6 Signature and £9 Prestige cocktail lists, plus the Cocktail Village. The official site
lists the bars but has no map, so this site plots them.

- Pins are coloured by area, and Prestige bars are gold-edged diamonds. Click one to see its cocktail photo, ingredients, opening hours and a walking directions link.
- Each bar shows whether it's open now (in Edinburgh time) and when it closes or next opens.
- Zoom in to see bar names on the map. Rotate the map with a two-finger twist, or right-click drag (Ctrl + drag) on a computer; the compass resets north.
- The map can be maximised, and the bar list can be hidden. Areas in the list start folded.
- The Cocktail Village at Festival Square has its own pin with opening times, pop-up bars and street food.
- "Nearest to me" uses your location to sort bars by distance and show walking times.
- You can search by bar, cocktail or ingredient. Accents and apostrophes don't matter.
- If the map can't load, the bar list still works, with a directions link for each bar.
- You can filter by list (Signature/Prestige), area, base spirit, style and flavour, and features (vegan alternative, accessible, dogs welcome, alcohol-free alternative). "Leave out" hides cocktails with egg white or foams, or with dairy, based on the listed ingredients.
- Once the festival is over, a note says so and gives the next dates.
- You can save bars to plan a night. Saved bars are stored in your browser.

It's a static site with no build step. The map is
[MapLibre GL JS](https://maplibre.org) (BSD-3-Clause), loaded from jsDelivr. The
basemap is drawn from embedded OpenStreetMap vector data, so there's no tile
server or API key. Map labels use Noto Sans (SIL Open Font License), with the
glyph files self-hosted in `public/fonts/`. Cocktail photos are loaded from Edinburgh
Cocktail Week's own image CDN, not copied into this repo.

## Structure

```
public/
  index.html          the app
  data/venues.json    bars, cocktails, coordinates, Cocktail Village (generated)
  data/basemap.json   simplified streets/parks/water/coastline (generated)
  fonts/              Noto Sans glyphs (PBF) for map labels
  _headers            cache and security headers on Cloudflare
scripts/
  update_venues.py    scrape the ECW pages + geocode → venues.json
  geocache.json       address → [lat, lng]; edit to correct a pin by hand
  hours_manual.json   opening hours researched from bars' own websites (wins over OpenStreetMap)
  build_basemap.py    fetch OSM data via Overpass → basemap.json
wrangler.jsonc        Cloudflare Workers config: serves public/ as-is
vercel.json           the same for Vercel, until the move to Cloudflare is finished
```

## Run locally

```bash
python3 -m http.server 4173 -d public
```

## Refresh the data

If the bar list changes:

```bash
python3.14 scripts/update_venues.py
```

The script lists what changed. If a listing was misread, or a lot of bars or details have
disappeared, it stops without saving anything. If a big drop is right, such as at the start of a new
festival year, run it again with `--accept-changes`.

The scripts need Python 3.14 and use only its standard library. Addresses already in
`scripts/geocache.json` aren't looked up again. New ones are geocoded with
postcodes.io and OpenStreetMap Nominatim, at about one per second. Known typos
in the source listings are fixed in `ADDRESS_FIXES` and `PREFER_NOMINATIM` at
the top of the script. Check any new bars on the map after a refresh.

The basemap rarely needs rebuilding:

```bash
python3.14 scripts/build_basemap.py
```

## Deploy

The site is moving from Vercel to Cloudflare Workers (static assets only, no
Worker script). To set it up in the Cloudflare dashboard:

1. Go to Workers & Pages → Create application and connect this GitHub repo.
2. Name the Worker `ecw-map`, to match `wrangler.jsonc`.
3. Leave the build command empty and keep the deploy command as
   `npx wrangler deploy`.

Each push to `main` then deploys. Until the move is finished, Vercel deploys
from `main` too, using `vercel.json`.

## Support

If the map helped your night out, you can [buy me a coffee](https://buymeacoffee.com/cbchalmers).

## Credits

The bar and cocktail data comes from edinburghcocktailweek.co.uk. This is an
unofficial fan project and isn't affiliated with Edinburgh Cocktail Week.
Map data © OpenStreetMap contributors, ODbL.

## Licence

The code is released under the [MIT licence](LICENSE). The licence doesn't
cover the data files or photos: the bar and cocktail listings and the cocktail
photos belong to Edinburgh Cocktail Week, and `public/data/basemap.json` is derived from OpenStreetMap
under the [ODbL](https://www.openstreetmap.org/copyright).
