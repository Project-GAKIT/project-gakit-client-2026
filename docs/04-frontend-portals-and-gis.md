# 04 — Frontend Web Platform, Portals & Geospatial Engine

**Framework Stack:** Next.js `16.4.6` (App Router) · React `19.2.8` · TypeScript `5.7.4` · MapLibre GL JS `6.6.0` · PMTiles `4.4.1`

---

## 1. Frontend Architecture Overview

The Project GAKIT web client is a single unified Next.js application serving five role-separated portals over a shared WebGL geospatial engine:

1. **Public Hazard & Citizen Reporting Portal (`/`)** — Statically rendered edge-cached hazard map, point multi-hazard & heat-stress assessment, and geo-fenced citizen flood reporting.
2. **Flood Scenario Explorer (`/flood-scenarios`)** — Interactive 2D/3D playback of live rolling 24-hour + 6-hour nowcast inundation alongside historical Mindanao cyclones, UP DREAM / DOST-NOAH RIDF design storms, and PAGASA rainfall warning examples.
3. **Staff Operations Console (`/monitoring`)** — Role-guarded (`staff`, `admin`) operational situational awareness dashboard, multi-agency alert center, and citizen report verification workspace.
4. **Administration Console (`/admin`) & Storm Demo Lab (`/admin/demo`)** — Role-guarded (`admin`) user/role/audit management and isolated synthetic report-assimilation simulation sandbox.
5. **Authentication & Account Settings (`/login`, `/auth/*`, `/settings`)** — Invite-only staff onboarding, PKCE OAuth/recovery flows, session control, display preferences, and admin developer controls.

```mermaid
flowchart LR
    subgraph Edge["Next.js 16 Edge / Node Layer"]
        PX["Root Request Proxy\nZero-Overhead Public Pass-Through\nProtected RBAC Gate"]
        API_EL["/api/elevation\n10m Binary Grid Lookup"]
        API_HM["/api/himawari-proxy\nManifest + 307 Frame Redirect"]
        API_TY["/api/typhoon-track\nTrack + Geodesic Cone + PANAHON Fallback"]
    end

    subgraph Portals["App Router Portals"]
        PUB["/ (Public View)\nHazard Map + Report Submission"]
        SCN["/flood-scenarios\nLive & Historical Scenarios"]
        MON["/monitoring\nDashboard · Alerts · Reports"]
        ADM["/admin & /admin/demo\nRBAC · Audit · Storm Lab"]
        SET["/settings & /login\nAuth · Appearance · DevTools"]
    end

    subgraph GIS["MapLibre GL + Client GIS Engine"]
        PMT["PMTiles Direct MVT Reader\nFlood z16 · Landslide z14 · Surge z14"]
        GDEP["PNG gdEP Numeric Decoder\nDeflate float32-le Depth Hover"]
        WX["Weather & Satellite Layers\nGSMaP · Himawari-9 · ECMWF · Wind"]
    end

    PX --> Portals
    Portals --> GIS
    Portals --> API_EL & API_HM & API_TY
```

---

## 2. Core Dependencies & Request Routing

### 2.1 Runtime Stack

| Category | Packages & Versions | Role in GAKIT |
| :--- | :--- | :--- |
| **Core UI & Routing** | `next@^16.4.6`, `react@^19.2.8`, `typescript@^5.7.4`, `tailwindcss@^3.4.4` | App Router RSC, route handlers, semantic CSS design tokens |
| **WebGL & Vector Tiles** | `maplibre-gl@^6.6.0`, `pmtiles@^4.4.1`, `@mapbox/vector-tile@^3.0.0`, `@maplibre/vt-pbf@4.3.2`, `pbf@^5.1.2` | 2D/3D terrain map, HTTP range-request tile archives, client-side MVT point queries, Web Worker polygon smoothing |
| **Computational Geometry** | `polyclip-ts@0.16.8`, `@mapbox/point-geometry@^1.1.0`, `topojson-server@3.0.1` | Geodesic typhoon forecast cone boolean union, point-in-polygon ray casting |
| **Auth & Validation** | `@supabase/ssr@^0.12.4`, `@supabase/supabase-js@^2.112.2`, `react-hook-form@^7.86.0`, `zod@^3.23.0` | Cookie-backed SSR auth, RBAC lookup, live timeline & demo schema guards |
| **Media & Telemetry** | `sharp@^0.35.5`, `lucide-react@^1.35.0`, `react-toastify@^11.1.0` | Satellite WebP processing, operational iconography, non-blocking notifications |

