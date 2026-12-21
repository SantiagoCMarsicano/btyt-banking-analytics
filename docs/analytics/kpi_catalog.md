# BTYT Part I — KPI catalog

**Scope:** fictional bank, synthetic data, January 2021–December 2026. Updated 21 December 2026. This register follows the seven Power BI pages and the published portfolio. All figures below are for BTYT's simulation.

[Report pages](../../powerbi/BTYT_Banking_Analytics.Report/definition/pages/) · [DAX measures](../../powerbi/BTYT_Banking_Analytics.SemanticModel/definition/tables/_Measures.tmdl) · [SQL views](../../scripts/sql/views/) · [Portfolio](https://santiagocmarsicano.github.io/btyt/) · [Previous 52-item register](https://github.com/SantiagoCMarsicano/btyt-banking-analytics/blob/e0c5dfb2c2fb87acd3d933481109a6c39b39bbe7/docs/analytics/kpi_catalog.md)

## How to read the numbers

- **Time:** a flow adds over the selected months. A stock uses the indicated snapshot or monthly mean. A rate uses its stated numerator and denominator under the same filters unless specified. DAX iteration skips blank values. Do not silently fill missing months with zeros.
- **Money:** bank and branch performance arrive in UYU equivalents. Divide each month's amount by that year's UYU per USD before aggregating. For native-currency loans and transactions, keep USD and convert UYU once. Never convert a USD view twice. M means millions. Round only for display.
- **Annual assumptions:** 2021 43.6 · 2022 41.2 · 2023 38.8 · 2024 40.3 · 2025 42.0 · 2026 43.5. See [DimDate](../../powerbi/BTYT_Banking_Analytics.SemanticModel/definition/tables/DimDate.tmdl) and [SQL FX rates](../../scripts/sql/views/08_usd_reporting_views.sql).
- **Ratios:** percentages are fractions displayed × 100. A change in percentage points (pp) is 100 × (current fraction − prior fraction). DAX `DIVIDE` returns blank for zero or blank denominators unless an alternate value is specified. Flag negative bases when interpreting growth or efficiency.
- **Evidence:** measure names below refer to model properties. Some visual query aliases still carry older names. Titles, color rules, selectors and chart geometry do not count as additional business KPIs.

## 1. Executive summary — Resumen ejecutivo

Source: [analytics.bank_performance_monthly](../../scripts/sql/views/01_bank_performance_monthly.sql), one row per bank month, plus annual market weights from section 7. The executive cards use the year of the last visible bank month and the preceding calendar year. Monthly charts keep their date context.

| Indicator | Power BI measure | Calculation and unit |
|---|---|---|
| Revenue | `Total Revenue` | Sum of total_revenue, equal to net interest income plus fee income, USD. |
| Net interest income and fees | `Net Interest Income`, `Fee Income` | Interest earned less interest expense, and fee income, respectively. Sum each in USD. |
| Operating expenses | `Total Operating Cost` | Sum of total_operating_cost, USD. Excludes credit losses and tax. |
| Credit losses | `Credit Loss` | Sum of credit_loss, USD. This is an expense amount, not a delinquency rate. |
| Income tax | `Income Tax Expense` | Sum of income_tax_expense, USD. See the reproduction notes below. |
| Net income | `Net Income` | Sum of net_income, USD. Reconcile to revenue − operating expenses − credit losses − income tax, allowing for source rounding. |
| Operating efficiency | `Cost-to-Income` | Operating expenses / revenue. Lower means less operating expense per unit of positive revenue. |
| Net margin | `Net Margin` | Net income / revenue. Both ratios use period totals, not the average of monthly ratios. |
| Annual changes | `Exec Revenue YoY %`, `Exec Net Income YoY %`, `Exec Credit Loss YoY %` | (Current − prior) / prior, via the temporal calculation group. Income growth uses the signed prior value. |
| Changes in ratios | `Exec Cost-to-Income Change (pp)`, `Exec Net Margin Change (pp)`, `Exec Market Share Change (pp)` | Current annual rate less prior annual rate, in pp. |
| Earnings bridge | `Bridge Value` | Express current USD flows at prior-year FX by multiplying by FX(current) / FX(prior). Take differences against prior USD flows, reversing expense signs. FX impact = current reported net income − current net income at prior FX. |
| Monthly loss alert | `Credit Loss Anomaly Flag` | One month in scope, 12 prior observations, positive baseline and current loss above twice the prior 12-month median, in source UYU. The last-month zero warning is a separate data check. |

**2026 check:** revenue USD 554.8M, net income USD 116.3M, credit losses USD 53.1M. The loss contribution to the bridge was −USD 33.7M at 2025 FX. A zero final-month expense in this simulation alone cannot establish a recovery.

## 2. Profitability and costs — Rentabilidad y costos

Source: [analytics.branch_performance_monthly](../../scripts/sql/views/03_branch_performance_monthly.sql), one row per branch and month. Pages 2 and 3 respect the selected year, branch size and region. Page 1 uses bank-level data.

| Power BI measure | Definition |
|---|---|
| `Branch Total Revenue`, `Branch Net Income` | Sum branch revenue and after-tax net income separately over selected branch-months, USD. |
| `Branch Personnel Cost`, `Branch Fixed Cost`, `Branch Variable Cost`, `Branch Operational Cost` | Sum each component in USD. The last measure is only the operational_cost component. |
| `Branch Total Operating Cost` | Sum total_operating_cost, USD. Reconcile with the four components above. |
| `Branch Cost-to-Income`, `Branch Net Margin` | Total operating cost / total revenue and net income / total revenue for the selected branches. Never average branch percentages. |

**Full-period check:** USD 2,884.2M revenue, USD 1,864.4M operating costs and USD 658.7M net income. Net margin peaked at 26.66% in 2024, then fell to 26.02% in 2025 and 20.95% in 2026.

## 3. Branch network — Sucursales

Same branch-month source as page 2. Aggregate the selected period **before** classifying each branch.

| Indicator | Definition |
|---|---|
| Branch comparison | Rank by `Branch Net Income` in USD. The scatter pairs it with `Branch Total Revenue` for the same branch and period. |
| Profitable and loss-making branches | `Profitable Branches` counts distinct branch IDs with positive net income. `Loss-Making Branches` counts those below zero. |
| Profitable share | `Profitable Branch Rate` = profitable / (profitable + loss-making). Zero-result and blank branches are excluded. `Profitable Branch Rate Label` formats the result as a whole percentage. |

**Full-period check:** 30 profitable and 7 loss-making branches, 30 / 37 = 81.08%, displayed as 81%. A period loss alone does not establish the savings from closing a branch.

## 4. Customers and accounts — Clientes y Cuentas

Sources: [analytics.customer_account_summary](../../scripts/sql/views/04_customer_account_summary.sql), one row per customer, and [Customer Monthly](../../powerbi/BTYT_Banking_Analytics.SemanticModel/definition/tables/Customer%20Monthly.tmdl), one row per customer-month from analytics.customer_monthly. Residence refers to the customer, unlike the map's branch location.

| Power BI measure | Definition and unit |
|---|---|
| `Average Monthly Active Customers` | Monthly distinct customers with active_accounts > 0, then average the monthly counts. Different from registered customers and December branch counts. |
| `Closed Customers` | Distinct customer IDs whose closing_year equals the maximum visible year. A count of exits, not a churn rate. |
| `Active Accounts` | Mean of monthly sums of active_accounts, in accounts. |
| `Period Deposits`, `Period Loan Balance` | Mean of monthly totals of average_deposits_uyu and outstanding_balance_uyu, respectively, converted to USD in each month. Neither is a cumulative flow. |
| `Customer Ranking Value` | Top customers by selected measure: `Transaction Volume` (sum of converted flows), `Outstanding Debt` or `Customer Deposits` (mean monthly balances), all USD. |
| `Relationship Customers` | Count customers present in the last visible month by relationship score over the observation window. See scoring below. |
| `Portfolio Total` | Deposits, debt, active accounts and active loans use mean monthly totals. Transaction count and USD transaction volume add over the period. |
| `Portfolio Average per Customer`, `Portfolio Median per Customer`, `Portfolio Std Dev per Customer` | Compute each customer's mean observed stock or cumulative flow first. Across visible IDs, take the mean, median or population standard deviation in the same unit. |
| `Portfolio Coefficient of Variation` | Population standard deviation / customer mean, dimensionless. A small mean can make the ratio unstable. |

**Relationship score:** one point each for at least two active accounts on average, an active card in the customer summary, active loans in at least half of observed months, and transaction activity in at least half of observed months. Básica = 0–1, Vinculada = 2, Profunda = 3, Integral = 4. The card flag is a master-data snapshot.

## 5. Credit risk — Riesgo de Crédito

Source: [analytics.credit_risk_monthly](../../scripts/sql/views/02_credit_risk_monthly.sql), loan-month. DPD means days past due. Retain segment, currency, origination cohort and loan filters when comparing exposures.

| Power BI measure | Definition |
|---|---|
| `Total Credit Exposure` | Outstanding principal in USD at the latest visible loan month. The month lookup clears delinquency-status filters. |
| `30+ DPD Exposure`, `90+ DPD Exposure` | Mean monthly sum of outstanding balances in USD with days_past_due ≥ 30 or ≥ 90, respectively. |
| `30+ DPD Exposure Rate`, `90+ DPD Exposure Rate` | Corresponding mean monthly overdue exposure / mean monthly total exposure. The denominator is **not** the latest-month exposure card. |
| `Selected DPD Rate` | Cohort selector switches between the two rates, default 90+. The segment selector switches exposure amounts separately. |
| `Payment Shortfall Rate` | Sum of max(scheduled payment − actual payment, 0) / sum of scheduled payments, after FX conversion. Measures unpaid amounts, not the fraction of borrowers missing a payment. |

**2025 → 2026:** 30+ rose from 9.11% to 10.43%, 90+ from 1.70% to 3.71%. Subtracting the displayed nested rates gives approximately 7.41% → 6.72% for 30–89 days. Use aligned month coverage for this calculation. These are exposure shares, not transitions between states. Compare cohorts at equal ages before drawing conclusions about underwriting.

## 6. Transactions and channels — Transacciones y Canales

Source: [analytics.transaction_channel_monthly_bi](../../scripts/sql/views/05_transaction_channel_monthly_materialized.sql), based on monthly counts and volumes by channel, transaction type, currency and customer dimensions. Refresh its materialized source after loading data.

| Power BI measure | Definition |
|---|---|
| `Completed Transactions` | Sum of completed_transaction_count. Only COMPLETED events. |
| `Completed Transaction Volume` | Sum of completed_transaction_volume converted to USD once. |
| `Channel Share` | Completed count for a channel / completed count with channel and channel-label filters removed. Other filters remain. |
| `Digital Channel Share` | Completed MOBILE and WEB count / completed count in the current context. A count share, not a share of money transferred. Compare channels with the channel slicer cleared. |
| `Failed Transaction Rate` | FAILED count / all attempted transactions. A rejection need not indicate a technical outage. |

**Full-period check:** 72.75M completions, 53.8% digital share and 2.71% overall failure rate. Mobile and web failure rates were 3.34% and 3.37%.

## 7. Market and campaigns — Mercado y Campañas

Sources: [analytics.market_performance_yearly](../../scripts/sql/views/07_market_performance_yearly.sql), bank-year, and [analytics.campaign_performance](../../scripts/sql/views/06_campaign_performance.sql), one row per campaign.

| Power BI measure | Definition |
|---|---|
| `BTYT Market Share by Year` | Sum of market_weight for BTYT in each year, ignoring bank-type filters. Synthetic competitive weight, not an observed share of deposits, lending or real Uruguayan banking activity. |
| `BTYT Market Share`, `Market Share Latest Year` | BTYT weight in the latest visible year, or sum of weights by displayed bank/group for the latest comparison year. Do not add weights across years. |
| `BTYT Market Rank` | Descending dense rank across bank names in the latest comparison year, removing bank-type filters. Ties share a rank. |
| `Exposed Customers` | Sum of distinct customers with confirmed exposure within each campaign. The same person can count in multiple campaigns. |
| `Campaign Coverage Rate` | Sum of exposed customers / sum of selected customers across campaigns. |
| `Positive Response Rate` | Sum of confirmed exposed customers with POSITIVE response / sum of exposed customers. A response is neither a verified product opening nor an incremental effect. |

**Trend check:** BTYT's simulated weight moved from 4.85% in 2023 to 3.85% in 2024 and 3.12% in 2026. The decline began before the 2026 increase in delinquency. This timing does not establish causation.

## 8. Portfolio and interactive map

[Annual report](https://santiagocmarsicano.github.io/btyt/) · [Currency and dashboard logic](https://github.com/SantiagoCMarsicano/SantiagoCMarsicano.github.io/blob/cbb14e10af900919b6ebe20977462e160a19ced1/src/scripts/btyt.js) · [Map data](https://github.com/SantiagoCMarsicano/SantiagoCMarsicano.github.io/blob/cbb14e10af900919b6ebe20977462e160a19ced1/src/components/departments.json) · [Map calculations](https://github.com/SantiagoCMarsicano/SantiagoCMarsicano.github.io/blob/cbb14e10af900919b6ebe20977462e160a19ced1/src/components/BranchMap.astro)

The web page is a fixed reporting snapshot. The header shows registered customers (about 107,000), 37 branches, completed transactions and loans analyzed. Registered customers are customer master records, not active customers. **[Loans analyzed](https://github.com/SantiagoCMarsicano/SantiagoCMarsicano.github.io/blob/2229fa38c6e8f0712e95643631957c1f0c5e2406/src/components/Bank.astro):** count distinct loan_id in Credit Risk across January 2021–December 2026. The 4,109,490 loan-month observations represent 157,385 distinct loans (157k displayed), including loans originated before 2021. This is neither new originations nor a closing balance.

The annual currency switch changes revenue, net income and their growth rates. The historical series uses nominal UYU. In 2026 revenue rose 1.4% in UYU but fell 2.1% in USD. Rates and pp changes are independent of that display switch.

The map uses the **Branch Performance** table from the [published Power BI file](../../powerbi/BTYT_Banking_Analytics.pbix). Group by branch department, not customer residence. Keep the branch ID until after sign classification. Use all 72 months for financial totals, and just December 2026 for customers.

| Map layer | Department value | Color rule |
|---|---|---|
| Net income | Sum 2021–2026 net_income after monthly FX conversion. | All branches profitable, mixed signs, or all loss-making. The color describes branch signs, not the department total. |
| Active customers | Sum active_customers for December 2026 by relationship branch. The monthly assignment uses the branch carrying the customer's largest average deposits. | Below 1,500, 1,500–4,999, or at least 5,000. |
| Operating costs | Sum 2021–2026 total_operating_cost after monthly FX conversion. | Below USD 50M, USD 50M to below 150M, or at least USD 150M. |

Color bands are display choices, not performance targets. Sum before rounding. **Controls:** 19 departments, 37 branches, 2,664 unique branch-months, 71,293 December customers, USD 658.68M net income and USD 1,864.42M operating costs. Durazno has 1,241 customers. Maldonado department earned USD 26.5M despite a loss of USD 37.2M at the namesake branch.

## Reproduction notes

Checked against BTYT revision `e0c5dfb` and portfolio revision `cbb14e1`. The report and packaged model have seven pages and 97 visual definitions. The model has 107 DAX measures. The visuals directly reference 80 distinct measure properties, including formatting and narrative helpers. Neither count represents the number of business KPIs. Use each visual's measure property rather than its query alias to locate the DAX.

Two dependencies need attention before rebuilding from a blank database:

1. The model imports `analytics.customer_monthly`. Its definition is absent from the versioned SQL views. The segment-level view does not preserve customer IDs at the required grain.
2. The base performance views in scripts 01 and 03 omit pre-tax income and income tax expense. The model contains these fields. Script 08 reads the underlying performance tables for its USD views. Check the live base views against the imported model before refreshing. Pointing existing conversion measures at already converted amounts would double-convert them.

The results above describe the saved report. No live PostgreSQL refresh is claimed. To update, compare the report bindings with the measures, check the schema and FX calendar, then reconcile bank totals to branch totals under identical filters. Investigate missing months, blank denominators and branch results equal to zero before publishing new ratios or map colors.

## Legacy ID crosswalk

The October priority tiers described proposals. The following groups preserve all 52 IDs without treating a suggested indicator as a published measure. “Outside report” means no dedicated current KPI was identified on these pages. Related source fields or exploratory SQL may still exist.

**Executive and profitability**

- 04 · Total Revenue
- 05 · Cost-to-Income
- 08 · Net Income
- 09 · Net Margin
- 10 · YoY Revenue Growth
- 11 · YoY Net Income Change

**Branch network**

- 37 · Branch Net Income
- 38 · Branch Cost-to-Income
- 41 · Profitable Branch Share

**Customer metrics with current time definitions**

- 01 · Active Customers
- 02 · Average Deposits
- 03 · Average Loan Balance
- 21 · Active Accounts

**Credit risk**

- 07 · 30+ DPD Exposure Rate
- 29 · 90+ DPD Exposure Rate
- 30 · Payment Shortfall Rate

**Transactions**

- 13 · Digital Transaction Share - Count
- 14 · Transaction Failure Rate
- 33 · Completed Transaction Count
- 34 · Completed Transaction Volume

**Campaigns and market**

- 43 · Campaign Exposure Rate
- 44 · Positive Response Rate
- 45 · BTYT Market Weight
- 46 · Market Weight Change YoY

**Related metrics only**

- 06 · Credit Loss Ratio
- 18 · Active Accounts per Customer
- 50 · Deposits per Active Customer
- 51 · Loan Balance per Active Customer

**Outside report**

- 12 · Loan-to-Deposit Operating Ratio
- 15 · Fee Income Share
- 16 · New Customers
- 17 · Net Customer Growth
- 19 · Active Card Penetration
- 20 · Average Customer Tenure
- 22 · Net Account Growth
- 23 · Net Account Flow
- 24 · Average Balance per Account
- 25 · Deposit Growth YoY
- 26 · Product Target Alignment Rate
- 27 · Opening Channel Share
- 28 · Loan Origination Amount
- 31 · Cure Rate
- 32 · Roll-to-30+ Rate
- 35 · Digital Transaction Share - Value
- 36 · External Transfer Share
- 39 · Revenue per Active Customer
- 40 · Net Income per Active Customer
- 42 · Branch Revenue Growth YoY
- 47 · Net Interest Income Share
- 48 · Pre-Provision Margin
- 49 · Credit Loss Absorption
- 52 · Operating Leverage

ID 46 is reported as a change in percentage points. ID 06 was a loss ratio, whereas the report shows a loss amount and its growth. IDs 18, 50 and 51 proposed active-customer denominators. The current distribution statistics use visible customer IDs instead.
