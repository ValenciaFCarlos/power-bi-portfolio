# India's Verkstore Executive Board

> **SAMPLE DATA, not the real results of any company.** 2026 is derived from 2025 (a reordered copy of Jan–Aug 2025), so year-over-year (YoY) comparisons are not interpretable as business change. The FX rate is fixed and comes from a third-party page (not verified). The terms of use of the data source have not been verified. The cover image is AI-generated.

## What it is

A ten-page Power BI report for sales managers of a fictional Indian retailer ("India's Verkstore"). It tracks revenue and profit against target for a monthly review, filtered by year, month and region. The data model is a star schema built in Power BI Desktop (PBIP/TMDL), with all amounts converted from INR to USD at a fixed rate.

Data covers 2025-01-01 to 2026-08-31 (8,356 order rows). Sep–Dec 2026 appears only as a forecast or plan, never as actual sales.

![India's Verkstore Executive Board cover page](screenshots/00_cover.jpg)


## Business questions it answers

1. How much have we sold in the selected year and month, and how are we doing against target?
2. How much profit do we make, and at what margin?
3. Which regions, states, categories, products and customers are above or below target?
4. How do revenue and profit evolve month by month?
5. How many orders and customers are behind those sales, and what is the status of the orders?
6. Which products and customers drive revenue?

## Pages

| # | Page | Content |
|---|---|---|
| 1 | Cover | Title and navigation buttons |
| 2 | Overview | KPI cards, sales vs target gauge, revenue vs target with forecast, map and region table, revenue by category, orders by status, key insights |
| 3 | Sales Analysis | Revenue vs last year by month, units vs price effect, cancellations, sales people vs target, change by category, insights panel |
| 4 | Product Analysis | Pareto of products, categories table, biggest movers, cancellation rate by category, insights panel |
| 5 | Profit Analysis | Profit per order and per unit, profit and margin by month, revenue vs margin effect, margin by category, top 10 products by margin, flagged-profit KPI |
| 6 | Customer Analysis | Top customer, customer ranking, cancellation and margin by customer, insights panel |
| 7 | Region Analysis | Map, region > state matrix, change vs last year by region, margin by region |
| 8 | Target Performance | Achievement gauge, achievement by month, region and customer, plan to reach the annual target, target insights |
| 9 | Order Data | Order-level detail table with filters |
| 10 | Data Notes | FX rate, calculation rules, flagged rows, data limitations |

## Calculation rules (summary)

- **Currency:** all amounts are shown in USD at a fixed rate of 95.3825 INR per 1 USD. The reference date is 2026-08-28 and the source is Bank of England via Pound Sterling Live, a third-party page that has not been verified.
- **Cancelled orders:** excluded from revenue, profit, target, orders, units and customers. The Order Data detail table shows all statuses.
- **Profit:** the file's own Profit column. 3,228 rows (all statuses, whole file) have Profit ≠ Revenue − Cost. They are kept and flagged, not removed.
  - For Jan–Aug 2026 (1,207 active flagged orders), the file shows $34.9K of profit, while Revenue − Cost for the same orders is $161.7K. The data does not show which is correct.
- **Other flagged rows:** 8 rows with margin > 100% and 97 rows with cost > revenue are also kept and flagged.
- **Target:** only revenue has a target. It uses the same orders and filters as revenue.
- **Sep–Dec 2026 targets:** there is no real business target for these months. The annual plan on Target Performance uses the real Jan–Aug targets plus an estimated assumption for Sep–Dec that is still pending approval.
- **"Others":** this region/state group appears in tables but is left off the maps. The "Others" customer group is excluded from the customer count.
- **Comparisons with last year:** they compare the same dates one year earlier. Because 2026 is derived from 2025, they are not interpretable.
- **Color legend:** Overview and Region use a traffic light for target (green ≥ 100%, amber 90% to < 100%, red < 90%). Target Performance uses dark blue for 100% or more and light blue below 100%. Its gauge uses five bands: red < 50%, orange 50–70%, amber 70–90%, light green 90–100%, green ≥ 100%.

## Main KPIs

| KPI | Definition |
|---|---|
| Revenue (USD) | Revenue of non-cancelled orders, converted at the fixed rate |
| Profit (USD) | File Profit of non-cancelled orders |
| Margin % | Profit / Revenue |
| Orders | Distinct non-cancelled Order IDs |
| Units Sold | Quantity of non-cancelled orders |
| Customers | Distinct named customers (excludes "Others") |
| Target Achievement % | Revenue / Revenue Target |
| Revenue Gap (USD) | Revenue − Revenue Target |
| Cancellation Rate % | Cancelled orders / all orders |

Reference figures, validated by an independent QA (file recomputed in Python vs live DAX, 0 difference):

| Period | Revenue (USD) | Target (USD) | Achievement |
|---|---|---|---|
| Jan–Aug 2026 | 477,972 | 461,969 | 103.5% |
| 2025 | 787,128 | 734,020 | 107.2% |

The exact DAX of the main measures, copied from the model, is in [docs/measures.md](docs/measures.md).

## Contents of this folder

- `README.md`: this file.
- `docs/measures.md`: definitions of the main measures (name, rule, DAX), copied verbatim from the model.
- `screenshots/`: existing screen captures of the report pages, taken in Power BI Desktop, plus `caso1_india_sales_dashboard.pdf`, a 10-page export of the report made on 2026-11-11.

Not included on purpose: the raw data file, the full PBIP project, and the build tooling.

## Known issues

- **Data Notes:** the figures (FX note, calculation rules, flagged rows, sample notice, legend) are fixed text copied from the model's measures. They must be updated by hand if the data changes.
- **Unused measure in error:** `Annual Target Basis Label` has a syntax error. No visual or other measure uses it (QA 2026-11-11).
- **Fixed on 2026-11-12.** The included PDF was exported on 2026-11-11, before this fix, so it still shows these layout issues. The screenshots show the fixed version.
  - Sales: the legend of "Revenue cancelled vs same month last year" was truncated.
  - Product: the "Cumulative share" axis title and two labels of "Cancellation rate by category" were cut.
  - Overview: the "Revenue by Category" table scrolled and hid 2 rows.
  - Target Performance: the "Target Insights" header went past the panel border.