### 2.2 Edge Proxy & RBAC Guard
- **Zero-Overhead Public Fast Path:** The root request proxy evaluates protected prefixes (`/admin`, `/monitoring`, `/settings`). Public requests (`/` and `/flood-scenarios`) bypass Auth round-trips completely to preserve CDN edge caching during emergency traffic spikes.
- **Invite-Only OAuth Guard:** Intercepts OAuth callback errors when an uninvited account attempts Google sign-in and redirects cleanly to `/login?google_failed=1`.
- **Resilient RBAC Enforcement:** On protected routes, authentication failures degrade gracefully to `/login` rather than HTTP `500`. Built-in `'admin'` unlocks `/admin`, `/monitoring`, and `/settings`; all other active catalog roles map to `'staff'` access (`/monitoring` and `/settings`).
- **Asset & API Rewrites:** Static PMTiles archives are served with `Cache-Control: public, max-age=86400, stale-while-revalidate=604800`, and `/api/v1/*` routes proxy seamlessly to the backend service.

---

## 3. Portal Workflows & Functional Specifications

### 3.1 Public Hazard & Citizen Reporting Portal (`/`)

- **Map-First Emergency Interface:** Full-viewport scroll-snap layout (`Hazard Map` and `About & Data Privacy` sections) with keyboard skip links and a 7-step interactive onboarding tour (`search`, `assess`, `layers`, `simulation`, `weather`, `reports`, `report`). By default, the public map displays only `VERIFIED` citizen reports from the trailing `48` hours.
- **Offline-Tolerant Local Search & Reverse Geocoding:**
  - Preloads local Iligan place, barangay, and road indices during idle browser frames so location lookup and pin placement require **no paid external geocoding API**.
  - Reverse geocoding (64-entry LRU cache) resolves street names within `60 m` (`"Near ..."` beyond `25 m`), key landmarks (`School`, `Hospital / Clinic`, `Government`, `Landmark`) within `100 m`, and the containing NAMRIA/PSA barangay polygon (`"Barangay <Name>, Iligan City"`).
  - **MSU-IIT Campus Focus:** Searching MSU-IIT (`8.2416°N, 124.2435°E`) activates an optional focused campus view masking external terrain.
- **Point Multi-Hazard & Heat Stress Assessment:**
  - Filters out sea/open-water clicks using a land polygon mask and vector water layers.
  - Queries maximum-zoom DOST-NOAH PMTiles directly in browser memory for **Flood (`z16`)**, **Rain-Induced Landslide (`z14`)**, and **Storm Surge SSA 1–4 (`z14`)**, paired with live **JAXA GSMaP point rainfall**, **ECMWF/PAGASA Heat Index (`°C` + stress tier)**, and actionable hazard safety guides.
- **Geo-Fenced Citizen Flood Reporting:**
  - **Polygon Geo-Fence:** Ray-casting point-in-polygon against all 44 barangays of Iligan City blocks out-of-city pins before submission while keeping server-side PostGIS validation authoritative.
  - **Anthropometric & Vehicle Depth Calibration:** Calibrated to a `159 cm` Filipino adult reference stature with quick-pick chips (`ankle` `10 cm`, `knee` `45 cm`, `waist` `95 cm`, `shoulder` `131 cm`, `head` `159 cm`, plus `overhead` `190 cm` anchor) and an interactive `260 cm` visual water-level picker (`adult` `159 cm`, `motorcycle` `110 cm`, `sedan` `148 cm`, `suv` `180 cm`, `jeepney` `195 cm`, `bus` `235 cm`). Criticality bands classify `≤ 27.5 cm` as `low`, `≤ 145 cm` as `medium`, and `> 145 cm` as `critical`.
  - **Client-Side Photo Compression:** Accepts JPEG/PNG/WebP/HEIC up to `5 MB`, downscales long edges to `1600 px` on an HTML5 Canvas, flattens alpha onto white, and steps JPEG quality (`0.82 → 0.70 → 0.60`) until payload size is `≤ 2 MB`, uploading asynchronously via `POST /api/v1/reports/{id}/photo` with `X-Report-Upload-Token`.
  - **Cold-Start Retry & Live Receipt Polling:** Submissions carry an anonymous device token (`X-Reporter-ID`), retry transient server wake-up timeouts (`90s` budget, 3 attempts), enforce the `1 report/min` rate limit on HTTP `429`, and poll `GET /api/v1/reports/{id}/receipt` every `5s` until automated validation finishes.
- **Data Privacy Compliance:** Documents compliance with the **Philippine Data Privacy Act of 2012 (RA 10173)**—public map markers strip personal identifiers while sharing verified operational hazard context with Iligan City CDRRMO.

