# PhishGuard
## Machine Learning-Based Phishing URL Detection

PhishGuard is a data-mining project that uses machine-learning models to distinguish phishing URLs from legitimate URLs using the PhiUSIIL Phishing URL (Website) Dataset.

**Research task:** classify a URL as phishing or legitimate.  
**Target variable:** `label`  
- `0` = phishing
- `1` = legitimate

The project treats phishing as the positive class when calculating phishing-specific metrics. In Notebook 05, the original labels are converted to `1 = phishing` for metric calculations.

## Dataset

This project uses the **PhiUSIIL Phishing URL (Website) Dataset** from the UCI Machine Learning Repository.

- **UCI dataset page:** https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset
- **Dataset ID:** 967
- **Records:** 235,795
- **Columns in the supplied CSV:** 56
- **Target:** `label`
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

Download the CSV from the UCI page and place it in the **project root** with this exact filename:

```text
PhiUSIIL_Phishing_URL_Dataset.csv
```

The notebooks read this filename directly from the project root.

### Dataset citation

Prasad, A. and Chandra, S., “PhiUSIIL Phishing URL (Website),” UCI Machine Learning Repository, 2024. [Online]. Available: https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset.

The dataset is licensed under CC BY 4.0. Retain this attribution when redistributing or adapting the dataset.

## Project structure

The repository is organized around five numbered notebooks and the supporting result/figure folders:

```text
PhishGuard_Project/
├── SalihaKapo_25040102005_PhishGuard_FEE308_Notebook01.ipynb
├── SalihaKapo_25040102005_PhishGuard_FEE308_Notebook02.ipynb
├── SalihaKapo_25040102005_PhishGuard_FEE308_Notebook03.ipynb
├── SalihaKapo_25040102005_PhishGuard_FEE308_Notebook04.ipynb
├── SalihaKapo_25040102005_PhishGuard_FEE308_Notebook05.ipynb
├── PhiUSIIL_Phishing_URL_Dataset.csv   # obtain from UCI; see Dataset section
├── requirements.txt
├── README.md
├── .gitignore
├── figures/
└── results/
```

The repository may also contain `data/` and `docs/` folders for supporting project materials. Keep the dataset filename and location consistent with the notebook code.

## Notebook workflow

Run the notebooks in numerical order, using the same project folder and Python environment:

1. **Notebook 01 – Data Exploration:** loads the dataset and examines its structure, data quality, target distribution, feature distributions, correlations, and duplicate records.
2. **Notebook 02 – Data Preprocessing:** prepares the feature matrix and target, creates the shared group-aware train/test split, examines training-only feature relationships, and defines/validates preprocessing.
3. **Notebook 03 – Model Training:** fits the baseline and base models, performs group-aware cross-validation and Decision Tree hyperparameter tuning, runs a label-permutation check, and stores shared training/test objects for later notebooks.
4. **Notebook 04 – Training-Only Model Diagnostics:** uses training data only. It reports group-aware cross-validation diagnostics, out-of-fold (OOF) ROC and precision-recall curves, learning curves, OOF confusion matrices, and training-only error summaries. **It does not load or evaluate the held-out test partition.**
5. **Notebook 05 – Feature Selection, Ensemble Models and Final Comparison:** compares the dummy, base, and ensemble models; performs mutual-information feature selection within the model pipeline; reports feature importance and ablation/error analyses; and performs the project's final held-out test evaluation.

### Evaluation protocol

- The shared group-aware train/test split is created in Notebook 02 and reused by later notebooks; do not create a new split in later notebooks.
- Cross-validation and hyperparameter tuning use the training partition and its group identifiers.
- Preprocessing and feature selection are fitted within the relevant model pipelines/folds to avoid fitting those transformations on the held-out test data.
- Notebook 04 is for training-only diagnostics. Its OOF results are not final test results; because model settings were selected using the training partition, these diagnostics may be somewhat optimistic.
- The held-out test partition is reserved for the final evaluation in Notebook 05. Do not use its results to make further modelling or tuning decisions.

## Setup

Use **Python 3.11 or later**.

Create and activate a virtual environment from the project root:

```bash
python -m venv .venv
```

**Windows PowerShell:**

```powershell
.venv\\Scripts\\Activate.ps1
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

Install the pinned dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Open the notebooks from the project root so relative paths resolve correctly.

## Reproducibility notes

- Run each notebook from top to bottom.
- Run notebooks 01–05 in numerical order in the same Python environment.
- The notebooks use IPython `%store` to pass prepared data, group identifiers, and fitted model objects between notebooks. Run the earlier notebooks first in the same IPython/Jupyter environment so these stored objects are available.
- If a notebook reports that a stored variable is missing, return to the notebook that creates it and run that notebook from top to bottom, then rerun the dependent notebook.
- Keep the dataset at the project root with the exact filename shown above.
- Random seeds are fixed in the modelling workflow for reproducibility.
- `requirements.txt` records the package versions used for the project.

## Models and evaluation

The project includes:

- **Dummy baseline:** Majority Class (`DummyClassifier`)
- **Base models:** Logistic Regression and Decision Tree
- **Ensemble models:** Random Forest and HistGradientBoosting

The evaluation focuses on phishing detection and includes accuracy, precision, recall, F1-score, ROC-AUC, PR-AUC, cross-validation mean and standard deviation, confusion matrices, ROC/precision-recall curves, learning curves, feature importance, ablation analysis, and error analysis.

## Limitations

High scores on this dataset do not guarantee equivalent performance on URLs from different sources, domains, or time periods. The dataset may contain patterns specific to its collection process. Independent external and time-based testing would be useful to assess real-world generalization.

## Presentation and submission

The final project deliverables include the report (PDF), numbered notebooks, Python requirements, README, dataset or clear instructions for obtaining it, and the presentation video. The presentation video must be no longer than 10 minutes and uploaded to YouTube as public or unlisted. Include the repository and video links on the report cover page, and submit the required files to both GitHub and ALMS according to the course brief.
