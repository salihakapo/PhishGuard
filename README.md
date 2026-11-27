# PhishGuard

### Machine Learning-Based Phishing URL Detection

PhishGuard is a machine learning project that aims to detect phishing URLs and distinguish them from legitimate URLs using URL-based features.

## Project Overview

Phishing attacks are a common cybersecurity threat that attempt to steal sensitive information by directing users to malicious websites.

The goal of this project is to develop and evaluate machine learning models that can identify potentially malicious URLs based on their characteristics.

## Dataset

- **Dataset:** PhiUSIIL Phishing URL Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset)
- **Task:** Binary Classification
- **Target:** URL classification (legitimate or phishing)

The dataset is not included in this repository because of its file size. Please download it from the original UCI source.

## Project Structure

```text
PhishGuard/
│
├── data/
│   └── README.md
│
├── 01_data_exploration.ipynb
├── 02_data_preprocessing.ipynb
├── 03_model_training.ipynb
│
├── .gitignore
└── README.md
```

## Methodology

The project follows these main steps:

1. Data exploration and understanding
2. Data preprocessing and feature analysis
3. Feature selection and leakage investigation
4. Model development and training
5. Model evaluation and comparison

## Machine Learning

The project uses supervised machine learning techniques for binary classification.

The models and evaluation results will be documented as the experiments are completed.

## Evaluation Metrics

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Authors

PhishGuard Project

## Disclaimer

This project is developed for educational and research purposes. It is not intended to replace professional cybersecurity tools.
