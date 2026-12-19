# Thai Dialect Spatial Mapping (QGIS)

A linguistic geography project mapping and predicting Isan dialect variants for **"twenty" (ยี่สิบ)** across river basins in Northeast Thailand using **QGIS** and **k-NN spatial interpolation**.

## Project Overview
This project examines how geographic features, watershed boundaries and major road networks, relate to dialectal distribution and lexical shift across Northeast Thailand. It analyzes **5 spatial data layers** alongside **k-NN spatial interpolation** to evaluate dialect points, natural isoglosses, highway-driven assimilation, and areas preserving older lexical forms.

## Spatial Layers & Methodology
This repository summarizes the analytical pipeline and final spatial outputs across **5 layers**:
1. **Dialect Points** — Georeferenced lexical data points for target dialectal vocabulary.
2. **Watershed Boundaries** — River basin divisions used to inspect geographic alignment with natural barriers.
3. **Road Networks** — Infrastructure layer to examine potential language contact and diffusion paths.
4. **Hub Distance** — Proximity analysis measuring distance from reference centers.
5. **k-NN Spatial Interpolation** — Surface interpolation visualizing predicted spatial distributions across unsampled areas.

## Map Overview

![Map_Overview](images/Map_Overview.jpeg)

## Data Note
The raw dialectal dataset used in this project was provided for academic coursework and is not included in this repository. Only the resulting cartographic outputs, and methodology are shared here.

## Repository Structure
```text
thai-dialect-spatial-mapping/
├── images/
│   └── map_overview.jpg
└── README.md
