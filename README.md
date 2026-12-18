# AquaSense
**Satellite screening for groundwater field surveys · Venkatapur, Telangana, India**

Can seasonal changes in satellite imagery help narrow down where to investigate groundwater? AquaSense compares optical, radar and terrain evidence in a 5 km study area around Venkatapur, Korutla Mandal, Jagtial District. The pilot tests which patterns hold up when the analysis assumptions change.

[Findings and limitations](docs/06_scenario_review.md) · [Python and QGIS setup](src/README.md) · [Satellite data plan](docs/04_public_satellite_data_plan.md)

## What the imagery revealed

**Greenness and moisture usually moved together.** Across 81,423 pixels with usable observations after recurrent water exclusion, the vegetation index (NDVI) and moisture index (NDMI) changed in the same direction in **90.33%** of pixels. Both indices share a near-infrared band. Counting them as independent evidence could give vegetation patterns too much weight.

![Seasonal NDVI and NDMI changes in 2023–2025. With a ±0.02 tolerance, 81.15 percent moved together, 4.16 percent moved in opposite directions and 14.69 percent had at least one near-zero change.](aquasense-optical-review.svg)

The chart tests how much the result depends on small changes. With an illustrative ±0.02 tolerance, **81.15%** still moved together. The denominator stays the same. [Review the calculation](src/review_optical_confounding.py) · [Read the evidence](docs/06_scenario_review.md#findings-from-existing-sensitivity-outputs)

> **Scope** — The 5 km radius is a planning buffer. Its boundary is unverified. The pilot has no verified borewell observations and cannot establish groundwater presence, yield, drilling depth or the probability of drilling success.

## How the pilot works

```mermaid
flowchart TD
    A["Sentinel-2 · NDMI and NDVI"] --> C["Compare pre- and post-monsoon changes within each year"]
    B["Sentinel-1 · same-orbit VV and VH"] --> C
    C --> D["Check water masks, vegetation and common pixel coverage"]
    E["Copernicus GLO-30"] --> F["Test slope, wetness and drainage assumptions"]
    D --> G["Review separate evidence layers in QGIS"]
    F --> G
    H["IMERG · regional rainfall context"] --> G
```

| Evidence | Coverage | What the review tests |
| --- | --- | --- |
| Optical and radar | 2023–2025 · March–May vs October–December | Whether seasonal changes persist across years and masks |
| Terrain | 10 hypothetical terrain scenarios | How weights and normalization affect rankings |
| Rainfall | May 2025 · two native IMERG cells | Regional conditions only. The cells recorded 123.32 and 123.98 mm of uncalibrated rainfall. |

The pilot keeps terrain and surface evidence separate. Before combining them in a weighted overlay, the next steps are to verify the village boundary, expand the rainfall record, assess crop and irrigation effects, and review the local hydrogeology. Any drilling decision requires independent field assessment.

## Reproduce the review

Start with the [environment and input instructions](src/README.md). The repository contains code and documentation. Generated maps, the report and the portable demo are stored locally. The offline workflow rebuilds **49 QGIS layers and tables** and a **three-page report** from cached inputs.

### Local output paths

- QGIS: `data/processed/integrated_evidence_review/venkatapur_evidence_review.qgz`.
- Report: `data/processed/integrated_evidence_review/venkatapur_analysis_review.pdf`.
- Run record: `data/processed/integrated_evidence_review/offline_review_run.json`.

These generated outputs are Git-ignored and are not included in a GitHub clone. The QGIS project requires the sibling processed-data folders; it is not a standalone portable file.

For sharing a local demonstration, `data/processed/share/venkatapur_evidence_demo.zip` packages the required derived layers, a portable QGIS project, report, limitations and attribution. Extract the entire ZIP, read `START_HERE.txt`, then open `OPEN_IN_QGIS.qgz`. QGIS is required; this is not a hosted website. The bundle was relocation-tested with all 49 layers and file hashes verified. Rebuild it with QGIS Python using `src/package_evidence_demo.py` after the offline review. The ZIP remains outside Git.

With the completed cached inputs available, close QGIS and run in PowerShell:

```powershell
& 'C:\Program Files\QGIS 3.40.11\bin\python-qgis-ltr.bat' src/run_offline_review.py
```

This rebuilds review outputs only, without downloads or login. It does not obtain missing source data or independently validate the science. QGIS installation paths may differ on another computer. Source extraction and rainfall environment instructions are in [src/README.md](src/README.md).

## Coordinate standard

- Boundary exchange: WGS 84 longitude/latitude (EPSG:4326).
- Analysis: UTM zone 44N (EPSG:32644), aligned 30 m cells.

## Folder guide

- `data/raw/`: original inputs, stored outside Git as specified in the plan.
- `data/interim/`: local source copies and intermediate processing, ignored by Git.
- `data/processed/`: screening rasters and quality outputs, ignored by Git.
- `qgis/`: QGIS project and styles.
- `src/`: implemented extraction, processing, exploratory scenarios and review code.
- `docs/`: methodology and provenance.

Keep raw satellite data, generated rasters, secrets and credentials out of Git. Any extension requiring additional downloads or private authentication should document its scope and retain native data support and missing-data checks.
