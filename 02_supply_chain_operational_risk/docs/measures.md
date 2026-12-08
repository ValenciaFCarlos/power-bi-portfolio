# DAX Measures

48 measures in the `_Measures` table, grouped by display folder.

## 1. Sales & Orders

### AVG Paid Order Value
Format: `$#,0.0;($#,0.0);$#,0.0`

```dax
DIVIDE([Total Sales],[Paid Orders])
```

### Gross Profit
Format: `$#,0.0;($#,0.0);$#,0.0`

```dax
[Total Sales]-[Total Cost]
```

### Paid Orders
Format: `0`

```dax
CALCULATE([Total Orders], dim_orders_junk[payment_status] = "paid" )
```

### Profit Margin %
Format: `0.0%;-0.0%;0.0%`

```dax
DIVIDE([Gross Profit],[Total Sales])
```

### Repeat Customer Rate %
Format: `0%;-0%;0%`

```dax
VAR CustomerOrders =
    ADDCOLUMNS(
        VALUES(dim_customers[customer_id]),
        "@PaidOrders", CALCULATE([Paid Orders])
    )
RETURN
    DIVIDE(
        COUNTROWS(FILTER(CustomerOrders, [@PaidOrders] > 1)), COUNTROWS(FILTER(CustomerOrders, [@PaidOrders] > 0)), 0
    )
```

### Total Orders
Format: `0`

```dax
DISTINCTCOUNT(fact_order_items[order_id])
```

### Total Sales
Format: `$#,0.0;($#,0.0);$#,0.0`

```dax
CALCULATE(
    SUM(fact_order_items[net_line_total]), dim_orders_junk[payment_status] = "paid"
)
```

## 2. Inventario

### Inventory Value
Format: `$#,0`

```dax
SUMX(fact_inventory, fact_inventory[available_stock] * RELATED(dim_products[cost_price]))
```

## 2. Inventory & Suppliers

### AVG Supplier Lead Days
Format: `0`

```dax
AVERAGE(dim_suppliers[lead_time_days])
```

### AVG Supplier Rating
Format: `0.0`

```dax
AVERAGE(dim_suppliers[supplier_rating])
```

### Inventory Status Share %
Format: `0.0%`

```dax
DIVIDE([Inventory Positions], CALCULATE([Inventory Positions], REMOVEFILTERS(fact_inventory[Inventory_Status])))
```

### Low-Out of Stock Positions
Format: `0`

```dax
CALCULATE( [Inventory Positions], Fact_Inventory[Inventory_Status] IN {"Low Stock", "Out of Stock"}
)
```

### Network Stock Mix Label
Format: default

```dax
VAR o = COALESCE(CALCULATE([Inventory Status Share %], fact_inventory[Inventory_Status] = "Overstock"), 0)
VAR i = COALESCE(CALCULATE([Inventory Status Share %], fact_inventory[Inventory_Status] = "In Stock"), 0)
VAR l = COALESCE(CALCULATE([Inventory Status Share %], fact_inventory[Inventory_Status] = "Low Stock"), 0)
VAR u = COALESCE(CALCULATE([Inventory Status Share %], fact_inventory[Inventory_Status] = "Out of Stock"), 0)
VAR sep = " " & UNICHAR(183) & " "
RETURN
    "Network stock mix: Overstock " & IF(o > 0 && o < 0.001, FORMAT(o, "0.00%", "en-US"), FORMAT(o, "0.0%", "en-US"))
    & sep & "In Stock " & IF(i > 0 && i < 0.001, FORMAT(i, "0.00%", "en-US"), FORMAT(i, "0.0%", "en-US"))
    & sep & "Low " & IF(l > 0 && l < 0.001, FORMAT(l, "0.00%", "en-US"), FORMAT(l, "0.0%", "en-US"))
    & sep & "Out " & IF(u > 0 && u < 0.001, FORMAT(u, "0.00%", "en-US"), FORMAT(u, "0.0%", "en-US"))
```

### Overstock Positions
Format: `0`

```dax
CALCULATE(
    [Inventory Positions],
    Fact_Inventory[Inventory_Status] = "Overstock"
)
```

### Overstock Risk %
Format: `0%;-0%;0%`

```dax
DIVIDE(
    [Overstock Positions],
    CALCULATE(
        [Inventory Positions],
        REMOVEFILTERS(Fact_Inventory[Inventory_Status])
    ),
    0
)
```

### Positions at Risk
Format: `#,0`

```dax
[Low-Out of Stock Positions]
```

