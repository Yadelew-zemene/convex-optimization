# Convex Optimization: Models and Numerical Experiments

This repository explores how convex optimization models can be formulated, solved, and evaluated in applied settings. It brings together mathematical background and reproducible Python experiments in duality, binary classification, and portfolio selection.

The computational studies use CVXPY to express optimization problems and compare numerical solutions with independent feasibility, optimality, or predictive checks. Synthetic and illustrative inputs make the experiments reproducible; they are not empirical market evidence or recommendations for real-world decisions.

## Studies

- [Duality principle](task-1-duality/Principle_of_Duality.pdf) — foundational reference on primal and dual optimization.
- [Soft-margin support vector machine](task-2-soft-margin-svm/README.md) — primal SVM formulation, solver diagnostics, comparison with scikit-learn, and held-out evaluation.
- [Markowitz portfolio optimization](task-3-markowitz/README.md) — long-only mean–variance models, efficient frontier, feasibility checks, and sensitivity analysis.

## Reproducibility

The Python studies include notebooks and task-specific dependencies. Follow the run instructions in each study's README to install dependencies and execute the notebook from top to bottom. Solver versions and numerical tolerances may affect small details of the reported results.
