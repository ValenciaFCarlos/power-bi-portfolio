# Global Electronics · Sales Performance

[Español](README.md) · English

**Sales performance of an electronics retailer, 2016-2021: a Power BI remix with 9 pages, a navigation cover page and synthetic data**

![Report cover page](screenshots/00_cover.png)

> Independent project with synthetic data (Maven Analytics). It does not describe any real company.

## Overview

**How is the business doing, what drives it, and where is the risk?**

The report reviews how much a fictional electronics retailer sells and earns, which products, customers, stores and channels carry the revenue, which customers stopped buying, and how long online orders take to arrive. It ends with four verified findings and their limits. It is descriptive analysis on practice data; it is not a recommendation or a forecast.

## Scope

The analysis covers sales from January 2016 to 20 February 2021 (2021 is partial). It answers questions about sales, profit, products, customers, stores and delivery. It does not assess operating costs, inventory or profitability by store beyond revenue per square meter, because the dataset does not include them. Amounts use catalog list prices and unit costs, with no discounts or currency conversion.

## At a glance

- Power BI report with one navigation cover page, seven analysis pages and a notes and findings page (9 pages).
- Synthetic data: Maven Analytics practice dataset (Public Domain).
- Amounts in USD millions (USD M), with the unit in the title or label of every visual.
- Report text in English; documentation in Spanish and English.

| Item | Detail |
|---|---|
| Report pages | 9 (Cover, Overview, Products, Customers, Stores and Online Delivery, Inactive Customers, Product Catalog, Matrix Table, Notes and Findings) |
| Source | Maven Analytics, Global Electronics Retailer (Public Domain) |
| Fact table | 1 (`Sales`, 62,884 order lines) |
| DAX measures | 44 |
| Period | January 2016 to 20 February 2021 (2021 partial) |

### Key numbers

| Figure | Value |
|---|---|
| Total revenue | USD 55.76M |
| Profit margin | 58.58% |
| Orders | 26,326 |
| Revenue 2020 vs 2019 | −49.1% (USD 18.26M to USD 9.29M) |
| Class A products (up to 80% of cumulative revenue) | 708 of 2,492 |
| In-store / online revenue | USD 44.35M / USD 11.40M |

## Download

- **PBIP** (project with the model in TMDL and the report in PBIR): folder [`pbip/`](pbip/). Open it with [`pbip/Global_Electronics.pbip`](pbip/Global_Electronics.pbip) in Power BI Desktop (with the PBIP project preview enabled).
- No `.pbix` file is included: the only `.pbix` that exists belongs to the original project and is not redistributed here.

### How to point the PBIP to your data

