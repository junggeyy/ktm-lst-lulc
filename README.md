# Land Cover and Surface Temperature Analysis of Kathmandu District, Nepal

This study examines how land use and land cover (LULC) changed in Kathmandu District from 2004 to 2024 and how those changes relate to land surface temperature (LST). It compares five epochs (2004, 2009, 2014, 2019, and 2024) during the pre-monsoon season (March–May) and winter (December–February). The analysis tracks built-up expansion, temperature differences among land-cover classes, and changes in the district’s thermal hotspots.

# Preliminary Results

### Land cover in 2004 and 2024

![Kathmandu District land cover in 2004 and 2024](figures/03_LULC/Kathmandu%202year%20LULC.png)
*Figure 1: Mapped built-up land in Kathmandu District roughly doubled, from 53 km² in 2004 to 106 km² in 2024.*

### Pre-monsoon land surface temperature in 2004 and 2024

![Kathmandu District pre-monsoon land surface temperature in 2004 and 2024](figures/02_LST/Kathmandu%202year%20MAM%20LST%20.png)
*Figure 2: During March–May, district-average land surface temperature was about 26.0 °C in 2004 and 29.4 °C in 2024 in the scene-offset-adjusted Landsat composites.*

## Repository contents

- `notebooks/` — Five notebooks covering the Landsat scene audit, seasonal LST extraction, LULC classification, independent accuracy assessment, and combined LULC–LST analysis.
- `data/00_inputBundle/` — Input ZIP for notebooks 01–03.
- `data/01_AOI/` — Kathmandu District boundary, water corridors, and ponds geopackages.
- `data/02_LST/` — Seasonal LST rasters, including raw and scene-offset-adjusted composites.
- `data/03_LULC/` — Five classified land-cover maps, one per epoch.
- `tables/` — CSV outputs for the LST, LULC, and combined analyses.
- `figures/` — Analysis figures and seasonal raw-versus-adjusted LST comparisons.

## Using the notebooks

All results are reproducible. Start with the input bundle for notebooks 01–03. Landsat processing requires Google Earth Engine access. Notebook 04 uses the maps from notebook 03 to generate blind validation samples and assess accuracy once reference labels are available. Notebook 05 requires the district boundary, the LST rasters from notebook 02, and the LULC maps from notebook 03.

## Data sources

- **Landsat imagery** — USGS Landsat Collection 2 Level-2 surface reflectance and surface temperature products, accessed through Google Earth Engine.
- **Land-cover reference rasters** — Nepal National Land Cover Monitoring System (NLCMS), Forest Research and Training Centre and ICIMOD. Five-class reference rasters are used for 2004, 2009, 2014, 2019, and 2022.
- **Water corridors, ponds, and district boundary** — © OpenStreetMap contributors.
