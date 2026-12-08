# Supply Chain Performance & Operational Risk Analysis

🇬🇧 English · 🇲🇽 [Leer en español](README.es.md)

**End-to-end Power BI analysis of sales, inventory, suppliers, warehouses and logistics risk**

> Portfolio project built on a public synthetic dataset. Based on the original dashboard by Y0USSEF-HAZEM, extended by Valencia F. Carlos.

## Project Overview
The report follows a supply chain from the paid order to the risk event. It answers four questions: where revenue and margin come from, which stock positions need attention, how reliable deliveries really are, and which suppliers and warehouses concentrate the losses. The data covers orders from July 2024 to July 2026 and risk events logged during 2025.

The source files contain fields that contradict each other: line totals that do not add up, a delivery flag that misses most late shipments, and a stock status that understates overstock. Instead of trusting those fields, the model rebuilds each figure from its components. Every rule is documented in the report's Notes & Findings page.

This version extends the original four-page dashboard with three new pages: Supplier Profitability, Warehouse Performance, and Notes & Findings.

## At a Glance
- **Risk concentration:** Critical and High severity events are **25%** of the 5,000 risk events but **82%** of the $1.9M estimated loss.
- **Discount margin squeeze:** the High and Top discount tiers bring **45%** of net sales but only **26%** of gross profit.
- **Hidden late deliveries:** with a strict "any day late" rule, **37%** of eligible shipments arrive late; the source "Delayed" flag shows only **7%**.
- **Overstock:** **52.1%** of the 25,000 stock positions hold more than 150% of their reorder need; the source status flags only 16.8%.

| Project Scope | Details |
|---|---|
| Report pages | 7 (Home, Revenue & Customer Behavior, Inventory & Suppliers, Logistics & Risk, Supplier Profitability, Warehouse Performance, Notes & Findings) |
| Data source | End-to-End Supply Chain dataset by shivangirathore28 (Kaggle, Apache 2.0) |
| Data model | 5 fact tables and 11 dimension tables, 20 single-direction relationships |
| Data scale | 15,000 orders, 44,965 order lines, 25,000 inventory positions, 15,000 shipments, 5,000 risk events, 5,000 products, 50 suppliers, 25 warehouse cities |
| Measures | 48 DAX measures in display folders by page |
| Currency | USD, converted from INR at a fixed rate of 88.2 |

## Dashboard Preview

### 1. Home
Landing page. Each card opens one analysis page, and the bottom banner opens Notes & Findings.

![Home](screenshots/01_home.png)

### 2. Revenue & Customer Behavior
Net sales ($18.8M), gross profit ($2.4M), repeat rate and order value, with the monthly trend, the customer segment mix and the margin at each discount tier.

![Revenue & Customer Behavior](screenshots/02_revenue_customer.png)

### 3. Inventory & Suppliers
Stock positions by status, the 1,557 SKUs with replenishment risk, stockout loss, and supplier rating against lead time.

![Inventory & Suppliers](screenshots/03_inventory_suppliers.png)

### 4. Logistics & Risk
Risk events and estimated loss by severity, category and shipping partner, and the strict on-time rate (63%) next to the one-day-tolerance rate (93%).

![Logistics & Risk](screenshots/04_logistics_risk.png)

### 5. Supplier Profitability *(new)*
Which suppliers pay off once risk losses are counted: net margin against risk loss as a share of sales, a scorecard, and the suppliers and risk types behind the losses.

![Supplier Profitability](screenshots/05_supplier_profitability.png)

### 6. Warehouse Performance *(new)*
Replenishment risk against overstock risk by warehouse, a heat map by warehouse and category, and the Top 10 warehouses by replenishment risk and by stockout loss.

![Warehouse Performance](screenshots/06_warehouse_performance.png)

### 7. Notes & Findings *(new)*
Five key findings computed live from the model, the data quality checks with their status, the data model diagram, limitations and credits.

![Notes & Findings](screenshots/07_notes_findings.png)

## Data Challenges & Analytical Decisions
The original author identified these issues first. They were re-verified here against the CSV files and the model before being reused.

### 1. Line totals in the source do not match their own components
**Problem:** all 44,965 order lines (100%) differ from quantity × price − discount + tax by more than ±0.01 INR, the precision of the data. The source `line_total` adds up to $8.82M, while the rebuilt figure is $24.61M. (With a looser ±1 INR tolerance, 44,959 lines still differ.)

