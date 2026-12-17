# Brain Tumor Segmentation Using Deep Learning
A medical image segmentation project focused on identifying and delineating brain tumors in MRI scans using deep learning techniques.

**Project status:** In development

## Overview
Brain tumor segmentation is an important task in medical image analysis. It involves identifying tumor regions in magnetic resonance imaging (MRI) scans and assigning each voxel to the corresponding anatomical or pathological region.

The goal of this project is to develop a deep learning model capable of automatically segmenting brain tumors from multimodal MRI data.

This project is developed as an educational and experimental application of artificial intelligence in medical imaging. It is not intended for clinical diagnosis or medical decision-making.

## Objectives
- Understand and explore multimodal brain MRI data.
- Implement an image preprocessing pipeline.
- Develop a U-Net-based model for brain tumor segmentation.
- Train and evaluate the model using appropriate segmentation metrics.
- Visualize MRI scans, ground-truth masks and model predictions.
- Explore improvements and alternative architectures.

## Dataset
This project uses **Task01_BrainTumour** from the Medical Segmentation Decathlon (MSD).

The dataset contains multimodal MRI scans and corresponding segmentation annotations.

The four MRI modalities are:

- **T1:** Anatomical information.
- **T1ce:** T1-weighted images with contrast enhancement.
- **T2:** Tissue and fluid information.
- **FLAIR:** Highlights certain abnormalities and suppresses fluid signal.

Dataset files are not included in this repository. Please refer to the official source for access and usage conditions.

## Technologies
- Python
- PyTorch
- MONAI
- NiBabel
- SimpleITK
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Methodology
The planned workflow includes:

1. Dataset exploration and visualization.
2. MRI preprocessing and normalization.
3. Development of a baseline 2D U-Net architecture.
4. Model training.
5. Evaluation using Dice Score and Intersection over Union (IoU).
6. Visualization and analysis of segmentation predictions.
7. Exploration of more advanced architectures.

## Project Structure

```text
brain-tumor-segmentation/
├── configs/
├── data/ (excluidos en .gitignore)
│   └── raw/ 
│   └── interim/
│   └── processed/
├── notebooks/
├── reports/
│   └── figures/
├── src/
├── .gitignore
├── README.md
└── requirements.txt
```

## Results
Results and performance metrics will be added after model training and evaluation.

## Disclaimer

This project is intended for educational and research purposes only. It has not been validated for clinical use and must not be used to make medical decisions.