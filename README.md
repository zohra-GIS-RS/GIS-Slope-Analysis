# GIS & Remote Sensing Analysis: Slope Analysis from DEM

## 📌 Project Overview

This project demonstrates a practical **GIS and Remote Sensing workflow using Google Earth Engine (GEE)** for slope analysis.

The project focuses on extracting a **Digital Elevation Model (DEM)**, calculating slope, classifying it into thematic classes, visualizing the results on an interactive map, and exporting GIS-ready outputs for the selected study area.

## 🗺️ Study Area

The analysis was conducted using a study-area boundary imported from a **Google Earth Engine Asset**.

The boundary was used to clip the DEM and generate spatially focused slope results.

## 🎯 Objectives

* Extract elevation data from the SRTM DEM using Google Earth Engine
* Calculate slope in degrees
* Classify slope into thematic classes
* Visualize the results on an interactive map with a legend
* Calculate slope statistics and the area of each class
* Generate a slope distribution chart
* Create export-ready GIS outputs (GeoTIFF)
* Demonstrate practical GIS and Remote Sensing skills

## 🔬 Methodology

The project workflow includes the following steps:

1. Import the study-area boundary from a GEE Asset
2. Load the SRTM 30 m DEM (`USGS/SRTMGL1_003`)
3. Clip the DEM to the study area
4. Calculate slope using `ee.Terrain.slope()`
5. Classify slope into five classes
6. Visualize the DEM, slope and slope classes on the map
7. Calculate slope statistics (minimum, maximum, mean, standard deviation)
8. Calculate the area of each slope class (km²)
9. Generate a slope histogram
10. Export the slope and slope-class rasters to Google Drive

## 🧮 Slope Classification

| Class | Slope (degrees) | Description |
|---|---|---|
| 1 | < 5° | Flat / gentle |
| 2 | 5° – 15° | Moderate |
| 3 | 15° – 30° | Steep |
| 4 | 30° – 45° | Very steep |
| 5 | > 45° | Extreme |

## 🛠️ Tools & Technologies

* **Google Earth Engine**
* **JavaScript**
* **GIS**
* **Remote Sensing**
* **Digital Elevation Model (SRTM)**
* **Terrain Analysis**
* **Spatial Analysis**
* **Thematic Mapping**
* **Data Visualization**

## 📊 Results

The processed DEM was used to generate a slope map and a classified slope map for the study area.

The outputs show the steepness of the terrain, the distribution of slope classes, and the area covered by each class. They can support further GIS-based analysis and interpretation.

## 📈 Key Findings

* DEM data can provide valuable information about terrain steepness in the study area.
* Google Earth Engine enables efficient processing of large-scale elevation datasets.
* Slope classification converts raw elevation data into meaningful, easy-to-interpret thematic information.
* The resulting outputs can be used for hazard, hydrological, environmental, agricultural and geographic analysis.

## 💡 Applications

The workflow can be adapted for:

* Landslide susceptibility mapping
* Flood risk and hazard assessment
* Watershed and drainage analysis
* Site suitability analysis
* Agricultural and land-use planning
* Infrastructure and road planning
* Soil erosion assessment
* Climate and environmental assessment

## 🚀 How to Use

1. Sign in to the [GEE Code Editor](https://code.earthengine.google.com/).
2. Copy the contents of `gee/slope_analysis.js` into a new script.
3. Replace the asset path with your own study-area boundary:
   ```javascript
   var aoi = ee.FeatureCollection('users/yourname/your_asset');
   ```
4. Click **Run**.
5. Open the **Tasks** tab and click **Run** to start the exports.

## 📁 Project Structure

```text
GIS-Slope-Analysis/
│
├── README.md
├── results.md
└── gee/
    └── slope_analysis.js
```

## 🚀 Future Improvements

Future work can include:

* Comparison of multiple DEMs (SRTM, ALOS, Copernicus GLO-30)
* Combining slope with aspect and elevation zones
* Landslide and flood susceptibility modeling
* Accuracy assessment against reference data
* Multi-criteria analysis (AHP) for suitability mapping
* Machine Learning and GeoAI integration
* Interactive web mapping

## 👩‍💻 Author

**Zohra**

GIS & Remote Sensing | Geospatial Analysis | Google Earth Engine

---

⭐ If you find this project useful, feel free to explore the repository and connect with me for GIS and Remote Sensing projects.
