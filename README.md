# Deep Learning Based Remote Sensing Satellite Image Classification to Assess the Environment

## Project Overview

This project focuses on **remote sensing satellite image classification** using deep learning techniques. The main objective is to classify land-use and land-cover images from the **EuroSAT Sentinel-2 RGB dataset** into different environmental categories.

Remote sensing image classification is useful for:

- Environmental monitoring
- Urban growth analysis
- Agriculture analysis
- Land-use and land-cover mapping
- Disaster assessment
- Ecosystem observation

In this project, two modern deep learning architectures were compared:

- **ConvNeXt**
- **Swin Transformer**

Both models were trained and evaluated using the same experimental pipeline to ensure a fair comparison.

---

## Project Title

**Deep Learning Based Remote Sensing Satellite Images Classification to Assess the Environment**

---

## Dataset

The dataset used in this project is the **EuroSAT Sentinel-2 RGB dataset**.

EuroSAT contains approximately **27,000 RGB satellite images** divided into **10 land-use and land-cover classes**.

### Dataset Classes

The dataset includes the following classes:

1. Annual Crop
2. Forest
3. Herbaceous Vegetation
4. Highway
5. Industrial
6. Pasture
7. Permanent Crop
8. Residential
9. River
10. Sea/Lake

Each image in the dataset originally has a size of **64 × 64 pixels**.

---

## Objective

The main objectives of this project are:

- To classify satellite images into land-use and land-cover categories.
- To compare CNN-based and Transformer-based deep learning architectures.
- To evaluate the performance of ConvNeXt and Swin Transformer.
- To analyze model performance using accuracy, precision, recall, F1-score, MCC, Cohen’s Kappa, and confusion matrix.
- To test the trained models on unseen real satellite images.

---

## Models Used

### 1. ConvNeXt

ConvNeXt is a modern convolutional neural network architecture. It improves traditional CNN models by introducing design ideas inspired by Vision Transformers.

ConvNeXt is effective in learning:

- Local texture patterns
- Color-based features
- Vegetation-related visual structures
- Spatial features in satellite images

### 2. Swin Transformer

Swin Transformer is a hierarchical Vision Transformer architecture. It uses shifted window-based self-attention to capture both local and global image features.

Swin Transformer is useful for identifying:

- Complex spatial patterns
- Urban structures
- Visually similar land-cover classes
- Long-range image dependencies

---

## Methodology

The complete project workflow includes the following steps:

1. Dataset validation and class identification
2. Dataset organization
3. Stratified dataset splitting
4. Image preprocessing
5. Data augmentation
6. Model selection
7. Transfer learning
8. Model training
9. Model evaluation
10. Real image prediction

---

## Dataset Splitting

The dataset was split using stratified sampling to maintain class balance.

| Dataset Part | Percentage |
|---|---:|
| Training Set | 70% |
| Validation Set | 15% |
| Testing Set | 15% |

Stratified splitting was used so that each class had a similar distribution in training, validation, and testing sets.

---
<img width="455" height="434" alt="image" src="https://github.com/user-attachments/assets/5e70a055-6a72-45f5-a529-f4badd6fc206" />
 Comparison on Real Image
<img width="766" height="363" alt="image" src="https://github.com/user-attachments/assets/2e134f13-f3c8-43b6-a479-fa7c38491862" />

## Folder Structure

```text
eurosat_split_final/
│
├── train/
│   ├── AnnualCrop/
│   ├── Forest/
│   ├── HerbaceousVegetation/
│   ├── Highway/
│   ├── Industrial/
│   ├── Pasture/
│   ├── PermanentCrop/
│   ├── Residential/
│   ├── River/
│   └── SeaLake/
│
├── val/
│   ├── AnnualCrop/
│   ├── Forest/
│   ├── HerbaceousVegetation/
│   ├── Highway/
│   ├── Industrial/
│   ├── Pasture/
│   ├── PermanentCrop/
│   ├── Residential/
│   ├── River/
│   └── SeaLake/
│
└── test/
    ├── AnnualCrop/
    ├── Forest/
    ├── HerbaceousVegetation/
    ├── Highway/
    ├── Industrial/
    ├── Pasture/
    ├── PermanentCrop/
    ├── Residential/
    ├── River/
    └── SeaLake/
