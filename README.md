# PhishGuard

## Machine Learning-Based Phishing URL Detection

PhishGuard is a machine-learning project that classifies URLs as phishing or legitimate using the PhiUSIIL Phishing URL Dataset.

The target variable is `label`:
- `0` represents phishing URLs.
- `1` represents legitimate URLs.

## Dataset

This project uses the **PhiUSIIL Phishing URL (Website) Dataset**, obtained from the UCI Machine Learning Repository.

- **Source:** [UCI Machine Learning Repository – PhiUSIIL Phishing URL Dataset](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset)
- **Dataset ID:** 967
- **Records:** 235,795
- **Columns in the supplied CSV:** 56
- **Target variable:** `label`
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

The dataset contains legitimate and phishing URLs and their corresponding webpage features.

Download the CSV file from the UCI repository and place it in the project root using the following filename:

`PhiUSIIL_Phishing_URL_Dataset.csv`

The notebooks expect this exact filename.

### Dataset Citation

Prasad, A. & Chandra, S. (2024). *PhiUSIIL Phishing URL (Website)* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.1016/j.cose.2023.103545.

The dataset is licensed under CC BY 4.0. Please provide appropriate attribution when sharing or adapting the dataset.

## Project Structure

```text
PhishGuard/
├── 01_data_exploration.ipynb
├── 02_data_preprocessing.ipynb
├── 03_model_training.ipynb
├── 04_model_evaluation.ipynb
├── PhiUSIIL_Phishing_URL_Dataset.csv
├── requirements.txt
├── README.md
└── .gitignore
```

## Notebook Workflow

Run the notebooks in numerical order:

1. **01 – Data Exploration:** Loads the dataset and examines its structure, data quality, target distribution, feature distributions, correlations, and duplicate records.

2. **02 – Data Preprocessing:** Defines the feature matrix and target variable, creates a connected-component group-aware train-test split using normalized domains, URLs, and feature signatures, performs training-only feature correlation analysis, evaluates a URL-structure-only model with group-aware cross-validation on the training partition, and defines and validates the preprocessing pipeline.

3. **03 – Model Training:** Trains the Majority Class Baseline, Logistic Regression, and Decision Tree models using the training partition. Performs group-aware cross-validation, Decision Tree hyperparameter tuning, and a label permutation test. Stores the fitted models and shared evaluation data for notebook 04.

4. **04 – Model Evaluation:** Compares the trained models on the held-out test set using classification metrics, ROC curves, precision-recall curves, learning curves, and confusion matrices.

## Setup

Use Python 3.10 or later.

Create and activate a virtual environment:

```bash
python -m venv .venv
```

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

## Important Execution Notes

- Run each notebook from top to bottom.
- Run notebooks 01–04 in the same Python environment.
- The project uses IPython `%store` to pass prepared datasets and trained models between notebooks.
- If stored variables are unavailable, rerun the preceding notebook cells in order.
- Do not create a second train-test split in notebooks 03 or 04. The group-aware split created in notebook 02 is the shared held-out split.
- Feature-target correlation analysis used for model-development decisions is restricted to the training partition. General exploratory analysis remains in notebook 01.
- The preprocessing pipeline is validated in notebook 02 and fitted within model pipelines in notebook 03 using training data only.
- The test set is reserved for final evaluation. Cross-validation and hyperparameter tuning use the training set and its group identifiers.

## Models and Evaluation

The project compares three approaches:

- Majority Class Baseline
- Logistic Regression
- Decision Tree

Evaluation emphasizes phishing detection (class `0`) and includes:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrices
- ROC curves
- Precision-recall curves
- Learning curves
- Class-based classification reports
- False-positive and false-negative counts

Group-aware stratified cross-validation is used during model development.

## Limitations

High scores on this dataset do not guarantee equivalent performance on URLs from different sources or time periods. Independent external testing is recommended to assess real-world generalization.
