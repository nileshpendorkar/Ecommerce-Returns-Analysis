# E-commerce Returns Analysis — Project Dataset

## Dataset source and preparation
This project dataset is a reproducible subset of the uploaded **ReturnIQ Demo Dataset**.
The original archive contains 49,000 orders and related customer, product, order-line,
return, and review tables. This project subset was created with `random_state=42`.

To retain time coverage, exactly 125 orders were sampled from each calendar month
from October 2024 through September 2026, giving **3,000 orders**. Related rows were
then selected by their keys; related tables were not sampled independently.

## Files and row counts
| File | Rows | Grain / key |
|---|---:|---|
| customers.csv | 2,056 | One row per customer; `customer_id` |
| orders.csv | 3,000 | One row per order; `order_id` |
| order_items.csv | 4,393 | One row per order-product line; (`order_id`, `product_id`) |
| products.csv | 598 | One row per referenced product; `product_id` |
| returns.csv | 660 | At most one recorded return per order; `order_id` |
| reviews.csv | 3,000 | One review per sampled order; `review_id` |

## Join keys
- `orders.customer_id` → `customers.customer_id`
- `order_items.order_id` → `orders.order_id`
- `order_items.product_id` → `products.product_id`
- `returns.order_id` → `orders.order_id`
- `reviews.order_id` → `orders.order_id`
- `reviews.customer_id` → `customers.customer_id`

**Important:** `orders` is one row per order, while `order_items` can have multiple
rows per order. Aggregate order items to order level before joining if the analysis
requires one row per order; otherwise joins can multiply rows.

## 30-day return-labeling rule
Use **30 September 2026** as the observation cutoff.

1. Calculate `return_deadline = order_date + 30 calendar days`.
2. An order is label-eligible only when `return_deadline` is **strictly earlier**
   than 30 September 2026.
3. Orders not eligible by this rule should be labelled `Pending` / left unlabeled,
   even if an early return event appears in the file.
4. For eligible orders, label `1` only when a recorded `return_date` falls from
   `order_date` through `return_deadline`, inclusive. Otherwise label `0`.

In this subset: 2,872 orders are eligible, 642 eligible
orders have a return within 30 days, and 128 orders remain pending.
There are 660 recorded return-event rows in `returns.csv`.
The raw event count is not the same as the number of positive 30-day labels.

## Data-use notes
- Currency values are in Indian rupees (INR).
- Dates are stored as `YYYY-MM-DD`.
- `COD` means cash on delivery.
- `reviews.csv` contains post-purchase information. Do not use the current order's
  review, realized delivery duration, or return fields as checkout-time predictors.
- The source dataset is simulated. Findings describe this dataset's generated
  patterns and should not be presented as real-world Indian retailer benchmarks.
- The source CSVs are preserved in meaning; this subset step did not inject missing
  values, duplicates, or other artificial errors. Your first cleaning task is to
  inspect and validate actual data quality rather than assume problems exist.

## Suggested project questions
- Which categories and states have the highest return rates?
- Is return rate associated with discount percentage?
- How do COD and prepaid orders compare?
- What are the most common return reasons?
- How do review ratings differ between returned and non-returned orders?
- What share of eligible orders were returned within 30 days?
- What is the total recorded refund amount?
