# Student Examination Score Prediction: Multiple Linear Regression vs Ridge Regression

## Project Overview

This project investigates how accurately student-related factors can predict examination scores using **Multiple Linear Regression (MLR)** and **Ridge Regression**. It compares the predictive performance of the two models using a consistent preprocessing and evaluation workflow.

**Research question:**  
How accurately can student-related factors predict examination scores using Multiple Linear Regression, and how does its performance compare with Ridge Regression?

## Dataset

- **Dataset:** Student Performance Factors
- **Source:** [Kaggle – Student Performance Factors](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors/data)
- **Original size:** 6,607 observations and 20 columns
- **Target variable:** `Exam_Score`

### Selected Predictors

| Type | Features |
|---|---|
| Numerical | `Attendance`, `Hours_Studied`, `Previous_Scores`, `Tutoring_Sessions` |
| Categorical | `Access_to_Resources`, `Parental_Involvement` |

Only the six predictors listed above were used in the final models.

## Methods

### 1. Data Preprocessing

- Split the data into training and test sets using an 80:20 ratio.
- Used `random_state=42` for reproducibility.
- Training set: 5,285 observations.
- Test set: 1,322 observations.
- Numerical missing values were handled using median imputation.
- Categorical missing values were handled using most-frequent imputation.
- Numerical features were standardized.
- Categorical features were one-hot encoded.
- Preprocessing was fitted on the training data only to avoid data leakage.

One target value of 101 was changed to 100 based on the assumption that the maximum examination score is 100. This assumption-based correction is acknowledged as a limitation because it was not independently verified against the dataset documentation.

### 2. Multiple Linear Regression

Multiple Linear Regression was used as the baseline model. It estimates examination scores as a linear combination of the selected predictors.

\[
\\hat{Y}=\\beta_0+\\beta_1X_1+\\beta_2X_2+\\cdots+\\beta_pX_p
\]

### 3. Ridge Regression

Ridge Regression extends linear regression by adding an L2 regularization penalty. The regularization strength was selected using five-fold cross-validation.

- Candidate alpha values: `0.001`, `0.01`, `0.1`, `1`, `10`, `100`, `1000`
- Best alpha: **1**
- Best cross-validation MSE: **5.4097**

## Results

The following results were obtained on the held-out test set.

| Metric | Multiple Linear Regression | Ridge Regression |
|---|---:|---:|
| R² | 0.7065 | 0.7065 |
| Adjusted R² | 0.7047 | 0.7047 |
| MAE | 0.9523 | 0.9523 |
| MSE | 4.1483 | 4.1481 |
| RMSE | 2.0367 | 2.0367 |

### Interpretation

Both models produced almost identical predictive performance. Ridge Regression achieved a marginally lower MSE, but the difference was extremely small and does not indicate a meaningful practical improvement.

Across the 1,322 test observations:
- MLR had the lower absolute prediction error in 667 cases (50.45%).
- Ridge Regression had the lower absolute prediction error in 655 cases (49.55%).

These results suggest that regularization provided little additional benefit for this particular dataset and selected feature set.

## Repository Contents

A suggested GitHub repository structure is:

```text
Student-Exam-Score-Regression/
├── README.md
├── data/
│   └── (download the dataset from Kaggle)
├── notebooks/
│   └── student_exam_score_regression.ipynb
├── reports/
│   ├── Student_Exam_Score_Regression_Report_3pages.docx
│   └── Student_Exam_Score_Regression_Report_3pages.pdf
└── presentation/
    └── Student_Exam_Score_Regression_Presentation.pptx
```

The folder and notebook names above are suggested. Adjust them to match the files actually uploaded to the repository.

## How to Reproduce

1. Clone or download this repository.
2. Download the dataset from the [Kaggle dataset page](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors/data).
3. Place the downloaded dataset in the project's `data/` folder.
4. Open the notebook in Jupyter Notebook, JupyterLab, or Google Colab.
5. Install the required Python packages if they are not already available.
6. Run the notebook cells in order.

### Main Python Libraries

- Python
- pandas
- NumPy
- scikit-learn
- Matplotlib
- Seaborn

Example installation:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

For reproducibility, the train/test split uses `random_state=42`. The preprocessing pipeline is fitted on the training set, and Ridge hyperparameter selection uses five-fold cross-validation.

## Evaluation Metrics

- **MAE:** Mean Absolute Error; average absolute prediction error.
- **MSE:** Mean Squared Error; average squared prediction error.
- **RMSE:** Root Mean Squared Error; square root of MSE, expressed in the target's units.
- **R²:** Proportion of target variance explained by the model.
- **Adjusted R²:** R² adjusted for the number of predictors.

## Limitations

- The analysis uses one dataset and one train/test split.
- Only six selected predictors were included in the final models.
- The correction of the score value 101 to 100 relies on an assumption about the score range.
- The data are observational; predictive associations do not establish causal relationships.
- The results may not generalize to other student populations or educational settings.

## Conclusion

Multiple Linear Regression and Ridge Regression performed almost identically on the held-out test set. Ridge Regression's marginally lower MSE was too small to represent a meaningful practical improvement. For this experiment, the simpler MLR model provides comparable predictive performance.

## References

1. Nguyen, L. (n.d.). *Student Performance Factors* [Dataset]. Kaggle. https://www.kaggle.com/datasets/lainguyn123/student-performance-factors/data
2. Scikit-learn developers. (n.d.). *Scikit-learn: Machine learning in Python*. https://scikit-learn.org/

## Academic Information

- **Course:** Special Topics in Artificial Intelligence
- **Instructor:** Assoc. Prof. Dr. Seda Karateke
- **Programme:** M.Sc. in Artificial Intelligence and Intelligent Systems
