# Color of the Year Prediction

## Project Overview

This project explores whether historical **Color of the Year (COTY)** selections can be used to predict future color trends using machine learning. Historical color selections from various paint and color companies are analyzed to identify patterns and evaluate how accurately different classification models can predict color categories.

The project focuses on three classification tasks:
- **Warm vs. Neutral vs. Cool:** Three-class classification based on color temperature.
- **Warm vs. Cool:** Binary classification that excludes neutral colors.
- **Dull vs. Vivid:** Binary classification based on color saturation.

## Project Structure

| Notebook | Description |
|---|---|
| `00_Data_Preprocessing.ipynb` | Cleans the original dataset, extracts color features, and generates the processed dataset. |
| `01_Neutral_Warm_Cool_Forecasting.ipynb` | Predicts whether a color is Warm, Neutral, or Cool. |
| `02_Warm_vs_Cool_Forecasting.ipynb` | Predicts whether a color is Warm or Cool. |
| `03_Dull_vs_Vivid_Forecasting.ipynb` | Predicts whether a color is Dull or Vivid. |

## Dataset

The project uses historical Color of the Year selections from multiple companies.

Color information is processed using HEX values and converted into:
- **RGB:** Red, Green, and Blue color components.
- **HSV:** Hue, Saturation, and Value.
- **Category:** Assigned color classifications used as prediction targets.

The preprocessing notebook generates `cleaned_coty.csv`, which is used by the forecasting notebooks.

## Machine Learning Experiments

Each forecasting notebook explores two feature configurations:

**Experiment 1: Year + Company**
- Uses the selection year and company as predictive features.
- Establishes a baseline for evaluating the usefulness of company and year information.

**Experiment 2: Historical Features**
- Incorporates information from previous selections.
- Explores whether historical company-specific trends improve predictive performance.

## Models

The following classification algorithms are evaluated:

- Majority Class Baseline
- Logistic Regression
- Decision Tree
- Random Forest
- AdaBoost
- K-Nearest Neighbors (KNN)

## Evaluation Metrics

Model performance is evaluated using:

- Accuracy
- Balanced Accuracy
- Macro F1-Score
- Confusion Matrices
- Classification Reports
- ROC Curves and ROC-AUC

## Train/Test Split

All forecasting experiments use a **chronological train/test split** rather than a random split.

- **Training Data:** Selections from 2022 and earlier.
- **Testing Data:** Selections from 2023 onward.

This approach simulates real-world forecasting by training models on historical selections and evaluating their ability to predict later selections.

## How to Run

1. Open the notebooks using Jupyter Notebook or Google Colab.
2. Run `00_Data_Preprocessing.ipynb` to generate the cleaned dataset.
3. Ensure `cleaned_coty.csv` is available in the working directory.
4. Run the forecasting notebooks individually.
5. Execute each notebook from top to bottom to reproduce the experiments and evaluation results.

## Project Goal

The overall goal is to investigate whether Color of the Year selections follow identifiable patterns and whether historical company selections, color characteristics, and yearly trends can provide useful information for predicting future color categories.

The results also help evaluate the limitations of machine learning when working with relatively small datasets and subjective design trends.
