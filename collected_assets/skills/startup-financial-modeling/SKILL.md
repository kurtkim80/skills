---
name: startup-financial-modeling
description: Build 3-5 year startup and mobile app financial models with cohort-based revenue projections, cost structures (COGS, S&M, R&D, G&A), cash flow analysis, burn rate, runway, unit economics (CAC, LTV, payback), pricing tiers, subscription audits, and fundraising scenarios. Use when forecasting revenue, modeling cash flow, evaluating subscription economics, or preparing investor financial plans.
---

# Startup & Mobile App Financial Modeling

Build grounded 3–5 year financial models connecting operational drivers (acquisition, retention, pricing, headcount) to cash flow, runway, and investor milestones.

## 1. Core Modeling Workflow

1. **Define the Business Model:** Clarify whether revenue comes from SaaS subscriptions, mobile app subscriptions/IAP (including store commissions), marketplace take rates, transactional volume, or services.
2. **Project Revenue by Cohort:** Model monthly acquisitions, retention curves, expansion/contraction, and ARPU rather than flat top-down growth percentages:
   ```text
   MRR = Σ (Cohort Size × Retention Rate × ARPU)
   ARR = MRR × 12
   ```
3. **Structure Costs Cleanly:** Group operating expenses into **COGS** (hosting, payment/app-store fees, variable support), **S&M** (acquisition spend, marketing/sales team), **R&D** (engineering, product, design), and **G&A** (executive, finance, legal, HR).
4. **Plan Headcount with Ramp & Burden:** Use fully-loaded compensation (typically `1.3–1.4x` base salary), realistic hiring lead times (3–6 months), and productivity ramp (3–6 months).
5. **Model Cash Separately from Recognized Revenue:** Apply billing/collection timing (upfront annual plans, net-30 invoices, app store payout cycles) to compute real monthly cash and runway:
   ```text
   Ending Cash = Beginning Cash + Cash Collected - OpEx Paid - CapEx
   Monthly Burn = Total Monthly Expenses - Monthly Revenue
   Runway (months) = Ending Cash / Average Monthly Burn
   ```
6. **Compute Unit Economics & Efficiency:** Track CAC, LTV (`ARPU × Gross Margin % / Monthly Churn`), CAC payback (<12–18 months), LTV:CAC (`> 3:1`), Burn Multiple (`Net Burn / Net New ARR`), Magic Number, and Rule of 40.
7. **Build Three Scenarios:** Produce **Conservative (P10)**, **Base (P50)**, and **Optimistic (P90)** cases by varying acquisition rate, churn, ACV/ARPU, and CAC. Ensure the Conservative case remains survivable.
8. **Integrate Fundraising & Operational Audits:** Size rounds to reach the next value-inflection milestone plus a 6-month buffer; model pre/post-money dilution (`Investment / Post-Money`). For operating teams, run quarterly recurring-cost/subscription audits before raising spend.

## 2. Time Horizon Standard

- **Years 1–2:** Monthly granularity across revenue, cohorts, headcount, and cash flow.
- **Year 3:** Quarterly granularity (or monthly if raising/scaling rapidly).
- **Years 4–5:** Annual summary metrics for long-term planning.

## 3. Detailed Templates & Mobile App Specifics

For business-model benchmarks (SaaS, Mobile App Subscriptions & App Store/Play Store commissions, Marketplace, E-Commerce, Services), typical retention curves, headcount ratios, fundraising use-of-funds templates, and quarterly subscription audit steps, see [references/models-and-mobile.md](references/models-and-mobile.md).

## 4. Common Pitfalls & Validation Checklist

- **Never confuse revenue with cash:** Upfront annual plans hide structural burn; app store payout delays defer cash inflows.
- **Add expense buffers:** First-time models underestimate tooling, benefits, legal, and hiring delays — add ~20% contingency to early expense estimates.
- **Never present assumptions as verified market facts:** Label benchmarks explicitly as planning baselines and adjust to the company's actual cohort data.

### Sanity Checks

- [ ] Revenue projections are cohort-driven, not arbitrary top-down percentages
- [ ] Unit economics hold (`LTV:CAC > 3:1`, payback `< 18 months`, gross margin matches model)
- [ ] Cash flow accounts for payment terms / store commissions (verify current Apple/Google rates)
- [ ] Conservative (P10), Base (P50), and Optimistic (P90) scenarios are modeled
- [ ] Headcount includes fully-loaded costs, hiring lag, and ramp time
- [ ] Shared exports contain no internal secrets, API keys, or sensitive employee PII
