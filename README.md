# Satellite Image Segmentation with Deep Learning

This repository contains the implementation of a **deep learning–based satellite image segmentation pipeline** for pixel-level land-cover classification.

The project focuses on learning spatial features from high-resolution satellite imagery to accurately segment regions of interest, enabling applications in **remote sensing, urban planning, and environmental analysis**.

## Contributors
- **Aryan Gautam** – [RishiGautam26](https://github.com/RishiGautam26)
- **Navdeep** – [navdeepiitk](https://github.com/navdeepiitk)

## Key Contributions
- Implemented an end-to-end **image segmentation pipeline** using deep neural networks
- Designed and trained a **CNN-based segmentation model** on satellite imagery
- Performed preprocessing, data loading, and augmentation for remote-sensing data
- Evaluated model performance using qualitative and quantitative metrics
- Built inference and visualization workflows for segmentation outputs

## Repository Structure
```text
.
├── data/                  # Dataset and preprocessing files
├── Main.ipynb             # Model training and experimentation
├── Prediction.ipynb       # Inference and segmentation visualization
├── my_model.h5            # Trained model weights
├── my_model.keras         # Saved Keras model
└── wandb/                 # Experiment tracking logs
