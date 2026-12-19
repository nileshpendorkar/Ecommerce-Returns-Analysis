# E-commerce Returns Analysis Using Python

## 1. Project Overview

This project analyses e-commerce orders and customer return behaviour using Python. The objective is to identify return patterns, understand factors associated with product returns, and generate actionable business recommendations.

The analysis covers sales performance, customer segments, product categories, payment methods, discounts, delivery times, and return reasons.

## 2. Business Problem

Product returns can affect revenue, profitability, inventory management, and customer satisfaction.

This project aims to answer questions such as:

- What is the overall order return rate?
- Which product categories have higher return rates?
- Are discounts associated with increased returns?
- Which payment methods have higher return rates?
- Does delivery time influence return behaviour?
- Which customer segments return more orders?
- What are the most common return reasons?
- Which products generate the highest revenue?

## 3. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 4. Dataset Description

The project uses six related datasets:

- Customers
- Orders
- Order Items
- Products
- Returns
- Reviews

The analysis uses a sample of 3,000 orders covering October 2024 to September 2026.

## 5. Data Preparation

The following tasks were performed:

- Loaded and inspected all datasets.
- Checked missing values and duplicate records.
- Converted date columns into datetime format.
- Created order year, month, and day features.
- Calculated discounts and final order values.
- Aggregated item-level data into order-level summaries.
- Calculated return eligibility using a 30-day return window.
- Classified orders as Returned, Not Returned, or Pending.

## 6. Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Orders | 3,000 |
| Total Revenue | ₹98,58,278.41 |
| Average Order Value | ₹3,286.09 |
| Eligible Orders | 2,872 |
| Returned Orders | 642 |
| Overall Return Rate | 22.35% |

Orders whose 30-day return observation window had not closed were excluded from the return-rate calculation.

## 7. Key Business Findings

1. Footwear recorded the highest order-linked item return rate at 33.79%.
2. Toys recorded the lowest order-linked item return rate at 17.09%.
3. Higher discount categories showed higher return rates.
4. COD orders showed higher return rates.
5. Regular-tenure customers recorded the highest return rate at 24.53%.
6. Orders delivered in 9 days recorded a 54.17% return rate, based on a relatively small group of 24 orders.
7. Changed Mind was the most common return reason.
8. All top 10 revenue-generating products belonged to the Electronics category.
9. Average customer ratings were similar between returned and non-returned orders.

## 8. Business Recommendations

- Improve footwear sizing information and product descriptions.
- Monitor return behaviour during high-discount campaigns.
- Strengthen COD order confirmation processes.
- Investigate return patterns among regular-tenure customers.
- Review delivery delays and logistics performance.
- Improve product images and descriptions to reduce avoidable returns.
- Maintain inventory availability for high-revenue electronics products.

## 9. Project Limitations

- The analysis uses a sample of 3,000 orders.
- Associations identified in the analysis do not establish causation.
- Category return rates are calculated using order-linked item counts because individual returned product details are not available.
- Delivery-time groups with fewer orders should be interpreted cautiously.

## 10. Project Structure

```text
Ecommerce_Returns_Analysis/
│
├── Dataset/
├── Output/
├── Visualizations/
├── ecommerce_returns_analysis.ipynb
└── README.md
```

## 11. Conclusion

This project demonstrates how Python can be used to clean, transform, analyse, and visualise e-commerce data.

The analysis identifies important return patterns and provides business recommendations that can help improve customer experience, operational efficiency, and return management.