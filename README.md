# ADAM.money

A personal finance workspace maintained by **cradams**. This repository combines lightweight automation with practical planning artifacts so daily money decisions stay organized and measurable.

## What this project includes

- A browser extension codebase (existing in this repo).
- A finance operating system layer (added here) for:
  - monthly budgeting
  - transaction tracking
  - debt and savings planning
  - investment check-ins

## Repository setup

- **GitHub remote:** `https://github.com/cradams/ADAM.money.git`
- **Primary branch:** `work` (current local default)

## Financial assistant workflow

1. Capture income, bills, and variable spending in `finance/data/transactions.csv`.
2. Keep account-level targets in `finance/data/accounts.csv`.
3. Track monthly budget allocations in `finance/data/monthly_budget.csv`.
4. Update action items in `finance/notes/monthly_review.md`.
5. Use this assistant to generate summaries, variances, and next-step plans.

## Directory map

```text
finance/
  data/
    transactions.csv
    accounts.csv
    monthly_budget.csv
  notes/
    monthly_review.md
```

## Next recommended steps

- Add your real account categories and balances.
- Import your last 30-90 days of transactions.
- Run a first monthly variance review (budget vs. actual).
- Define savings and debt payoff targets with deadlines.
