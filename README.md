# 🌱 Crop Recommendation System Using Machine Learning and Genetic Algorithm

## 📌 Project Overview

The **Crop Recommendation System** is a machine learning-based project designed to recommend suitable crops based on agricultural and environmental parameters.

The system uses a **Random Forest Classifier** to classify suitable crops and a **Genetic Algorithm (GA)** for feature selection to improve model performance.

By analyzing soil nutrients and environmental conditions, the project aims to support better agricultural decision-making.

## 🎯 Objectives

- Recommend suitable crops using machine learning.
- Analyze essential soil nutrients and environmental parameters.
- Apply Genetic Algorithm for optimal feature selection.
- Improve crop classification accuracy.
- Visualize feature importance and model performance.
- Display crop images corresponding to selected recommendations.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Genetic Algorithm (`geneticalgorithm`)

## 📊 Dataset Description

The project uses the Crop Recommendation Dataset containing **2,200 records and 8 columns**.

| Parameter | Description |
|---|---|
| N | Nitrogen content |
| P | Phosphorus content |
| K | Potassium content |
| Temperature | Environmental temperature |
| Humidity | Relative humidity |
| pH | Soil pH value |
| Rainfall | Rainfall measurement |
| Label | Recommended crop |

## ⚙️ Project Methodology

### 1. Data Loading and Preprocessing
- Import the dataset using Pandas.
- Separate input features and target labels.
- Prepare training and testing datasets.

### 2. Random Forest Classification
- Implement Random Forest Classifier.
- Train the model using agricultural parameters.
- Evaluate classification performance.

### 3. Genetic Algorithm for Feature Selection
- Apply Genetic Algorithm to identify important features.
- Optimize feature selection using classification accuracy.
- Identify the most suitable feature combination.

### 4. Model Evaluation
- Calculate training and testing accuracy.
- Generate confusion matrix.
- Analyze feature importance using visualization.

### 5. Crop Recommendation Visualization
- Use crop-related input parameters.
- Display crop images for selected crop categories.

## 📈 Results

The following results were obtained during experimentation:

| Model |
