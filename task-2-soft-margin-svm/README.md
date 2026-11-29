Here’s a polished, ready-to-paste version for `README.md`:

```markdown
# Task 2: Primal Soft-Margin SVM

The primary deliverable is `soft_margin_svm.ipynb`. It formulates and solves the primal soft-margin Support Vector Machine (SVM) as a convex quadratic optimization problem using CVXPY.

The experiment covers:

- Primal soft-margin SVM formulation and optimization.
- Solver status, primal and dual feasibility, KKT residuals, and primal-dual gap verification.
- Comparison with scikit-learn's linear `SVC`.
- Independent test-set evaluation.
- Sensitivity analysis across five values of the regularization parameter `C`.
- Decision boundaries, support vectors, and geometric margin visualization.

## Run

Install the listed dependencies and launch Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter notebook soft_margin_svm.ipynb
```

Run all notebook cells from top to bottom. The fixed random seed makes the dataset and train-test split reproducible. Solver timing and small numerical differences may vary across machines and solver versions.

## Experimental Setup

A synthetic binary classification dataset containing 360 samples and two features is generated. The data is divided into 270 training samples and 90 independent test samples.

Features are standardized using a `StandardScaler` fitted within each training fold during model selection. The regularization parameter is selected using repeated stratified 5-fold cross-validation, repeated five times, over:

`C = [0.01, 0.1, 1, 10, 100]`

The selected parameter is `C = 100`, with a mean cross-validation accuracy of approximately **83.78%**.

## Experimental Findings

### 1. Optimization and Convergence

The primal optimization problem was solved using the CLARABEL solver with an `optimal` status.

| Diagnostic                          |        Result |
| ----------------------------------- | ------------: |
| Maximum KKT residual                |  1.958 × 10⁻⁶ |
| Absolute primal-dual gap            |  6.544 × 10⁻⁷ |
| Relative primal-dual gap            | 5.399 × 10⁻¹¹ |
| Maximum primal constraint violation | 2.543 × 10⁻¹⁰ |

All reported feasibility and KKT checks passed the specified tolerance of `1e-5`.

### 2. Comparison with scikit-learn

The CVXPY implementation was compared against scikit-learn's linear `SVC`, using the same training data, feature scaling, and regularization parameter.

The learned weights and bias were nearly identical, with **100% training prediction agreement**. Both implementations also produced identical independent test-set metrics.

### 3. Independent Test Evaluation

| Metric         |   CVXPY | scikit-learn |
| -------------- | ------: | -----------: |
| Accuracy       |  78.89% |       78.89% |
| Precision (+1) | 100.00% |      100.00% |
| Recall (+1)    |  57.78% |       57.78% |
| F1 (+1)        |  73.24% |       73.24% |

The results demonstrate consistent predictions between the two implementations. However, the positive-class recall indicates that some positive examples were missed.

### 4. Effect of Regularization Parameter C

The cross-validation results show improving accuracy as `C` increases, with diminishing improvement at higher values.

The solutions for `C = 10` and `C = 100` are practically identical in terms of training accuracy, margin violations, and learned margin width. The selected `C = 100` achieved the highest mean cross-validation accuracy, although its improvement over `C = 10` was very small.

## Fairness of the Benchmark

The CVXPY objective is:

`0.5 * ||w||² + C * sum(xi)`

This matches the summed hinge-loss convention used by scikit-learn's linear `SVC`. Both implementations use the same training data, standardized features, and `C` value, making their learned parameters and predictions directly comparable.

The solver diagnostics provide numerical evidence of optimality and feasibility, rather than a formal mathematical proof certificate.
```