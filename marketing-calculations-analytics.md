---
name: marketing-calculations-analytics
description: Perform accurate digital marketing calculations, unit economics modeling, paid media KPI audits, funnel forecasting, break-even analysis, and budget allocation math with clear interpretations and optimization playbooks. Use when the user asks to calculate ROAS, CAC, LTV, CPA, CPM, CTR, CVR, MER, break-even metrics, ad budgets, email/social engagement rates, A/B test lift, or marketing ROI.
---

# Marketing Calculations and Analytics

Deliver exact, transparent digital marketing calculations paired with benchmark interpretation, sensitivity modeling, and concrete optimization levers.

## When to Use

- Auditing paid media performance (Meta, Google, TikTok, YouTube, LinkedIn)
- Forecasting campaign budgets, required traffic, and expected revenue before launch
- Calculating unit economics (CAC, LTV, LTV:CAC, payback period, contribution margin)
- Determining break-even ROAS, break-even CPA, and maximum allowable bid
- Measuring funnel conversion drop-offs and sizing the revenue impact of CRO improvements
- Evaluating email marketing, organic SEO, influencer, and social media engagement performance
- Checking A/B test conversion lift and pacing monthly/quarterly marketing spend

## Phase 1: Input Validation and Setup

Before computing, inspect all provided numbers to prevent garbage-in, garbage-out errors:

1. **Verify Units and Currency**: Confirm currency, time window (daily, monthly, quarterly, annual), and whether revenue is Gross Revenue, Net Revenue (after refunds/discounts), or Gross Profit.
2. **Clarify Attribution Scope**: Note whether spend includes media spend only or fully loaded costs (agency fees, creative production, software, salaries). State this explicitly.
3. **Flag Missing Inputs**: If a required input is missing (e.g., gross margin % when calculating break-even ROAS), ask for it or run a 3-scenario sensitivity range (e.g., 40%, 60%, 75% margin) so the user still gets an immediately usable answer.
4. **Show Your Work**: Always display the exact formula, substituted numbers, and final rounded result so the user can audit or copy the math into a spreadsheet.

## Phase 2: Master Formula Reference

### 1. Paid Media and Acquisition Metrics

- **CPM (Cost per 1,000 Impressions)**: `(Ad Spend / Impressions) * 1000`
- **CPC (Cost per Click)**: `Ad Spend / Link Clicks`
- **CTR (Click-Through Rate %)**: `(Link Clicks / Impressions) * 100`
- **CVR (Conversion Rate %)**: `(Conversions / Landing Page Visits or Clicks) * 100`
- **CPA / CPL (Cost per Acquisition / Lead)**: `Ad Spend / Conversions (or Leads)`
- **ROAS (Return on Ad Spend)**: `Attributed Ad Revenue / Ad Spend` (express as `X.XXx` or `%`)
- **POAS (Profit on Ad Spend)**: `Gross Profit from Ads / Ad Spend`
- **MER (Marketing Efficiency Ratio / Blended ROAS)**: `Total Business Revenue / Total Marketing Spend`
- **Frequency**: `Impressions / Reach`
- **Thumbstop / Hook Rate (Video %)**: `(3-Second Video Plays / Impressions) * 100`
- **Hold Rate (Video %)**: `(15-Second Plays or ThruPlays / 3-Second Video Plays) * 100`

### 2. Break-Even and Profitability Guardrails

- **Gross Margin (%)**: `((Revenue - COGS - Variable Fulfillment/Payment Fees) / Revenue) * 100`
- **Contribution Margin per Order**: `AOV * Gross Margin %`
- **Break-Even ROAS**: `1 / Gross Margin (as decimal)`
  - Example: At 50% gross margin, Break-Even ROAS = `1 / 0.50 = 2.00x`.
- **Break-Even CPA (Max Allowable CPA)**: `AOV * Gross Margin (as decimal)` (for first-order profitability)
- **Net Campaign Profit**: `(Attributed Revenue * Gross Margin %) - Ad Spend - Creative/Agency Costs`
- **Marketing ROI (%)**: `((Net Profit from Marketing - Total Marketing Cost) / Total Marketing Cost) * 100`

### 3. Customer Unit Economics and Retention

- **AOV (Average Order Value)**: `Total Revenue / Number of Orders`
- **CAC (Customer Acquisition Cost)**: `Total Sales and Marketing Spend / New Customers Acquired`
- **Simple LTV (Revenue-based)**: `AOV * Purchase Frequency per Year * Average Customer Lifespan (Years)`
- **Margin-Adjusted LTV (Preferred)**: `Simple LTV * Gross Margin %`
- **Subscription LTV**: `(ARPU * Gross Margin %) / Monthly Churn Rate`
- **LTV:CAC Ratio**: `Margin-Adjusted LTV / CAC` (healthy target is typically `>= 3:1`)
- **CAC Payback Period (Months)**: `CAC / (Monthly Revenue per Customer * Gross Margin %)`
- **Customer Churn Rate (%)**: `(Customers Lost in Period / Customers at Start of Period) * 100`
- **Retention Rate (%)**: `((Customers at End - New Customers Acquired) / Customers at Start) * 100`
- **Repeat Purchase Rate (%)**: `(Customers with 2+ Orders / Total Customers) * 100`

