<p align="center">
  <img src="assets/logo.png" alt="StockSwift logo" width="230">
</p>

<h1 align="center">StockSwift — Inventory Management System with Demand Forecasting</h1>

<p align="center">
  <b>Power your inventory.</b><br>
  A graduation project that combines an inventory management web app, machine-learning demand forecasting,
  automated replenishment logic and Power BI dashboards. It is built on four years of real data from a healthcare distributor.
</p>

<p align="center">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-Web-02569B?logo=flutter&logoColor=white">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Firestore%20%7C%20Auth-FFCA28?logo=firebase&logoColor=black">
  <img alt="Python" src="https://img.shields.io/badge/Python-pandas%20%7C%20CatBoost-3776AB?logo=python&logoColor=white">
  <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-Dashboards-F2C811?logo=powerbi&logoColor=black">
  <img alt="Kaggle" src="https://img.shields.io/badge/Kaggle-Scheduled%20Forecasts-20BEFF?logo=kaggle&logoColor=white">
</p>

<p align="center">
  <a href="docs/StockSwift_Project_Documentation.pdf"><b>📘 Full Documentation</b></a> ·
  <a href="#-power-bi-dashboards"><b>📊 Dashboards</b></a> ·
  <a href="#-web-app-ui-design"><b>🖥️ App Screens</b></a> ·
  <a href="#-demand-forecasting"><b>🤖 Forecasting</b></a>
</p>

---

## 📌 Overview

**StockSwift** is an Inventory Management System (IMS) designed for small and medium-sized enterprises. It tracks stock across warehouses, manages customer and supplier orders, forecasts demand at the SKU level, and suggests when and how much to reorder.

The project was built with **Al Madar Medical Company**, a Saudi supplier of critical-care and operating-theatre products. Al Madar provided four years of real sales, stock, pipeline and open-order data (Jan 2021 – Dec 2024).

**Graduation Project** · Business Analytics Department · Faculty of Computers and Data Science · Alexandria University · 2024–2025

## ❗ Problem

- **Lumpy, tender-driven demand:** most volume comes from large government (NUPCO) tenders, not steady consumption.
- **Stock that doesn't match demand:** ~300 products were held in stock with zero sales in four years, while 118 products had open customer orders with no stock and nothing incoming.
- **A large backlog:** ~6.9M units of customer orders were still open, and incoming supply covered only ~57% of them.
- **No single view** of sales, stock, supply and KPIs, so decisions were reactive.

## 💡 Solution

| Module | What it does |
|---|---|
| **Inventory web app** (Flutter + Firebase) | Products, stock by warehouse, customer orders, supplier replenishments, suppliers, warehouses, user accounts, role-based access, alerts and Excel/PDF export |
| **Data pipeline** (Python) | Two-phase cleaning, normalization into a relational model, and 51 engineered features |
| **Forecastability filter** | Seven business rules that pick the SKUs worth forecasting (312 of 2,003) |
| **Forecasting engine** (CatBoost on Kaggle) | Predicts 12 months of demand per SKU in one multi-output model, scheduled monthly, and writes results to Firestore |
| **Replenishment logic** | Calculates safety stock, reorder point (ROP) and order quantity from forecasts, stock, pipeline and open orders |
| **Power BI dashboards** | Four role-based dashboards refreshed daily through Firestore → Google Sheets → Power BI |
| **AI chatbot** | Turns plain-language questions into Firestore queries, limited by the user's role |

## 🏗️ Architecture

<p align="center"><img src="assets/architecture.png" alt="Solution architecture" width="760"></p>

| Layer | Technology |
|---|---|
| Frontend | Flutter Web · MVVM · Cubit/Bloc state management |
| Backend | Firebase Firestore (NoSQL), Firebase Authentication, Firebase Hosting |
| Forecasting | Kaggle Notebook (monthly schedule) · CatBoost · pandas · scikit-learn |
| Reporting | Google Apps Script (daily 1:00 AM sync) → Google Sheets → Power BI |
| Analysis | Python (pandas, matplotlib, seaborn) · Excel |

## 🗂️ Repository Structure

