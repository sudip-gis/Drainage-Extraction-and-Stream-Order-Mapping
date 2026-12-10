# 🏔️ Drainage Extraction and Stream Order Mapping – North Sikkim

### GIS-Based Hydrological Modelling | Remote Sensing | DEM Analysis

**Project:** MAPIFY – Mapathon  
**Study Area:** North Sikkim, Eastern Himalaya, India  
**Primary Dataset:** SRTM DEM (30 m)  
**Software:** ArcGIS | ArcGIS Pro | QGIS

---

## 📌 1. Project Overview

This project focuses on DEM-based drainage extraction, stream order classification and watershed delineation in North Sikkim using GIS-based hydrological modelling techniques.

The study uses a 30 m resolution Shuttle Radar Topography Mission (SRTM) Digital Elevation Model (DEM) to analyze terrain characteristics, surface water flow pathways, drainage density and stream hierarchy.

The project also examines the relationship between mountainous terrain, slope variation and drainage patterns.

### Project Preview

<p align="center">
  <img src="OUTPUTS/Project_Overview_North_Sikkim.jpg" width="900" alt="MAPIFY Project Overview">
</p>

---

## 🗺️ 2. Study Area

North Sikkim is located in the Eastern Himalayan region of India. The study area is characterized by rugged mountainous terrain, steep slopes, high elevation variation and complex drainage networks.

### Study Area Location Map

<p align="center">
  <img src="OUTPUTS/Study_Area_Locator_North_Sikkim.png" width="900" alt="North Sikkim Study Area Location Map">
</p>

---

## 🎯 3. Project Objectives

- Extract drainage networks from DEM using GIS-based hydrological modelling.
- Analyze natural flow pathways across North Sikkim.
- Classify streams using the Strahler Stream Order method.
- Delineate watershed boundaries and drainage basins.
- Analyze slope and drainage density characteristics.

---

## 🛰️ 4. Data Sources

| Dataset | Resolution / Details | Source |
|---|---|---|
| SRTM DEM | 30 m | USGS EarthExplorer |
| Study Area Boundary | Shapefile | Institutional source |

