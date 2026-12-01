# Regional-bathymetric-terrain-analysis
3D Bathymetric and Elevation Terrain Analysis of the Sea Basin using ArcGIS Pro
#### Regional Bathymetric & Elevation Terrain Analysis (3D)

This repository showcases a 3D bathymetric and topographic terrain visualization of the **Arabian Sea / Laccadive Sea basin**, created in **ArcGIS Pro**. Rather than focusing on a single island, this project models the broader underwater geomorphology—capturing deep ocean basins, submarine ridges, seamounts, and coral atoll shelves across the wider region, paired with a statistical distribution of elevation and depth values. 

#### Project Overview

The objective of this cartographic and spatial analysis project was to visualize the dramatic transition from deep pelagic ocean floors to shallow emergent atolls across the wider Lakshadweep–Chagos ridge system, supported by a regional locator inset and raster histogram analysis. 

#### Key Map Specifications & Statistics

* **Geographic Scope:** Regional Arabian Sea / Laccadive Sea seafloor topography (labeling Bitra, Agatti, Kavaratti, Amini, Kadmat, and Kiltan, with a regional Lakshadweep locator inset)
* **Map Scale:** 1:506,290
* **Elevation / Depth Range:** -4,634 m (abyssal seafloor) to +243 m (maximum emergent elevation)
* **Mean Depth:** -2,381.99 m
* **Median Depth:** -2,077.00 m
* **Standard Deviation:** 1,232.62 m

#### GIS Workflow & Cartographic Design

1. **3D Scene & Terrain Extrusion:** Loaded regional bathymetric and Digital Elevation Model (DEM) rasters into an ArcGIS Pro Local Scene, configuring vertical exaggeration and an oblique camera angle to reveal submarine relief across the broader ocean basin.
2. **Bathymetric Contouring:** Generated multi-interval contour lines from the elevation surface to clearly delineate continental/island shelf breaks, submerged banks, and abyssal plain gradients.
3. **Symbology & Hillshading:** Applied a graduated multi-stop blue bathymetric color ramp combined with 3D hillshade illumination to emphasize underwater ridges and seafloor texture.
4. **Statistical Distribution Analysis:** Built an integrated raster histogram (*Distribution of Bathymetric Depth / Elevation*) with a fitted normal distribution curve, mean line, and median line to quantify the frequency of depth zones across the entire extent.
5. **Layout & Inset Composition:** Designed a complete cartographic layout combining the primary 3D scene, a circular regional locator map, custom depth legend, rotated north arrow, and kilometer scale bar.

#### Data Sources & Attribution

* **Bathymetry & Elevation:** GEBCO, NOAA, NGA, NASA, CGIAR, USGS
* **Reference & Basemap Layers:** Esri, Survey of India, OpenStreetMap contributors, Garmin, TomTom, FAO

#### Repository Structure

Show Code

Hide Code

Download diagram SVG

ASCII

├── Exports/
│   ├── bathymetry_map.png    # High-resolution map preview
│   └── bathymetry.pdf    # Original print-quality layout
└── README.md                          # Project documentation

Use code with caution.

Copy code text to clipboard.

#### Tools Used

* **GIS Software:** Esri ArcGIS Pro (3D Analyst & Spatial Analyst extensions)
