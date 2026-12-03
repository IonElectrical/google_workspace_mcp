# Handover: building a true-scale 3D site model ("virtual world") for a new location

**From:** the Claude Code session that built the Manchester-Boston Regional Airport model (Ion Electrical job #1988, RFP 2600049).
**For:** a new Claude Code session that will build the same kind of model for a different location.
**Written:** December 3, 2026.

Everything in this report comes from the committed code and docs in the repo. The chat where the MHT model was first built is gone. If this report and the code disagree, **the code wins**.

---

## 0. Read this first (for the new Claude)

1. **A working reference implementation already exists. Reuse it; don't rebuild from scratch.**
   - Repo: `ionelectrical/google_workspace_mcp`
   - Branch: `claude/mht-1988-hvac-3d`
   - Folder: `site_models/mht_1988_hvac/`
   - Get it with:

     ```bash
     git fetch origin claude/mht-1988-hvac-3d
     git checkout claude/mht-1988-hvac-3d
     ```

2. **What is reusable and what isn't:**
   - `pipeline/` and `tools/` are job-agnostic. Everything job-specific lives in one file, `job_config.py`.
   - For a new location: copy `pipeline/` and `tools/` into a new folder `site_models/<new_slug>/`, write a new `job_config.py`, and write a new analysis module only if the purpose differs from "rooftop units and route lengths".
3. **Read these files in this order:**
   1. `README.md`
   2. `job_config.py`
   3. `docs/HANDOFF.md`
   4. `SOURCE_LOG.md`
   5. `pipeline/prepare_site.py` (docstring and `main()`)
   6. `pipeline/hvac_routes.py` (docstring)
   7. `pipeline/export_web.py`
   8. `pipeline/build_blend.py`
4. **Ask Edward the intake questions in §11 before downloading anything.**
5. **Never commit or push, and never publish anything outside a private page, unless Edward says so.**

---

## 1. What the MHT model is and why it was built

A **true-scale, georeferenced 3D model** of the MHT terminal, pedestrian bridge and parking garage. It was used to check electrical estimating quantities:

- feeder and branch-circuit routes from the electrical rooms to the rooftop HVAC units;
- riser heights;
- roof-edge distances (fall protection);
- crane staging and pick radius.

It ships as three things:

| Deliverable | File | Notes |
|---|---|---|
| Blender model | `blend/MHT1988_Terminal_v1.blend` (~45 MB, Blender 4.5 LTS) | UTM metres, displays feet. Docs and the five import tools are embedded in the Scripting tab. |
| Browser viewer | `web/MHT1988_Terminal_Viewer.html` (~7 MB, single file, three.js r147) | Orbit, walk at 5.5 ft eye height, drive and fly modes, measure in feet, click to identify, layers, narrated tour. Hosted copy was a **private** claude.ai artifact. |
| Reports | `README.md`, `ROUTE_LENGTHS.md`, `MISSING_MEASUREMENTS.md`, `SOURCE_LOG.md`, `NEXT_PHOTO_LIST.md`, `docs/SITE_LAYOUTS.md`, `docs/ROOF_LEVELS.md`, `docs/FIELD_PHOTOS.md`, `docs/HANDOFF.md`, `utilities/UTILITY_ITEMS.csv` | Generated from the analysis wherever possible, so the numbers match the model. |

**Lineage:**
- MHT was the first reuse of a pipeline first built for **Wilton job #1976**, an EV-charger layout job. That Wilton folder is **not in this repo**.
- For MHT, Wilton's hard-coded values were moved into `job_config.py`, and the EV layout module was replaced by `hvac_routes.py`.
- The new location is the **second** reuse, so the generalisation should mostly hold.

---

## 2. Ground rules (they carried over from MHT; confirm them for the new job)

1. **No guessed numbers.** Every number is one of:
   - **MEASURED**, from a named dataset or a tape, wheel or registered scan;
   - a **CALCULATED ESTIMATE**, with its method written next to it;
   - listed in `MISSING_MEASUREMENTS.md`.

   Unit tags and room locations are never assumed. Candidates are labelled as candidates.
2. **No drone capture.** MHT is controlled airspace. Ask Edward whether that applies at the new site; default to no drone.
3. **No Google Photorealistic 3D Tiles** unless Edward sets the API key in Blender's preferences himself.
   - They are visual only and must never be measured.
   - They are never committed: the `*_google.blend` pattern is git-ignored.
   - They do **not** improve accuracy: photogrammetry is off by about a metre or more at roof edges.
4. **Security and privacy.** For sensitive sites (airports, government, utilities):
   - The viewer is private.
   - Nothing restricted goes in any output: no gates, checkpoints, security cameras, badging/SIDA, access routes or restricted-area boundaries.
   - The prepare step strips these through `REDACT` in `job_config.py` before anything is written.
   - Site photos are **not** committed; only their metadata is.
5. **No pricing** anywhere in the model, viewer or repo.
6. **Never put an API key in chat or in files.** No step of the pipeline needs one.
7. Nothing goes to a customer or GC without Edward's explicit approval.

---

## 3. Architecture

```
job_config.py  (everything job-specific: frame, datasets, centre rule, sites, rooms, redaction, viewer, tour)
     │
     ▼
pipeline/frame.py          coordinate frame: UTM ↔ local, state plane; self-test against pyproj
pipeline/fetch.py          downloaders: S3 listing, Overture GeoParquet range reads, USGS EPT lidar (no keys)
pipeline/prepare_site.py   download + preprocess → WORK/ (DEM, lidar, footprints, roof blocks, trees,
                           roads, water, structures, places, ground texture, meta.json with checks)
     │
     ▼
pipeline/<analysis>.py     JOB-SPECIFIC analysis → WORK/analysis.json   (MHT: hvac_routes.py)
pipeline/<analysis>_viewer.py  analysis → WORK/viewer_content.json + generated .md docs   (MHT: hvac_viewer.py)
     │
     ▼
pipeline/export_web.py     single-file HTML viewer (viewer_template.html + tour.json)
pipeline/build_blend.py    .blend with the same features as the viewer + embedded docs/tools
tools/*.py                 run inside Blender later: field points, Polycam registration, GIS layers,
                           orthophoto drape, Google-tiles alignment
```

**Generic feature format.** The analysis writes this; `export_web.py` and `build_blend.py` both read it. All coordinates are model metres, z in NAVD88.

| Type | Fields |
|---|---|
| `box` | `{c:[x,y,z_base], w, d, h, rot, mat, info}` (a unit or pad) |
| `poly` | `{p:[x,y,z,...]` or `xy + drape:true, mat, info}` |
| `tube` | `{p:[...], r, mat, info}` (a route or riser) |
| `line` | `{p:[...], color}` |
| `marker` | `{at:[x,y,z], mat, size, h, info}` |

Any feature can also carry `label` and `la:[x,y,z]`. The `info` text is what shows when someone clicks the feature, so put the number **and its basis** there.

**Order to run:**

```bash
# Python 3.11+: numpy scipy shapely pyproj pyarrow laspy lazrs rasterio requests pillow pyogrio
cd site_models/<slug>/pipeline
python frame.py                                   # transform self-check vs pyproj
python prepare_site.py --cache CACHE --work WORK --nhd <NHD_HU8>.gpkg --struct <STRUCT_State>.gpkg
python <analysis>.py --work WORK                  # -> WORK/analysis.json
python <analysis>_viewer.py --work WORK --docs ../ # -> viewer_content.json + docs
python export_web.py --work WORK                  # -> web/<viewer>.html   (--bare for the hosted page)
# Blender: Python 3.11 venv, pip install "bpy==4.5.*" "numpy<2" shapely
python build_blend.py --work WORK --out ../blend
```

The scripts find the config through `--config PATH`, then the `JOB_CONFIG` environment variable, then `../job_config.py`.

---

## 4. Coordinate frame (get this right first)

| Item | MHT value | For the new site |
|---|---|---|
| Horizontal CRS | NAD83 / UTM 19N, EPSG:26919, metres | Pick the UTM zone that contains the site's longitude: zone = floor((lon + 180) / 6) + 1; NAD83 zones are EPSG:269xx. |
| Vertical datum | NAVD88 metres (GEOID12B per the lidar metadata) | Read the datum from the lidar project's metadata. |
| Scene origin | X = E − 301,000; Y = N − 4,756,000; Z = 0 | Round the **resolved** centre to the nearest 1 km. |
| Blender units | 1 unit = 1 m, display set to feet | Same. The Measure tool then reads feet. |
| State plane | NH, EPSG:3437, US ft (parameters in `FRAME["state_plane"]`) | Use the new state's zone. `frame.py` computes it with its own Krüger series and checks it against pyproj. |
| Georef keys stored in the scene | `SRID`, `crs x`, `crs y`, `lat`, `lon`, `crs_note`, `vertical_datum` | The Blender tools read the origin from `crs x` / `crs y`. Don't hard-code it in the tools. |

**Centre is resolved from data, never typed in** (`CENTER_RESOLVE` in the config). At MHT the steps were:
1. Find a seed structure in USGS National Structures.
2. Pick the Overture "Terminal Building" footprint that contains most of the "1 Airport Rd" places.
3. Cross-check against the Overture airport place and the lidar roof.
4. Write every distance into the README.

**Lessons:**
- USGS Structures **had no point for the terminal itself**.
- The Overture "airport" place sat **1,106 ft from the terminal**.
- A USGS point and an Overture point for the same fire station were **1,603 ft apart**.

Always cross-check, and write the distances down.

---

## 5. Data sources (all public, no API keys)

| Layer | MHT source | What to change for a new site |
|---|---|---|
| Terrain | USGS 3DEP **1 m DEM**, project `NH_Coastal_2019_B19`, tiles `USGS_1M_19_x{x}y{y}_….tif` on `prd-tnm.s3.amazonaws.com`, read by range from S3 | Find the 3DEP 1 m project covering the site (TNM / `StagedProducts/Elevation/1m/Projects/`). Tiles are 10 km UTM tiles, picked from the area bounds. |
| Lidar points | USGS 3DEP **EPT** on `usgs-lidar-public.s3.amazonaws.com` (`NH_Coastal_2_2019/`, fallback `NH_Coastal_1_2019/`). 14.1 M points, 15.2 pts/m² in the detail area. | Find the EPT project(s) covering the site. List several: the pipeline uses the first one that returns points. Note the flight year. |
| Buildings, roads, places, land use | **Overture Maps** GeoParquet (S3 `overturemaps-us-west-2`), release `2026-10-21.0`, range reads (OSM-derived; buildings also Microsoft ML) | Use the latest Overture release. |
| Water (context) | USGS **NHD** HR HU8 `01070006` GPKG | Use the HU8 basin covering the site. |
| Landmark check | USGS **National Structures**, NH state GPKG | Use the new state's GPKG. |
| Field photos | iPhone HEIC from the Drive job folder: **EXIF metadata only** | Same approach (§7). |
| Orthophoto, parcels, FEMA, wetlands | Not loaded at MHT (empty collections, loaded later with the tools) | Load if the purpose needs them (state GIS clearinghouse, FEMA NFHL, NWI). |

**Rules used in `prepare_site.py`** (keep them):
- **Every layer records** its source, date and accuracy in `meta.json`.
- **Registration between layers is measured, not assumed:**
  - **Lidar ground vs DEM:** median 0.2 cm, RMS 2.1 cm over 200,000 points.
  - **Footprints vs lidar roofs:** search for the best shift, and apply it only if it is ≥ 0.5 m **and** gains > 2 % roof points. At MHT the best shift was (0.5, −1.0) m for a 1.4 % gain, so none was applied.
- **Detail area:** footprints from the config, buffered by `detail_radius_m`.
  - At MHT: 300 m around the terminal and garage, using 1 m terrain cells.
  - The overview reaches 1 mile, using 8 m terrain cells and coarse lidar heights.
- **Redaction happens here:** `REDACT` terms, place categories, infrastructure classes and aeroway classes are dropped before anything is written. At MHT that was 104 infrastructure features and 10 places.
- **Ground colour** is a lidar-intensity composite, labelled "NOT a photo".

---

## 6. Analysis methods that worked (from `hvac_routes.py` and `prepare_site.py`)

### Roofs
- **DSM:** the highest lidar return per 0.25 m cell, with gaps filled from the nearest cell.
- **Roof surface:** a grey opening of the DSM (6.25 m window) inside the footprint.
- **Equipment:** cells 0.8–6 m above that surface, grouped into blobs.
- **Unit candidates:** blobs whose size fits a packaged unit (`ANALYSIS["unit_detect"]`: 0.9–4.5 m tall, ≥ 2 m², 0.5 m cells).
  - Size comes from the blob's **minimum rotated rectangle**, ±1 ft per side.
  - Tags are attached only when the bid documents leave exactly one candidate. Otherwise candidates are numbered (B1, B2, …) and tagged later in `BRIDGE_UNIT_TAGS`.
- **Roof levels:** a histogram of the DSM inside the footprint (0.5 m bins, levels over 400 m²), checked against the drawings. At MHT the GP-1 "34 ft" note was within 3 ft.
- **Display roofs:** flat blocks traced from a 0.5 m roof grid:
  - per-cell max, then a 3 × 3 median;
  - levels snapped within ±0.25 m;
  - outlines simplified to 0.6 m with shared edges kept.

  They are for display only: **every number comes from the raw lidar**, and none changed when the display switched from a 1 m grid to blocks. Thin parapets under about 1 m are not drawn.

### Heights and distances
- **Grade:** median DEM in a 1.5–4 m band outside the footprint (MHT: 68.81 m NAVD88).
- **Riser height:** roof surface at the unit minus the room floor.
  - Ground-floor rooms use slab = grade, a stated CALCULATED ESTIMATE.
  - Rooms on upper or elevated levels get **only an upper bound**.
- **Roof-edge distance:** plan distance from the unit outline to the nearest cell more than 1.5 m **below** (a drop edge) and more than 1.5 m **above** (a wall). OSHA setbacks of 6 ft and 10 ft are drawn.

### Structures OSM doesn't have
The MHT pedestrian bridge had no footprint, so it was found in the lidar:
- the longest connected run of cells 7–14 m above ground touching both building footprints;
- the principal axis, a roof profile in 2 m bins, and a cubic roof fit;
- arches (narrow, spanning the deck) and wings (reaching past the deck edge) excluded;
- the deck drawn 4 m deep and labelled as drawing-only, because the underside is not visible.

### Interior rooms
- These are **never** in public data.
- They are drawn as a labelled **placeholder row on open ground** so nobody reads them as positions.
- Their location is the #1 item in `MISSING_MEASUREMENTS.md`.

### Crane staging (CALCULATED ESTIMATE)
- A placeholder pad clear of lidar objects.
- Pick radius to the unit centre and to its far corner, plus the unit weight from the documents.
- Height of the roof above the crane surface.
- Road closures are drawn as bands, with "width NOT measured" stated.

### Route-length check
- The model fixes the vertical part (riser) and the geometry around it.
- Horizontal interior runs stay NOT MEASURED until there are wheel, tape or Polycam readings.
- `ROUTE_LENGTHS.md` shows each of Edward's assumed lengths against what the model can say.

### Lidar coverage warning
Black EPDM roofs return few points: 61 % of cells at MHT. Two RTUs were simply missing from the lidar. **Report coverage**, and treat "not seen" as "not measured", never as "not there".

---

## 7. Field data loop (how the model gets from ESTIMATE to MEASURED)

1. **`NEXT_PHOTO_LIST.md`:** a prioritised capture list. Items marked Blocking are the ones that flip route lengths to MEASURED.
   - wheel or tape per route leg (room → riser → roof);
   - floor-to-floor heights;
   - Polycam scans with **4 control points** each;
   - nameplates (a close-up plus a wide shot from about 20 ft);
   - disconnects;
   - roof penetrations;
   - hatches.
2. **Photo matching by EXIF** (`FIELD_PHOTOS` in the config, `docs/FIELD_PHOTOS.md`):
   - Each photo's GPS (±10–50 ft) and **true heading** select the candidate within ±12°.
   - This identifies which unit is in the photo; it never measures anything.
   - Matched photos show as purple posts and sight lines in the viewer.
3. **Tools that run inside Blender** (Scripting tab):

   | Tool | What it does |
   |---|---|
   | `register_capture.py` | Fits a Polycam/GLB scan to the model from `CPn_scan` / `CPn_model` empty pairs (Umeyama similarity transform). Prints the scale and RMS in feet and stores them on the object. A scale far from 1.0 means a bad pair or a non-metric scan. |
   | `import_field_points.py` | Imports a CSV (`tools/field_points_template.csv`: id, type, tag, lat/lon or E/N, source, accuracy) and stands the points on the terrain. |
   | `import_gis_layer.py` | Imports Shapefile/GeoJSON, reading the CRS from the `.prj`: geographic, state plane ft, or UTM. Anything else is rejected with a message. |
   | `drape_orthophoto.py` | Drapes orthophoto tiles that come with world files. |
   | `google_tiles_to_utm.py` | Moves a Blosm Google-tiles import into the frame. Visual only, saved to a git-ignored `…_google.blend` copy. |

   > **Note:** the tools' docstrings still say "UTM 19N" and NH State Plane. For a site in another UTM zone or state, check each tool's CRS handling, and generalise it to read the zone from the scene or config before use.
4. **Fold it back in.** Update `job_config.py` (tags, photos) and `UTILITY_ITEMS.csv`, then rerun `analysis → viewer → export_web → build_blend`. Write wheel readings into `ROUTE_LENGTHS.md` as **MEASURED (wheel, date, who)**.

---

## 8. Viewer details (`export_web.py` + `viewer_template.html`)

- **Format:**
  - one self-contained HTML file, three.js **r147**;
  - geometry embedded as base64 little-endian float32 / uint32;
  - terrain heights quantised to 0.01 m.

  Target under 16 MB (`VIEWER["max_mb"]`). MHT came to ~7.3 MB.
- **Contents:**
  - terrain (1 m detail grid, meshed every 2nd cell);
  - detail buildings (lidar roof triangles plus walls);
  - overview buildings (roofs triangulated in the browser);
  - draped road and footway centrelines with street labels;
  - water;
  - the site features from `viewer_content.json`.
- **Controls:**
  - orbit;
  - walk (5.5 ft eye height);
  - drive and fly;
  - measure in feet;
  - click to identify (shows the `info` text);
  - layers and legend;
  - **narrated tour**.
- **Tour:** `web/tour.json` stops with `{placeholders}` filled from `viewer_content.json → tour_vars`.
  - **Narration may only use measured numbers or labelled estimates.**
  - Rewrite every stop for the new site.
- **Hosting:**
  - `--bare` builds the copy for a **private** claude.ai artifact.
  - **Check the sharing setting after publishing.** The MHT page came up as "Anyone with the link" and had to be switched to private.
  - Republish to the same link to update.

---

## 9. Blender build details (`build_blend.py`)

- **How it was built:** the `bpy` 4.5 wheel (4.5.15 used) in a **Python 3.11 venv**, with `numpy<2` and shapely. Alternatively: `blender -b --factory-startup -P build_blend.py -- --work WORK --out ../blend`.
- **Collections:**

  | # | Collection |
  |---|---|
  | 00 | Terrain |
  | 01 | Orthophoto drape (empty) |
  | 02 | Buildings, detail and overview; purple = height not measured |
  | 03 | Trees, from lidar canopy tops |
  | 04 | Water |
  | 05–07 | Flood, wetlands, parcels (empty, each named with the tool that fills it) |
  | 08 | Roads |
  | 09 | Utilities (empty, for field tags) |
  | 10–14 | One collection per site from the config |
  | 15 | Roof levels |
  | 20 | Cameras + lights: `CAM aerial` and `CAM eye level` per site |
  | 30 | Google 3D Tiles (empty) |

- **Object data:** numbers are stored as custom properties on each object (N panel → Item → Properties).
- **Embedded text blocks:** all the docs and the five tools, so the `.blend` is self-explanatory offline.
- **Size:** the MHT `.blend` is ~45 MB and **is committed**. Keep the new one under GitHub's 100 MB file limit, or ask Edward about Git LFS.

---

## 10. Environment lessons (cloud Claude Code session)

| Topic | Lesson |
|---|---|
| Scratch is temporary | Cached lidar, venvs and WORK/ disappear with the session. `prepare_site.py` re-downloads everything. Commit what matters (with Edward's OK); `CACHE/` and `WORK/` are git-ignored. |
| Hosts that worked through the proxy | `prd-tnm.s3.amazonaws.com` (DEM, NHD, Structures), `usgs-lidar-public.s3.amazonaws.com` (EPT), Overture's S3 bucket, the PyPI/npm registries. |
| Hosts that were blocked | `cdn.jsdelivr.net`: the viewer loads three.js from it in a normal browser, so the headless test used the same r147 files from the npm registry. Also `app.companycam.com` (photos not reviewed: export them to Drive or ask Edward to allow the host), NAIP / USGS imagery services, `flymanchester.com`, BuildingConnected. Check the new site's sources early; if one is blocked, use `read_documentation` (`environment.network`) and let Edward decide. |
| Photos | Pull from the Drive job folder, read EXIF (GPS, heading, time), commit **metadata only**. |
| Meeting context | Plaud recordings of the pre-bid and site walk held the unit positions, roof heights and crane constraints. Read them fully before tagging anything. |
| Lint | `uv run --frozen ruff check` / `ruff format` (the repo's pinned ruff, not a newer local one). |
| Viewer test | A headless Chromium/Playwright check that the page loads and renders before publishing. |

---

## 11. Recipe for the new location

### A. Intake: ask Edward before anything else
1. Address, and which building(s) or area are the subject. Job number and slug.
2. **Purpose.** What must the model answer? Examples: route lengths to rooftop units, EV charger layout, service and utility routing, crane and staging, site plan.
3. Is the site sensitive (airport, government, utility, healthcare)? Which terms must be redacted? Is the viewer private?
4. Drone allowed? Google 3D Tiles wanted (only with his own key in Blender)?
5. Documents: RFP / drawings (Drive folder), single lines, equipment schedules, the photo folder, Plaud recordings, CompanyCam.
6. Edward's own assumed numbers to check (like MHT's 250 / 120 / 120 / 60 ft).

### B. Build
1. Branch: `claude/<jobnumber>-<short-name>-3d`. Folder: `site_models/<slug>/`. Copy `pipeline/`, `tools/` and `.gitignore` from MHT.
2. Write `job_config.py` (start from MHT's and keep the same section names):
   - `JOB`;
   - `FRAME` (UTM zone, origin after the centre resolves, state plane, radii);
   - `DATASETS` (DEM project and tile URL, EPT list, Overture release, NHD HU8, Structures state file);
   - `CENTER_RESOLVE`, `DETAIL`;
   - `SITES`, `ROOMS`, `FEEDERS` (or the new purpose's inputs);
   - `ANALYSIS`, `REDACT`, `FIELD_PHOTOS`, `VIEWER`, `TOUR`.
3. `python frame.py`. It must pass against pyproj for the new zone and state plane.
4. `prepare_site.py`. Read `meta.json` checks (lidar vs DEM, footprint shift, point density, coverage) and the centre-check distances.
5. **Analysis module:**
   - If the purpose is rooftop equipment and routes, adapt `hvac_routes.py`. The bridge logic is MHT-specific.
   - If it's EV or site layout, write a new module that emits `analysis.json`.
6. **Viewer content module** (`<analysis>_viewer.py`): writes `viewer_content.json` in the generic feature format, plus the docs (`ROUTE_LENGTHS.md` or equivalent, `docs/SITE_LAYOUTS.md`, `docs/ROOF_LEVELS.md`, `docs/FIELD_PHOTOS.md`).
7. `tour.json`: new stops and new narration, measured or labelled numbers only.
8. Run `export_web.py`, then a headless render check, then `build_blend.py`.
9. Write the docs by hand where they aren't generated:
   - `README.md`: purpose, frame, centre check, headline findings, accuracy;
   - `SOURCE_LOG.md`: every source, its status, date and accuracy, plus what was removed for security;
   - `MISSING_MEASUREMENTS.md`;
   - `NEXT_PHOTO_LIST.md`;
   - `docs/HANDOFF.md`.
10. Lint. Then, **only with Edward's OK**, commit and push the branch and publish the viewer as a **private** artifact. Verify the sharing setting afterwards.

### C. After the site visit
Run the §7 loop: register scans, import points, fix tags, rerun, and flip ESTIMATE to MEASURED.

---

## 12. Accuracy you can promise (from MHT; restate for the new data)

| What | Accuracy | Basis |
|---|---|---|
| Ground heights | ~0.1 ft | QL2 lidar / 1 m DEM, checked against each other |
| Roof height at a unit | ±0.2–0.5 ft | 15 pts/m²; dark membranes are worse |
| Unit outlines | ±1 ft per side | 0.25 m DSM, minimum rotated rectangle |
| Building outlines | 1.5–3 ft | OSM traces |
| Road centrelines | 3–10 ft | OSM; widths not measured |
| Riser heights | Assumption-limited | Slab-at-grade assumption |
| Interior rooms and horizontal runs | **Not measured** | Needs tape, wheel or a registered scan |

Only tape, wheel or registered scans get route lengths to the ±1 ft an estimate needs. The lidar model is the frame they are registered into.

---

## 13. What is MHT-specific (don't copy blindly)

- `hvac_routes.py`: bridge detection, the valley-roof AHU logic, Airport Road closure, apron crane pad.
- `hvac_viewer.py`: MHT feature styling and docs text.
- Everything in `job_config.py`: frame, datasets, sites, rooms, feeders, `BRIDGE_UNIT_TAGS`, `FIELD_PHOTOS`, the airport `REDACT` terms, the viewer titles.
- `web/tour.json` narration.
- NH-specific tool defaults (UTM 19N, NH State Plane, GRANIT orthophoto).

---

## 14. Starter prompt to paste into the new Claude Code conversation

> Read `SITE_MODEL_HANDOVER.md` (attached/pasted). Then fetch branch `claude/mht-1988-hvac-3d` of `ionelectrical/google_workspace_mcp` and read `site_models/mht_1988_hvac/README.md`, `job_config.py` and `docs/HANDOFF.md`. We're building the same kind of true-scale 3D site model for a new location. Reuse the MHT pipeline: copy `pipeline/` and `tools/`, write a new `job_config.py`, and only write a new analysis module if the purpose differs. Before downloading anything, ask me the intake questions in section 11A. Rules: no guessed numbers (MEASURED / CALCULATED ESTIMATE / MISSING), no drone, no Google 3D Tiles unless I set the key myself, private viewer, redact security items, no pricing, no API keys in chat or files, and don't commit, push or publish without my OK.
</content>
</invoke>
