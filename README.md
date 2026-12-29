# Student Placement Prediction

An introductory machine-learning project exploring how academic performance and resume scores relate to student placement outcomes. The project currently focuses on loading and exploring the dataset; model training and evaluation are planned next.

## Project status

**In progress - exploratory data analysis and baseline model**

The notebook loads the dataset, explores placement outcomes, standardizes the input features, trains a logistic-regression classifier, calculates test accuracy, and plots a decision boundary. It saves the trained classifier as `notebook/model.pkl`. The scaler is not saved with the classifier, so the pickle is not yet a standalone prediction pipeline.

## Dataset

- **Source:** [Kaggle - Placement Dataset](https://www.kaggle.com/datasets/abhasmalguri/placement)
- **Rows:** 100
- **Features:** `cgpa`, `resume_score`
- **Target:** `placed`
- **Local copy:** [`datasets/placement.csv`](datasets/placement.csv)

The dataset is included for convenience. Please review the source dataset's terms before redistributing it.

## Project structure

```text
placement_prediction/
├── datasets/
│   ├── placement.csv
│   └── student.csv
├── notebook/
│   ├── placement.ipynb
│   └── model.pkl
├── .gitignore
└── README.md
```

`student.csv` is currently empty and is not used by the notebook.

## Getting started

Python 3.12 is the project's current environment.

1. Clone the repository and move into its directory.
2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   On Windows:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   On macOS or Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install the notebook dependencies:

   ```bash
   python -m pip install pandas matplotlib seaborn kagglehub jupyter scikit-learn mlxtend
   ```

4. Open `notebook/placement.ipynb` in Jupyter or VS Code and run its cells from top to bottom. The notebook uses KaggleHub to download the dataset. Kaggle authentication may be required; configure it locally and never commit credentials.

The notebook copies the downloaded CSV into `datasets/placement.csv`. Its relative paths expect the notebook's working directory to be `notebook/`.

## Current exploration

- Load the Kaggle dataset and inspect its shape, columns, data types, and missing values.
- Review the distribution of placement outcomes.
- Visualize CGPA against resume score, grouped by placement status.
- Compare average CGPA and resume score for placed and not-placed students.
- Train a logistic-regression baseline on standardized features using a 90/10 train/test split.
- Calculate test accuracy and visualize the training data's decision boundary.
- Save the fitted classifier to `notebook/model.pkl`.

## Planned next steps

- Make evaluation reproducible and compare additional classification models.
- Save the scaler together with the classifier and add a prediction workflow.

## Tools

Python 3.12 · Pandas · Matplotlib · Seaborn · KaggleHub · Jupyter Notebook

---

This repository is a learning project with an initial trained and evaluated baseline; it is not yet a production-ready prediction system.
