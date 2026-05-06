# Spatial-Crime-Analysis-London

Advanced spatial data analysis of urban crime patterns in London using GIS, KDE, Moran’s I, LISA, clustering techniques, and spatial regression models.

---

## Project Overview

This repository presents a spatial data analysis project focused on understanding urban crime patterns in London. The project critically evaluates how Geographic Information Systems (GIS), spatial statistics, and spatial analytical techniques can be applied to identify, visualise, and interpret crime concentration across urban environments.

Using publicly available datasets and academic literature, the study explores how crime is spatially distributed and how socio-economic and environmental factors influence crime patterns within different areas of London. The project also examines the strengths, limitations, and policy implications of spatial analytical methods used in crime analysis.

The work was completed as part of the DS7002 Spatial Data Analysis module at the University of East London.

---

## Objectives

The main objectives of this project are:

- To analyse spatial patterns of urban crime in London
- To identify crime hotspots using density-based methods
- To measure spatial dependence and clustering
- To evaluate the relationship between crime and socio-economic factors
- To critically assess spatial analytical techniques and their limitations
- To explore the role of GIS and spatial modelling in evidence-based policing and urban policy

---

## Spatial Techniques Used

### 1. Kernel Density Estimation (KDE)
Kernel Density Estimation is used to transform crime event points into a continuous density surface. This helps identify crime hotspots and areas with high crime concentration.

Applications:
- Hotspot mapping
- Crime concentration analysis
- Visual interpretation of urban crime intensity

---

### 2. Spatial Clustering Techniques
The project discusses clustering methods including:

- DBSCAN
- K-means clustering

These methods are used to detect groups of crime incidents based on spatial proximity and urban activity patterns.

Applications:
- Identifying irregular crime clusters
- Detecting concentrated urban activity zones
- Understanding spatial grouping behaviour

---

### 3. Spatial Autocorrelation
Spatial autocorrelation methods are applied to evaluate whether crime patterns are spatially dependent or randomly distributed.

Techniques:
- Moran’s I
- Local Indicators of Spatial Association (LISA)

Applications:
- Identifying statistically significant hotspots and coldspots
- Measuring spatial dependence
- Detecting local spatial outliers

---

### 4. Spatial Regression Models
Spatial regression approaches such as Geographically Weighted Regression (GWR) are explored to explain spatial variation in crime patterns.

Applications:
- Analysing socio-economic influences on crime
- Understanding spatial heterogeneity
- Modelling local relationships between variables

---

## Key Findings

- Crime in London demonstrates strong spatial clustering, especially in central boroughs.
- Commercial areas, transport hubs, and nightlife districts show higher crime concentration.
- KDE effectively visualises hotspots but is sensitive to bandwidth selection.
- Moran’s I and LISA provide stronger statistical evidence of spatial dependence.
- Spatial regression models provide deeper explanatory insights into socio-economic influences.
- Crime distribution is influenced by:
  - Urban structure
  - Human mobility
  - Transport accessibility
  - Commercial activity
  - Socio-economic deprivation

---

## Ethical and Methodological Considerations

The project also discusses several important challenges associated with spatial crime analysis:

- Data bias and underreporting
- Sensitivity to model parameters
- Spatial scale limitations
- Predictive policing concerns
- Fairness and transparency issues in spatial machine learning

These limitations highlight the importance of responsible and ethical use of spatial analytical methods in policing and public policy.

---

## Datasets and Sources

The project refers to publicly available datasets and research sources including:

- data.police.uk
- Office for National Statistics (ONS)
- London Datastore
- Academic journals and GIS research literature

---

## Tools and Technologies

The project involves concepts and workflows related to:

- Geographic Information Systems (GIS)
- Spatial statistics
- Spatial data analysis
- Urban analytics
- Geospatial visualisation

Software and platforms discussed include:

- QGIS
- GeoDa
- Spatial analytical methods
- GIS-based mapping tools

---

## Repository Structure

```text
Spatial-Crime-Analysis-London/
│
├── README.md
├── DS7002_CW2_final.docx
├── images/
├── maps/
├── references/
└── datasets/
```

---

## Academic Information

Module: DS7002 Spatial Data Analysis  
Institution: University of East London  
Coursework Type: Critical Review  
Submission Year: 2026

---

## Author

### Keshav Poudel
MSc Data Science  
University of East London

---

## Future Research Directions

Future research can extend this work by:

- Integrating temporal crime analysis
- Using mobility and transport datasets
- Applying explainable machine learning models
- Exploring smart city applications
- Developing ethical predictive policing frameworks
- Combining spatial AI with urban analytics

---

## Disclaimer

This repository is intended for academic and portfolio purposes only. All datasets referenced are publicly available, and interpretations are based on educational analysis and research review.