```
stockswift-inventory-management-system/
├── assets/                     # Logo, architecture image, forecast chart
├── docs/
│   ├── StockSwift_Project_Documentation.pdf   # Full graduation documentation (89 pages)
│   ├── proposal/               # Project proposal (EN) and initial idea (AR)
│   ├── requirements/           # Data requirements, dashboard business questions, KPI definitions, cleaning guide
│   ├── diagrams/               # ERD, solution architecture, use case and activity diagrams
│   ├── data_model.md           # Tables, Firestore collections, DAX measures
│   └── feature_dictionary.md   # The 51 engineered features
├── analysis/
│   └── reports/                # Five analysis reports (EDA, customer behavior, hidden features, classification)
├── notebooks/
│   ├── 01_data_cleaning_and_eda.ipynb
│   ├── 02_data_overview_and_returns.ipynb
│   └── 03_kpi_pipeline.ipynb
├── dashboards/
│   ├── powerbi/                # .pbix files + custom theme
│   └── screenshots/            # Dashboard previews
├── ui-design/
│   └── screens/                # 28 app screen designs
└── data/
    └── README.md               # Data sources and folder layout (data itself not included)
```

## 🧾 Data

| Source | Rows | Content |
|---|---|---|
| **Sales** | 32,428 invoice lines | Jan 2021 – Dec 2024: product, quantity, price, customer, region, sector |
| **Stock** | 1,086 products | On-hand inventory snapshot with value (SAR) |
| **Pipeline** | 792 PO lines | Open purchase orders from suppliers |
| **Open POs** | 3,411 order lines | Customer orders not yet delivered (backlog) |

**Cleaning, in two phases:**
1. **Business logic:**
   - flag returns (`is_return`) and exclude free samples
   - drop NUPCO zero-quantity records
   - merge split invoice lines
   - remove pipeline orders older than 2021
2. **Technical:**
   - snake_case headers and type casting
   - remove duplicates
   - normalize into `sales`, `products`, `customers`, `suppliers`, `pipeline`, `open_pos` and `warehouse` tables

<p align="center"><img src="docs/diagrams/erd.png" alt="Data model ERD" width="720"></p>

> 🔒 The raw and cleaned company data are **not** included in this repository. See [`data/README.md`](data/README.md).

## 🔍 Key Insights

- Units sold jumped from ~7.3M (2021) to 93.0M (2023), then fell to 75.8M (2024). The trend follows tenders, not steady growth.
- **December is always a peak** (16–50% of yearly volume) because of fiscal year-end buying.
- **NUPCO buyers took more than 96% of units.** In ~80% of product-months, one customer bought more than 60% of the volume.
- **General & Nursing Consumables** (syringes, needles, gloves) make up ~92% of units, while respiratory devices carry much of the value.
- **~76% of SKUs sell rarely**, and only ~3.5% have steady monthly demand. That is why a forecastability filter was needed.

Full analysis: [`analysis/reports/`](analysis/reports).

## 🧠 Feature Engineering

**51 features** in eight groups:
- Product attributes
- Calendar and seasonality (including `month_sin` / `month_cos`)
- Religious events (Ramadan, Hajj)
- Tender cycles
- External events (flu alerts, air-quality orders)
- Sales history (lags 1/2/12, 3- and 6-month rolling stats, trends)
- Customer concentration and NUPCO dependency
- Behavioral signals (spikes, dormancy, reactivation)

Details: [`docs/feature_dictionary.md`](docs/feature_dictionary.md).

## 🎯 SKU Forecastability Filter

| Rule | Threshold |
|---|---|
| C1 · History length | ≥ 6 months |
| C2 · Months with sales | ≥ 3 |
| C3 · Volume / value | Tiered by unit price (high-value > 1,000 SAR) |
| C4 · Demand consistency | CV < 2.0 |
| C5 · Market breadth | > 6 customers |
| C6 · Commercial traction | > 12 invoices |
| C7 · Recency | Last sale ≤ 3 months ago |

**312 of 2,003 SKUs (15.6%) passed.** The rest are managed with rule-based reorder alerts.

## 🤖 Demand Forecasting

- **Setup:** trained on data up to Dec 2023 and tested on 2024 (time-based split, no leakage).
- **One multi-output model** predicts all 12 months at once, which avoids the error build-up of recursive forecasting.

| Metric | **CatBoost** | LightGBM | SARIMA | Holt-Winters |
|---|---|---|---|---|
| WAPE Accuracy | **73.80%** | 58.62% | 11.08% | −47.44% |
| MAE | **1,127** | 1,916 | 2,903 | 4,392 |
| RMSE | **3,206** | 4,940 | 8,168 | 12,493 |
| ±25% Tolerance | **30.56%** | 20.83% | 13.19% | 18.75% |
| ±50% Tolerance | **47.92%** | 33.33% | 30.56% | 45.14% |

