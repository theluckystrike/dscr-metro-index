# US Metro DSCR Index — Q2 2026

Open, citable, fully-modeled data study of the **Debt Service Coverage Ratio (DSCR)** for
the 50 largest US metropolitan rental markets.

**Headline:** In Q2 2026, *zero* of the 50 largest US rental markets produce a
positive-cash-flow DSCR at prevailing rates. Closest is Philadelphia, PA at **0.846**;
Cleveland sits at **0.808**.

Live site: https://theluckystrike.github.io/dscr-metro-index/

## Methodology (disclosed, deterministic)

- Down payment: 25% · Closing costs: 3% (cash, not financed) · Opex ratio: 40% of gross rent
- Amortization: 30 years · Mortgage rate: 6.8% (MORTGAGE30US area)
- DSCR = (gross rent × 12 × 0.60) ÷ (monthly P&I × 12)

Median prices/rents are **modeled estimates** based on Q2 2026 Zillow ZHVI/ZORI public
reporting bands — rounded, not surveyed quotes. Full methodology on the site.

## Files

- `docs/index.md` — published study with full 50-metro table
- `docs/dscr-metro-index-2026q2.csv` — machine-readable dataset (CC0)
- `mkdocs.yml`, `.github/workflows/ci.yml` — Material build + Pages deploy

License: CC0 1.0 (public domain). Live calculator: [DSCRRadar DSCR Loan Calculator](https://dscrradar.com/dscr-loan-calculator/).
