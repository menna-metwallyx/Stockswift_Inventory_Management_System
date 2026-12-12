# Data Model

![ERD](diagrams/erd.png)

## Normalized tables

These tables are stored as Firestore collections (with suffix `1`) and used by Power BI.

| Table | Key fields | Description |
|---|---|---|
| `sales` | `invoice_id`, `article_id`, `customer_id` | Invoice lines: dates, quantity, unit price, sales amount, `is_return` |
| `products` | `article_id`, `supplier_id` | Description, business unit, line, category, unit of measure, stock quantity, value, lead time |
| `customers` | `customer_id` | Name, region, sector |
| `suppliers` | `supplier_id` | Name, full name, `lead_time_days` |
| `pipeline` | `article_id`, `purchase_order_number` | Open supplier orders: quantity on order, value, order date, estimated arrival date |
| `open_pos` | `sales_order_id`, `article_id`, `customer_id` | Customer backlog: remaining quantity and amount |
| `warehouse` | `warehouse_id` | Location, capacity, total quantity stored, total products |

Firestore also holds:
- `forecasts` (`article_id`, `month`, `predicted_quantity`), written monthly by the Kaggle forecasting notebook.
- `Business_Rules` (stock, forecast, open POs, lead time, cycle stock, safety stock, ROP, order quantity, reorder status), used by the Analysis dashboard.

## Data flow

```
Flutter app ─► Firestore ─► Google Apps Script (daily) ─► Google Sheets ─► Power BI
                   ▲
                   └── Kaggle notebook (monthly): reads sales/products/customers, writes forecasts
```

## Power BI measures

| Area | Measures |
|---|---|
| Sales | Net Sales, Net Quantity Sold, Total Sales Quantity, Total Orders, AOV, COGS, Avg Daily Sales (Last 90 Days), Return Rate %, Total Customers |
| Inventory & supply | Inventory Value, Total Inventory, Total Inventory Quantity, Total Items, Days of Supply, Turnover Rate, Incoming Supply Quantity, Incoming Supply Value |
| Backlog | Open Orders, Open Backlog Value, Backorder Rate |
| Forecast | Plot - Forecast 2025 Dashed, Plot - Forecast Bridge |

## Custom visuals

ChicletSlicer · Text Search Slicer · Text Filter · Performance Bubble Chart · ZoomCharts Drill Down Timeline PRO · ZoomCharts Pie Chart · Box and Whisker (validation dashboard)

Theme: [`dashboards/powerbi/StockSwift_Theme.json`](../dashboards/powerbi/StockSwift_Theme.json). Main colors are `#287279` (teal), `#FBBF24` (amber), `#F4A261` (orange) and `#E76F51` (coral).
