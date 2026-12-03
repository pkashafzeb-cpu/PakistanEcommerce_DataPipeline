# Business Analysis and Key Findings

## 1. Overview

This report presents business insights derived from Pakistan's Largest E-Commerce Dataset using Python, Pandas, SQL and Power BI.

The analysis focuses on order performance, cancellations, recorded order value, payment methods and product categories.

- **Dataset period:** July 2016 – August 2018
- **Analysis level:** Order-level and item-level
- **Dashboard:** Pakistan E-Commerce Business Intelligence Dashboard

## 2. Key Performance Indicators

The Power BI dashboard includes the following KPIs:

| KPI | Observed result |
|---|---:|
| Total Orders | Approximately 408K |
| Completed Orders | 169,502 |
| Canceled Orders | 148,656 |
| Completed Order Value | Approximately 946.84 million |
| Average Order Value | Approximately 5.59K |
| Cancellation Rate | Approximately 36% |

**Important:** The dataset does not establish the currency unit. Therefore, monetary values are reported without assuming PKR or another currency.

Completed Order Value represents the recorded `grand_total` for completed orders. It should not automatically be interpreted as net revenue or profit.

## 3. Order Status Analysis

The order-level analysis identified completed and canceled orders as two major status groups.

- Completed orders: 169,502
- Canceled orders: 148,656
- Other statuses include refunded, received, refund, paid, pending and processing.

These categories should be interpreted carefully. For example, `received` should not automatically be treated as equivalent to `complete`, and refunded statuses require separate consideration.

## 4. Monthly Order Trends

The monthly order analysis covers 26 months.

Notable observations:

- November 2016 recorded approximately 55,450 orders.
- November 2017 recorded approximately 57,244 orders.
- Order activity varied considerably across the dataset period.
- Some months in 2018 showed unusual changes in order-status distribution.

November had the highest observed order counts in both 2016 and 2017. However, two annual observations are not sufficient to establish a reliable seasonal pattern.

## 5. Product Category Analysis

The item-level analysis identified the following categories as having the highest recorded gross item value:

| Product Category | Gross Item Value |
|---|---:|
| Mobiles & Tablets | 516.05 million |
| Appliances | 184.99 million |
| Entertainment | 176.00 million |
| Women's Fashion | 42.13 million |
| Computing | 36.82 million |

These values are calculated using item price multiplied by ordered quantity.

Mobiles & Tablets had the highest recorded gross item value among the product categories.

These figures are not net revenue because they do not represent a complete reconciliation of discounts, refunds, returns and other adjustments.

## 6. Completed Orders by Category

The analysis also examined the number of completed orders associated with different product categories.

Leading categories included:

- Mobiles & Tablets: 39,001
- Men's Fashion: 31,459
- Appliances: 19,284
- Women's Fashion: 16,630
- Beauty & Grooming: 15,560

One order may contain products from multiple categories. Therefore, category-level order counts can overlap and should not be added together to calculate total unique orders.

## 7. Payment Method Analysis

The dashboard includes payment-method comparisons to examine:

- Order distribution by payment method.
- Canceled orders by payment method.
- Cancellation rates by payment method.
- Changes in order performance when payment filters are applied.

These comparisons describe observed patterns. They do not establish that a payment method causes an order to be canceled.

## 8. Business Recommendations

Based on the observed data:

1. **Monitor cancellations:** Investigate the reasons behind the high number of canceled orders.
2. **Analyze product performance:** Give attention to high-value categories such as Mobiles & Tablets, Appliances and Entertainment.
3. **Review payment patterns:** Compare cancellation rates across payment methods while accounting for the number of orders in each group.
4. **Improve reporting:** Maintain consistent definitions for completed, received, canceled and refunded orders.
5. **Improve data collection:** Record more complete information about delivery, returns, refunds and customer behavior.

## 9. Limitations

- The dataset covers July 2016 to August 2018 and does not represent current market conditions.
- Currency is not independently verified.
- Gross item value is not equivalent to net revenue or profit.
- Historical order statuses may not represent final delivery outcomes.
- Observed relationships do not prove causation.
- Some category-level order counts overlap because orders can contain multiple categories.

## 10. Conclusion

The analysis provides an overview of historical Pakistani e-commerce order activity, cancellations, recorded order values and product-category performance.

Combining Python analysis with an interactive Power BI dashboard makes these patterns easier to explore and communicate.

**Status:** Business analysis and dashboard development completed.