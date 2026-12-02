# 01 — System Overview & Architecture

**System:** GAKIT (*Geohazard Assessment and Knowledge Integration Tool*)  
**Target Domain:** Iligan City — Mandulog and Iligan River Basins (`8.10°N–8.35°N`, `124.15°E–124.50°E`)

---

## 1. Purpose & Problem Statement

Steep tropical coastal cities in Northern Mindanao—most notably Iligan City—experience rapid-onset flash flooding driven by intense convective rainbands and tropical cyclones funneling down the Mandulog, Iligan/Tubod, and Pugaan watersheds. Two operational constraints hinder local early warning:

1. **Telemetry Gap:** Local automatic rain gauges (ARGs) provide retrospective monthly records for calibration, yet real-time gauge feeds are unavailable to municipal responders during storm landfall.
2. **Computational Latency vs. Physical Fidelity:** Full 2D hydrodynamic solvers (e.g., FLO-2D or shallow-water equations on `10 m` grids) require minutes to hours per scenario, whereas uncalibrated crowd reports suffer from false alarms and positional noise.

Project GAKIT bridges both gaps through a unified three-pillar architecture:

- **Pillar 1 — Gauge-Free Satellite Rainfall Bias Correction (`Power + Spatial Tail`):** Ingests 30-minute-latency JAXA `GSMaP_NOW` + `GSMaP_Gauge_NOW` grids and applies a 3-parameter physical spatial-coherence gate that preserves cyclone peaks (`149.3 mm` vs. `144.5 mm` observed on TS Basyang) while eliminating dry-day phantom drizzle (`0.0 mm/h` exact dry invariance).
- **Pillar 2 — Sub-Second Physics-Informed Flood Surrogate (`PIMLFloodUNet`):** Emulates `10 m` DOST-NOAH FLO-2D inundation maps (`2700 × 3780` = `10.21M` cells) across 8 hydro-topographic and SCS-CN runoff channels via a `285 KB` ONNX neural surrogate achieving **`81.12%` mean Critical Success Index (CSI)** (`77.20%–83.14%` CSI, `88.53%–93.90%` recall, `0.200–0.214 m` depth MAE).
- **Pillar 3 — Knowledge Integration API & Deterministic Citizen Validation ("Truth Consensus"):** Fuses multi-agency hydrometeorological feeds (JAXA GSMaP, ECMWF IFS / Open-Meteo, DOST-PAGASA MINPRSD & Panahon, JMA Himawari-9, DOST-NOAH) with an internal geo-fenced citizen reporting portal governed by deterministic physical and peer-corroboration rules.

---

## 2. End-to-End System Topology

```mermaid
flowchart TB
    subgraph External["External Hydrometeorological & Hazard Sources"]
        JAXA["JAXA EORC FTP\nGSMaP_NOW (30m) · NRT v9 · RNC"]
        ECMWF["ECMWF IFS 0.1° / Open-Meteo\nPrecipitation · Wind · Heat Index"]
        PAGASA["DOST-PAGASA\nPanahon Cyclones · MINPRSD · Drought"]
        HIMA["JMA Himawari-9 Band 13 IR\nNOAA CIRA SLIDER (10m)"]
        NOAH["UP DREAM / DOST-NOAH\n10m Flood · Landslide · Storm Surge"]
    end

    subgraph CloudWorkers["Out-of-Band Publishers & Edge Proxies"]
        GHA_FC["Scheduled Forecast Worker\necCodes GRIB2 -> WebP + int16 Wind"]
        GHA_SAT["Scheduled Satellite Publisher\nHimawari-9 WebP Frames"]
        CFW["Edge Cache Proxy\nOpen-Meteo Rate Shield"]
    end

    subgraph Backend["Backend API & Inference Service (FastAPI, Single Worker)"]
        POLL["17 Async Lifespan Pollers & Backfills"]
        CORR["Power + Spatial Tail\nNumPy Rainfall Correction"]
        SURR["ONNX Flood Surrogate Service\nHann-64 Strip Renderer + gdEP PNG"]
        VAL["Deterministic Evidence Engine\nAuditable Decision Tree + Durable Job Queue"]
        API["FastAPI v1 Router (11 Modules, 51 Endpoints)\nRate Limiter 300/min + JWKS Auth"]
    end

    subgraph DataLayer["Managed Persistence & CDN"]
        PG[("PostgreSQL 14+ / PostGIS\n21 App Tables · 100% RLS Locked")]
        STO[("Object Storage CDN\nlive-flood · weather-maps · satellite · photos")]
        AUTH["Identity Provider\nJWKS ES256/RS256 · Invite RBAC"]
    end

    subgraph Client["Web Platform (Next.js 16 + MapLibre GL)"]
        PUB["Public Hazard & Reporting (/)"]
        SCN["Flood Scenario Explorer (/flood-scenarios)"]
        MON["Staff Operations Console (/monitoring)"]
        ADM["Admin & Storm Lab (/admin, /admin/demo)"]
    end

    JAXA --> POLL
    PAGASA --> POLL
    ECMWF --> GHA_FC & CFW
    CFW --> POLL
    HIMA --> GHA_SAT
    GHA_FC & GHA_SAT --> STO

    POLL --> CORR --> SURR --> STO
    POLL --> PG
    NOAH --> Client
    API <--> PG & STO & AUTH
    VAL <--> PG
    SURR --> VAL
    Client <--> API
    Client <-- "Public CDN WebP / PNG / PMTiles" --> STO
```