**CatBoost configuration:**
- `iterations=1200`, `learning_rate=0.03`, `depth=6`, `l2_leaf_reg=7`
- `bootstrap_type="Bayesian"`
- `loss_function="Quantile:alpha=0.8"`: aims slightly high to protect against stockouts
- native categorical features

<p align="center"><img src="assets/forecast_sku_100-199-075.png" alt="Actual vs forecast for SKU 100/199/075" width="720"></p>

## 🔁 Replenishment Logic

```
Average daily demand = Forecast for lead-time window / days
Cycle stock          = Average daily demand × days
Safety stock         = Z (1.65) × σ_daily × √days
Reorder point (ROP)  = Cycle stock + Safety stock
Total available      = Stock + Pipeline − Open POs
Order quantity       = (ROP + Cycle stock) − Total available
```

The documentation walks through five scenarios:
- stock exactly at ROP
- overstock caused by forecast error
- a shortage
- a demand spike
- a slow-moving product

## 📊 Power BI Dashboards

| Company Operations | Sales Performance |
|---|---|
| ![Company Operations](dashboards/screenshots/01_company_operations.png) | ![Sales Performance](dashboards/screenshots/02_sales_performance.png) |

| Inventory & Supply Chain | Inventory Analysis |
|---|---|
| ![Inventory & Supply Chain](dashboards/screenshots/03_inventory_supply_chain.png) | ![Inventory Analysis](dashboards/screenshots/04_inventory_analysis.png) |

**KPIs by dashboard:**
- **Company Operations:** Net Sales, Inventory Value, Open Backlog, Open Orders, Customers, Return Rate
- **Sales Performance:** AOV, COGS, Avg Daily Sales (90 days)
- **Inventory & Supply Chain:** Days of Supply, Turnover Rate, Backorder Rate, Incoming Supply, warehouse capacity
- **Inventory Analysis:** safety stock, ROP, order quantity and Reorder Status per SKU, plus the 2025 forecast

| File | Pages |
|---|---|
| `StockSwift_Full_Dashboard.pbix` | Home, Sales, Inventory, Analysis |
| `StockSwift_Sales_Dashboard.pbix` | Home, Sales |
| `StockSwift_Inventory_Dashboard.pbix` | Home, Inventory, Analysis |
| `Data_Validation_Dashboard.pbix` | Data checks on cleaned sales and open orders |

## 🖥️ Web App UI Design

| Login | Home |
|---|---|
| ![Login](ui-design/screens/01_login.png) | ![Home](ui-design/screens/02_home.png) |

| Stock | Forecasting |
|---|---|
| ![Stock](ui-design/screens/06_stock.png) | ![Forecasting](ui-design/screens/11_forecasting.png) |

| New Customer Order | Replenishment |
|---|---|
| ![Orders](ui-design/screens/03_orders.png) | ![Replenishment](ui-design/screens/13_replenishment.png) |

All 28 screens are in [`ui-design/screens/`](ui-design/screens).

**User roles:**

| Role | Access |
|---|---|
| Admin | Everything, including user management |
| Sales Manager | Customers, sales, open POs (add/view), forecasts |
| Supply Chain & Logistics | Suppliers, products, pipeline (add/view), warehouse, forecasts |
| Customer Service | Customers, sales, open POs (view only), forecasts |

## ▶️ How to Open

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/stockswift-inventory-management-system.git
   ```
2. **Dashboards:** open the `.pbix` files in `dashboards/powerbi/` with [Power BI Desktop](https://powerbi.microsoft.com/desktop/). The data is embedded in the files.
3. **Notebooks:** open them in Jupyter or VS Code. They need the data files, which are not in this repo.
4. **Documentation:** start with [`docs/StockSwift_Project_Documentation.pdf`](docs/StockSwift_Project_Documentation.pdf).

## 👥 Team

| | | |
|---|---|---|
| Moaz Mohamed | Ziad Mohamed | Youssef Magdy |
| Waleed Mohamed | Menna Metwally | Salma Mohamed |
| Mohamed Adel | Kareem Amr | Ramy Ahmed |
| Mohamed Fakhry | | |

**Supervisor:** Prof. Dr. Magda Madbouly

## 🙏 Acknowledgment

Thanks to **Al Madar Medical Company** for the real-world data and feedback, and to the Faculty of Computers and Data Science, Alexandria University, for its support.

---

<p align="center"><i>StockSwift · Powered by Warriors 🔥 · 2025</i></p>