### Replenishment Risk %
Format: `0%;-0%;0%`

```dax
DIVIDE(
    [Low-Out of Stock Positions],
    CALCULATE(
        [Inventory Positions], REMOVEFILTERS(Fact_Inventory[Inventory_Status])
    )
)
```

### Replenishment Risk % (1 dp)
Format: `0.0%`

```dax
[Replenishment Risk %]
```

### SKUs with Replenishment Risk
Format: `0.0`

```dax
CALCULATE(
    DISTINCTCOUNT(Fact_Inventory[product_id]),
    Fact_Inventory[Inventory_Status] IN {"Low Stock", "Out of Stock"}
)
```

### Total SKUs
Format: `0`

```dax
DISTINCTCOUNT(Fact_Inventory[product_id])
```

### Unique Suppliers
Format: `0`

```dax
DISTINCTCOUNT(dim_suppliers[supplier_name])
```

## 3. Logistics & Risk

### Active Risk Exposure
Format: `$#,0;($#,0);$#,0`

```dax
CALCULATE(
    [Total Estimated Loss],
    KEEPFILTERS( dim_risk_resolution[status] IN {"Open", "Investigating"})
)
```

### Estimated Loss Share %
Format: `0%;-0%;0%`

```dax
DIVIDE(
    [Total Estimated Loss],
    CALCULATE(
        [Total Estimated Loss],REMOVEFILTERS(dim_risk_classify[severity])),
    0
)
```

### Estimated Loss per Risk Event
Format: `$#,0;($#,0);$#,0`

```dax
DIVIDE([Total Estimated Loss], [Total Risk Events], 0)
```

### Risk Response Rate %
Format: `0%;-0%;0%`

```dax
DIVIDE(
    CALCULATE(
        [Total Risk Events], dim_risk_resolution[status] IN {"Resolved","Mitigated"}
    ),
    CALCULATE(
        [Total Risk Events],
        REMOVEFILTERS(dim_risk_resolution[status])
    ),0
)
```

### Stockout Loss
Format: `$#,0.0;($#,0.0);$#,0.0`

```dax
CALCULATE([Total Estimated Loss], KEEPFILTERS(dim_risk_detail[risk_type] = "Stockout"))
```

### Strict On-Time Delivery Rate %
Format: `0%;-0%;0%`

```dax
DIVIDE(
    CALCULATE(
        [Total Shipments],
        dim_shipment_tracking[is_on_time] = "Yes", dim_ship_junk[shipment_status] <> "Returned"
    ),
    CALCULATE(
        [Total Shipments],
        dim_shipment_tracking[is_on_time] IN {"Yes", "No"}, dim_ship_junk[shipment_status] <> "Returned"
    ),
    0
)
```

### Total Estimated Loss
Format: `$#,0.0;($#,0.0);$#,0.0`

```dax
SUM(fact_risk_events[estimated_loss])
```

### Total Risk Events
Format: `0`

```dax
COUNTROWS(fact_risk_events)
```

## 5. Rentabilidad

### Supplier Net Margin %
Format: `0.0%`

```dax
DIVIDE([Gross Profit], [Total Sales], 0)
```

### Supplier Risk Loss
Format: `$#,0.0;($#,0.0);$#,0.0`

```dax
[Total Estimated Loss]
```

### Supplier Risk Loss % of Sales
Format: `0.0%`

```dax
DIVIDE([Supplier Risk Loss], [Total Sales])
```

## 6. Notes & Findings

### NF Finding 1 Severity
Format: default

```dax
VAR e = DIVIDE ( CALCULATE ( [Total Risk Events], dim_risk_classify[severity] IN { "Critical", "High" } ), CALCULATE ( [Total Risk Events], REMOVEFILTERS ( dim_risk_classify[severity] ) ) )
VAR l = DIVIDE ( CALCULATE ( [Total Estimated Loss], dim_risk_classify[severity] IN { "Critical", "High" } ), CALCULATE ( [Total Estimated Loss], REMOVEFILTERS ( dim_risk_classify[severity] ) ) )
RETURN FORMAT ( e, "0%", "en-US" ) & " / " & FORMAT ( l, "0%", "en-US" )
```

### NF Finding 2 Discount
Format: default

