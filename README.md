# Robust PCA Analysis on Air Quality Index

## Project Overview

This project explores the application of **Principal Component Analysis (PCA)** and **Robust Principal Component Analysis (RPCA)** to urban air quality data.

The main objective was to compare classical PCA with Robust PCA in identifying the underlying structure of air pollution data, detecting outliers, reducing dimensionality, and improving predictive performance.

The analysis also uses K-means clustering on the RPCA output to identify groups of air quality observations with similar characteristics.

## Objectives

- Compare Standard PCA and Robust PCA.
- Reduce the number of features while retaining important information from the dataset.
- Identify dominant variables influencing air quality.
- Investigate outliers and understand their impact on dimensionality reduction.
- Compare regression performance using PCA and RPCA components.
- Apply K-means clustering to identify patterns in air quality observations.

## Dataset

**Source:** [UCI Machine Learning Repository – Air Quality Dataset](https://archive.ics.uci.edu/dataset/360/air+quality)

The dataset contains:

- **9,358 observations**
- **13 continuous variables**
- Hourly measurements collected from a network of chemical sensors in an urban environment.

### Variables

The dataset includes three main categories:

**1. Pollutant Measurements**
- CO(GT)
- NMHC(GT)
- C6H6(GT)
- NOx(GT)
- NO2(GT)

**2. Sensor Responses**
- PT08.S1(CO)
- PT08.S2(NMHC)
- PT08.S3(NOx)
- PT08.S4(NO2)
- PT08.S5(O3)

These sensor readings represent electrical responses associated with specific gases rather than direct pollutant concentrations.

**3. Environmental Conditions**
- T – Temperature (°C)
- RH – Relative Humidity
- AH – Absolute Humidity (g/m³)

## Methodology

### 1. Standard Principal Component Analysis (PCA)

Standard PCA was used to reduce dimensionality and identify the principal directions of variation in the dataset.

The analysis showed that:
- The first principal component (PC1) explained approximately 50% of the variance.
- At least three principal components were required to explain approximately 80% of the variance.
- Standard PCA was sensitive to extreme observations, which could influence the resulting principal components.

### 2. Robust Principal Component Analysis (RPCA)

Robust PCA was used to separate the underlying low-rank structure of the data from sparse components representing outliers or unusual observations.

The analysis showed that:
- The first principal component explained more than 70% of the variance.
- The first two principal components together explained over 80% of the variance.
- RPCA identified substantially more outliers than Standard PCA.

### 3. Regression Comparison

Regression models were evaluated using four principal components from each dimensionality-reduction method.

The performance was compared using:
- Root Mean Squared Error (RMSE)
- R-squared (R²)

### 4. Principal Component Loadings

Principal component loadings were examined to understand which variables contributed most strongly to the underlying data structure.

The first principal component was associated with:
- C6H6(GT): 0.3806
- PT08.S1(CO): 0.3638
- Temperature: 0.3610
- Absolute Humidity: 0.3628
- PT08.S5(O3): 0.2986

The second principal component was primarily associated with nitrogen oxide measurements:
- NOx(GT): -0.5279
- NO2(GT): -0.4828

### 5. K-Means Clustering

K-means clustering was applied to the RPCA output to identify groups of observations with similar air quality characteristics.

The analysis identified two main clusters:

- **Cluster 1:** Concentrated mainly in the lower PC1 region, representing observations associated with comparatively lower air quality and moderate pollution patterns.
- **Cluster 2:** Concentrated mainly in the higher PC1 region, representing observations associated with comparatively cleaner air conditions and generally lower pollution patterns.

## Results

### Standard PCA vs. Robust PCA

| Evaluation Metric | Standard PCA | Robust PCA |
|---|---:|---:|
| Principal Components Used | 4 | 4 |
| RMSE | 128.1545 | 107.796 |
| R-squared | 0.7458 | 0.8201 |

**Key observations:**
- Robust PCA achieved a lower RMSE than Standard PCA.
- Robust PCA achieved a higher R-squared value.
- RPCA captured more variance using fewer principal components.
- RPCA detected more outliers while preserving the underlying data structure.

### Key Findings

1. Robust PCA provided a more effective representation of the dataset in the presence of outliers.
2. RPCA required fewer components to explain a large proportion of the variance.
3. Regression using RPCA components produced better results than regression using Standard PCA components.
4. Principal component loadings highlighted the contribution of pollutant measurements, sensor responses, and environmental conditions.
5. K-means clustering revealed two distinct groups of air quality observations.

## Conclusion

This project demonstrates the advantages of Robust Principal Component Analysis over classical PCA when working with air quality data containing outliers.

RPCA captured the underlying data structure more effectively, identified more outliers, and improved regression performance compared with Standard PCA.

Combining RPCA with K-means clustering also helped reveal meaningful groupings within the air quality observations.

The project highlights the value of robust statistical methods for exploratory data analysis, dimensionality reduction, outlier detection, and environmental data analysis.
