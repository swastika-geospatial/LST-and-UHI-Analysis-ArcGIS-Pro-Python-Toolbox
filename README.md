# 🌡️ LST and UHI Analysis – ArcGIS Pro Python Toolbox

### GIS Automation | Remote Sensing | Thermal Analysis | Python

**Project Documentation:** Swastika Mukherjee  
**Academic Programme:** M.Sc. Geoinformatics  
**Institution:** Adamas University  
**Platform:** ArcGIS Pro  
**Programming Language:** Python  
**Geospatial Libraries:** ArcPy and ArcGIS Spatial Analyst  
**Toolbox Development:** Sudip Adhikary

---

## 1. Project Overview

This project presents a custom ArcGIS Pro Python Toolbox designed to automate Land Surface Temperature (LST) and Urban Heat Island (UHI) analysis using Landsat satellite imagery.

The toolbox integrates raster preprocessing, spectral calculations, vegetation analysis, emissivity estimation, thermal analysis and urban heat-related indices into a single geoprocessing workflow.

It demonstrates the application of GIS automation and remote sensing techniques for understanding land surface thermal characteristics.

### Project Preview – Toolbox Interface

<p align="center">
  <img src="outputs/maps/LST_UHI_Toolbox_Interface_Side_by_Side.png" width="900" alt="ArcGIS Pro LST and UHI Toolbox Interface">
</p>

---

## 2. Project Objectives

- Automate Land Surface Temperature processing using ArcGIS Pro.
- Calculate spectral radiance and brightness temperature.
- Derive NDVI, vegetation proportion and emissivity.
- Estimate LST using Landsat thermal bands.
- Calculate Average LST, UHI, SUHI and UFTVI.
- Generate multiple raster outputs through an integrated workflow.

---

## 3. Software and Technologies

| Technology | Application |
|---|---|
| ArcGIS Pro | GIS processing and visualization |
| Python | Toolbox development |
| ArcPy | Geoprocessing automation |
| Spatial Analyst | Raster and spatial analysis |
| Landsat Imagery | Thermal and multispectral data |
| Raster Calculator | Spectral and thermal calculations |

---

## 4. Input Parameters

The toolbox accepts the following input parameters:

- Study Area Polygon
- Landsat Band 4
- Landsat Band 5
- Landsat Band 10
- Landsat Band 11
- Radiance Multiplicative and Additive Factors
- Thermal K1 and K2 Constants

### Toolbox Parameter Interface

<p align="center">
  <img src="outputs/maps/Landsat8_MTL_Calibrated_North24Parganas_Toolbox.png" width="900" alt="Landsat LST and UHI Toolbox Parameters">
</p>

---

## 5. Processing Methodology

The toolbox automates the following processing steps:

1. Study-area masking using Extract by Mask.
2. Radiance calculation for Bands 4, 5, 10 and 11.
3. Brightness Temperature calculation for Bands 10 and 11.
4. NDVI calculation.
5. Proportion of Vegetation (Pv) calculation.
6. Emissivity estimation.
7. LST calculation for Bands 10 and 11.
8. Average LST calculation.
9. UHI calculation.
10. SUHI calculation.
11. UFTVI calculation.

### Methodology Workflow

<p align="center">
  <img src="outputs/maps/Methodology.png" width="950" alt="LST and UHI Processing Methodology">
</p>

---

## 6. Generated Raster Outputs

The toolbox generates 15 raster outputs across different processing categories.

| Category | Generated Raster Outputs |
|---|---|
| Radiance | Radiance B4, B5, B10, B11 |
| Brightness Temperature | BT B10, BT B11 |
| Vegetation | NDVI, Pv |
| Emissivity | Emissivity |
| Land Surface Temperature | LST B10, LST B11, Average LST |
| Urban Heat Indices | UHI, SUHI, UFTVI |

### Generated Output Interface

<p align="center">
  <img src="outputs/maps/outputs.png" width="900" alt="Generated LST and UHI Raster Outputs">
</p>

---

## 7. Output Maps and Visualization

The following maps represent the spatial outputs generated through the toolbox.

### 7.1 Average Land Surface Temperature (LST)

<p align="center">
  <img src="outputs/maps/AVG_LST.jpg" width="900" alt="Average Land Surface Temperature Map">
</p>

### 7.2 Urban Heat Island (UHI)

<p align="center">
  <img src="outputs/maps/UHI.jpg" width="900" alt="Urban Heat Island Map">
</p>

### 7.3 Surface Urban Heat Island (SUHI)

<p align="center">
  <img src="outputs/maps/SUHI.jpg" width="900" alt="Surface Urban Heat Island Map">
</p>

### 7.4 Urban Thermal Field Variance Index (UFTVI)

<p align="center">
  <img src="outputs/maps/UFTVI.jpg" width="900" alt="Urban Thermal Field Variance Index Map">
</p>

---

## 8. Requirements

- ArcGIS Pro
- Python environment configured for ArcGIS Pro
- ArcPy
- Spatial Analyst extension licence
- Landsat satellite imagery
- Study-area boundary polygon

---

## 9. Repository Structure

```text
LST-UHI-Analysis/
│
├── README.md
│
├── toolbox/
│   └── LST_UHI_Toolbox.pyt
│
├── outputs/
│   ├── maps/
│   │   ├── LST_UHI_Toolbox_Interface_Side_by_Side.png
│   │   ├── Landsat8_MTL_Calibrated_North24Parganas_Toolbox.png
│   │   ├── Methodology.png
│   │   ├── outputs.png
│   │   ├── AVG_LST.jpg
│   │   ├── UHI.jpg
│   │   ├── SUHI.jpg
│   │   └── UFTVI.jpg
│   │
│   └── rasters/
│
└── documentation/
    └── Methodology.pdf
```

---

## 10. Applications

- Urban thermal environment assessment.
- Land surface temperature monitoring.
- Urban heat island analysis.
- Vegetation and thermal relationship assessment.
- Remote sensing-based environmental studies.
- GIS-based urban planning and decision support.

---

## 11. Author and Academic Profile

**Swastika Mukherjee**  
M.Sc. Geoinformatics  
Adamas University

**LinkedIn:** [Swastika Mukherjee](https://www.linkedin.com/in/swastika-mukherjee-27573b367/)

**Technical Interests:** GIS | Remote Sensing | Spatial Analysis | Python | GeoAI | Environmental Applications

---

## Important Note

The toolbox provides an automated workflow for LST and UHI analysis. Sensor-specific equations, input calibration factors, units and index interpretation should be verified for the selected Landsat dataset before operational use.

*This repository documents an ArcGIS Pro Python Toolbox project demonstrating GIS automation, thermal remote sensing and spatial analysis.*
