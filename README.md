# FloodLens Italy

A work-in-progress WebGIS for exploring assets inside the ISPRA medium-probability flood-hazard zone in the Comune di Forl?, Emilia-Romagna. The current prototype displays the municipality, hazard area, affected roads, schools and hospitals using Leaflet.

[Open the prototype](https://hafizsarwary.github.io/floodlens-italy/)

## What exists

The included map layers and preliminary indicators were prepared in QGIS. Buildings are shown as a summary indicator but are not loaded as a browser layer. `docs/project_plan.md` records the preparation steps, source descriptions and preliminary counts.

The web map is usable independently of the Python folder. The scripts under `src/` are unfinished entry points and currently raise `NotImplementedError`; they do not reproduce the QGIS analysis. No composite risk score has been implemented.

## Data and method

The project notes identify the flood layer as the ISPRA National Mosaic of Flood Hazard Zones, v5.0 (2020), medium-probability scenario. Asset features were downloaded from OpenStreetMap using QuickOSM.

Buildings, schools and hospitals were selected by intersection with the clipped hazard area. Road geometries were clipped to the hazard area, and length was calculated in QGIS. The saved source GeoPackages, exact OSM extraction date and a complete processing record are not included. Recover those inputs before treating the analysis as reproducible.

The web road GeoJSON has been compacted by removing empty/null attributes and whitespace. Coordinates, feature count and non-empty attributes are preserved. Summary indicators remain the original preliminary QGIS figures; they have not been independently recomputed during the website cleanup.

## Run the map

```sh
python -m http.server 8000
```

Open `http://localhost:8000/web/`. No Python GIS packages are needed to view the map. `requirements.txt` lists packages intended for the unfinished analysis workflow.

## Limits and next steps

Exposure means intersection with a hazard zone, not observed inundation, building damage or expected loss. Counts depend on OSM coverage and how point, polygon and duplicate asset records are handled. The hazard area covers much of the municipality, so the preliminary counts need further checks.

Next: archive the source extracts and QGIS processing steps, verify the exposure summaries, compare hazard scenarios, then implement the Python workflow against the same inputs.

Project maintained by Hafizullah Sarwary. Data credits: ISPRA and OpenStreetMap contributors. Basemap attribution appears on the map.