### 4. Funnel Forecasting and Reverse-Engineering

To reverse-engineer required ad budget from a revenue target:

1. **Required Orders**: `Target Revenue / AOV`
2. **Required Website Visits**: `Required Orders / Expected CVR`
3. **Required Impressions**: `Required Visits / Expected CTR`
4. **Estimated Ad Spend**: `Required Visits * Expected CPC` (or `(Required Impressions / 1000) * Expected CPM`)
5. **Cross-Check Implied ROAS**: `Target Revenue / Estimated Ad Spend` (verify it exceeds Break-Even ROAS)

### 5. Social Media, Email, and Content Metrics

- **Engagement Rate by Reach (ERR %)**: `(Total Engagements / Reach) * 100` (most accurate for algorithm comparison)
- **Engagement Rate by Followers (ERF %)**: `(Total Engagements / Followers) * 100`
- **Save Rate (%)**: `(Saves / Reach) * 100`
- **Share Rate (%)**: `(Shares / Reach) * 100`
- **Email Delivery Rate (%)**: `(Emails Delivered / Emails Sent) * 100`
- **Email Open Rate (%)**: `(Unique Opens / Emails Delivered) * 100` (note Apple MPP inflation)
- **Email Click-to-Open Rate (CTOR %)**: `(Unique Clicks / Unique Opens) * 100`
- **Influencer Effective CPM (eCPM)**: `(Influencer Fee / Total Video or Post Views) * 1000`
- **Influencer Effective CPA**: `Influencer Fee / Tracked Conversions (Code or UTM)`

### 6. Experimentation and Pacing Math

- **Relative Lift (%)**: `((Variant Rate - Control Rate) / Control Rate) * 100`
- **Absolute Lift (percentage points)**: `Variant Rate - Control Rate`
- **Budget Pacing (%)**: `(Spend to Date / Total Period Budget) / (Days Elapsed / Total Days in Period) * 100`
  - `100%` = on pace; `>105%` = overspending; `<95%` = underspending.

## Phase 3: Diagnostic Interpretation Playbook

Never stop at raw numbers. Diagnose what the numbers mean using funnel-level causality:

- **High CPM + Low CTR**: Creative fatigue, weak hook, or overly narrow audience targeting.
- **Strong CTR + High CPC or Low Landing Page View Rate**: Slow page load speed, click-to-load drop-off, or accidental clicks on low-intent placements.
- **Strong CTR + Low CVR**: Message mismatch between ad and landing page, weak offer, friction at checkout, high shipping costs, or missing trust signals.
- **Strong CVR + Low ROAS**: AOV is too low relative to CPC/CPA; focus on bundles, upsells, free-shipping thresholds, or higher-margin hero SKUs.
- **High Platform ROAS + Low MER**: Platform is over-attributing warm/branded traffic or retargeting existing buyers instead of driving incremental new customers.

## Phase 4: Output Format and Scenario Modeling

Present results in this structured format:

1. **Executive Summary Table**: Metric | Formula | Result | Benchmark / Status (Healthy / Watch / Critical).
2. **Step-by-Step Calculations**: Clean math showing substituted values.
3. **Sensitivity / What-If Scenarios** (for forecasts and budgets): Show Conservative (-20%), Base Case, and Optimistic (+20%) outcomes.
4. **Top 3 Optimization Levers**: Concrete actions tied directly to the weakest metric in the chain, estimating the revenue or CPA impact of improving it.

## Gotchas

- **Confusing Revenue ROAS with Profit**: A 3.0x ROAS loses money if gross margin is 30% (break-even is 3.33x). Always check margin before calling a campaign profitable.
- **Confusing Relative vs. Absolute Lift**: Moving CVR from 2.0% to 2.5% is a `+0.5 percentage point` absolute lift and a `+25%` relative lift. Always label both clearly.
- **Using Blended ROAS and Platform ROAS interchangeably**: Platform-reported ROAS double-counts across channels; always ground total business health in MER and new-customer CAC.
- **Ignoring sample size in A/B tests**: Warn the user if conversion volume is too small (e.g., under 100 conversions per variant) to draw statistically reliable conclusions.
- **Using Link Clicks vs. All Clicks**: On Meta/TikTok, always use Outbound Link Clicks (not "Clicks All," which includes likes, comments, and profile taps) when calculating landing page CPC and CTR.
