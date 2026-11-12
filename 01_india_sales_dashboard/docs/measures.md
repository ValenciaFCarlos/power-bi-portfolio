# Measure definitions

Copied verbatim from the semantic model (`fact_pedidos` table, TMDL). The *Rule* line is the measure's own description in the model. Not rewritten.

## Base and currency

### FX Rate INR per USD

**Rule:** Fixed exchange rate used for all USD amounts: INR per 1 USD from table parametros (95.3825, reference date 2026-08-28; rule E, decision P5). Not affected by filters. Unit: INR per USD.

**Format:** `0.0000`

```dax
CALCULATE ( MAX ( parametros[Valor_Numerico] ), parametros[Parametro] = "Tipo_Cambio_INR_por_USD" )
```

### Revenue INR

**Rule:** Revenue in Indian rupees (base, hidden): sum of Revenue_INR. Excludes Cancelled orders (rule B). Responds to all slicers and filters. Unit: INR.

**Format:** `#,0.00`

```dax
CALCULATE ( SUM ( fact_pedidos[Revenue_INR] ), KEEPFILTERS ( fact_pedidos[Order_Status] <> "Cancelled" ) )
```

### Profit INR

**Rule:** Profit in Indian rupees (base, hidden): sum of the file's Profit_INR column (rule A; 3228 rows where Profit is not Revenue - Cost are kept and flagged). Excludes Cancelled orders (rule B). Responds to all filters. Unit: INR.

**Format:** `#,0.00`

```dax
CALCULATE ( SUM ( fact_pedidos[Profit_INR] ), KEEPFILTERS ( fact_pedidos[Order_Status] <> "Cancelled" ) )
```

### Revenue Target INR

**Rule:** Revenue target in rupees (base, hidden): sum of Target_Revenue_INR over the same orders and filters as revenue (rule C). Excludes Cancelled orders. Only revenue has a target. Unit: INR.

**Format:** `#,0.00`

```dax
CALCULATE ( SUM ( fact_pedidos[Target_Revenue_INR] ), KEEPFILTERS ( fact_pedidos[Order_Status] <> "Cancelled" ) )
```

### Revenue USD

**Rule:** Revenue in US dollars: Revenue INR / fixed FX rate. Excludes Cancelled orders (rule B). Responds to all slicers and filters. Unit: USD. KPI 1.

**Format:** `\$#,0`

```dax
DIVIDE ( [Revenue INR], [FX Rate INR per USD] )
```

### Profit USD

