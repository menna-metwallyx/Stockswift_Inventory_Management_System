# Feature Dictionary

The 51 features engineered for SKU-month demand forecasting. Full reasoning is in chapter 5 of the [project documentation](StockSwift_Project_Documentation.pdf) and in [`analysis/reports/`](../analysis/reports).

## Basic

| Feature | Meaning |
|---|---|
| `article_id` | Product (SKU) identifier |
| `month_period` | Year-month |
| `sales_quantity` | Units sold in the month (**target**) |

## Product attributes (static)

| Feature | Meaning |
|---|---|
| `business_unit`, `product_category` | Catalog position (e.g. Surgical, Pharma) |
| `product_type` | Consumable, Durable Equipment, Pharma, Surgical |
| `usage_environment` | ICU/OR, Ward, Home/Outpatient, Emergency |
| `is_high_value` | Unit price in the top 5% |
| `is_key_account_product` | ≤ 2 buyers, or top buyer(s) hold > 60% of volume |
| `is_nupco_dependent` | More than 50% of volume sold through NUPCO |
| `nupco_share` | Share of volume sold to NUPCO / government |

## Calendar & seasonality

| Feature | Meaning |
|---|---|
| `month_num`, `quarter` | Calendar position |
| `is_winter`, `is_summer`, `is_q4`, `is_december_spike` | Seasonal flags |
| `month_sin`, `month_cos` | Cyclical encoding of the month |

## Religious events

| Feature | Meaning |
|---|---|
| `is_near_ramadan` | Ramadan month and the month before |
| `is_near_hajj` | Hajj period |

## Procurement / tenders

| Feature | Meaning |
|---|---|
| `is_tender_submission_month` | Mar, Jun, Sep, Dec |
| `is_tender_delivery_buffer` | Apr, Jul, Oct, Jan |
| `is_tender_spike_window` | Submission OR delivery month |
| `months_since_last_tender` | 0–1–2 cycle within each quarter |
| `tender_keyaccount` | Tender window × key-account product |

## External events

| Feature | Meaning |
|---|---|
| `flu_alert`, `is_pre_flu_alerts` | Flu season and the month before |
| `air_quality_order` | Sandstorm / poor air-quality months |

## Sales history

| Feature | Meaning |
|---|---|
| `t_1_qty`, `t_2_qty`, `t_12_qty` | Lagged quantities |
| `rolling_mean`, `rolling_std`, `rolling_max`, `rolling_cv` (3M / 6M) | Rolling statistics |
| `rolling_diff_1m`, `rolling_diff_3m`, `rolling_slope_3m` | Trend indicators |
| `is_active_last_3m` | Any sales in the last 3 months |

## Behavioral & derived

| Feature | Meaning |
|---|---|
| `spike_flag_3x_mean` | Month above 3× the rolling mean |
| `spike_ratio_3m` | Current quantity ÷ 3-month mean |
| `months_since_last_nonzero` | Gap since last sale |
| `is_dormant_reactivation` | First sale after a long gap |
| `log_qty_mean_6m` | Log of 6-month mean quantity |
| `december_high_value` | December × high-value product |
| `flu_icu` | Flu alert × ICU product |

## Segmentation labels (used for analysis, not as model inputs)

| Label | Values |
|---|---|
| `replenishment_tag` | Steady (≥ 50% active months), Occasional, Rare (≤ 25%) |
| `demand_profile` | HF-HV, HF-LV, LF-HV, LF-LV (frequency × average quantity per active month) |
| `is_forecastable_refined` | Passed all seven forecastability rules (C1–C7) |