### 3.2 Flood Scenario Explorer (`/flood-scenarios`)

- **10 Configured Presets Across 4 Scenario Families:**
  1. **Live Rolling Estimates (`live`):** Polls `/api/v1/surrogate/live/v2/timeline` every `5 min` (`2s` while building), replaying trailing `24h` bias-corrected satellite rainfall plus `+1h..+6h` nowcast frames overlaid with active verified citizen report observations.
  2. **Historical Mindanao Cyclones:** *STS Sendong (Washi, Dec 2011)*, *TS Basyang (Penha, Feb 2026)*, and *STY Odette (Rai, Dec 2021)*.
  3. **UP DREAM / DOST-NOAH RIDF Design Storms:** *5-Year* (`110.4 mm`), *25-Year* (`148.2 mm`), and *100-Year* (`179.4 mm`).
  4. **PAGASA Rainfall Examples:** *Yellow* (`100.0 mm`), *Orange* (`160.0 mm`), and *Red* (`280.0 mm`).
- **Content-Addressed Raster Splitting:** A pre-build asset preparation stage extracts inline PNG frames into SHA-256 deduplicated rasters and lightweight JSON manifests so clients never download multi-megabyte monolithic JSON bundles before first paint.
- **Timeline Playback, Road Flood Focus & Disclaimers:**
  - `800 ms/frame` animation player with pointer-release scrubbing, Peak jump, rainfall hyetograph bars, model capability info modal, and first-visit disclaimer modal.
  - **Road Flood Focus:** Subdivides visible road vectors (`step ≥ 15 m`), samples exact numeric flood depth at each segment midpoint, and renders 5-tier road passability (`dry`, `<0.2 m`, `0.2–0.5 m`, `0.5–1.5 m`, `≥1.5 m`) with `8 px` hover inspection.

### 3.3 Staff Operations Console (`/monitoring`)

- **Operations Dashboard:** Polls `/api/v1/reports/dashboard` every `30s`, displaying live weather/advisory freshness strips, priority reports (`head`/`overhead` critical depths and evidence-conflict flags), 24-hour stacked hourly report inflow, barangay hotspots, background validation queue health, and an annual/daily archive calendar.
- **Reports Verification Workspace:** Split-pane map and collapsible table/drawer (with 3-snap mobile bottom sheet: `44px`, `54%`, `92%`). Supports 350ms debounced UUID/address search, status/depth/time/campus filters, deep-link parameter handoff, evidence photo lightbox, mini-map, 4-pillar validation breakdown (Rainfall, PAGASA advisory, Peer consensus, Terrain/Surrogate), manual `reassess`, and audited status updates (`PATCH /api/v1/reports/{id}/status` with structured `reasonCode`).
- **Alerts & Notifications:** Dual-column citizen report alerts + PAGASA/weather advisories (`Active` and `Archived` tabs) with server-persisted read/dismiss/restore receipts synced to navigation badges.

### 3.4 Administration Console (`/admin`) & Storm Demo Lab (`/admin/demo`)

- **RBAC & Audit Governance (`/admin`):** Manage invite-only staff accounts (`invite`, `resend-invite`, `suspend`/`activate`, role assignment), custom catalog roles, and filterable immutable audit logs (`action`, `actor_email`, `resource_type`, date range).
- **Interactive Storm & Observation Assimilation Lab (`/admin/demo`):** Replays static storm timelines (`5 demo min / real sec`), lets admins inject up to `50` synthetic citizen reports across 12 virtual reporters (varying observation lag, depth accuracy, manual pin vs GPS radius, and auto-approve mode), runs server-side `POST /api/v1/admin/demo/analysis`, toggles **Without reports** (`baseline`) vs **With reports** (`corrected`) rasters (`±wet area m²`, `maxDepthChangeM`, `storageChangeM3`), and persists reusable scenes via `/api/v1/admin/demo/behaviors`.

---

## 4. Geospatial Layer & Binary Protocol Specifications

### 4.1 Basemaps, 3D Terrain & Urban Vectors
- **Basemaps:** OpenFreeMap `positron` (`light`), `bright`, and `dark` vector styles plus Esri `World_Imagery` (`satellite`, `z0–z18`).
- **3D DEM (`1.15×` exaggeration):** Mapterhorn Terrarium WebP tiles (`512 px`, `z0–z12`) with adaptive hillshade; desktop clients hydrate in `3d` pitch while mobile viewports (`≤ 767 px`) hydrate in `2d` for GPU thermal efficiency.
- **Single-Bucket 2D/3D Buildings:** Iligan building footprints (`z12–z16`, PMTiles) mount exclusively either the 2D `fill` layer or 3D `fill-extrusion` (`6 m`) layer at any instant to halve WebGL worker memory, auto-hiding on `satellite` imagery.

