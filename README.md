# Feature Selection for Diabetes Prediction

Group project comparing filter (Mutual Information), wrapper (RFE) and embedded (Lasso)
feature selection methods on the PIMA Indians Diabetes dataset (768 patients, 8 features),
using Logistic Regression, Random Forest and SVM (12 experiments).

**Methods:** stratified 10-fold cross-validation, leakage-free scikit-learn pipelines,
accuracy / precision / recall / F1, Wilcoxon signed-rank test with Bonferroni correction.

**Key findings**
- Glucose and BMI were selected by all three methods in every fold.
- Mutual Information with only 4 features matched or slightly beat using all 8 features for LR and SVM.
- No method improved F1 significantly; RFE reduced Random Forest performance.

**Tools:** Python (pandas, scikit-learn, SciPy, matplotlib), Jupyter Notebook, Power BI (Power Query, DAX)

![Data overview](page1_overview.png)
![Model results](page2_results.png)
Full paper: Feature_Selection_Diabetes_Paper_v15.pdf.
