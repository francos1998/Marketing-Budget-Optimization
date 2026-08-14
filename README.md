# Marketing Budget Allocation — Integer Programming

Optimization models allocating a $10 million marketing budget across ten platforms to maximize expected return, built up in four stages: a linear program under diminishing returns, a mixed-integer program for non-concave ROI data, an extension with minimum-spend thresholds, and a 12-month dynamic reinvestment model.

Built by Aileen Li, Emily Lagnese, Franco Salinas, and Niladri Nath for RM 294: Optimization I, MSBA program, McCombs School of Business, UT Austin (November 2025).

## Problem

A company needs to allocate $10M across ten marketing platforms (AdWords, Email, Facebook, Instagram, LinkedIn, Print, SEO, Snapchat, TV, Twitter). Each platform has multiple investment tiers with different ROI, and spending is subject to business rules set by leadership:

- No platform may receive more than $3M
- Combined Print + TV spending cannot exceed combined Facebook + Email spending
- Total social media spending (Facebook, LinkedIn, Instagram, Snapchat, Twitter) must be at least double combined SEO + AdWords spending

## Model 1: Baseline Linear Program (Concave ROI)

The first ROI dataset (from "Company 1") is concave — each platform's ROI decreases as investment increases, so the return function is a sum of linear pieces joined at tier breakpoints. This lets the problem be solved as a straightforward LP with continuous decision variables, no binary/integer logic needed.

![Total return vs. investment — concave ROI, decreasing segments in bold](./docs/figures/01_concave_roi_curves.png)

**Result: $0.5436M optimal expected return.** Email, Instagram, and TV were funded to their $3M cap (highest first-tier ROI), with the remaining budget going to AdWords. Facebook received nothing despite the Print+TV ≤ Facebook+Email constraint — TV absorbed that requirement instead, since Facebook's ROI was too low to be worth funding directly.

![Baseline LP allocation by platform and tier](./docs/figures/02_baseline_lp_allocation.png)

## Model 2: Mixed-Integer Program (Non-Concave ROI)

A second ROI dataset (from "Company 2") turned out **not** to be concave — some platforms have *increasing* marginal returns at higher tiers. Under a plain LP, the solver could jump straight to a high tier and skip a lower, less attractive one, which isn't actually a valid piecewise-linear allocation. This requires a mixed-integer formulation: a convex-combination (SOS2-style) construction over tier breakpoints, with binary tier-activation variables ensuring only contiguous tiers get funded.

**Result: $0.4528M optimal expected return**, funding Print, Facebook, AdWords, and LinkedIn.

![MIP allocation by platform and tier under non-concave ROI](./docs/figures/03_mip_allocation.png)

**The two ROI datasets produce genuinely different optimal strategies** — only AdWords appears in both allocations, and even then at a different amount. Cross-testing confirms the cost of getting the ROI model wrong: using Allocation 2 when Company 1's data is actually correct costs $0.2687M in lost return; using Allocation 1 when Company 2's data is correct costs $0.1751M. Removing the $3M per-platform cap entirely raises the MIP's return only slightly, to $0.4670M, but concentrates the *entire* budget into a single platform (Facebook) — evidence the cap is a deliberate diversification/risk control rather than a costly constraint.

## Model 3: Minimum Investment Thresholds

Extends Model 2 with an all-or-nothing rule per platform: either invest at least a specified minimum, or don't invest at all. This adds a binary activation variable per platform plus linking constraints (`min_spend ≤ investment ≤ cap`, gated by the activation variable).

**Result: unchanged from Model 2 ($0.4528M).** The minimum thresholds turned out to be non-binding — every platform Model 2 already chose to fund was already investing above its required minimum, so this extension didn't change the allocation.

![Allocation before vs. after adding minimum-spend constraints](./docs/figures/04_before_after_min_spend.png)

## Model 4: Dynamic Reinvestment (12 Months)

Extends the framework to a rolling 12-month horizon where each month's budget grows with half of the previous month's return (`Budget[t+1] = 10 + 0.5 × Return[t]`), solved sequentially month by month using monthly-varying ROI data.

**Result: budget grew from $10.0M to $10.38M over the year**, with monthly returns ranging $0.45M–$0.76M. Facebook, LinkedIn, and Print stayed consistently near their $3M caps; AdWords and Snapchat picked up allocation opportunistically when their monthly ROI improved.

**Stability finding:** month-to-month allocations were volatile — AdWords swung from $0 to $2.66M between January and February, for instance — well outside a reasonable ±$1M stability band. The report's recommendation is to add explicit stability constraints (or penalize large swings) in a production version of this model, trading a small amount of ROI for an allocation plan that's actually executable month to month.

## Recommendations (from the report)

1. Adopt the mixed-integer formulation as the standard approach, since it correctly handles both concave and non-concave ROI structures — a plain LP silently produces wrong answers once concavity breaks.
2. Periodically revisit minimum-spend thresholds; as currently set, they don't bind and so don't actually influence decisions.
3. Add stability constraints to the reinvestment model before using it operationally.
4. Run sensitivity analysis on ROI estimates and the platform cap given how much the optimal allocation shifts between the two ROI datasets.

## Repository Structure

```
marketing-budget-optimization/
├── README.md
├── notebooks/
│   └── marketing_budget_optimization.ipynb   # All four models: LP, MIP, min-spend MIP, dynamic reinvestment
└── docs/
    ├── project_report.pdf                     # Full report with methodology, math formulations, and all figures
    └── figures/                                # Selected charts, extracted directly from the notebook's own output
```

## Running It

The notebook depends on four input files that were provided by the course and aren't included here, since they aren't this team's data to redistribute:

- `roi_company1.csv`, `roi_company2.csv` — tiered ROI data per platform from the two consulting-firm scenarios
- `min_amount.csv` — minimum investment thresholds per platform
- `roi_monthly.csv` — monthly ROI data for the 12-month dynamic model

With those files present, the notebook runs via [Gurobi](https://www.gurobi.com/) (`gurobipy`, requires a license — free for academic use):

```bash
pip install gurobipy pandas numpy matplotlib
```

## Tech Stack

Python, Gurobi (`gurobipy`) — linear and mixed-integer programming, pandas, NumPy, Matplotlib

## License

MIT
