# Markowitz Mean–Variance Portfolio Optimization

A reproducible portfolio optimization experiment using **Python, CVXPY, and CLARABEL**. The notebook implements long-only Markowitz models for five hypothetical asset classes and evaluates their risk–return trade-offs.

> **Data note:** All input data are illustrative annual assumptions, not actual market observations.

## 1. Optimization models

Let $w$ be the vector of portfolio weights, $\mu$ the vector of expected returns, and $\Sigma$ the covariance matrix. Portfolio expected return and variance are

$$
\mathbb{E}[R_p] = \mu^\top w,
\qquad
\operatorname{Var}(R_p) = w^\top \Sigma w.
$$

Every model uses a fully invested, long-only portfolio:

$$
\sum_{i=1}^{n} w_i = 1,
\qquad
w_i \geq 0 \quad (i=1,\ldots,n).
$$

The notebook implements three optimization problems:

1. **Global Minimum Variance (GMV):** minimize portfolio variance.
2. **Target return:** minimize portfolio variance subject to a minimum expected return.
3. **Maximum return:** maximize expected return subject to the portfolio constraints.

The GMV and target-return models are convex quadratic programs. The maximum-return model is a linear program.

## 2. Implementation and experiments

- Build the covariance matrix from asset volatilities and correlations, then check symmetry and positive semidefiniteness.
- Solve with CVXPY using CLARABEL, with OSQP as a fallback.
- Independently check budget, long-only, and target-return feasibility.
- Demonstrate an infeasible target-return case.
- Compare the target constraint's dual value with a finite-difference sensitivity estimate.
- Construct a 40-point efficient frontier.
- Compare portfolio performance and calculate asset-level risk contributions.
- Visualize the correlation heatmap, efficient frontier, portfolio allocations, allocation changes across target returns, and risk contributions.

## 3. Experimental results

All three optimization models returned **optimal** solutions using CLARABEL, and all independent feasibility checks passed.

| Portfolio | Expected return | Annual volatility | Variance |
|---|---:|---:|---:|
| Equal Weight | 6.80% | 11.35% | 0.012885 |
| Global Minimum Variance | 3.38% | 3.77% | 0.001423 |
| Representative Target | 7.65% | 13.56% | 0.018379 |
| Maximum Return | 10.50% | 26.00% | 0.067600 |

### Key findings

- **GMV:** Allocates 81.47% to Treasury bonds and achieves the lowest portfolio volatility, 3.77%.
- **Target return:** Achieves approximately 7.65% expected return with 13.56% volatility.
- **Maximum return:** Allocates 100% to small-cap equities, the asset with the highest assumed expected return (10.50%).
- **Efficient frontier:** All 40 target-return optimization problems solved successfully.
- **Infeasibility:** A 10.60% target was correctly identified as infeasible because it exceeds the maximum available asset return.
- **Sensitivity:** The target constraint's dual estimate (0.953902) closely matches the finite-difference estimate (0.955565).

## 4. Installation and execution

Use Python 3.10 or later in a virtual environment:

```bash
python -m venv .venv
# Activate the environment
pip install -r requirements.txt
jupyter notebook markowitz_mean_variance.ipynb
```

Run all notebook cells from top to bottom. CLARABEL or OSQP must be installed.

## 5. Assumptions and limitations

Expected returns, volatilities, and correlations are hypothetical annual inputs. The illustrative 2% risk-free rate is used only for descriptive Sharpe ratios.

Results depend on the selected assumptions and do not account for estimation error, transaction costs, taxes, liquidity constraints, or changing market conditions. This experiment is educational and is not investment advice.
