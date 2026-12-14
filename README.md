# Social Media and Teen Mental Health Predictive Analysis

An exploratory data analysis and machine learning project that studies how teenagers’ social media habits and lifestyle measures relate to the dataset’s `depression_label` target. It includes a Jupyter notebook for exploration and a command-line training script for a repeatable baseline model.

> **Important:** This is an educational analysis, not a mental health screening or diagnostic tool. A model prediction must not be used to diagnose a person or make decisions about a teenager.

## Project contents

```text
.
├── README.md
├── requirements.txt
├── Social_Media_and_Teen_Mental_Health_Predictive_Analysis.ipynb
├── data/
│   └── .gitkeep
└── src/
    └── train_model.py
```

## Dataset

The CSV is not included in this project bundle. The supplied notebook loaded `Teen_Mental_Health_Dataset.csv` from a personal Google Drive path, so the original download location and redistribution license could not be confirmed. Obtain a copy you are allowed to use and place it here:

```text
data/Teen_Mental_Health_Dataset.csv
```

The supplied notebook’s previous output reported 1,200 rows and these columns:

| Column | Expected content |
| --- | --- |
| `age` | Age in years |
| `gender` | Categorical gender value |
| `daily_social_media_hours` | Daily social media use in hours |
| `platform_usage` | Platform category |
| `sleep_hours` | Sleep duration in hours |
| `screen_time_before_sleep` | Screen use before sleep in hours |
| `academic_performance` | Numeric academic performance measure |
| `physical_activity` | Numeric physical activity measure |
| `social_interaction_level` | Categorical interaction level |
| `stress_level` | Numeric stress measure |
| `anxiety_level` | Numeric anxiety measure |
| `addiction_level` | Numeric measure from the dataset |
| `depression_label` | Classification target (the sample contains `0` and `1`) |

The CSV must include `depression_label`; the training script uses all other columns as predictors. Check the dataset’s own documentation to confirm what each target value means. Do not assume the labels are a clinical diagnosis.

## Setup

Use Python 3.10 or newer. From the project root, create and activate a virtual environment, then install the dependencies:

```bash
python -m venv .venv
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the packages:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Train and evaluate the baseline model

After placing the CSV in `data/`, run:

```bash
python src/train_model.py --data data/Teen_Mental_Health_Dataset.csv
```

The script prints the target class counts, a classification report, a confusion matrix, balanced accuracy, and the most important encoded features. It saves the fitted preprocessing and model pipeline to `models/random_forest_pipeline.joblib`.

Optional arguments:

```bash
python src/train_model.py --help
python src/train_model.py --data path/to/dataset.csv --test-size 0.25 --random-state 7
```

`--test-size` controls the fraction held out for evaluation; `--random-state` makes the split and model repeatable. The script stratifies the split so both target classes are represented in training and evaluation. It uses class weighting and reports balanced accuracy and per-class precision/recall alongside overall accuracy because an earlier run showed a strong class imbalance.

## Explore the notebook

Start Jupyter from the project root:

```bash
jupyter notebook Social_Media_and_Teen_Mental_Health_Predictive_Analysis.ipynb
```

The notebook loads the CSV from `data/Teen_Mental_Health_Dataset.csv`, explores distributions and relationships, then trains and evaluates a Random Forest pipeline. Run the cells from top to bottom. In Google Colab, upload the CSV and set `DATA_PATH` in the loading cell to the uploaded file’s path.

## How the model works

1. The data is split into training and test sets before preprocessing.
2. Numeric predictors have missing values filled with the training-set median.
3. Categorical predictors have missing values filled with the training-set most frequent value, then are one-hot encoded. Unseen categories are ignored safely.
4. A class-weighted Random Forest classifier is fitted on the training data.
5. Predictions on the held-out test set are summarized with per-class metrics, a confusion matrix, balanced accuracy, and feature importance.

The preprocessing is part of the saved scikit-learn pipeline, so new rows passed to that pipeline receive the same transformations as training data.

## Limitations

- An earlier run of the supplied notebook had only 6 examples of class `1` in its 240-row test set. Its 97.9% accuracy therefore did not mean the model reliably found the minority class: it correctly identified only 1 of those 6 examples. The revised pipeline uses class weighting; re-run it for fresh results, and focus on class-specific recall and balanced accuracy as well as accuracy.
- A single train/test split on a small, imbalanced dataset gives an unstable estimate of performance. The data and labels need independent validation before drawing strong conclusions.
- Correlations and feature importance do not establish that social media use causes a mental health outcome.
- This project is for learning and analysis. It is not validated for real-world clinical, school, or individual use.

