# mediterranean-wildfire-recovery
Remote sensing analysis of wildfire impacts and post-fire vegetation recovery using Sentinel-1 and Sentinel-2 data in Mediterranean forests.
# Mediterranean Wildfire Recovery Using Sentinel-1 and Sentinel-2

Author:Sarah El Azizi  
Research area: Mediterranean Forests, Northern Morocco  
Research domains: Earth Observation | Remote Sensing | Vegetation Dynamics | Machine Learning

## Overview

This project investigates the impacts of wildfire on Mediterranean forest ecosystems and examines post-fire vegetation recovery using multi-temporal optical and radar satellite observations.

The workflow integrates Sentinel-2 optical imagery and Sentinel-1 Synthetic Aperture Radar (SAR) observations to investigate changes in vegetation greenness, moisture conditions and radar coherence following wildfire.

## Research Objectives

- Assess post-fire vegetation changes using optical remote sensing.
- Characterise burn severity using spectral indices.
- Investigate vegetation recovery trajectories across different burn-severity classes.
- Examine temporal changes in radar coherence.
- Evaluate the contribution of optical and radar predictors to machine-learning classification.

## Satellite Data

Sentinel-2
- Normalised Difference Vegetation Index (NDVI)
- Normalised Difference Moisture Index (NDMI)
- Normalised Burn Ratio (NBR)
- Multi-temporal vegetation analysis

Sentinel-1
- VV and VH backscatter
- Interferometric coherence
- Temporal analysis of forest structural conditions

## Methodological Workflow

1. Satellite data acquisition and preprocessing.
2. Calculation of vegetation and burn-severity indices.
3. Multi-temporal analysis of post-fire vegetation conditions.
4. Radar coherence analysis.
5. Random Forest classification.
6. Model evaluation using grouped cross-validation.
7. Interpretation of vegetation recovery patterns.

## Tools and Technologies

- Python
- Google Earth Engine
- Sentinel-1 and Sentinel-2
- QGIS
- GIS and spatial analysis
- Machine Learning

## Study Area

Mediouna and Slokia forests, Cap Spartel region, northwestern Morocco.

## Scientific Relevance

This project demonstrates the potential of integrating optical and radar remote sensing for monitoring wildfire impacts and vegetation recovery in Mediterranean forest ecosystems.

## Repository Contents

This repository will progressively include:

- Reproducible processing scripts
- Python notebooks
- Scientific figures and maps
- Methodological documentation
- Example datasets where permitted

## Example Scientific Visualisation

The following figure illustrates the comparison of NDVI, NDMI and NBR across different vegetation conditions using synthetic demonstration data.

![Vegetation Indices Comparison](figures/vegetation_indices_comparison.png)
## Raster Analysis and Visualisation

This notebook demonstrates a Python workflow for generating, analysing and visualising spatial raster datasets commonly used in Earth observation.

**Variables demonstrated:**
- NDVI – vegetation greenness
- NDMI – vegetation moisture
- dNBR – burn-related spectral change

**Methods and tools:**
- NumPy and Pandas for numerical analysis
- Matplotlib for raster visualisation
- Descriptive statistics and distribution analysis
- High-resolution scientific figure export

### Example raster visualisation

![Synthetic raster maps](figures/synthetic_raster_maps.png)

### Statistical distributions

![Synthetic index distributions](figures/synthetic_index_distributions.png)

**Data note:** All raster datasets in this demonstration are synthetic. They do not represent actual satellite observations or unpublished wildfire research results.

**Notebook:** [02 – Raster Analysis and Visualisation](notebooks/02_raster_analysis_and_visualisation.ipynb)
## Geospatial Raster Processing with Python

This workflow demonstrates the creation, inspection and analysis of multiband GeoTIFF datasets.

**Processing capabilities:**
- Creation of georeferenced raster datasets.
- Assignment of coordinate reference systems (CRS).
- Raster resolution and spatial metadata inspection.
- Individual band extraction.
- Raster descriptive statistics.
- Export of statistical results to CSV.

**Libraries:** Rasterio, NumPy, Pandas and Matplotlib.

**Demonstration dataset:** A synthetic three-band GeoTIFF containing NDVI, NDMI and dNBR layers.

**Notebook:** [Raster Analysis and Visualisation](notebooks/02_raster_analysis_and_visualisation.ipynb)

**Data note:** The GeoTIFF is synthetic and uses illustrative spatial coordinates. It does not contain actual study-area data.

## Author

Sarah El Azizi
Earth Observation & Vegetation Dynamics Scientist

Research interests: Hyperspectral Remote Sensing, Plant Spectroscopy, Vegetation Dynamics, SAR Remote Sensing and Environmental Monitoring.
