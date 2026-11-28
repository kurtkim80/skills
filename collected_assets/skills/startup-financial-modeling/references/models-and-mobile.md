# Financial Model Templates, Benchmarks & Mobile Specifics

> **Note:** Benchmarks below are planning baselines, not guarantees. Replace with historical cohort data whenever available and verify current App Store / Google Play commission tiers before finalizing mobile models.

## 1. Business Model Benchmarks & Templates

### SaaS & Subscription

- **Drivers:** New MRR + Expansion MRR − Contraction MRR − Churned MRR.
- **Typical retention baseline:** Month 1: 100%, Month 3: 90%, Month 6: 85%, Month 12: 75%, Month 24: 70%.
- **Target ratios:** Gross margin 75–85%, CAC payback < 12 months (< 18 acceptable), Net Dollar Retention 100–120%.

### Mobile App Subscriptions & Pricing

- **Freemium:** Core features free; premium via subscription or IAP. Typical free-to-paid conversion: 2–5% (requires strong top-of-funnel volume).
- **Subscription (Monthly vs. Annual):** Annual plans increase LTV and cash flow; typically priced at a 30–50% discount vs. annualized monthly billing.
- **Store Commissions:** Model platform fees explicitly in COGS (historically 30% year one / 15% year two+, or reduced small-business tiers — verify current Apple/Google program rules).
- **One-Time Purchase:** Viable for simple utilities, but lacks recurring revenue for sustained development.

### Marketplace

- **Drivers:** `Net Revenue = GMV × Take Rate` (typically 10–30%). Model buyer and seller CAC separately if acquisition motions differ. Contribution margin target: 60–70%.

### E-Commerce

- **Drivers:** Traffic × Conversion Rate × AOV × Purchase Frequency. Gross margin 40–60%; contribution margin 20–35%; CAC payback 3–6 months.

### Services / Agency

- **Drivers:** Billable hours/projects × Rate × Utilization (70–85%). Gross margin 50–70%; track revenue per employee.

## 2. Early-Stage Headcount & Expense Ratios

- **Headcount mix (early-stage software/mobile):** Engineering 40–50% (often largest at early mobile stage), S&M 25–35%, G&A 10–15%, Customer Success 5–10%.
- **Fully-loaded multiplier:** 1.30–1.40× base salary (benefits, payroll taxes, equipment).
- **Ramp time:** ~3 months for individual contributors, ~6 months for managers.
- **Tooling spend guardrails:** Dev tools < 8% of R&D payroll; marketing tools < 5% of S&M spend; infra < 10% of COGS.

## 3. Three-Scenario Assumptions Guide

| Lever                | Conservative (P10)    | Base (P50)          | Optimistic (P90)         |
| -------------------- | --------------------- | ------------------- | ------------------------ |
| Customer Acquisition | −30% vs. base         | Current trajectory  | +30% vs. base            |
| Monthly Churn        | +20% vs. base         | Realistic cohort    | −20% vs. base            |
| CAC                  | +25% vs. base         | Channel baseline    | −25% vs. base            |
| Purpose              | Cash floor & survival | Board & budget plan | Upside & hiring triggers |

Keep pricing structure and core roles consistent across scenarios; flex hiring timing rather than deleting essential capabilities.

## 4. Fundraising & Dilution Template

```text
Post-Money Valuation = Pre-Money Valuation + Investment Amount
Investor Dilution %  = Investment Amount / Post-Money Valuation
```

Size the raise to reach the next milestone (e.g., product launch, $1M ARR, CAC breakeven, Series A metrics) plus a **6-month cash buffer**.

```text
Use of Funds Allocation:
- Product Development: [X]% — Engineering headcount & infrastructure
- Sales & Marketing:   [X]% — UA / sales capacity
- G&A & Operations:    [X]% — Finance, legal, compliance
- Working Capital:     [X]% — Contingency buffer
```

## 5. Quarterly Operational Subscription Audit

For live businesses before cutting headcount or raising capital:

1. Export the last 3 months of recurring card/bank charges.
2. Categorize every line item: **actively used**, **occasionally used**, **unused**, or **unknown**.
3. Cancel unused/unknown items immediately; downgrade or consolidate occasionally used tools onto annual plans.