**Decision:** recalculate every line in Power Query and use the net line value (without tax) for sales.

**Impact:** paid net sales are $18.8M and gross profit is $2.4M (13.0% margin). Figures based on the source field would understate revenue by roughly two thirds.

### 2. The "Delayed" status misses most late shipments
**Problem:** only 600 shipments are marked "Delayed", yet many more arrive after their expected date.

**Decision:** a shipment counts as on time only if it arrives on or before the expected date. Returned shipments are excluded. A one-day-tolerance rate is shown next to it for reference.

**Impact:** 37% of eligible shipments are late (strict on-time rate 62.7%), against 7% when using the source flag.

### 3. The source overstock status understates excess stock
**Problem:** the source status marks 16.8% of stock positions as "Overstock", with no stated rule.

**Decision:** a position is overstocked when its available stock exceeds 150% of its reorder level plus its reorder quantity.

**Impact:** 52.1% of positions are overstocked. The 150% threshold is a modelling choice, so the report marks it as "Review" for confirmation with the business.

### 4. Money columns are in Indian rupees
**Problem:** prices, costs, taxes and losses come in INR.

**Decision:** convert every money column to USD in Power Query at a fixed 88.2 INR per USD.

**Impact:** all figures in the report are in USD and comparable.

### 5. Stock value is not comparable with sales
**Problem:** stock valued at cost ($2.19B) is out of proportion to annual cost of sales, so inventory turnover comes out near 0.0075x.

**Decision:** turnover and coverage days are left out of the report. Inventory value is used only to rank categories.

**Impact:** the report shows no metrics that look precise but mean nothing.

## Insights & Recommended Actions
The findings describe what the data shows. Because the dataset is synthetic, the actions are examples of how a team would act on similar figures.

### 1. Supplier losses are concentrated in a few names *(new)*
- Supplier risk losses total **$1.9M**, **10.2%** of net sales; net margin across the 50 suppliers is **13.0%**.
- Some suppliers lose almost as much to risk events as they sell:

| Supplier | Net Sales | Risk Loss | Risk Loss % of Sales |
|---|---:|---:|---:|
| Toshiba | $7.5K | $5.9K | **78.6%** |
| Sharp | $41.2K | $28.3K | **68.7%** |
| Reliance Retail | $325.8K | $140.9K | **43.3%** |
| Godrej & Boyce | $2.42M | $201.7K | 8.3% |

**Action:** review contracts and quality terms for suppliers whose risk loss is above 40% of their sales. Godrej & Boyce has the largest absolute loss, but it is small relative to what it sells.

### 2. Stockout losses spread across many warehouses *(new)*
- Stockout events cost **$117.9K**. The top 5 of 25 warehouse cities account for **38%** of that amount; Chandigarh ($10.4K), Indore ($10.3K) and Coimbatore ($9.0K) lead.
- Coimbatore appears on both lists: it is third in stockout loss and third in replenishment risk (8.4%). Patna (9.5%) and Bhopal (9.0%) have the highest replenishment risk.
- Overall, 1,797 positions are Low or Out of Stock, a replenishment risk of 7.2%, while 52% of positions are overstocked.

**Action:** start with Coimbatore, where low stock already turns into losses, and reallocate excess stock from overstocked positions before placing new orders.

### 3. A quarter of risk events drives most of the loss
- Critical and High severity events (25% of cases) carry 82% of the estimated loss.

**Action:** prioritize response capacity by severity, not by number of cases.

### 4. Deep discounts sell volume but not profit
- The High and Top discount tiers bring 45% of net sales and only 26% of gross profit.

**Action:** test smaller discounts on those tiers and measure the effect on volume before changing the policy.

### Questions to explore further
- Do supplier risk losses repeat every month, or do a few large events explain them?
- Does moving overstock between warehouses lower stockout losses?

## Data Model & Technical Highlights

### Data Model
A galaxy schema: five fact tables share conformed product, warehouse and date dimensions. Low-cardinality order and shipment attributes are grouped into junk dimensions.

| Fact Table | Grain |
|---|---|
| `fact_orders` | One row per customer order |
| `fact_order_items` | One row per order line |
| `fact_inventory` | One row per product and warehouse stock position |
| `fact_shipment` | One row per shipment |
| `fact_risk_events` | One row per risk event |

**Dimensions (11):** `dim_customers`, `dim_products`, `dim_suppliers`, `dim_warehouses`, `dim_date`, `dim_orders_junk`, `dim_ship_junk`, `dim_shipment_tracking`, `dim_risk_classify`, `dim_risk_detail`, `dim_risk_resolution`.