**Rule:** Profit in US dollars: Profit INR (file's Profit column, rule A) / fixed FX rate. Excludes Cancelled orders. Responds to all filters. Unit: USD. KPI 2. No profit target exists.

**Format:** `\$#,0`

```dax
DIVIDE ( [Profit INR], [FX Rate INR per USD] )
```

### Revenue Target USD

**Rule:** Revenue target in US dollars: Revenue Target INR / fixed FX rate; same orders and filters as revenue (rule C). Excludes Cancelled orders. Unit: USD. KPI 6.

**Format:** `\$#,0`

```dax
DIVIDE ( [Revenue Target INR], [FX Rate INR per USD] )
```

## Core KPIs

### Margin %

**Rule:** Profit / revenue (both in INR, so independent of the FX rate). Excludes Cancelled orders. Responds to all filters. Unit: percent. KPI 3.

**Format:** `0.0%`

```dax
DIVIDE ( [Profit INR], [Revenue INR] )
```

### Orders

**Rule:** Active orders: distinct Order_ID excluding Cancelled (rule B). Responds to all filters. Unit: count. KPI 4.

**Format:** `#,0`

```dax
CALCULATE ( DISTINCTCOUNT ( fact_pedidos[Order_ID] ), KEEPFILTERS ( fact_pedidos[Order_Status] <> "Cancelled" ) )
```

### Units Sold

**Rule:** Units sold: sum of Qty excluding Cancelled orders (same rule as Revenue USD and Orders). Responds to all filters. Unit: units.

**Format:** `#,0`

```dax
CALCULATE ( SUM ( fact_pedidos[Qty] ), KEEPFILTERS ( fact_pedidos[Order_Status] <> "Cancelled" ) )
```

### Avg Unit Price USD

**Rule:** Average selling price per unit: Revenue USD / Units Sold (both exclude Cancelled). Mixes price and product mix. Blank without units. Unit: USD per unit.

**Format:** `\$#,0.00`

```dax
DIVIDE ( [Revenue USD], [Units Sold] )
```

### Customers

**Rule:** Distinct Customer_ID with at least one non-Cancelled order, excluding the 'Others' customer group (rule D). Not additive across months. Unit: count. KPI 5.

**Format:** `#,0`

```dax
CALCULATE ( DISTINCTCOUNT ( fact_pedidos[Customer_ID] ), KEEPFILTERS ( fact_pedidos[Order_Status] <> "Cancelled" ), KEEPFILTERS ( dim_cliente[Es_Others] = 0 ) )
```

### Cancellation Rate %

**Rule:** Cancelled orders / all orders (Orders Cancelled / Orders All Statuses, distinct Order_ID). Unit: percent.

**Format:** `0.0%`

```dax
DIVIDE ( [Orders Cancelled], [Orders All Statuses] )
```

## Target

### Target Achievement %

**Rule:** Revenue / revenue target over the same orders and filters (rule C). 100% = target met. Excludes Cancelled orders. Unit: percent. KPI 7. Traffic light: Green >= 100%, Amber 90% to < 100%, Red < 90% (decision P15).

**Format:** `0.0%`

```dax
DIVIDE ( [Revenue INR], [Revenue Target INR] )
```

### Revenue Gap USD

**Rule:** Revenue minus revenue target in US dollars. Negative = below target. Excludes Cancelled orders. Unit: USD.

**Format:** `\$#,0`

```dax
DIVIDE ( [Revenue Gap INR], [FX Rate INR per USD] )
```

### Achievement Status

**Rule:** Traffic light text for Target Achievement %: Green >= 100%, Amber 90% to < 100%, Red < 90% (decision P15). Blank when there is no target.

```dax
VAR a = [Target Achievement %] RETURN IF ( ISBLANK ( a ), BLANK (), IF ( a >= 1, "Green", IF ( a >= 0.9, "Amber", "Red" ) ) )
```

### Revenue Target USD Annual incl. Estimated (Chart Year)

**Rule:** Annual target of the effective year for the monthly chart, always the 12 months regardless of the month on the axis: real Revenue Target USD of the year (rule C, Cancelled excluded) + EstimatedTarget of that year (2026: real Jan-Aug 461,968.62 + estimated Sep-Dec 235,797.12 = 697,765.74; 2025: real 734,019.59). BLANK with any dimensional filter (company level only). Unit: USD.

**Format:** `\$#,0`

```dax
VAR y = [Chart Year (Selected or Latest)]
VAR dimFilter = ISFILTERED ( fact_pedidos ) || ISFILTERED ( dim_geografia ) || ISFILTERED ( dim_producto ) || ISFILTERED ( dim_cliente )
VAR realT = CALCULATE ( [Revenue Target USD], REMOVEFILTERS ( Dim_Calendar ), Dim_Calendar[Year] = y )
VAR estT = CALCULATE ( SUM ( EstimatedTarget[Target_USD] ), EstimatedTarget[Year] = y )
RETURN IF ( NOT dimFilter && NOT ISBLANK ( y ), realT + estT )
```

### Annual Target Achievement %

**Rule:** Annual Target Achievement = Revenue USD Cumulative (Selected) (revenue of the effective year from January to the month on the axis) / Revenue Target USD Annual incl. Estimated (Chart Year) (12-month annual target). Rises month by month and can exceed 100%. BLANK in months without revenue and with dimensional filters. Shown without decimals because the 2026 denominator includes estimated months. Not the KPI Target Achievement % (which compares revenue with the target of the same orders). Unit: percent.

**Format:** `0%`

```dax
VAR c = [Revenue USD Cumulative (Selected)]
VAR t = [Revenue Target USD Annual incl. Estimated (Chart Year)]
RETURN IF ( NOT ISBLANK ( c ) && NOT ISBLANK ( t ), DIVIDE ( c, t ) )
```

### Plan Annual Target Remaining USD

**Rule:** Revenue still needed to reach 100% of the annual target of the chart year: Revenue Target USD Annual incl. Estimated (Chart Year) minus Revenue USD of the whole year (all months with data). Negative = annual target exceeded. Blank with a region, customer or product filter (the estimated target has no split). Unit: USD.

**Format:** `\$#,0`

```dax
VAR y = [Chart Year (Selected or Latest)]
VAR annual = [Revenue Target USD Annual incl. Estimated (Chart Year)]
VAR sold = CALCULATE ( [Revenue USD], REMOVEFILTERS ( Dim_Calendar ), Dim_Calendar[Year] = y )
RETURN IF ( NOT ISBLANK ( annual ), annual - sold )
```

### Plan Remaining Months

**Rule:** Months of the chart year after the last month with revenue (Last Actual Month (Chart Year)); does not use today's date.

**Format:** `0`

```dax
VAR lastM = [Last Actual Month (Chart Year)]
RETURN IF ( NOT ISBLANK ( lastM ), 12 - lastM )
```

### Plan Needed per Month USD

**Rule:** Even monthly pace to reach 100% of the annual target: MAX ( 0, Plan Annual Target Remaining USD ) / Plan Remaining Months. Unit: USD.

**Format:** `\$#,0`

```dax
VAR r = [Plan Annual Target Remaining USD]
VAR n = [Plan Remaining Months]
RETURN IF ( n > 0 && NOT ISBLANK ( r ), MAX ( 0, r ) / n )
```

## Prior-year comparison

### Revenue Growth YoY %

**Rule:** Revenue Growth YoY = Revenue USD CY Comparable / Revenue USD LY Comparable - 1. Independent reference metric (tooltip of Business Growth); not the Business Growth Index. Unit: percent.

**Format:** `+0.0%;-0.0%;0.0%`

```dax
VAR c = [Revenue USD CY Comparable]
VAR l = [Revenue USD LY Comparable]
RETURN IF ( l > 0 && NOT ISBLANK ( c ), c / l - 1 )
```

### Margin vs LY pp

**Rule:** Margin CY Comparable % - Margin LY Comparable %, a difference in percentage points (0.01 = 1 pp), not a growth rate. Blank when either side is blank (no comparable prior-year data). Without filters: 18.27% - 19.09% = -0.82 pp (CSV check). Unit: percentage points.

**Format:** `+0.00%;-0.00%;0.00%`

```dax
VAR c = [Margin CY Comparable %]
VAR l = [Margin LY Comparable %]
RETURN IF ( NOT ISBLANK ( c ) && NOT ISBLANK ( l ), c - l )
```

## Data quality

### Orders Profit Inconsistent All

**Rule:** Rows with Profit not equal to Revenue - Cost over the WHOLE file and all statuses, ignoring every filter (Data Notes). Expected 3228. Unit: count.

**Format:** `#,0`

```dax
CALCULATE ( COUNTROWS ( fact_pedidos ), REMOVEFILTERS ( fact_pedidos ), fact_pedidos[Flag_Profit_Inconsistente] = 1 )
```

### Orders Profit Flagged

**Rule:** Active orders (Cancelled excluded) flagged Flag_Profit_Inconsistente = 1: the file's Profit differs from Revenue - Cost. Profit keeps the file's value (rule A). Unit: count.

**Format:** `#,0`

```dax
CALCULATE ( [Orders], KEEPFILTERS ( fact_pedidos[Flag_Profit_Inconsistente] = 1 ) )
```

### Profit Recalculated USD

**Rule:** Alternative profit for comparison only: (Revenue INR - Cost INR) / FX Rate INR per USD, Cancelled excluded. Differs from Profit USD (rule A, the file's Profit column, which remains the official profit) on orders flagged Flag_Profit_Inconsistente = 1. Unit: USD.

**Format:** `\$#,0`

```dax
VAR r = [Revenue INR]
VAR c = CALCULATE ( SUM ( fact_pedidos[Cost_INR] ), KEEPFILTERS ( fact_pedidos[Order_Status] <> "Cancelled" ) )
RETURN IF ( NOT ISBLANK ( r ), DIVIDE ( r - c, [FX Rate INR per USD] ) )
```

### Profit Recalculated Flagged USD

**Rule:** Revenue - Cost (Profit Recalculated USD) of the active orders flagged Profit <> Revenue - Cost (Flag_Profit_Inconsistente = 1), Cancelled excluded; same universe as Orders Profit Flagged. Unit: USD.

**Format:** `\$#,0`

```dax
CALCULATE ( [Profit Recalculated USD], KEEPFILTERS ( fact_pedidos[Flag_Profit_Inconsistente] = 1 ) )
```

### Profit Flagged In File USD

**Rule:** Profit USD (file Profit column) of the same flagged active orders as Orders Profit Flagged. Unit: USD.

**Format:** `\$#,0`

```dax
CALCULATE ( [Profit USD], KEEPFILTERS ( fact_pedidos[Flag_Profit_Inconsistente] = 1 ) )
```
