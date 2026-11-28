# Task 2: Primal Soft-Margin SVM

The primary deliverable is `soft_margin_svm.ipynb`. It derives and solves
the primal soft-margin SVM with CVXPY, checks feasibility and solver status,
and compares against a linear scikit-learn `SVC` using the same data split,
scaling, and summed-slack penalty convention. It also sweeps five values of
`C` and plots the learned boundaries and diagnostics.

## Run

From this directory, install the listed dependencies and launch Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter notebook soft_margin_svm.ipynb
```

Run all notebook cells from top to bottom. The fixed random seed makes the
dataset and split reproducible. Solver timing and tiny numerical differences
can vary across machines and solver versions.

## Fairness of the benchmark

The CVXPY objective is `0.5 * ||w||^2 + C * sum(xi)`. `SVC` minimizes a
hinge-loss objective with a sum over training examples and the same `C`; its
linear kernel has the same L2-regularized soft-margin optimum. The notebook
reports parameter differences and independently evaluates CVXPY's slacks
from the margins. Close parameters are expected, while solver tolerances and
non-unique solutions can create small differences.

The solver status and feasibility checks are numerical evidence, not a
formal proof certificate. The notebook explains the distinction and includes
technical viva questions with concise answers.
