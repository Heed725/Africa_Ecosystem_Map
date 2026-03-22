# Africa Ecosystem Map

This repository contains an Africa-focused subset of the WWF Terrestrial Ecoregions dataset, together with a QGIS style file and a published project page describing the layer.

Live site: https://heed725.github.io/Africa_Ecosystem_Map/

## Overview

The dataset represents terrestrial ecoregions across Africa and nearby islands as polygon features. The accompanying web page documents the layer in a clean, shareable format for GitHub Pages, while the QGIS style file preserves the categorized symbology used to display ecoregions by name.

The hosted page summarizes:

- Layer geometry, CRS, feature count, and rendering method
- Major biome groups across the continent
- Core attribute fields used in the layer
- Selected color legend examples
- Source and citation information

## Repository Contents

| File | Description |
| --- | --- |
| `index.html` | Static GitHub Pages entry point with the layer description for Africa Terrestrial Ecoregions |
| `Eco_Ecoregions.qml` | QGIS style file containing categorized symbology for the ecoregions layer |
| `Africa_Ecosystem_Shapefile.shp` | Main shapefile geometry for polygon features |
| `Africa_Ecosystem_Shapefile.shx` | Shapefile positional index |
| `Africa_Ecosystem_Shapefile.dbf` | Attribute table for the ecoregions layer |
| `Africa_Ecosystem_Shapefile.prj` | Coordinate reference system definition |
| `Africa_Ecosystem_Shapefile.cpg` | Character encoding information for the shapefile |

## Data Structure

The current layer description highlights two key fields:

- `ECO_NAME`: full ecoregion name, used for category labels and map labeling
- `ECO_SYM`: numeric symbol code from the source classification, used to preserve original color assignments

According to the included project page, the Africa subset contains 123 terrestrial ecoregions and uses:

- Geometry type: Polygon
- CRS: EPSG:4326 (WGS 84)
- Renderer: Categorized renderer based on `ECO_NAME`

## Using The Files In QGIS

1. Open QGIS.
2. Add `Africa_Ecosystem_Shapefile.shp` as a vector layer.
3. Open the layer's Properties panel.
4. Go to Symbology and load `Eco_Ecoregions.qml`.
5. Confirm that the layer is rendered with categorized colors by ecoregion name.

If labeling is needed, the project page assumes polygon-interior placement using `ECO_NAME`.

## GitHub Pages

The repository is configured to publish the static documentation page from the root of the `main` branch. The published site is available here:

https://heed725.github.io/Africa_Ecosystem_Map/

This makes the project easier to share without requiring QGIS to inspect the dataset description.

## Source

Primary citation referenced by the project:

Olson, D. M., Dinerstein, E., Wikramanayake, E. D., et al. (2001). *Terrestrial ecoregions of the world: a new map of life on Earth*. BioScience, 51(11), 933-938.

This repository contains an Africa subset adapted for project use, with color preservation carried through the included QGIS style file.

## Notes

- Shapefiles are multi-file datasets, so the `.shp`, `.shx`, `.dbf`, `.prj`, and `.cpg` files should be kept together.
- The web page is documentation only; the spatial data remains in the shapefile set.
- For collaboration or publication updates, edit `index.html` for the site and keep the QGIS layer/style files in sync with any data changes.
