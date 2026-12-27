# Vegetable Recommender Using Content-Based Filtering

## Project Overview

A content-based vegetable recommendation system
that identifies similar nutritional profiles using
Cosine Similarity and StandardScaler.

This project is part of The Manhattan Project
Data Science Masterclass.

## Problem Statement

Develop a recommendation system that identifies
vegetables with similar macro, micro and combined
nutritional characteristics.

## Dataset

Original dataset: vegetables.csv

- Total vegetables analyzed: 94
- Nutritional features: 21
- Macronutrient features: 7
- Micronutrient features: 14

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- IPywidgets
- Google Colab

## Project Workflow

1. Data understanding
2. Data cleaning
3. Median imputation
4. Exploratory data analysis
5. Nutritional feature segmentation
6. Feature standardization
7. Cosine similarity
8. Content-based recommendation
9. PCA dimensionality reduction
10. Similarity and feature weighting experiments
11. Recommendation consistency evaluation
12. Interactive recommendation interface

## Model Analysis

| Metric | Result |
|---|---:|
| Original Dimensions | 21 |
| PCA Dimensions | 10 |
| PCA Explained Variance | 91.20% |
| Dimensionality Reduction | 52.38% |
| PCA Top-5 Overlap | 82.77% |
| Euclidean Top-5 Overlap | 74.47% |
| Macro-Micro Top-5 Overlap | 20.64% |

Overlap measures recommendation consistency, not accuracy.

## Recommendation Engines

- Macronutrient Similarity
- Micronutrient Similarity
- Holistic Nutritional Similarity
- PCA-based Similarity
- Euclidean Similarity
- Adjustable Feature Weighting

## Key Features

- Case-insensitive vegetable search
- Partial name suggestions
- Top-N recommendations
- Interactive user interface
- Dimensionality reduction
- Similarity heatmaps
- Recommendation validation

## How to Run

1. Download or clone the repository.
2. Open the notebook in Google Colab.
3. Upload vegetables.csv.
4. Run all cells sequentially.
5. Select a vegetable and recommendation engine.

## Limitations

The project measures mathematical nutritional similarity.
It does not establish dietary equivalence or medical suitability.

## Author

Sohely Das

B.Tech in Computer Science and Engineering

Government College of Engineering and Ceramic Technology

## Academic Project

The Manhattan Project - Data Science Masterclass