```dax
VAR s = DIVIDE ( CALCULATE ( [Total Sales], fact_order_items[discount_segment] IN { "High", "Top" } ), CALCULATE ( [Total Sales], REMOVEFILTERS ( fact_order_items[discount_segment] ) ) )
VAR g = DIVIDE ( CALCULATE ( [Gross Profit], fact_order_items[discount_segment] IN { "High", "Top" } ), CALCULATE ( [Gross Profit], REMOVEFILTERS ( fact_order_items[discount_segment] ) ) )
RETURN FORMAT ( s, "0%", "en-US" ) & " / " & FORMAT ( g, "0%", "en-US" )
```

### NF Finding 3 Late
Format: default

```dax
VAR b = CALCULATE ( [Total Shipments], dim_shipment_tracking[is_on_time] IN { "Yes", "No" }, dim_ship_junk[shipment_status] <> "Returned" )
VAR lt = CALCULATE ( [Total Shipments], dim_shipment_tracking[is_on_time] = "No", dim_ship_junk[shipment_status] <> "Returned" )
VAR dl = CALCULATE ( [Total Shipments], dim_shipment_tracking[is_on_time] IN { "Yes", "No" }, dim_ship_junk[shipment_status] = "Delayed" )
RETURN FORMAT ( DIVIDE ( lt, b ), "0%", "en-US" ) & " / " & FORMAT ( DIVIDE ( dl, b ), "0%", "en-US" )
```

### NF Finding 4 Overstock
Format: default

```dax
FORMAT ( [Overstock Risk %], "0.0%", "en-US" )
```

### NF Finding 5 Supplier
Format: default

```dax
VAR t = TOPN ( 1, FILTER ( VALUES ( dim_suppliers[supplier_name] ), NOT ISBLANK ( [Supplier Risk Loss % of Sales] ) ), [Supplier Risk Loss % of Sales], DESC )
VAR n = MAXX ( t, TRIM ( dim_suppliers[supplier_name] ) )
VAR p = MAXX ( t, [Supplier Risk Loss % of Sales] )
RETURN n & " " & FORMAT ( p, "0.0%", "en-US" )
```

## Inventory & Suppliers

### Inventory Positions
Format: `0`

```dax
COUNTROWS(Fact_Inventory)
```

## Logistics & Risk

### Estimated Loss Per Shipment
Format: `$#,0.0;($#,0.0);$#,0.0`

```dax
```
DIVIDE([Total Estimated Loss],[Total Shipments]) 
```
```

### On-Time Rate (1-day tolerance)
Format: `0%;-0%;0%`

```dax
DIVIDE(
    CALCULATE(
        [Total Shipments],
        fact_shipment[delay_days] <= 1,
        dim_shipment_tracking[is_on_time] IN {"Yes", "No"}, dim_ship_junk[shipment_status] <> "Returned"
    ),
    CALCULATE(
        [Total Shipments],
        dim_shipment_tracking[is_on_time] IN {"Yes", "No"}, dim_ship_junk[shipment_status] <> "Returned"
    ),
    0
)
```

### Risk Events Share%
Format: `0%;-0%;0%`

```dax
DIVIDE(
    [Total Risk Events],
    CALCULATE(
        [Total Risk Events], REMOVEFILTERS(dim_risk_classify[severity])
    ),
    0
)
```

### Total Shipments
Format: `#,0`

```dax
COUNTROWS(fact_shipment)
```

## Sales & Orders

### Gross Profit MoM %
Format: default

```dax
VAR Prev = [Last Month Profit]
RETURN IF([Month Check] && NOT ISBLANK(Prev), DIVIDE([Gross Profit] - Prev, Prev))
```

### Last Month Profit
Format: default

```dax
CALCULATE([Gross Profit], PREVIOUSMONTH(Dim_Date[Date]))
```

### Last Month Sales
Format: default

```dax
CALCULATE(
    [Total Sales],
    PREVIOUSMONTH(Dim_Date[Date])
)
```

### Month Check
Format: `"""TRUE"";""TRUE"";""FALSE"""`

```dax
VAR MinD = MIN(Dim_Date[Date])
VAR MaxD = MAX(Dim_Date[Date])
RETURN EOMONTH(MinD, -1) = EOMONTH(MaxD, -1)
```

### Total Cost
Format: `$#,0.0;($#,0.0);$#,0.0`

```dax
```

CALCULATE(
    SUMX(
        fact_order_items, 
        fact_order_items[quantity] * RELATED(dim_products[cost_price])
    ),
    dim_orders_junk[payment_status] = "paid"
)
```
```

### Total Sales MoM %
Format: default

```dax
VAR Prev = [Last Month Sales]
RETURN IF([Month Check] && NOT ISBLANK(Prev), DIVIDE([Total Sales] - Prev, Prev))
```
