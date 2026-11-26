# Titanic Survival Prediction (Machine Learning)

A beginner-friendly classification project using Kaggle's Titanic dataset.

## Objective
Predict passenger survival (`Survived`: 0 or 1) from passenger features.

## Dataset
Download `train.csv` and `test.csv` from:
https://www.kaggle.com/competitions/titanic/data

Do not commit large/private data files to GitHub unless the dataset's terms permit it.

## Run in Google Colab
1. Open `Titanic_Survival_Prediction.ipynb` in Google Colab.
2. Upload Kaggle's `train.csv` when prompted.
3. Run cells from top to bottom.
4. Optionally upload `test.csv` to generate `submission.csv`.
5. Upload `submission.csv` to Kaggle's Titanic competition.

## Methods
- EDA with Pandas, Matplotlib and Seaborn
- Missing-value imputation
- One-hot encoding of categorical features
- Train/validation split
- Logistic Regression, Random Forest and Gradient Boosting
- Accuracy, classification report and confusion matrix

## Project structure
- `Titanic_Survival_Prediction.ipynb`: complete notebook
- `README.md`: project guide

## Notes
The notebook uses a scikit-learn pipeline to prevent preprocessing leakage and keep train/test transformations consistent.