---

## 3. System Components & Lifecycle Scope

| Subsystem | Role & Scope | Status |
| :--- | :--- | :--- |
| **Backend API & Inference Service** | FastAPI v1 REST service (`11` domain modules, `51` API routes), PostgreSQL/PostGIS persistence (`29` schema migrations), ONNX flood surrogate runtime, 17 async hydromet pollers, and deterministic report validation worker. | **Active Implementation** (`Python 3.11`, containerized) |
| **Web Client Platform** | Next.js 16 App Router platform with 5 role-separated portals, MapLibre GL 2D/3D geospatial engine, client-side PMTiles multi-hazard queries, `gdEP` numeric depth hover, and 102 automated unit/contract test suites. | **Active Implementation** (`Node 22`, Edge/Docker) |
| **Satellite Rainfall Calibration Subsystem** | Strictly causal 10-model, 365-day + Leave-One-Gauge-Out (LOGO) benchmark (`Aug 2023 – Jul 2026`) over 7 audited PAGASA gauges, producing the 3-parameter `Power + Spatial Tail` operational formula. | **Active Implementation** (deployed in pure NumPy) |
| **Offline 2D Hydraulic Pilot** | Conservative 2D local-inertial rain-on-grid shallow-water solver (Bates et al., 2010) + Priority-Flood coastal catchment delineation (`30 m`, `EPSG:32651`) validating mass-conserving drainage dynamics for future dynamic model development. | **Experimental Pilot** (retained offline for experimental development) |
| **Calibration & Hydrologic Reference Archive** | Audited PAGASA regional hourly/daily rainfall records (`2023–2026`, spanning Iligan and adjacent Agus-corridor gauges) and UP DREAM / PAGASA Lumbia RIDF return-period tables. | **Authoritative Reference Data** |

---

## 4. Key Architectural Decisions & Scope Boundaries

### 4.1 Native Citizen Reporting Portal vs. External Integration
Originally envisioned as an external integration with Project ECT, citizen ground-truth reporting was built natively inside the GAKIT platform at **zero added grant cost**. Native integration enabled strict polygon geo-fencing to Iligan City, calibrated Filipino stature/vehicle depth references (`10–250 cm`), anonymous 15-minute upload/receipt tokens, and direct coupling with live JAXA rainfall and ONNX flood depths.

### 4.2 Single-Worker Bounded-Memory Runtime (`≤ 512 MiB` Ceiling)
To run reliably on constrained cloud containers (`512 MiB` RAM) without external Redis infrastructure, the backend operates as a **single Uvicorn worker (`--workers 1`)** backed by strict memory engineering (verified at **`411.3 MiB` peak RSS** under concurrent wet-load profiling):
- Read-only memory-mapped terrain arrays with explicit page-cache release (`MADV_DONTNEED`) after rolling `128 × 3780` strip inference.
- Bounded allocator tuning (`MALLOC_ARENA_MAX=2`, `MALLOC_MMAP_THRESHOLD_=131072`) and ONNX Runtime CPU memory arena disabled (`enable_cpu_mem_arena = False`).
- Heavy GRIB2 decoding (`ecCodes` ECMWF 0.1° global forecasts) and Himawari-9 full-disk cropping are offloaded to scheduled out-of-band publishers writing immutable WebP/JSON assets to CDN object storage.

### 4.3 Explicit Scientific Honesty & Hazard Scope Boundaries
To protect operational safety and peer-review integrity, both runtime contracts and user-facing disclaimers enforce strict truth-in-modeling boundaries:
- **Static Hazard Emulator:** `PIMLFloodUNet` is a **static spatial hazard emulator** trained on DOST-NOAH 5-, 25-, and 100-year FLO-2D return-period depth maps (`temporal_state = False`, `discharge = "not_simulated"`). Hourly scenario frames represent rainfall-conditioned spatial quasi-steady states, **not** routed flood-wave arrival or recession hydrographs.
- **Multi-Hazard Screening:** Flood inundation is dynamically inferred at `10 m`; rain-induced **landslide** (`z14`) and **storm surge (`SSA 1–4`, `z14`)** are served as authoritative DOST-NOAH susceptibility screening layers via client-side PMTiles rather than unvalidated dynamic slope-stability or coastal surge solvers.
- **Deterministic Evidence Over Heuristic Scores:** Citizen report validation never fabricates point scores or rejects reports merely for lacking GPS/photos; reports verify only via **independent multi-reporter spatial-temporal corroboration** (`≥ 2` distinct sources within `50 m` and `45 min`) or **convergent physical support** (active storm rainfall/PAGASA warning + low-HAND gentle-slope terrain or modeled inundation).
