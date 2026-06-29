# Predicting ED Admission with MIMIC-IV

## Project Overview
Built a machine learning model to predict which emergency department patients will be admitted to the hospital using vital signs, acuity, and clinical features from the MIMIC-IV-ED database.

## Dataset
- **Source**: MIMIC-IV-ED Demo (PhysioNet)
- **Patients**: 100 patients
- **Tables**: edstays, triage, diagnosis, vitalsign, pyxis, medrecon

## Tools
- Python, Pandas, NumPy
- Scikit-learn (Logistic Regression, Random Forest)
- Matplotlib, Seaborn

## Results
 Model  Accuracy   AUC-ROC
0  Logistic Regression  0.636364  0.634524
1        Random Forest  0.704545  0.551190

## Confusion Matrix
![Confusion Matrix](images/confusion_matrices.png)

## Limitations
- Small sample size (100 patients) limits model performance
- Results are preliminary

## How to Run
1. Clone this repository
2. Install: `pip install -r requirements.txt`
3. Run: `jupyter notebook MIMIC-IV-ED.ipynb`

## Author
Mahdieh Jafari | Medical Doctor & Data Science Enthusiast