**DEM Download:** [USGS EarthExplorer](https://earthexplorer.usgs.gov/)

---

## ⚙️ 5. Methodology

The project follows a DEM-based hydrological processing workflow.

### Methodology Diagram

<p align="center">
  <img src="[Methodology_Diagram_North_Sikkim.png](https://github.com/sudip-gis/Drainage-Extraction-and-Stream-Order-Mapping/blob/main/OUTPUTS/Methodology_Diagram_North_Sikkim.png)" width="1000" alt="North Sikkim GIS Methodology Diagram">
</p>

### Processing Workflow

1. DEM acquisition and preprocessing.
2. DEM clipping using the North Sikkim study-area boundary.
3. Sink filling to remove topographic depressions.
4. Flow direction analysis.
5. Flow accumulation analysis.
6. Drainage extraction using Raster Calculator thresholding.
7. Drainage network vectorization.
8. Strahler Stream Order classification.
9. Watershed boundary delineation.
10. Final GIS visualization and map preparation.

### Additional Terrain Analysis

- Slope analysis.
- Drainage density analysis.
- Integrated elevation and stream-order visualization.

---

## 🗺️ 6. GIS Outputs and Map Visualization

The following maps represent the major terrain and hydrological outputs of the project.

### 6.1 Digital Elevation Model (DEM) and Hillshade

<p align="center">
  <img src="OUTPUTS/DEM_Hillshade_North_Sikkim.png" width="900" alt="North Sikkim DEM and Hillshade">
</p>

### 6.2 Slope Analysis Map

<p align="center">
  <img src="OUTPUTS/Slope_Map_North_Sikkim.jpg" width="900" alt="North Sikkim Slope Map">
</p>

### 6.3 Drainage Density Map

<p align="center">
  <img src="OUTPUTS/Drainage_Density_Map_North_Sikkim.jpg" width="900" alt="North Sikkim Drainage Density Map">
</p>

### 6.4 Stream Order Classification Map

<p align="center">
  <img src="OUTPUTS/Stream_Order_Map_North_Sikkim.jpg" width="900" alt="North Sikkim Strahler Stream Order Map">
</p>

### 6.5 Watershed Delineation Map

<p align="center">
  <img src="OUTPUTS/Watershed_Delineation_North_Sikkim.jpg" width="900" alt="North Sikkim Watershed Delineation Map">
</p>

---

## 📊 7. Key Findings and Interpretation

### 7.1 Terrain Characteristics

The DEM interpretation indicates an elevation range of approximately 5,300–7,700 m, with rugged mountainous terrain, deep valleys and prominent Himalayan ridges.

### 7.2 Slope Characteristics

Steep slopes dominate the mountainous terrain and influence surface runoff, erosion potential and drainage development.

### 7.3 Drainage Density

High drainage-density zones indicate closely spaced streams and greater surface runoff, whereas low-density zones have comparatively fewer drainage channels.

### 7.4 Stream Order

The drainage network follows a hierarchical structure based on the Strahler method. Lower-order streams combine to form higher-order channels.

### 7.5 Watershed Characteristics

Watershed delineation identifies drainage basins and sub-basins based on topographic flow pathways.

### Integrated Hydrological Analysis

<p align="center">
  <img src="OUTPUTS/Integrated_Hydrological_Analysis_North_Sikkim.jpg" width="950" alt="Integrated Hydrological Analysis of North Sikkim">
</p>

---

## 🌍 8. Applications

- Watershed management and planning.
- Flood risk assessment in mountainous regions.
- Soil erosion and conservation planning.
- Hydrological analysis.
- Sustainable land-use planning.
- Geospatial decision support.

---

## 🛠️ 9. Software and Technologies

- ArcGIS
- ArcGIS Pro
- QGIS
- SRTM DEM
- Raster Analysis
- Spatial Analysis
- Hydrological Modelling
- Strahler Stream Order Analysis

---

## 👥 10. Project Team

**Team MAPIFY**

1. Sudip Adhikary
2. Swastika Mukherjee
3. Arpita Samanta
4. Nilay Kumar Dalui

**Project Type:** Academic Group Project / Mapathon

---

## 📁 11. Repository Structure

```text
Drainage-Extraction-and-Stream-Order-Mapping/
│
├── README.md
│
├── DOCUMENTS/
│   └── Methodology_Diagram_North_Sikkim.png
│
├── OUTPUTS/
│   ├── Study_Area_Locator_North_Sikkim.png
│   ├── DEM_Hillshade_North_Sikkim.png
│   ├── Slope_Map_North_Sikkim.jpg
│   ├── Drainage_Density_Map_North_Sikkim.jpg
│   ├── Stream_Order_Map_North_Sikkim.jpg
│   ├── Watershed_Delineation_North_Sikkim.jpg
│   ├── Integrated_Hydrological_Analysis_North_Sikkim.jpg
│   └── Project_Overview_North_Sikkim.jpg
│
└── MAPIFY_DRAINAGE_EXTRACTION.pptx
```

---

## 📚 12. Project Documentation

The original project presentation contains the study objectives, data sources, methodology, map outputs, interpretations and conclusions.

---

## ⚠️ 13. Limitations

- The study uses a 30 m resolution DEM.
- Drainage extraction depends on the selected flow-accumulation threshold.
- The threshold value and quantitative validation statistics are not documented in the presentation.
- Further field validation and hydrological measurements would strengthen the analysis.

---

## 👨‍💻 Author

**Sudip Adhikary**  
M.Sc. Geoinformatics

**GitHub:** [sudip-gis](https://github.com/sudip-gis)

**LinkedIn:** [Sudip Adhikary](https://linkedin.com/in/sudip-adhikary-38445237a)

---

*This repository presents an academic GIS-based hydrological analysis of North Sikkim, demonstrating DEM processing, terrain analysis, drainage extraction and watershed delineation.*
