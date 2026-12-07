# Counterfactual Explainable RUL Prediction Using Deep Learning

## Project Overview

This research investigates an explainable deep learning framework for Remaining Useful Life (RUL) prediction in turbofan engines using the NASA C-MAPSS FD002 dataset.

The study compares three deep learning architectures: Multilayer Perceptron (MLP), Long Short-Term Memory (LSTM) and Gated Recurrent Unit (GRU). The selected model is further examined using feature-attribution and counterfactual explanation techniques.

## Research Objectives

- Develop and evaluate MLP, LSTM and GRU architectures for RUL prediction.
- Compare model performance using validation and official test datasets.
- Apply SHAP-based feature attribution to interpret model predictions.
- Generate counterfactual explanations to examine how changes in input sensor sequences affect predicted RUL.
- Assess the potential usefulness of explainable predictions for predictive maintenance decision support.

## Dataset

**NASA C-MAPSS – FD002**

The dataset contains simulated turbofan engine degradation trajectories, including time-series measurements from multiple engine sensors under different operating conditions.

Dataset source: https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data

## Methodology

1. Data preprocessing and RUL target calculation.
2. Training and validation dataset preparation at engine level.
3. Development and comparison of MLP, LSTM and GRU models.
4. Model evaluation using regression performance metrics.
5. SHAP-based feature attribution.
6. Counterfactual explanation generation and evaluation.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy and Pandas
- Scikit-learn
- SHAP
- Matplotlib
- Jupyter Notebook

## Repository Contents

Final_Thesis_Mayur_Prakash_Gaikwad.ipynb – Main research notebook containing the experimental implementation and analysis.

## Reproducibility

The Jupyter Notebook contains the implementation, model development, evaluation and explainability experiments. Refer to the notebook for the complete experimental workflow.

## Research Context

This project forms part of an MSc dissertation in Data Science and Artificial Intelligence at Liverpool John Moores University.

Author: Mayur Prakash Gaikwad
