# Handover: building a true-scale 3D site model ("virtual world") for a new location

**Primary template:** the Wilton NH downtown model (Ion Electrical job #1976).
**Also folded in:** everything reusable from the Manchester-Boston Regional Airport model (job #1988).
**From:** the Claude Code session that built the Wilton model.
**For:** a new Claude Code session that will build the same kind of model somewhere else.
**Written:** December 3, 2026.

Sources for this report:
- The Wilton code and docs on branch `claude/wilton-ev-charger-3d-x6q8tp`.
- The airport code and docs, plus the airport session's own handover (`site_models/SITE_MODEL_HANDOVER.md`), on branch `claude/mht-1988-hvac-3d`.

If this report and the code disagree, **the code wins**.

One correction to the airport handover: it says the Wilton folder "is not in this repo". It is. It sits on a different branch of the same repo (see §0).

---

## 0. Read this first (for the new Claude)

### 0.1 Where the two reference builds are

Both builds are in the GitHub repo `IonElectrical/google_workspace_mcp`. **That repo is public**, so read from it but do not put the new location in it (§2, rule 4).

| Build | Branch | Folder | What to take from it |
|---|---|---|---|
| **Wilton #1976** (primary) | `claude/wilton-ev-charger-3d-x6q8tp` | `site_models/wilton_1976_ev/v2/` (v2 imports helpers from the v1 scripts one folder up) | The look and the level of detail, which Edward prefers: lidar-shaped roofs, trees, textured ground, water, a dense town. Also the site-layout logic (parking, ADA slope, trenches, overlays), roof planes and solar, the Blender trench tool with a live length label, and the field-import tools. |
| **MHT #1988** (airport) | `claude/mht-1988-hvac-3d` | `site_models/mht_1988_hvac/` | The **job-agnostic structure**: one `job_config.py` plus reusable `pipeline/` and `tools/`. Also the centre resolved from data, security redaction, a generic feature format, rooftop-equipment detection, roof levels, roof-edge distances, crane staging, EXIF photo matching and generated docs. |

Get both:

```bash
# If this session already has the repo:
git fetch origin claude/wilton-ev-charger-3d-x6q8tp claude/mht-1988-hvac-3d

# If it doesn't: the repo is public, so a read-only clone works
git clone --no-checkout https://github.com/IonElectrical/google_workspace_mcp.git ref_models
cd ref_models
git fetch origin claude/wilton-ev-charger-3d-x6q8tp claude/mht-1988-hvac-3d
git worktree add ../ref_wilton origin/claude/wilton-ev-charger-3d-x6q8tp
git worktree add ../ref_mht   origin/claude/mht-1988-hvac-3d
```

Clone with `--no-checkout` and worktrees as above. The Wilton `.blend` is 66 MB and the airport one is 44 MB, so check out only what you need.

### 0.2 The plan in one paragraph

The airport pipeline **is** the Wilton pipeline, generalised. Its docstrings say so: `fetch.py` was copied from Wilton's `prepare_data.py`, and `export_web.py` was generalised from Wilton's. The browser viewer template is nearly identical: the same textured ground, trees, roadster drive/fly, narrated tour and presenter sync. So:

1. Start from the **airport's structure**: `job_config.py`, `pipeline/`, `tools/`, `.gitignore`.
2. Put back the **Wilton look** in the places the airport build changed it (§1.3).
3. Bring over the **Wilton analysis modules** that match the new job's purpose (§6).

Don't start from the Wilton v2 scripts directly. Their sites, origin, anchors and fact panels are hard-coded for Wilton, and the airport build already did the work of moving those into config.

### 0.3 Read these files in this order

1. This file, all of it.
2. Wilton: `v2/README_v2.md`, `v2/SOURCE_LOG.md`, `v2/docs/SITE_LAYOUTS.md`, `v2/MISSING_MEASUREMENTS.md`. These are the documents to match in tone and rigour.
3. `site_models/LOCATION_BUILD_PLAYBOOK.md` on the Wilton branch: the step list and intake form.
4. Airport: `README.md`, `job_config.py`, `docs/HANDOFF.md`, then `site_models/SITE_MODEL_HANDOVER.md` on the airport branch.
5. Code: `pipeline/prepare_site.py` (docstring and `main()`), `pipeline/export_web.py`, `pipeline/build_blend.py`. Then the Wilton modules you will port: `v2/layouts.py`, `v2/mill_roof.py`, and `build_site_blend.py` (`trench_node_group`).

### 0.4 Before you download anything

Ask Edward the intake questions in §11A.

---

## 1. What the Wilton model is and why it looks the way it does

### 1.1 What it is

A true-scale, georeferenced model of downtown Wilton NH, built to plan a public Level 2 EV charging pilot at four candidate sites:

- the police lot;
- a Main St lot;
- street-side at the library;
- the mill.

| Item | Value |
|---|---|
| Detail area | ~400 m around each site (about 3,000 × 3,500 ft in all) |
| Overview | Terrain and buildings out to 2 miles |
| Units | 1 Blender unit = 1 m, displayed in feet |

| Deliverable | File | Notes |
|---|---|---|
| Blender model | `v2/blend/Wilton1976_Downtown_v2.blend` (~66 MB, Blender 4.5 LTS) | Docs and five import tools are embedded in the Scripting tab. No API key inside. |
| Browser viewer | `v2/web/Wilton_Downtown_Viewer.html` (~8 MB, single file, three.js r147) | The hosted copy was a **private** claude.ai page. |
| Reports | `README_v2.md`, `docs/SITE_LAYOUTS.md`, `docs/MILL_ROOF.md`, `MISSING_MEASUREMENTS.md`, `SOURCE_LOG.md`, `NEXT_PHOTO_LIST.md`, `FIELD_CHECKLIST.md`, `utilities/UTILITY_ITEMS.csv` | `SITE_LAYOUTS.md` and `MILL_ROOF.md` are generated by the scripts, so their numbers match the model. |

### 1.2 Lineage

| Version | Scripts | What it built |
|---|---|---|
| **v1** | `build_site_blend.py`, `prepare_data.py`, `sites.py` | Three separate per-site `.blend` files, ~9 MB each |
| **v2** | the `v2/` scripts | One downtown model with four sites. Reuses v1's tested helpers: the Overture and EPT downloaders, Blender materials, text, curves and the trench node group. |
| **MHT** | `job_config.py`, `pipeline/`, `tools/` | Generalised v2: config-driven, with the EV layout module replaced by `hvac_routes.py` |
| **New location** | | The third build |

### 1.3 Why Wilton looks better, and what to keep

| Look | How Wilton does it | Airport build | What to do |
|---|---|---|---|
| **Roofs that read as real roofs** (gables, hips, sawtooth) | `roof_mesh()` in `prepare_downtown.py`: footprint plus a 1 m interior grid, Delaunay-triangulated, with z at each vertex = 90th percentile of lidar roof points within 1 m (details in §6.1) | Still computes `roof_mesh()`, but the viewer and the `.blend` draw **flat roof blocks** (`roof_blocks()`) whenever they exist. Pitched roofs come out as stepped boxes. | Add a config switch, e.g. `VIEWER["roof_style"] = "lidar_mesh" \| "blocks" \| "auto"`. Default to **`lidar_mesh`** (Wilton). Use blocks only for large flat commercial roofs where rooftop units need clean edges. In `export_web.py` and `build_blend.py`, the `if bm.get("f")` branch is where the choice is made. |
| **Textured ground** | `ground_detail.png`: lidar intensity of ground returns at 0.5 m, tinted by land use (OSM roads and parking, footways, NHD water). Labelled "NOT a photo". | Same | Keep. Replace it with a real orthophoto drape when one can be downloaded. |
| **Trees** | Lidar canopy-height model: local maxima make tree tops; crown size is a stated estimate. The viewer draws ~30 % as conifers, chosen at random with seed 1976. | Same | Keep. **Say in the README that conifer versus deciduous is decoration, not measured.** |
| **Dense context** | 264 detail buildings, plus 1,353 overview buildings out to 2 miles. Overview roofs whose height wasn't measured are purple. | 1-mile overview | Use a 2-mile overview for a town. Use 1 mile for a single campus. |
| **Water** | NHD flowlines and waterbodies, the lidar water surface, and a traced dike | Context only | Keep the Wilton treatment wherever water, flooding or shoreland matter. |
| **Site layouts in colour** | Stalls, ADA stall and aisle, pedestals on pads, plow buffer, red trench tubes with length labels, translucent overlays (keep-clear, deed area, hazard, flood rings, bridge corridor), and a fact label per site | Units, routes, crane pads | Port `layouts.py` when the job is parking, EV or site work (§6.2). |
| **Blender trenches that update** | `trench_node_group()` in `build_site_blend.py`: a geometry-nodes group "Trench route + length (ft)" puts a 0.4 m tube on each trench curve plus a **live length label in feet**. Edit the curve (Tab, then G or E) and the number updates. | **Missing** from `pipeline/build_blend.py` | Port it into `build_blend.py` and use it for every route or trench feature. |
| **Viewer extras** | Roadster drive and fly, narrated partner tour, "Lead the tour" presenter sync, site fact panels with basis tags, site jump buttons with URL hash links (`#s1` …) | Same template, made data-driven | Keep the airport template. It is the Wilton viewer with facts, layers and the legend driven by `viewer_content.json`. |

---

## 2. Ground rules (Edward's rules on both jobs; confirm them for the new one)

1. **No guessing.** Every number is one of three things:
   - **MEASURED**, from a named dataset, or from a tape, wheel or registered scan;
   - a **CALCULATED ESTIMATE**, with its method and source written next to it;
   - an entry in `MISSING_MEASUREMENTS.md`.

   Don't invent equipment ratings, owners, parcel lines, easements, capacities, regulatory setbacks or engineered dimensions. Facts taken from search-result summaries are labelled "per search summary, page not opened".
2. **No API keys or tokens**, in chat or in any file. Nothing in the pipeline needs one.
   - If a key is ever needed (Google tiles), it goes in Blender's add-on preferences on Edward's Mac, or into the environment's secrets through `request_credential`.
   - Tell Edward where it goes; he enters it himself.
3. **No pricing, labour rates or hours** anywhere: model, viewer, docs or repo. No customer secrets either:
   - no private contact details;
   - no bills, account numbers or meter numbers;
   - nothing an owner said in confidence.
4. **Private by default.**
   - Work in a **private** repo. `IonElectrical/google_workspace_mcp` is public; use it only to read the reference code.
   - The viewer is published only as a **private** page. Check the sharing setting after publishing: the airport page first came up as "Anyone with the link".
   - Ask before any commit, push or publish that Edward hasn't already approved.
5. **Sensitive sites** (airport, government, utility, healthcare):
   - Use the airport's `REDACT` filter. It drops gates, checkpoints, cameras, badging, security places and access routes before anything is written.
   - Commit photo metadata only, never the photos.
6. **Google Photorealistic 3D Tiles** are optional and **visual only**:
   - Never measure from them, and never commit them (the `*_google.blend` pattern is git-ignored).
   - They are about a metre off at roof edges, so they add no accuracy.
7. **Drone:** ask. Default to no drone; the airport is controlled airspace.
8. **Human review.** A named reviewer at Ion (Edward) approves anything before it goes outside Ion: to the Town, the client, the GC or the crew.
9. **Planning only.** The model is not a survey and never replaces Dig Safe (811) or the utility's records. Say so in the README.

---

## 3. Architecture (the airport layout, with the Wilton modules in place)

```
job_config.py   everything job-specific: JOB, FRAME, DATASETS, CENTER_RESOLVE, DETAIL, SITES,
                 ANALYSIS, REDACT, FIELD_PHOTOS, VIEWER, TOUR (+ purpose-specific inputs)
     │
pipeline/frame.py         UTM ↔ local ↔ state plane, own Krüger series, self-test vs pyproj
pipeline/fetch.py         S3 listing, Overture GeoParquet range reads, USGS EPT lidar (no keys)
pipeline/prepare_site.py  download + preprocess → WORK/: DEM grids, lidar, buildings (roof mesh +
                          blocks), trees, roads, water, places, structures, ground texture,
                          meta.json (sources, dates, accuracy, registration checks)
     │
pipeline/<analysis>.py         job-specific → WORK/analysis.json
     Wilton purposes: layouts.py (parking / EV / trenches), mill_roof.py (roof planes / solar)
     MHT purpose:     hvac_routes.py (rooftop units, risers, roof edges, crane, bridge)
pipeline/<analysis>_viewer.py  analysis → WORK/viewer_content.json + generated .md docs
     │
pipeline/export_web.py    single-file HTML viewer (viewer_template.html + web/tour.json)
pipeline/build_blend.py   .blend with the same features + embedded docs and tools
tools/*.py                run inside Blender later: GIS layers, orthophoto drape, field points,
                          Polycam registration, Google-tiles alignment
```

### 3.1 The generic feature format

The analysis writes these features; `export_web.py` and `build_blend.py` both read them. All coordinates are model metres, with z in NAVD88.

| Type | Fields | Use |
|---|---|---|
| `box` | `{c:[x,y,z_base], w, d, h, rot, mat, info}` | Unit, pad, pedestal, stall block |
| `poly` | `{p:[x,y,z,...]` or `xy` + `drape:true`, `mat, info}` | Stall, aisle, overlay, keep-clear zone |
| `tube` | `{p:[...], r, mat, info}` | Trench, conduit route, riser |
| `line` | `{p:[...], color}` | Rings, edges |
| `marker` | `{at:[x,y,z], mat, size, h, info}` | Power placeholder, field tag, photo post |

Any feature can also carry `label` and `la:[x,y,z]`. The `info` text appears when someone clicks the feature. Put the number **and its basis** there, e.g. "Trench 40.8 ft · CALCULATED ESTIMATE from placeholder power point".

**Porting Wilton's `layouts.py` and `mill_roof.py`:** today they write `layouts.json` and `mill_roof.json` for the Wilton-specific exporter. Add a small `layouts_viewer.py` that turns them into these features, following `hvac_viewer.py` as the example.

### 3.2 Order to run

```bash
# Python 3.11+: numpy scipy shapely pyproj pyarrow laspy lazrs rasterio requests pillow pyogrio
cd site_models/<slug>/pipeline
python frame.py                       # must pass vs pyproj for the new zone + state plane
python prepare_site.py --cache CACHE --work WORK --nhd <NHD_HU8>.gpkg --struct <STRUCT_State>.gpkg
python <analysis>.py --work WORK      # -> WORK/analysis.json
python <analysis>_viewer.py --work WORK --docs ../
python export_web.py --work WORK      # -> ../web/<viewer>.html   (--bare = copy for the hosted page)
# Blender: separate Python 3.11 venv with  pip install "bpy==4.5.*" "numpy<2" shapely
python build_blend.py --work WORK --out ../blend
#   or: blender -b --factory-startup -P build_blend.py -- --work WORK --out ../blend
```

The scripts find the config in this order: `--config PATH`, then the `JOB_CONFIG` environment variable, then `../job_config.py`.

---

## 4. Coordinate frame (get this right first)

| Item | Wilton value | Airport value | New site |
|---|---|---|---|
| Horizontal CRS | NAD83 / UTM 19N, EPSG:26919, m | same | UTM zone = floor((lon + 180) / 6) + 1. NAD83 zones are EPSG:269xx. |
| Vertical | NAVD88 m (GEOID12B, from the lidar metadata). Blender Z **is** the NAVD88 height. | same | Read the datum from the lidar project's metadata. |
| Scene origin | X = E − 276,000; Y = N − 4,747,000; Z = 0 | X = E − 301,000; Y = N − 4,756,000 | Round the resolved centre to the nearest 1 km |
| State plane | NH, EPSG:3437, US ft. The origin there is computed in `frame.py` and checked against pyproj to < 1 mm. | same | Use the new state's zone and put its parameters in `FRAME["state_plane"]`. |
| Grid convergence | 1.863° at the Wilton mill | | Report it. Roof azimuths in the docs are **true** north, not grid north. |
| Georef keys in the scene | `SRID`, `crs x`, `crs y` (BlenderGIS); `lat`, `lon` (Blosm); `crs_note`; `vertical_datum` | same | The Blender tools read the origin from `crs x` / `crs y`. Never hard-code it. |
| Radii | Detail 400 m per site; overview 2 mi (3,218.7 m) | 300 m; 1 mi | From the intake |

**To get a real coordinate in Blender:** E = X + E0, N = Y + N0, and NAVD88 ft = Z × 3.28083. Put that sentence in the README.

**Resolve the centre and the sites from data, and check every point.**
- Wilton's centre was typed in from the brief. The airport resolved it from data: a USGS Structures seed, then the Overture building that contains the address places, cross-checked against the lidar. Do it the airport way (`CENTER_RESOLVE`).
- Check every site point against landmarks: USGS Structures, Overture places, address points. Write each distance into the README. Never move a site silently.

Why this matters, from both jobs:
- **Wilton S2:** the brief put the lot at the SE corner of a junction, but the paving in the data is SW. USGS placed Town Hall 1,284 ft from the brief's point; Overture placed it 162 ft away.
- **Wilton S3:** OSM called the street Forest Rd, while the brief said Main St.
- **Airport:** USGS had no point for the terminal itself. Overture's "airport" place sat 1,106 ft from the terminal. USGS and Overture put the same fire station 1,603 ft apart.

---

## 5. Data sources (all public, no keys)

| Layer | Wilton source | Notes for a new site |
|---|---|---|
| Terrain | USGS 3DEP **1 m DEM**, project `NH_Coastal_2019_B19`, tiles `USGS_1M_19_x27y475` and `x27y476` on `prd-tnm.s3.amazonaws.com`, read by range from S3 | Find the 1 m project under `StagedProducts/Elevation/1m/Projects/`. The tiles are a 10 km UTM grid. Read each tile's bounds to confirm coverage. |
| Lidar points | USGS **EPT** `usgs-lidar-public.s3.amazonaws.com/NH_Coastal_2_2019/` (QL2): 4,448,332 points in the Wilton detail area, 4.56 pts/m² | Its bounds also covered Wilton, but `NH_Coastal_1_2019` **returned no points there**. List several EPT projects; the pipeline uses the first that returns points for a small test box. Note the flight year. |
| Buildings, roads, footways, places, land use | **Overture Maps** GeoParquet, S3 `overturemaps-us-west-2`, release 2026-09-23.1 (the airport used 2026-10-21.0) | Use the latest release |
| Water | USGS **NHD** HR HU8 `01070006` GPKG | NHD was retired 2023-10-01 (3DHP is the successor), but the files are still on S3. Use the HU8 basin that covers the site. |
| Landmark checks | USGS **National Structures**, state GPKG | The new state's file |
| Photos | iPhone HEIC from the job's Drive folder; read EXIF only | §7 |
| Orthophoto, parcels, FEMA flood, wetlands | **Not reachable from the cloud container** for Wilton: GRANIT, NH GeoData, FEMA MSC/NFHL, NWI, NRPC and the town site were all blocked | Ship the import tools and write Mac download steps, with exact URLs and product IDs (Wilton `README_v2.md` §5 is the model to copy). Or ask Edward to allow the hosts (§10). |

### 5.1 Checks to run and report (in `meta.json` and the README)

**Lidar ground vs DEM**

| Job | Median | RMS | Sample |
|---|---|---|---|
| Wilton | 0.1 cm | 5.6 cm | 200,000 points |
| Airport | 0.2 cm | 2.1 cm | 200,000 points |

Stop and report if the RMS is over 0.15 m.

**Footprints vs lidar roofs**
- Search for the best shift, and apply it only if it is ≥ 0.5 m **and** gains more than 2 % of roof points. That is the airport rule; use it.
- Wilton: (0.5 m E, −1.25 m N), applied.
- Airport: (0.5, −1.0) m for a 1.4 % gain, so not applied.

**Lidar coverage per building**
- Wilton: 5 buildings had no returns, so they are drawn as outlines only.
- Airport: black EPDM roofs returned few points (61 % of cells), and two rooftop units were missing entirely.

"Not seen" means **not measured**, never "not there".

---

## 6. Analysis methods that worked

### 6.1 Buildings, trees and ground (Wilton `prepare_downtown.py`, carried into the airport's `prepare_site.py`)

**Point split.** Only ground (class 2) was classified in this lidar, so buildings and trees were separated as follows:

| Point type | Test |
|---|---|
| Above ground | Class 1, 2–45 m above the DEM |
| Building | Above ground, inside a footprint, single return |
| Vegetation | Above ground and more than 1.5 m outside every footprint |

**Detail roofs** (`roof_mesh`, the Wilton look):
- **Needs** at least 8 roof points, and at least 0.15 points per m² of footprint.
- **Mesh:** the footprint ring and holes are segmentized at 1 m, interior grid points are added at 1 m, and the result is Delaunay-triangulated.
- **Vertex height:** the 90th percentile of roof points within 1 m. Vertices on the edge are sampled 0.35 m inside the footprint, so eaves don't pick up ground.
- **Clipping:** heights are clipped to the range from base + 2.2 m up to top + 0.5 m, where top = min(97th percentile, 90th percentile + 1 m).
- **Walls** drop to the base, 0.3 m below grade.
- Buildings that fail the point test are drawn as outlines only.

**Overview buildings:**
- Height is the 85th percentile of sparse returns.
- With fewer than 3 returns, **no height is given**; the building is drawn purple, not guessed.

**Trees:**
- Canopy-height model at 0.5 m, Gaussian-smoothed (σ = 0.8 cells).
- Tops are local maxima in a 9-cell window, at least 5 m tall, where at least 35 % of the window is canopy over 2 m.
- Crown radius = 1.2 + 0.18 × height, clipped to 2–7.5 m. This is a **CALCULATED ESTIMATE**.
- Accuracy: position ±1 m, height ±0.5 m.

**Ground texture:**
- Lidar intensity of ground returns at 0.5 m, coloured green to tan for open ground.
- Asphalt grey where OSM shows roads or parking, light grey for footways, dark teal for NHD water. Named streams are buffered 3 m.
- Gamma 2.2.
- Labelled "NOT an orthophoto". Pavement markings show where the intensity picks them up.

**Paved area from intensity:**
- Normalised intensity: asphalt measured 0.25–0.42, grass 0.68 or more, on a cross-section of the library street.
- `ASPHALT_MAX = 0.5` separates paving from grass for the layouts.
- **Re-measure the threshold on a cross-section at the new site.**

### 6.2 Site layouts: parking, EV and trenches (Wilton `layouts.py`)

**Design inputs** (`DESIGN`):

| Input | Value | Basis |
|---|---|---|
| Stall | 18 × 9 ft | 9 ft is an assumption; confirm it |
| ADA van stall | 8 ft wide, with an 8 ft aisle | ADA 2010 §502.2 option |
| Pedestals | 2 dual-port per site | |
| Pedestal envelope | 0.40 × 0.30 × 1.80 m | Generic; replace with the cut sheet |
| Pad | 0.76 × 0.61 × 0.15 m | |
| Plow buffer | 3 ft | Assumption |
| Drive aisle | 24 ft | Assumption |

Every assumption is labelled as one in the code and the docs.

**Search** (`search(anchor, thetas, half, step, kind, region, pref)`):
- Candidate rows are generated every 1.5–2 m, at orientations aligned with nearby buildings and streets.
- A candidate is kept only if:
  - at least 85 % of it sits on lidar-detected asphalt;
  - it clears buildings by 1 m, and also clears water and footways;
  - it stays at least 4.5 m off street centrelines.
- The winner has the **flattest ADA stall and aisle**, then the flattest stalls, then the site preference stated in the brief.
- Row kinds are perpendicular, or parallel for street-side.

**Slopes:**
- A plane is fitted to the DEM under each stall and aisle.
- The ADA limit is **2.08 %**. Report pass or fail, plus the steepest stall.
- Wilton S2 failed at 3.06 %, with one stall at 10.72 %, and the report said so.

**Trenches:**
- They start from a **labelled power placeholder** until the real transformer or panel is tagged on site.
- `route()` draws a straight line if it clears buildings, otherwise the shorter of the two L-routes.
- Lengths are in feet, labelled CALCULATED ESTIMATE.
- Report the elevation drop: the Wilton library trench drops 13.4 ft over ~71–75 ft, so the plan is a bore or a stepped trench.

**Measured context per site:**
- ground at the stalls (NAVD88 ft);
- nearest building clearance;
- distance to mapped water, choosing water by **proximity to the site, not by size**;
- height above the stream's lidar water surface (**not a BFE**);
- distance to the footway or riverwalk.

**Overlays the intake can ask for:**
- keep-clear zones (e.g. a police exit, drawn from an assumed route and labelled as assumed);
- an undelineated deed area, shaded whole;
- hazard warnings (e.g. a reported buried vault, location unmapped);
- 150 / 250 ft flood-distance rings, which are distances only;
- bridge corridors;
- a traced dike crest, as an ESTIMATE.

**Output:** `layouts.json` (geometry) plus `layouts.md`, which becomes `docs/SITE_LAYOUTS.md`.

### 6.3 Roofs, solar and claims (Wilton `mill_roof.py`)

- **Planes:** RANSAC fits to single-return lidar points, split into connected patches on a 0.5 m raster.
- **Per plane:** plan and sloped area, pitch, **true-north** azimuth, and height (NAVD88 and above ground).
- **Obstructions:** returns more than 0.5 m above the plane, plus 1 m clearance.
- **Setbacks:** 3 ft and 4 ft, by exact distance-transform erosion.
- **Solar (CALCULATED ESTIMATE):** usable m² × 215 W/m² × coverage, with coverage 0.70 on flat roofs and 0.85 on pitched roofs. North-facing pitches are excluded.
- **Claims check:** compare published area claims with the measured footprint. The Wilton claims were 1.99–2.14 × the footprint, which showed they were floor area across about 2 levels.
- **Not measured:** structure, age, membrane, load capacity. Say so.

### 6.4 Rooftop equipment, risers and crane (airport `hvac_routes.py`; use these when the job is mechanical or rooftop work)

**Rooftop surfaces:**
- DSM at 0.25 m.
- The roof surface is a grey opening of the DSM.
- Equipment is cells 0.8–6 m above that surface, grouped into blobs.
- Unit candidates are blobs 0.9–4.5 m tall and at least 2 m². Their size comes from the minimum rotated rectangle, ±1 ft per side.
- Tags are attached only when the documents leave exactly one candidate. Otherwise number them B1, B2 … and tag them later.

**Heights and edges:**
- Roof levels come from a DSM histogram, checked against the drawings.
- Grade is the median DEM in a band 1.5–4 m outside the footprint.
- Riser height = roof surface − room floor. Ground-floor rooms use slab = grade, a stated estimate; upper floors get an upper bound only.
- Roof-edge distance is measured to the nearest drop of more than 1.5 m, with the OSHA 6 ft and 10 ft lines drawn.

**Things public data doesn't have:**
- **Structures with no footprint** (the airport's pedestrian bridge) are found in the lidar: cells 7–14 m above ground touching both buildings, then the principal axis, a roof profile and a cubic fit.
- **Interior rooms** are never in public data. Draw them as a labelled placeholder row on open ground, and make their location item #1 on the missing list.

**Crane:** a placeholder pad clear of lidar objects, with pick radius to the unit centre and far corner. Road closures are drawn as bands, with "width NOT measured".

**Routes:** the model fixes the vertical part of each route. Horizontal interior runs stay NOT MEASURED until a wheel, tape or Polycam reading exists. Show Edward's assumed lengths next to what the model can say (`ROUTE_LENGTHS.md`).

---

## 7. Field data loop (how the model moves from ESTIMATE to MEASURED)

### 7.1 Capture

**`NEXT_PHOTO_LIST.md`** is a prioritised capture list. Items marked Blocking are the ones that flip numbers to MEASURED:
- nameplates and tags: a close-up, then a wide shot from ~20 ft showing a building corner or curb, with GPS on;
- wheel readings along every trench or route leg, with surface types;
- cones at each proposed charger spot;
- floor-to-floor heights, disconnects, penetrations and hatches (rooftop jobs);
- Polycam scans with **at least 4 named control points** spread around each scan, plus one taped distance.

### 7.2 Photos (EXIF)

**Getting them out of Drive:**
- Download with the **Google Drive connector's `download_file_content`**. It saves large binaries to a tool-results file.
- The ION Workspace connector's download URL points at a host the container proxy blocks.

**Decoding HEIC:**
- Use `pillow-heif` in a venv; ImageMagick in the container lacks the HEIC codec.
- Read from EXIF: time (tag 36867), GPS (IFD 0x8825: lat/lon, altitude, horizontal error tag 31), **true heading** (tag 17), and the camera model.

**Matching photos to features (airport method, `FIELD_PHOTOS` in the config):**
- Each photo's GPS (good to ±10–50 ft) plus its heading selects the candidate within ±12°.
- This identifies what is in the photo; it never measures anything.
- Matched photos are drawn as purple posts with sight lines in the viewer.

**Volume:** Wilton's 10/29 site visit produced 454 HEIC photos. Sort them by GPS and time first, then read nameplates only where a checklist item needs it. Don't decode everything blindly; each photo is one download call.

**Sensitive sites:** commit metadata only.

### 7.3 Tools that run inside Blender (Scripting tab, embedded in the `.blend`)

| Tool | What it does |
|---|---|
| `import_gis_layer.py` | Shapefile or GeoJSON. Reads the CRS from the `.prj`: NH State Plane ft (3437/3445), UTM 19N and lon/lat are handled; anything else stops with a message. |
| `drape_orthophoto.py` | GeoTIFF or JPG with world files, draped on the terrain |
| `import_field_points.py` | CSV (`field_points_template.csv`: id, type, tag, lat/lon or E/N, source, accuracy), stood on the terrain |
| `register_capture.py` | Fits a Polycam GLB to the model from `CPn_scan` / `CPn_model` empty pairs with an Umeyama similarity transform. Prints the scale and the RMS in ft. A scale far from 1.0 means a bad pair. |
| `google_tiles_to_utm.py` | Converts a Blosm Google-tiles import into the frame, then snaps it to the lidar ground. Save the result to a git-ignored `…_google.blend`. |

All five were tested on synthetic data:

| Test | Result |
|---|---|
| GeoJSON / State Plane shapefile | 0.0 / 0.3 mm |
| Field points | 0.4 mm |
| Capture registration | scale recovered to 0.1 %, RMS 0.14 ft with 2 cm noise |
| Google conversion | 0.2 mm on markers |

> **Before a site outside UTM 19N or NH:** the tools' CRS handling is NH-specific. Make them read the zone and state plane from the scene keys or the config, then re-run the synthetic tests.

### 7.4 Fold the readings back in

1. Update `job_config.py` (tags, photos, power points) and `UTILITY_ITEMS.csv`.
2. Rerun analysis → viewer content → `export_web` → `build_blend`.
3. Record each reading as **MEASURED (wheel, date, who)**.

---

## 8. Viewer (Wilton look, airport plumbing)

### 8.1 Format and size

- **One self-contained HTML file.** Geometry is embedded as base64 little-endian float32 or uint32.
- **Terrain:** quantised to 0.01 m in the detail area and 0.05 m in the overview. The overview DEM drops from 8 m to 24 m cells in the browser.
- **Lines** are densified adaptively: every 2 m in the detail area, every 25 m in the overview.
- **Ground texture:** JPEG, quality 78.
- **three.js r147:** the last release with the classic `examples/js` controls. It loads from jsDelivr.
- **Size:** under **16 MB**. Wilton was 8.0 MB.

### 8.2 Controls

| Mode | How it works |
|---|---|
| Orbit | Default mode |
| Walk | 5.5 ft eye height; W/A/S/D or the arrow keys; Shift runs |
| Roadster drive | W/A/S/D or the arrow keys |
| Fly | **F** toggles it; **E**/**Q** (or PageUp/PageDown) go up and down. The roadster is a generic electric car, not a branded model. |
| Measure | Distances in feet; Esc clears |
| Identify | Click a feature to show its `info` text |

The rest of the interface:
- layer toggles and a legend;
- site jump buttons, with `#s1`-style hash links;
- site fact panels with a basis tag on every number (DEM, lidar/OSM, NHD, estimate, proposal) and red alert boxes for conflicts and hazards.

### 8.3 Partner tour

- **Stops:** `web/tour.json` holds `{id, title, anchor, narration}`. `export_web.py` resolves each anchor to a camera, a look-at target and a parking spot for the roadster.
- **Placeholders:** in the airport version, `{placeholders}` in the narration are filled from `viewer_content.json → tour_vars`.
- **Playback:** the roadster flies to each stop. The narrator uses the device's built-in speech, with captions always shown, auto-advance, and pause/next/previous.
- **Narration rules:**
  - only measured numbers or labelled estimates;
  - say what is not loaded yet (flood, parcels, utilities);
  - say every dig starts with a Dig Safe call;
  - no pricing.

### 8.4 "Lead the tour" (presenter sync)

- It only works on the **hosted** page, through the page's shared-room capability (`window.claude.use("room")`). Load the `artifact-capabilities` skill when publishing so it's declared.
- Only people who can edit the page can lead.
- The offline file simply hides the Lead/Follow controls.

### 8.5 Publishing

1. Build the copy for the hosted page with `--bare`, and publish it as a **private** page.
2. Check the sharing setting afterwards.
3. Republish to the same link to update it.

### 8.6 Testing

- Use headless Chromium with Playwright. **The container blocks `cdn.jsdelivr.net`**, so serve the same three r147 files from the npm registry for the test.
- Check that the page throws no errors and that the logic works. Headless rendering runs at about 1 frame per second, so don't judge speed.

---

## 9. Blender build

- **Toolchain:** Blender **4.5 LTS**, or the `bpy` 4.5 wheel in a separate Python 3.11 venv with `numpy<2`.
  - Not Blender 5.1+: the Blosm add-on imports `distutils`, which 5.1 no longer ships.
  - In headless `bpy`, finish with `os._exit(0)` or the process hangs.
- **Collections** (same numbering in both jobs):

  | # | Collection | Notes |
  |---|---|---|
  | 00 | Terrain | |
  | 01 | Orthophoto drape | Empty until loaded |
  | 02 | Buildings, detail and overview | Purple = height not measured |
  | 03 | Trees | |
  | 04 | Water | |
  | 05–07 | Flood, wetlands, parcels | Empty; each is named after the tool that fills it |
  | 08 | Roads + sidewalks | |
  | 09 | Utilities | Empty, for field tags |
  | 10+ | One per site | |
  | 14/15 | Roof planes or roof levels | |
  | 20 | Cameras + lights | `CAM eye level` (5.5 ft) and `CAM aerial` per site |
  | 30 | Google 3D Tiles | Empty, optional |

- **Numbers on objects:** stored as custom properties (N panel → Item → Properties), with source and value.
- **Trenches and routes:** use the **live-length geometry-nodes group** from Wilton (§1.3).
- **Embedded material:**
  - every doc and the five tools are embedded as text blocks;
  - textures are packed with relative paths;
  - the georef keys are set (§4);
  - Blosm's import extent is preset to the detail area (Wilton `--blosm ADDONS`).
- **Size:** keep the `.blend` under GitHub's 100 MB limit; GitHub warns above 50 MB. Wilton is 66 MB.
  - **Never commit a file that contains Google tiles.**
- **Mac instructions:** the Wilton `README_v2.md` "Step by step on Edward's Mac" section (walk mode, cameras, measure, layer loading, Google key placement) is the one to copy and adapt.

---

## 10. Environment lessons (cloud Claude Code session)

| Topic | Lesson |
|---|---|
| Scratch is temporary | Caches, venvs and `WORK/` disappear with the container. `prepare_site.py` re-downloads everything (~5 min at Wilton). `CACHE/` and `WORK/` are git-ignored. |
| Hosts that worked | `prd-tnm.s3.amazonaws.com` (DEM, NHD, Structures), `usgs-lidar-public.s3.amazonaws.com` (EPT), `overturemaps-us-west-2` S3, PyPI and npm, GitHub |
| Hosts that were blocked | GRANIT, NH GeoData, FEMA MSC and NFHL, NWI, NRPC / ArcGIS services, town websites, OSM/Overpass, apps.nationalmap.gov, NOAA, `cdn.jsdelivr.net`, CompanyCam, `des.nh.gov`, `support.google.com`, and the ION Workspace connector's download host. The web-fetch tool also failed DNS for every host. |
| What "blocked" means | It says nothing about whether the site is up. Log it as BLOCKED in `SOURCE_LOG.md` and write the Mac steps, or use `read_documentation` (topic `environment.network`) and let Edward decide whether to allow the host. Wilton's `SOURCE_LOG.md` ends with the exact host list to allow. |
| Search summaries | When a fact comes only from a search excerpt, label it that way. Don't present it as read. |
| Meeting context | The airport's Plaud recordings of the pre-bid and the walk held unit positions, roof heights and crane constraints. Read any recordings in full before tagging anything. |
| Lint | `uv run --frozen ruff format` and `ruff check`, using the repo's pinned ruff. CI checks it. |

---

## 11. Recipe for the new location

### A. Intake: ask Edward before anything else

1. **The job:**
   - JobTread number, client, project name and slug;
   - address and centre;
   - the sites, one line each: key, name, address, lat/lon, where that coordinate came from, type (lot, street-side, roof, grass, building), what to lay out, constraints.
2. **Purpose.** What must the model answer? Examples:
   - an EV or parking layout (Wilton);
   - route lengths to rooftop units (airport);
   - service or utility routing;
   - roof or solar;
   - crane and staging;
   - a site plan base.
3. **Sensitivity.** Is the site sensitive? What gets redacted? The viewer is private either way.
4. **Optional sources.** Is a drone allowed? Does Edward want Google 3D Tiles (only with his own key in Blender)?
5. **Documents:**
   - RFP, brief and drawings;
   - the photo folder;
   - CompanyCam;
   - Polycam scans;
   - Plaud recordings;
   - program or funding rules (ports per site, ADA, term).
6. **Edward's own numbers to check** (like the airport's 250 / 120 / 120 / 60 ft run lengths).
7. **Radii.** Detail radius per site (default 400 m), overview radius (default 2 mi for a town, 1 mi for a campus), deadline.

### B. Build

1. **Set up.** In a **private** repo, create branch `claude/<jobnumber>-<short-name>-3d` and folder `site_models/<slug>/`. Copy the airport's `pipeline/`, `tools/` and `.gitignore`.
2. **Bring over the Wilton pieces:**
   - `roof_style` defaulting to `lidar_mesh`;
   - the trench node group in `build_blend.py`;
   - `layouts.py` and/or `mill_roof.py` as analysis modules, plus a `*_viewer.py` that writes the generic features;
   - for water or flood sites, the water treatment.
3. **Write `job_config.py`.** Start from the airport's and keep its section names: `JOB`, `FRAME`, `DATASETS`, `CENTER_RESOLVE`, `DETAIL`, `SITES`, `ANALYSIS`, `REDACT`, `FIELD_PHOTOS`, `VIEWER`, `TOUR`, plus the purpose's inputs (e.g. `DESIGN` for layouts).
4. **Check the frame.** `python frame.py` must pass against pyproj for the new zone and state plane.
5. **Prepare.** Run `prepare_site.py`, then read the `meta.json` checks (§5.1) and the distances from the centre check and the site checks. Stop and report on missing lidar coverage, or an RMS over 0.15 m.
6. **Analyse.** Run the analysis and viewer-content modules, which also generate the docs.
7. **Tour.** Write `tour.json`: new stops and new narration, using measured or labelled numbers only.
8. **Export.** Run `export_web.py`, then the headless check, then `build_blend.py`.
9. **Docs.** Write by hand where nothing generates them, matching Wilton's documents:
   - `README.md`: purpose, frame, site checks, headline findings, a site summary table, the Mac steps, an accuracy table, rebuild commands;
   - `SOURCE_LOG.md`;
   - `MISSING_MEASUREMENTS.md`, with who can supply each item;
   - `NEXT_PHOTO_LIST.md`;
   - `UTILITY_ITEMS.csv`;
   - `docs/HANDOFF.md`.
10. **Lint and publish.** Run ruff. Then, with Edward's OK, commit, push and publish the viewer as a private page. Verify the sharing setting.

### C. Completion checks

- Every number traces to a dataset, or is a labelled CALCULATED ESTIMATE with its method.
- Site-coordinate checks are in the README, with conflicts called out.
- The missing list covers at least:
  - service size, voltage and phase;
  - transformer kVA and location;
  - wheel-measured lengths;
  - parcel lines;
  - flood zone and BFE;
  - wetlands;
  - orthophoto;
  - utilities;
  - roof structure.
- The viewer loads with no page errors and is under 16 MB. The `.blend` is under 100 MB and contains no Google tiles.
- The final message to Edward lists findings, conflicts, blocked sources and links.

### D. After the site visit

Run the §7 loop:
1. Register scans, and import points and tags.
2. Re-route trenches from the real power source.
3. Rerun the pipeline.
4. Flip ESTIMATE to MEASURED.

---

## 12. Accuracy you can promise (restate for the new data)

| What | Wilton | Airport | Basis |
|---|---|---|---|
| Ground heights | ~0.2 ft (non-vegetated) | ~0.1 ft | QL2 lidar and the 1 m DEM, checked against each other |
| Ground position (curbs, grade breaks) | ~1.5–3 ft | | 1 m DEM; 0.5 m intensity raster |
| Building outlines | ~1.5–3 ft after registration | 1.5–3 ft | OSM traces; roof edges from lidar |
| Roof heights and planes | ±0.5 ft | ±0.2–0.5 ft at a unit | Lidar single returns; point density differs (Wilton 4.6 vs airport 15 pts/m²) |
| Equipment outlines | | ±1 ft per side | 0.25 m DSM |
| Roads and footways | 3–10 ft | 3–10 ft | OSM centrelines; widths not measured |
| Water lines | NHD HR, 1:24k or better | | Use the lidar water surface for heights. It is **not** a flood elevation. |
| Trench and route lengths | CALCULATED ESTIMATE from placeholders | Not measured (horizontal interior runs) | Needs a wheel, tape or registered scan |
| Google tiles | Visual only | Visual only | Not survey grade |

The briefs asked for ~1 ft. Only tape, wheel, total station or a registered Polycam scan gets there. The lidar model is the frame those readings are registered into.

---

## 13. What not to copy blindly

**From Wilton:**
- `frame.py` `SITES` and `CENTER`;
- the per-site `search()` rules and overlays in `layouts.py` (police exit, deed area, vault, dike, bridge);
- `mill_roof.py` `CLAIMS`;
- the tour anchors in `export_web.build_tour`;
- the site-specific alert text in `viewer_template.html` → `siteFacts()`;
- the NH data choices: DEM tiles, EPT project, HU8, GRANIT.

**From the airport:**
- `hvac_routes.py` (bridge detection, valley-roof logic, road closure, apron crane pad);
- `hvac_viewer.py` text;
- everything in its `job_config.py` (rooms, feeders, unit tags, photos, airport `REDACT` terms);
- `tour.json`.

**From both:**
- the NH-only defaults in `tools/` (UTM 19N, NH State Plane, GRANIT);
- every number in the README findings. They belong to those sites.

---

## 14. Starter prompt to paste into the new Claude Code conversation

Fill in the brackets, then paste:

> We're building a true-scale 3D site model ("virtual world") of a new location, the same way Ion built Wilton (#1976) and the Manchester airport (#1988).
>
> 1. Read the handover first: `site_models/WILTON_MODEL_HANDOVER.md` on branch `claude/wilton-ev-charger-3d-x6q8tp` of `IonElectrical/google_workspace_mcp`. That repo is public. If it isn't in this session, add it read-only, or clone it as section 0.1 shows. Then follow its reading order in 0.3, which covers both reference branches.
> 2. Wilton is the primary build: match its look and detail (lidar-shaped roofs, trees, textured ground, water, site layouts, live trench lengths). Use the airport's config-driven `pipeline/` and `tools/` as the skeleton, and keep everything useful from it, as the handover describes.
> 3. Rules:
>    - No guessed numbers: everything is MEASURED, a labelled CALCULATED ESTIMATE, or on the missing list.
>    - No API keys or tokens in chat or in any file. Tell me where a key goes and I'll enter it.
>    - No pricing, labour rates or hours. No customer secrets.
>    - Work in this private repo, never the public one.
>    - Private viewer only.
>    - Ask before any commit, push or publish I haven't approved.
>    - Nothing goes outside Ion until I review it.
> 4. Before downloading anything, ask me the intake questions in section 11A that my notes below don't answer.
>
> New location:
> - Job: [JobTread #] / [client] / [project name]
> - Address or centre: [address, or lat, lon]
> - Purpose: [EV charging / rooftop HVAC / service upgrade / solar / site plan / other]
> - Sites: [one line each: name | address | lat, lon | what to lay out | constraints]
> - Sensitive site? [yes or no; what to redact]
> - Drone allowed? [yes or no]   Google 3D Tiles? [yes, with my key in Blender / no]
> - Documents and photos: [Drive folder links, CompanyCam, Polycam, Plaud]
> - My numbers to check: [e.g. run lengths, sq ft]
> - Deadline: [date]
