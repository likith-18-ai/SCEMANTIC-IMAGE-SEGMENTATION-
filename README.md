# Multi-Class Semantic Image Segmentation

## Project Overview

This project explores multi-class semantic image segmentation using deep learning. The aim is to identify and classify four object categories in images:

- Person
- Car
- Chair
- Clock

A fifth class, background, is used for all remaining pixels.

The project uses a subset of 700 images combining the ADE20K and COCO datasets.

## Dataset

The dataset contains:
- 700 images
- 4 target object categories
- 5 segmentation classes, including background
- JSON annotations containing image and object information

The dataset was explored to understand image dimensions, annotation formats, class distribution and class imbalance.

## Methodology

The project includes the following stages:

1. Exploratory Data Analysis (EDA)
2. Image and annotation preprocessing
3. Semantic mask generation
4. Training and evaluation of segmentation models
5. Comparison of model performance
6. Generalisation testing using AI-generated images

## Models

Two main models were evaluated:

**1. U-Net (Baseline)**

A U-Net architecture trained from scratch using the prepared dataset.

**2. DeepLabV3 with ResNet50**

A pretrained DeepLabV3 model using a ResNet50 backbone, adapted for five-class semantic segmentation.

## Results

The DeepLabV3 model achieved the following test results:

| Metric | Result |
|---|---:|
| Mean IoU (all classes) | 0.3861 |
| Mean IoU (foreground classes) | 0.2499 |
| Mean Dice score | 0.4703 |
| Pixel accuracy | 0.9334 |

The baseline U-Net achieved a mean IoU of 0.1778 and a foreground mean IoU of 0.

The results indicate that DeepLabV3 performed better than the baseline U-Net. However, performance varied across object categories, with clock segmentation particularly challenging.

## Generalisation Testing

Ten AI-generated images were used to explore how the trained DeepLabV3 model responded to images outside the original dataset.

The images included different visual styles and object appearances. Predictions were examined qualitatively because ground-truth segmentation masks were not available for these generated images.

## Repository Contents

- `README.md` – Project description and documentation
- `*.ipynb` – Google Colab/Jupyter notebook
- `*.py` – Python source code, if included
- `*.csv` – Saved generalisation test results
- `*.pth` – Saved trained model, if included

## TO run the code

1. Open the Google Colab notebook.
2. Upload or connect the required dataset and JSON annotations.
3. Run the notebook cells in order.
4. Follow the preprocessing, training and evaluation stages.

Check the notebook for the dataset paths and dependencies required to run the project.

## Project Notebook

**Google Colab:** https://colab.research.google.com/drive/1VOzf1sfc5J7Z4L2cDUdxIwgo96OH6J2e

## Author

LIKITH RATHIPINNI

