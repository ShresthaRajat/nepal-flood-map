# Nepal Flood 2026 — Bhote Koshi & Trishuli

Interactive map of the 26 August 2026 glacier-collapse flood along the Lhende, Bhote Koshi and
Trishuli rivers, Nepal. Merges two sources:

- **Base layers**: open satellite imagery (Sentinel-1/2, PlanetScope, SkySat, Pelican, Vantor
  WorldView-2/3 and Legion) registered and tiled for before/after comparison, plus Copernicus
  GLO-30 contours. Carried over from the earlier `trisuli-flood-map` project.
- **Detail layers**: Humanitarian OpenStreetMap Team response data from HDX — flood extent,
  OSM/Overture features with Standing/Damaged/Destroyed status, fAIr AI damage, ground-reported
  bridge conditions.
- **Bridge type and repair**: every bridge ground report is classed motorable, footbridge or
  type-not-recorded from the OSM span next to it, and coloured by repair status — destroyed,
  damaged, under repair, repaired — from `data/bridge_status.json`, a hand-maintained file
  compiled from NDRRMA situation reports and press coverage.
- **Road accessibility**: both road overlays are coloured by whether a vehicle gets through today
  — white restored, orange under repair, red destroyed, closed or unreported — from
  `data/road_status.json`, 23 corridor segments compiled the same way. A curated route describes a
  route, not an alignment, so the per-segment damage grade wins: a stretch Copernicus or OSM records
  as destroyed stays red however open the route through it is. Routes being open is shown by the
  corridor ribbons at low zoom, which is also how the hill detours appear at all.
- **Road condition**: Copernicus EMS rapid-mapping grades (EMSR927) for every road and bridge
  segment in four assessed areas, plus a computed overlay of roads inside the observed flood extent.
- **Ground evidence**: geotagged photographs and videos from the community
  [Rasuwa Flood Evidence Map](https://archive.rasuwaflood.org/), read live where the browser is
  allowed to and otherwise from an hourly snapshot. Crowd-sourced and unverified; rights stay with
  the photographers.

[![Trisuli Bazar: Esri basemap on the left, Vantor WorldView-2 of 28 Aug 2026 on the right, with the observed flood extent and volunteer-recorded destroyed and damaged features in dark red](docs/img/trisuli-bazar-swipe.jpg)](https://shrestharajat.github.io/nepal-flood-map/#m=swipe&pre=none&post=post_wv02_20260828&c=85.15298%2C27.92922&z=15.68&s=73.3&b=esri&ov=-hot_bridges%2C-bridge_damage%2C-hydro%2C-fair%2C-fair_aoi)

*Trisuli Bazar reach, swipe view. Left: pre-flood Esri World Imagery. Right: Vantor WorldView-2,
28 Aug 2026. Dark red: observed flood extent and volunteer-recorded destroyed or damaged features
from OpenStreetMap; olive: GLO-30 contours. [Open this view](https://shrestharajat.github.io/nepal-flood-map/#m=swipe&pre=none&post=post_wv02_20260828&c=85.15298%2C27.92922&z=15.68&s=73.3&b=esri&ov=-hot_bridges%2C-bridge_damage%2C-hydro%2C-fair%2C-fair_aoi).*

Layout:

- `index.html` — the map (MapLibre GL, swipe compare)
- `tiles/<layer>/{z}/{x}/{y}.webp` — Web Mercator imagery pyramids; `tiles/contours/` vector tiles
- `data/imagery.json` — imagery catalogue read by the app
- `data/hdx/` — HDX downloads (GeoJSON + PMTiles), 3 Oct 2026 snapshot
- `tools/` — reproducible build scripts, including `imagery_watch.py` (6-hourly scan for new scenes; see
  docs/ARCHITECTURE.md)

## Run it locally

The site is static, with no build step and no npm dependencies. It needs a server that supports
HTTP Range requests (PMTiles is read by byte range), so use the one in the repo:

    git clone --depth 1 https://github.com/ShresthaRajat/nepal-flood-map.git
    cd nepal-flood-map
    python3 tools/serve.py          # http://127.0.0.1:1111/index.html
    python3 tools/serve.py 8080     # or another port

The imagery tiles are committed to the repo, so even a shallow clone is a large download.

## Built with

- MapLibre GL JS 6.8.0 and pmtiles 4.5.0, loaded from unpkg
- Plain HTML, CSS and JavaScript
- Python and GDAL for the data and tile pipeline
- GitHub Actions for refreshes, GitHub Pages for hosting

## Status

Maintained as of December 2026. A daily job re-runs the automatable parts of the data pipeline
([docs/DAILY_REFRESH.md](docs/DAILY_REFRESH.md)) and an hourly job refreshes the ground evidence
snapshot. Some figures, such as casualty numbers, are transcribed by hand and can lag.

## Licensing

The code in this repository (`index.html`, `app/`, `tools/`, `docs/`) is MIT
licensed, see [`LICENSE`](LICENSE). The imagery and data under `data/` and
`tiles/` are third-party works under their own terms — several imagery layers
are non-commercial (CC BY-NC 4.0) and vector data is ODbL. See
[`docs/LICENSING.md`](docs/LICENSING.md) for the full source-by-source
breakdown and what it means for reuse.

## Disclaimer

This is an independent volunteer visualisation, not an official government or
humanitarian source. Damage statuses (Standing / Damaged / Destroyed), fAIr
AI damage detections, and bridge ground reports are provisional remote and
crowd assessments as of the 3 October 2026 HDX snapshot, and may be wrong,
incomplete, or outdated. Do not use this map for navigation or operational
decision-making without independent verification. Imagery layers are
registered approximately; positions may be offset by tens of metres.
