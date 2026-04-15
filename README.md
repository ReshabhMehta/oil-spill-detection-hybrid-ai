# Oil Spill Detection using Hybrid AI

This project explores oil spill detection from Sentinel-1 SAR imagery using a hybrid AI pipeline that combines image-based deep learning with environmental context from ERA5 climate data.

## Project Overview

The system was designed to improve oil spill detection by integrating:

- **Satellite imagery** for visual pattern recognition
- **Environmental features** such as wind speed and temperature
- **Explainable AI** methods including SHAP and Grad-CAM
- **Physics-informed constraints** for improved reliability

## Models Developed

- Random Forest baseline
- Compressed Random Forest
- CNN baseline
- Hybrid binary model (image + environmental data)
- Multi-class hybrid model
- Physics-informed hybrid extension

## Key Results

- Hybrid binary model achieved approximately **81% accuracy**
- Physics-informed extension improved performance further to approximately **81.4%**
- Multi-class modelling showed that **open-water oil detection remains the hardest scenario**
- SHAP and Grad-CAM improved interpretability of both the tabular and visual model components

## Dataset and Features

This repository includes:
- selected notebooks
- processed metadata (`metadata_final.csv`)
- selected model artifacts
- reproducible project structure

Large raw datasets are intentionally excluded from this repository.

## Sustainability Relevance

This work supports **SDG 14: Life Below Water** by contributing to automated marine oil pollution monitoring using AI.

## Repository Structure

- `notebooks/` – key project notebooks
- `models/` – selected saved models
- `figures/` – visual outputs for showcase
- `metadata_final.csv` – processed metadata
- `requirements.txt` – dependencies

## Author

**Reshabh Mehta**  
MSc Artificial Intelligence, University of Surrey