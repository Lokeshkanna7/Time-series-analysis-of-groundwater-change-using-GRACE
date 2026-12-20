# Groundwater Storage Change — Cauvery River Basin

**Remote sensing · GIS · Spatial interpolation · Time-series analysis**

A research study of groundwater storage variation in the Cauvery basin over 2003–2022, using GRACE-derived total water storage and GLDAS hydrological variables.

## Reading the figures

Compare the same part of the basin in two annual panels before interpreting the full series. Check the reference period, units and missing months. Rainfall and storage evolve on different timescales, so simultaneous movement alone cannot establish causality.

The available images support visual inspection. Reproduction requires the original product versions, basin mask, temporal alignment and processing scripts.

## Research workflow

```mermaid
flowchart TD
 A[GRACE total water storage] --> C[NetCDF extraction with Panoply]
 B[GLDAS hydrological variables] --> C
 C --> D[CSV and coordinate preparation]
 D --> E[Groundwater storage estimation]
 E --> F[ArcGIS point layers]
 G[Basin boundary] --> H[QGIS masking and projection]
 F --> H
 H --> I[IDW interpolation]
 I --> J[Annual and seasonal maps]
 J --> K[Trend and rainfall comparison]
```

## Data and tools

| Source or tool | Role |
| --- | --- |
| GRACE CSR and JPL products | Total water storage observations |
| GLDAS | Soil moisture, runoff and canopy water variables |
| Panoply | NetCDF inspection and extraction |
| ArcGIS and QGIS | Spatial preparation, mapping and interpolation |
| Excel | Tabular calculations and trend analysis |

## Results and outputs

The repository includes maps for 2003–2022 and supporting analytical figures. The original study reports groundwater decline estimates alongside other change measures. Their units, baselines and interpretation need reconciliation before drawing a quantitative conclusion.

![Groundwater map for 2022](groundwater%20change%20maps/2022.png)

## Repository structure

- [Groundwater maps](groundwater%20change%20maps): annual map images.
- [Analytical representations](analytical%20representation%20of%20groundwater%20change): supporting figures.
- [Study area](study%20area%20descrption): geographic context.

## Reproducibility and limitations

The published repository is primarily a research-output archive, not an executable pipeline. Reproduction requires original NetCDF products, basin geometry, unit conversions, temporal alignment, interpolation settings and the original calculation methodology. GRACE resolution, missing months and hydrological model uncertainty limit interpretation. Surface runoff is a flux, not a storage term; its treatment in the groundwater calculation must be validated. The analysis was not rerun during documentation review.

[Lokesh Kanna Rajaram](https://github.com/Lokeshkanna7) · [LinkedIn](https://www.linkedin.com/in/lokeshkannarajaram/) · [Portfolio](https://lokeshkanna7.github.io/Lokesh-kanna-rajaram/)
