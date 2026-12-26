# Assessing Mangrove Loss and Land Cover Transitions in the Ayeyarwady Delta, Myanmar (2000–2020)

## Overview

This project investigates the spatiotemporal changes in mangrove forests in the Ayeyarwady Delta, Myanmar, between 2000 and 2020 using Landsat imagery and machine learning techniques.

The study examines the influence of seasonal imagery on land cover classification accuracy and quantifies mangrove gains, losses and transitions to other land cover types over two decades.

## Research Objectives

This study examines changes, particularly losses, in mangrove forests in the Ayeyarwady Delta and the associated land cover transitions.

The following research questions are addressed:

1. How have mangrove forests in the Ayeyarwady Delta changed from 2000 to 2020, and how does combining different seasonal data improve classification accuracy?

2. What is the extent and nature of mangrove transitions and losses to other land cover types over the study period?

## Study Area

The Ayeyarwady Delta, Myanmar.

## Data and Methodology

The analysis was conducted using Python and Google Earth Engine (GEE).

The methodological workflow consists of the following steps:

- Delineation of the study area.
- Collection of training samples using high-resolution imagery and ESA WorldCover 2020.
- Acquisition and preprocessing of Landsat 5, 7 and 8 imagery.
- Generation of wet- and dry-season spectral composites.
- Extraction of spectral values at training locations.
- Land cover classification using Random Forest (RF).
- Hyperparameter tuning using GridSearchCV.
- Comparison of wet-season and combined wet- and dry-season classification models.
- Assessment of model performance using three-fold cross-validation and Out-of-Bag (OOB) scores.
- Generation of annual land cover maps.
- Quantification of mangrove gains, losses and land cover transitions.
- Correlation, linear regression and lag analysis.

## Key Findings

- Combining wet- and dry-season imagery improved classification performance across all 21 years.
- Approximately 567.18 km² of mangrove cover present in 2000 transitioned to other land cover classes by 2020.
- Approximately 993.59 km² remained classified as mangrove at both endpoints.
- Cropland conversion represented a major component of mangrove loss.

### Mangrove Transitions (2000–2020)

| Land Cover Transition | Area (km²) |
|------------------------|-----------:|
| Mangrove to Cropland | 217.20 |
| Mangrove to Water | 62.85 |
| Mangrove to Built-up Areas | 50.82 |

Other vegetation was also included in the total mangrove loss calculation but was excluded from further statistical analysis.

## Tools and Libraries

| Tool / Library | Application |
|----------------|-------------|
| Python | Programming and data analysis |
| Google Earth Engine | Satellite imagery processing |
| geemap | Geospatial analysis and visualisation |
| pandas | Tabular data processing |
| NumPy | Numerical computations |
| GeoPandas | Spatial data processing |
| scikit-learn | Machine learning and hyperparameter tuning |
| Matplotlib | Data visualisation |
| statsmodels | Statistical and regression analysis |

## Reproducibility

The notebook contains placeholder paths for Google Earth Engine assets, project identification and local directories. These must be replaced with the user's own paths and project details before execution.

The original training datasets and intermediate Earth Engine assets are not included in this repository.

## Author and Acknowledgements

**Shreya Wadhwa**  
M.Sc. Global Change Geography  
Humboldt-Universität zu Berlin, Germany

This project was completed as part of the Geoprocessing in Python course at Humboldt-Universität zu Berlin.

## Research Report

The complete research report is available upon reasonable request.
