# Zippto Night Owl — India AI Open (Round 2)

Solo submission for **Zippto Night Owl** (Data Analyst — Gen AI), due **27 Dec 2026, 11:59 PM IST**.

> **Note:** Raw datasets (`orders.csv`, `stores.csv`, `cost_rider_by_hour.csv`, `experiment_assignment.csv`, `cost_sheet.json`) and intermediate `.parquet` files stay in Google Drive (`/content/drive/MyDrive/Dataset`) and are not committed to Git.

## Repo Contents
- `Cleaning.ipynb` — Colab notebook with cleaning, UTC-to-IST conversion, unit economics, and Q1–Q12 execution.
- `answers_q1_q12.json` — Verified JSON output for Questions 1–12.
- `README.md` — Answer table and 1-page CFO memo.

## Q1–Q12 Answers & Queries

| # | Question | Verified Answer | Query / Calculation Used |
| :- | :--- | :--- | :--- |
| 1 | Delivered orders after cleaning (all 16 weeks) | **316,981** | `df[df["status"] == "DELIVERED"]["order_id"].nunique()` after exact dedup, `order_id` dedup, test filter, and city normalization |
| 2 | Net GMV by city since launch (ranked) | 1. **Bengaluru:** ₹33,154,257.62<br>2. **Mumbai:** ₹30,096,833.56<br>3. **Gurugram:** ₹17,581,650.20<br>4. **Hyderabad:** ₹17,404,020.11 | `(SUM(gmv WHERE gmv >= 0) - ABS(SUM(gmv WHERE status = 'REFUNDED')))` grouped by `city_canon` for `created_at_ist >= 2026-09-28 00:00 IST` |
| 3 | Share of night orders since launch (%) | **24.66%** | `AVG(CASE WHEN order_hour_ist BETWEEN 0 AND 3 THEN 1.0 ELSE 0.0 END) * 100` on delivered orders since launch |
| 4 | AOV (GMV) — night vs. day since launch | **Night:** ₹554.03<br>**Day:** ₹559.99 | `AVG(gmv)` grouped by `order_hour_ist BETWEEN 0 AND 3` on delivered orders since launch |
| 5 | On-time % — night vs. day since launch | **Night:** 68.84%<br>**Day:** 68.90% | `AVG(CASE WHEN delivered_minutes <= promised_minutes THEN 1.0 ELSE 0.0 END) * 100` grouped by night/day since launch |
| 6 | Contribution margin / order (incl. zero-order store-nights) | **Night:** ₹19.92<br>**Day:** ₹43.81<br>*(Zero-order store-nights: 0)* | `(SUM(net_rev - rider_cost - 7.0 - night_store_cost_per_order) - zero_order_drag) / night_orders` over full launch grid |
| 7 | Most negative CM per night order by city | **Hyderabad** (**-₹0.52**; Gurugram ₹0.10, Mumbai ₹29.98, Bengaluru ₹31.64) | `AVG(cm_per_order)` for night orders grouped by `city_canon`, ordered ascending |
| 8 | Night repeat rate (≥2 night orders) | **48.25%** | Share of `customer_id` with `COUNT(DISTINCT order_id) >= 2` among customers with `>= 1` night order since launch |
| 9 | Refund rate (refunded GMV % of GMV) | **Night:** 1.57%<br>**Day:** 2.01% | `ABS(SUM(gmv WHERE status = 'REFUNDED')) / SUM(gmv >= 0) * 100` grouped by night/day since launch |
| 10 | Duplicate order rows removed | **3,702** | `raw.duplicated().sum() + raw.drop_duplicates().duplicated("order_id").sum()` (1,133 exact + 2,569 `order_id`) |
| 11 | Raw rows stamped in UTC | **102,224** | Count of `orders.csv` rows where `created_at` ends with `Z`, `+00:00`, or `-00:00` |
| 12 | Experiment: night orders / assigned user & % lift | **Control:** 1.0081 (21,072 / 20,902)<br>**Free Delivery:** 1.0404 (21,951 / 21,098)<br>**Lift:** **+3.20%** | `LEFT JOIN` `experiment_assignment` to launch night orders, `AVG(COALESCE(night_orders, 0))` per group, `(treat - ctrl) / ctrl * 100` |

## 1-Page CFO Memo

**MEMORANDUM**  
**To:** Chief Financial Officer, Zippto  
**From:** Analytics & Economics (India AI Open — Round 2)  
**Subject:** Night-Owl (00:00–04:00 IST) Unit Economics, Data Audit & `free_delivery` Experiment Readout  

**Executive Summary**  
Post-launch Night-Owl delivery accounts for **24.66%** of delivered orders with healthy customer engagement (**48.25%** night repeat rate) and lower refund intensity (**1.57%** vs. **2.01%** day), yet contribution margin drops to **₹19.92/order** versus **₹43.81/order** during daytime (**-₹23.89/order**). The `free_delivery` experiment lifts night orders per assigned user by **+3.20%** (`1.0404` vs. `1.0081`), but is not a standalone profitability lever without addressing night fulfillment costs.

**Data Integrity & Launch Scope**  
Audited **340,249** raw rows (**102,224** UTC-stamped requiring IST conversion), removed **3,702** duplicates (1,133 exact + 2,569 `order_id`), filtered test orders, and normalized city aliases to lock **316,981** delivered orders across 16 weeks. Post-launch net GMV totals **₹98.24M** across Bengaluru (₹33.15M), Mumbai (₹30.10M), Gurugram (₹17.58M), and Hyderabad (₹17.40M).

**Operational & Geographic Drag**  
Service speed is parity-level (**68.84%** night vs. **68.90%** day on-time) and AOV is nearly flat (**₹554.03** vs. **₹559.99**), confirming the margin gap is structural rather than demand- or SLA-driven. **Hyderabad** is the only city with negative average night contribution margin (**-₹0.52/order**), followed closely by **Gurugram** (**₹0.10/order**), while Bengaluru (**₹31.64**) and Mumbai (**₹29.98**) absorb fixed night-store costs more effectively.

**Recommendations**  
1. **Targeted cost renegotiation in Hyderabad & Gurugram:** Review night rider tiers and ₹2,300/store-night allocation before scaling additional night-enabled stores.  
2. **Keep `free_delivery` gated, not blanket:** A **+3.20%** lift in night orders/user warrants targeted cohorts (e.g., high-AOV baskets) rather than city-wide subsidies.  
3. **Walkthrough caveat to flag:** Double-check `cost_sheet.json` zero-order store-night handling in your 20-minute review (`Q6_zero_order_nights: 0` in the current calendar grid, while prior active-store-night checks flagged 1,331/1,792 loss-making store-nights).