```mermaid
erDiagram
    dim_date ||--o{ fact_orders : order_date
    dim_date ||--o{ fact_shipment : shipped_date
    dim_date ||--o{ fact_risk_events : event_date
    dim_customers ||--o{ fact_orders : customer_id
    dim_orders_junk ||--o{ fact_orders : orders_junk_id
    fact_orders ||--o{ fact_order_items : order_id
    dim_products ||--o{ fact_order_items : product_id
    dim_products ||--o{ fact_inventory : product_id
    dim_products ||--o{ fact_risk_events : product_id
    dim_suppliers ||--o{ dim_products : supplier_id
    dim_warehouses ||--o{ fact_inventory : warehouse_id
    dim_warehouses ||--o{ fact_shipment : warehouse_id
    dim_warehouses ||--o{ fact_risk_events : warehouse_id
    dim_shipment_tracking ||--o{ fact_shipment : ship_track_id
    dim_ship_junk ||--o{ fact_shipment : ship_junk_id
    dim_risk_classify ||--o{ fact_risk_events : risk_classify_id
    dim_risk_detail ||--o{ fact_risk_events : risk_detail_id
    dim_risk_resolution ||--o{ fact_risk_events : risk_resulotion_id
    dim_shipment_tracking ||--o{ fact_risk_events : ship_track_id
    dim_ship_junk ||--o{ fact_risk_events : ship_junk_id
```

### Key Technical Highlights
- **Power Query:** one `RutaDatos` parameter points every query to the dataset folder, so the model refreshes on another machine by changing a single value. Line totals are rebuilt and currencies converted before load.
- **Measures:** 48 DAX measures grouped by page. The Notes & Findings figures are measures too, so they update with the data instead of being typed into the report.
- **Supplier and warehouse pages:** risk losses reach suppliers through the product they relate to, and stockout loss is calculated per warehouse from risk events of type "Stockout".
- **Navigation:** a sidebar on every analysis page with one icon per page and an active-page marker in that page's accent color. All icons and the Home background are original work.
- **Validation:** the headline figures ($18.8M sales, 1,557 SKUs at replenishment risk, $1.9M estimated loss, 62.7% strict on-time) were checked with DAX after every refresh. The data quality figures were recalculated from the CSV files.

<details>
<summary>Scope and interpretation notes</summary>

- The dataset is synthetic: the figures illustrate the method, not a real company.
- July 2024 and July 2026 are partial months.
- Shipments are not related to orders in the model, so the two do not filter each other.
- The 150% overstock threshold is a modelling rule pending business confirmation.
</details>

## How to Open the Report
1. Clone the repository and open `pbip/Supply_Chain_Performance_and_Operational_Risk_Analysis.pbip` in Power BI Desktop.
2. The `RutaDatos` parameter points to `C:\power-bi-portfolio\02_supply_chain_operational_risk\datos\`. If you cloned the repository somewhere else, go to **Transform data → Edit parameters** and set `RutaDatos` to the full path of this project's `datos\` folder, ending with `\`.
3. Select **Refresh**. The headline figures should read $18.8M net sales, 1,557 SKUs at replenishment risk, $1.9M estimated loss and 62.7% strict on-time.

A ready-to-open `.pbix` is attached to the `supply-chain-v1.0` release.

## Documentation & Data Source
- **Dataset:** [End-to-End Supply Chain dataset](https://www.kaggle.com/datasets/shivangirathore28/end-to-end-supply-chain-dataset) by shivangirathore28 on Kaggle, released under the Apache 2.0 license.
- **Original dashboard:** based on the original dashboard by Y0USSEF-HAZEM, extended by Valencia F. Carlos. The three new pages, the supplier and warehouse analysis, and the re-verification of the data decisions are part of this extension.
- **Report:** Power BI project (PBIP) in [`pbip/`](pbip/); the Notes & Findings page documents every data rule.
- **Measures:** all DAX measures with their format in [`docs/measures.md`](docs/measures.md).
- **Data:** the 11 source CSV files with their license in [`datos/`](datos/).

## About the Author
**Carlos Valencia** · Valencia F. Carlos DevOps BI

- LinkedIn: [valencia-f-carlos](https://www.linkedin.com/in/valencia-f-carlos-77a1b213b/)
- GitHub: [ValenciaFCarlos](https://github.com/ValenciaFCarlos)
