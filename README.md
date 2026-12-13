# FinanceMaster — Financial Management Calculator

A responsive, dependency-free financial management calculator built for students and finance learners. It works without a backend. Open `index.html` in any modern browser.

## Features

**37 calculators across seven categories:** capital budgeting (NPV, IRR, payback, discounted payback, PI, ARR, EAA, MIRR), cost of capital (WACC, CAPM, dividend-growth equity, debt, preference shares), leverage and capital structure (DOL, DFL, DCL, EBIT–EPS, EPS, Walter, Gordon), working capital (NWC, operating cycle, financing estimate, EOQ, reorder level), cash and receivables (Baumol, Miller–Orr, receivables funding, supplier discounts), ratio analysis (liquidity, margins, gearing, turnover) and time value (PV/FV, annuities, EMI, bond value).

Every calculator has example inputs, a visible formula, step-by-step numerical workings and a plain-English interpretation. The app requires no login, cookies, dependencies or API calls, and can be hosted as a static site.

## Launch

1. Download and extract this project.
2. Open `index.html` in a browser.
3. Choose a calculator, input your values, and select **Calculate result**.

## Publish with GitHub Pages

Upload `index.html`, `style.css`, `app.js`, and `manifest.webmanifest` to a GitHub repository. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, and save. GitHub Pages will issue a public URL when deployment completes.

## Notes

- All rates are entered as percentages (for example, 10 means 10%).
- Time periods and rate periods must agree. Loan EMI uses annual nominal rate divided by 12.
- ARR uses average investment, calculated as `(initial + salvage)/2`.
- IRR can have multiple solutions for non-conventional cash flows; NPV is generally more informative.
- Miller–Orr requires **daily cash-flow variance** and a **daily interest rate**, not annual figures.
- Results are rounded for display only; calculations use full floating-point precision.
- This educational application is not a full financial reporting, accounting ledger or tax compliance system.

## Developer

No build step. Vanilla HTML, CSS and JavaScript. Extend the `calculators` array in `app.js` to add more tools.