The Power Query queries read the CSV files in [`datos/`](datos/) through the **`RutaDatos`** parameter. Its default value is a placeholder (`C:\REPLACE_WITH_YOUR_PATH\datos\`); you must change it:

1. Open `pbip/Global_Electronics.pbip` in Power BI Desktop.
2. **Home → Transform data → Manage parameters**.
3. In `RutaDatos` enter the full path of the `datos` folder of your copy, **with a trailing backslash** (for example `D:\projects\global-electronics\datos\`).
4. Click **OK** and then **Refresh**.

The PBIP does not include `cache.abf`, so the first time the model opens empty until it is refreshed. No credentials are stored.

## Preview

Click an image to see it full size. Some screenshots show a dot as thousands separator (for example 26.326 = 26,326): see *Assumptions and limitations*.

| | | |
|---|---|---|
| [![Cover](screenshots/00_cover.png)](screenshots/00_cover.png) | [![Overview](screenshots/01_overview.png)](screenshots/01_overview.png) | [![Products](screenshots/02_products.png)](screenshots/02_products.png) |
| Cover | Overview | Products |
| [![Customers](screenshots/03_customers.png)](screenshots/03_customers.png) | [![Stores and Online Delivery](screenshots/04_stores_online_delivery.png)](screenshots/04_stores_online_delivery.png) | [![Inactive Customers](screenshots/05_inactive_customers.png)](screenshots/05_inactive_customers.png) |
| Customers | Stores and Online Delivery | Inactive Customers |
| [![Product Catalog](screenshots/06_product_catalog.png)](screenshots/06_product_catalog.png) | [![Matrix Table](screenshots/07_matrix_table.png)](screenshots/07_matrix_table.png) | [![Notes and Findings](screenshots/08_notes_and_findings.png)](screenshots/08_notes_and_findings.png) |
| Product Catalog | Matrix Table | Notes and Findings |

| Page | Question it answers |
|---|---|
| Cover | Where do I start? Eight cards (one per page) and the key finding |
| Overview | How are we doing? Revenue, profit and orders, year-over-year growth, revenue by category and channel |
| Products | What drives profit? Products, brands and categories by profit and margin |
| Customers | Who comes back? Customers by number of orders, revenue by age and gender, loyalty by country, map |
| Stores and Online Delivery | Where, and how fast? Revenue per square meter, online share, delivery days |
| Inactive Customers | Who are we losing? Customers with no purchase in 365 days, revenue at risk, year-over-year retention |
| Product Catalog | What needs review? Top 10 by revenue, products by category, catalog and high-volume / low-margin products |
| Matrix Table | Revenue and margin by country, category, year and channel, with totals |
| Notes and Findings | What does the data say? Four findings with a supporting chart and their limits |

## Data challenges and analytical decisions

- **Revenue at list price.** `Total Revenue` is quantity × the list unit price of each order line; cost uses the unit cost. There are no discounts or currency conversion, so the margin is a catalog margin.
- **2021 is partial.** It only covers 1 January to 20 February. Year-over-year measures use the last full year when no year is selected, and the notes warn about it.
- **Delivery exists only for online orders.** 13,165 online lines carry a delivery date; the 49,719 in-store lines do not. Delivery days describe the online channel only.
- **ABC class.** A: up to 80% of cumulative revenue; B: up to 95%; C: the rest. With that cut-off (cumulative ≤ 80%) class A has 708 products; including the product that crosses 80% would make it 709.
- **Inactive customers.** A customer is inactive if their last purchase is more than 365 days before 20 February 2021 (a fixed reference date in the model).
- **Country.** On the customer and matrix pages it is the customer's country; on the stores page it is the store's country.
- **Scales and units.** Amounts are shown in USD M (or thousands) with the unit in the title or label; cards and tables follow the same convention.
- **Source combination (`fastCombine`).** The model has it enabled, as in the base project, so the Power Query load keeps working; it is safe here because every source is a local CSV in the same folder.
- **No cache.** If row counts do not change after a refresh, close Desktop, delete `cache.abf` (the model's `.pbi` folder) and reopen and refresh. This repository does not include that file.

## Findings

**What does the data say?** With synthetic practice data, these are the findings of the *Notes and Findings* page (computed on the full dataset, from 2016 to February 2021; filters do not change them):

1. **Revenue nearly halved in 2020.** It fell from USD 18.26M in 2019 to USD 9.29M in 2020 (−49.1%), after growing 42.8% in 2019 over 2018. *Caution:* 2021 holds USD 1.04M but only covers 1 January to 20 February, so it is not comparable with full years.
2. **Margin stayed flat while revenue moved.** The overall margin is 58.58% and the annual margin stayed between 58.4% and 59.1% in every year from 2016 to February 2021. *Caution:* margin = profit ÷ revenue using list prices and unit costs; the data is synthetic.
3. **A minority of products carries the revenue.** 708 of 2,492 products (class A) hold USD 44.59M of the USD 55.76M total, about 80%. *Caution:* classes are computed on the full catalog; separately, 988 products combine above-median volume with a margin below the overall margin (see *Product Catalog*).
4. **Delivery data covers online orders only.** 13,165 online lines have a delivery date and the 49,719 in-store lines do not. *Caution:* in-store delivery times cannot be measured from this data.

Channel context: in-store sales total USD 44.35M and online USD 11.40M (rounded figures; together USD 55.76M).

**Conclusion:** in this synthetic dataset the business is very profitable in margin terms (around 58%) but very sensitive to volume: 2020 revenue was half of 2019 with no movement in margin, and a few products concentrate most of the revenue. These are descriptive readings of practice data, not conclusions about any company.

## Assumptions and limitations

- The data is synthetic; no figure describes a real company.
- Revenue and cost use list prices and unit costs; there are no discounts, taxes or currency conversion.
- 2021 is partial (up to 20 February 2021).
- Delivery times exist only for online orders.
- Number separators follow the viewer's regional settings; some screenshots show a dot as thousands separator (e.g. 26.326 = 26,326).
- The reference date and the inactivity threshold (365 days) are fixed in the model.
- The model, the Power Query load and the base measures come from the original project (see *Credits and transparency*).

## Data model

The screenshot shows the model in Power BI Desktop: one fact table (`Sales`), four dimensions and an exchange-rate table. `Sales` relates to the calendar by order date (active relationship) and by delivery date (inactive relationship, used by the `Orders Delivered` measure). `Exchange_Rates` has no relationships.

![Data model](screenshots/modelo_datos.png)

| Table | Type | Content | Source (file in `datos\`) |
|---|---|---|---|
| `Sales` | Fact | Order lines with order and delivery dates, customer, store, product, quantity and currency | `Sales.csv` |
| `Customers` | Dimension | Synthetic customers: gender, location and birth date | `Customers.csv` |
| `Products` | Dimension | Products: brand, category, unit cost and price in USD | `Products.csv` |
| `Stores` | Dimension | Stores: country, state, square meters and opening date | `Stores.csv` |
| `Date` | Dimension | Calculated calendar | Calculated |
| `Exchange_Rates` | Support | Daily exchange rates (not related to `Sales`) | `Exchange_Rates.csv` |
| `_Measures_` | Measures | 44 DAX measures (base and the `Remix` folder) | — |

## Documentation and sources

- [`docs/diccionario_kpis.md`](docs/diccionario_kpis.md): definition and formula of every measure (in Spanish).
- [`docs/guia_usuario.md`](docs/guia_usuario.md): how to move around the report and use the filters (in Spanish).
- [`datos/PROCEDENCIA.md`](datos/PROCEDENCIA.md): source, license and row counts of the CSV files (in Spanish).

| Source | What it provides | License / use |
|---|---|---|
| Maven Analytics, Maven Data Playground, "Global Electronics Retailer" (https://mavenanalytics.io/data-playground) | All the CSV files in `datos/` | Public Domain; synthetic data |
| Base project: [Zhakingg/global-electronics-powerbi](https://github.com/Zhakingg/global-electronics-powerbi) | Data model, Power Query steps and base measures of the remix | No license declared (see residual risk) |

## Credits and transparency

- **Data.** Maven Analytics, "Global Electronics Retailer" practice dataset (Public Domain). It is synthetic data.
- **Remix base.** This report starts from the project [Zhakingg/global-electronics-powerbi](https://github.com/Zhakingg/global-electronics-powerbi). The data model (tables, relationships, calculated columns), the Power Query steps that load and clean the CSV files, and the base measures were created by that author.
- **Residual risk, declared.** The base repository has no license. This remix keeps its model, Power Query code and base measures; if the original author asks for it to be removed, it will be taken down. The base project's screenshots, Excel profile, PDF, design backgrounds and theme, `.pbix` and history are not included here. New work: the report pages, the cover, the navigation, the theme, the conditional formatting, the notes and the measures in the `Remix` folder.
- **AI-generated images.** The cover background and the logos were generated with AI tools (OpenAI and Gemini). They are decorative and contain no data; the report text is native Power BI text.
- **Tools.** Power BI Desktop (PBIP, TMDL and PBIR formats), Power Query and DAX; AI assistants as support for design, documentation and review.

## About the author

**Valencia F. Carlos** · BI DevOps

- GitHub: https://github.com/ValenciaFCarlos
- LinkedIn: https://www.linkedin.com/in/valencia-f-carlos-77a1b213b/

*Independent project with synthetic data. It does not describe any real company.*
