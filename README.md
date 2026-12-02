# Dhaka Urban Green Space & Surface Temperature Analysis

## Overview
A spatial analysis examining the relationship between vegetation cover (NDVI) and land surface temperature across Dhaka wards using Sentinel-2 imagery and QGIS.

## Data Sources
* **Satellite Imagery:** Copernicus Sentinel-2 Level-2A (Dry Season, 2026)
* **Administrative Boundaries:** OpenStreetMap / Local Ward Shapefiles

## Tools & Methods
* **QGIS 3.x:** Reprojected layers to WGS 84 / UTM Zone 46N, clipped raster bands, and calculated Normalized Difference Vegetation Index (NDVI).
* **Python (`pandas`, `matplotlib`):** Cleaned zonal statistics and plotted correlation charts.

## Key Findings
* Wards with less than 15% green cover recorded average surface temperatures 2.5°C to 4.0°C higher than vegetated zones.

## Project Structure
* `data/` — Cleaned zonal statistics CSV (`ward_ndvi_summary.csv`)
* `maps/` — High-resolution exported map layout (`dhaka_ndvi_map.png`)
* `scripts/` — Data cleaning and plotting script (`analyze_ndvi.py`)# Dhaka-air-quality-analysis
Spatial mapping of flood-prone zones and drainage networks across Dhaka wards using QGIS and OpenStreetMap data.
