# Data for Task A1: Breast Cancer Diagnosis

Dataset: Breast Cancer Wisconsin (Diagnostic), UCI Machine Learning Repository (id 17).
Link: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
Size: 569 samples, 30 numeric features, target malignant (212) / benign (357).
Licence: see the licence listed on the UCI dataset page.

## How to get the data
The data is not stored in this repository. The notebook loads it directly:

    from sklearn.datasets import load_breast_cancer
    data = load_breast_cancer()

The same data can be downloaded from the UCI link above.

Note: in scikit-learn the label 0 means malignant. The notebook flips the labels so that malignant = 1.