### 4.2 DOST-NOAH Multi-Hazard PMTiles & `smoothpmtiles://`

| Layer | Zoom Range | Source Layer & Attribute | Risk Mapping |
| :--- | :--- | :--- | :--- |
| **Flood Hazard** | `z3–z16` | `flood-zones` · `risk_level` | `low` / `medium` / `high` |
| **Landslide** | `z1–z14` | `landslide` · `LH` | `1` (Low) / `2` (Med) / `3` (High) |
| **Storm Surge (`SSA 1–4`)** | `z1/2–z14` | `storm_surge_ssa{1..4}` · `HAZ` | `1` (1–2m) / `2` (2–3m) / `3` (>3m) |

Display zooms `≤ z12` use Tippecanoe polygon simplification while `z13+` retain exact full-fidelity NOAH geometries. Visual rendering wraps `pmtiles://` with a custom Web Worker corner-smoothing protocol (`smoothpmtiles://`, capped at tiles `≤ 128 KB`), whereas point assessments always decode raw unsmoothed MVT rings at `header.maxZoom`.

### 4.3 Embedded `gdEP` Numeric Depth PNG Chunk
To avoid lossy RGB color-to-depth inversion while keeping MapLibre raster overlays fast, every flood PNG embeds a custom ancillary chunk **`gdEP`**:
- **Binary Layout:** `[4B length][4B 'gdEP'][4B magic 'GDK1'][uint32LE width][uint32LE height][zlib/deflate float32-le grid][4B CRC]`.
- **Safety & Precision:** Rejects grids `> 4,194,304` pixels (`2048 × 2048`), decompresses via native browser `DecompressionStream('deflate')`, suppresses cells `< 0.20 m`, applies base64 `float32-le` local observation patches, and updates a `requestAnimationFrame` DOM tooltip (`~XX cm`) with zero React re-renders.

### 4.4 Real-Time Hydromet, Cyclone & Climate Layers
- **JAXA GSMaP Rainfall (`105°–150°E, 0.2°S–29.2°N`):** Races pre-rendered WebP frames from object storage against `/api/v1/rainfall/gsmap/numeric?hours=1|4|8|12|24` (`float32-le` binary grid), ensuring map visuals and hover readouts match identically.
- **Himawari-9 Band 13 IR (`105°–150°E, 0.25°S–29.25°N`):** Automated publisher produces `1800 × 1180` WebP frames (`2h` retention) animated in a 6-frame `167 ms/frame` loop (`raster-fade-duration: 0`), pausing automatically when backgrounded.
- **ECMWF IFS Forecast & Animated Wind Trails:** Consumes `0.1°` precipitation grids and `int16-le` (`0.01 m/s`) 3-hourly wind vectors interpolated linearly per hour, driving a `30 fps` DPI-capped particle canvas (`650` desktop / `260` touch particles, auto-throttling slow frames and honoring `prefers-reduced-motion`).
- **DOST-PAGASA Cyclone Track & Geodesic Uncertainty Cone:** Plots official 6-tier PAGASA cyclone categories (`LPA`, `TD`, `TS`, `STS`, `TY`, `STY`), observed/forecast tracks, PAR boundary (`115°–135°E, 5°–25°N`), and a dissolved geodesic forecast uncertainty polygon (`180`-vertex great-circle rings + pairwise convex hulls unioned via `polyclip-ts`), with automatic fallback to PAGASA PANAHON.
- **Heat Index & Provincial Drought:** 250-point ECMWF Heat Index land-masked canvas (`0, 3, 6, 12, 24h`, 5 PAGASA stress stops `20°C–52°C+`) and 82-province DOST-PAGASA DroughtCaster choropleth (`observed` & `forecast` monthly frames).

---

## 5. Quality Guardrails & Automated Verification
- **Unit & Contract Suite (`102` Vitest Suites):** Enforces scenario integrity (`static-illustration-v1`, cent-exact cumulative rainfall sums, mandatory `gdEP`/`GDK1` numeric depth chunks), asset round-tripping, MVT geohazard queries, RBAC rules, and live timeline schemas.
- **Semantic Styling Gate:** Automated static checker rejects raw hex codes, literal `rgb()/rgba()`, and ad-hoc Tailwind color classes outside semantic design tokens unless explicitly allowlisted.
- **Browser Smoke Suite:** 9 headless browser smoke tests covering public map startup, themes, land-mask assessment clicks, live flood playback, and staff report workflows.
