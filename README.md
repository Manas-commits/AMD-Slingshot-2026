# AquaPINN: Physics-Informed Neural Network for Groundwater Modeling in Tamil Nadu

## Overview
AquaPINN is a Physics-Informed Neural Network (PINN) model designed for simulating and predicting groundwater levels (GWL) in Tamil Nadu, India. It integrates data from CGWB wells, SRTM DEM, GRACE, and GLDAS datasets to discover aquifer properties like hydraulic conductivity (K) and specific storage (Ss) while enforcing Darcy's Law physics.

This project was developed for a hackathon, focusing on hydrogeology applications. The model is trained in phases (Adam optimizer followed by L-BFGS fine-tuning) and validated with metrics like RMSE and R².

Key Features:
- Data preprocessing from wide to long format.
- PINN architecture with DeepXDE and PyTorch backend.
- Visualization of predictions, errors, and spatial maps.
- Discovered aquifer parameters for Tamil Nadu regions.

## Datasets
- CGWB Wells (2000-2022): Filtered for Tamil Nadu.
- SRTM DEM: Elevation proxy.
- GRACE & GLDAS: Regional groundwater signals secured from Earthdata (NASA)


## Requirements
See `requirements.txt` for dependencies. 
