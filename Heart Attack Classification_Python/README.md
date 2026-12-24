## 📌 Project Overview
This project classifies heart attack cases in a dataset of 1,319 records with eight features, using statistical testing, classification models and clustering.

## 🛠️ Tech Stack & Methodologies
- **Analysis:** Python (Pandas, NumPy, SciPy)
- **Machine Learning:** Scikit-learn (Logistic Regression, Decision Tree, Random Forest, GridSearchCV, K-Means, PCA)
- **Imbalance Handling:** Imbalanced-learn (SMOTE)
- **Visualization:** Seaborn, Matplotlib

## 📊 Analysis
- **Statistical testing:** Used Shapiro-Wilk tests to check normality, then applied Mann-Whitney U, Kruskal-Wallis and Chi-Square tests.
- **Modeling:** Applied SMOTE to the training data only and tuned three classifiers with GridSearchCV.
- **Clustering:** Scaled all features, ran K-Means and visualized the clusters with PCA.

## 🖥️ Key Results
| Model | Test accuracy |
|---|---|
| Logistic Regression | 81% |
| Decision Tree | 98% |
| Random Forest | 97% |

- Troponin and CK-MB were the strongest markers.
- Without these two markers, 10-fold Random Forest accuracy fell from 99% to 64% (baseline: 61%).
- Clustering showed weak separation (silhouette ≈ 0.20) and did not identify a distinct high-risk group.

## ⚠️ Limitations
- Troponin and CK-MB are diagnostic markers, so this is classification at diagnosis, not early risk prediction.
- Some implausible values (e.g. heart rate of 1111) were not removed.
