# Olist E-Commerce Business Intelligence
**NTI Final Project** | Sara Atef | Under the supervision of Eng. Aya Ayman

An end-to-end Power BI analysis of the Brazilian E-Commerce Public Dataset by Olist: data cleaning, data modeling, a two-page interactive dashboard, business insights and recommendations.
## Business Question

How does delivery performance affect customer satisfaction, and where is the marketplace most exposed?
## Dashboard
### 1. Overview: Olist Marketplace Pulse
![Overview](screenshots/01-overview.png)

KPIs, payment value by type, sales by product category, and slicers for order status and customer state.

### 2. Delivery and Customer Experience
![Delivery](screenshots/02-delivery.png)

On-time vs late orders, average delivery days, and order performance by status, filterable by customer state.

| KPI | Value |
|---|---|
| Total Sales (item price) | 13.59M |
| Total Orders | 99K |
| Average Order Value (price + freight) | 159.33 |
| On-Time Delivery | 92% |
| Average Delivery Days | 13 |

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle, CC BY-NC-SA 4.0): about 100K anonymised orders from 2016 to 2018, split into 9 related tables.

| Table | Rows |
|---|---|
| Customers | 99,441 |
| Orders | 99,441 |
| Order Items | 112,650 |
| Payments | 103,886 |
| Reviews | 99,224 |
| Products | 32,951 |
| Sellers | 3,095 |
| Category Translation | 71 |
| Geolocation | 1,000,163 (excluded) |

The raw data is not included in this repository. Download it from Kaggle.

## Data Preparation (Power Query)

- Fixed data types: dates as Date/Time, ZIP codes as Text to keep leading zeros
- Cleaned text columns with Trim, Clean and proper case
- Reviews: kept the latest review per order (99,224 to 98,673 rows; 547 orders had multiple reviews)
- Products: labeled 610 missing categories as Unknown and merged English category names
- Payments: flagged undefined and zero-value rows
- Orders: added delivery_days, delay_days, is_late and data_issue columns; nulls were kept, not invented
- Excluded the Geolocation table (1M rows, 26% duplicates, not needed for the analysis)

## Data Model

Orders is the central table. Customers, Order Items, Payments and Reviews connect to it, Products and Sellers connect through Order Items, and a Calendar table supports time analysis. Order Items and Payments are each joined to Orders separately to avoid counting revenue twice. KPIs are built with DAX measures.

## Key Insights

- **Late delivery hurts satisfaction:** late orders average 2.27 stars vs 4.29 for on-time orders, and 62% of late orders get 1 or 2 stars (9% for on-time)
- **Regional gap:** average delivery takes about 9 days in SP vs 21 to 25 days in AL, PA, MA and CE
- **Growth peaked in November 2017** with 7,544 orders
- **Sales are concentrated:** SP, RJ and MG generate 63% of sales; the top 10% of sellers generate 67.5%
- **Payments:** credit card is 78% of payment value
- **Retention is low:** only 3% of customers ordered more than once

## Recommendations

1. Close the delivery gap in the North and Northeast with regional fulfilment or carrier partners
2. Set realistic delivery estimates and notify customers early when an order will be late
3. Encourage repeat purchases with vouchers and follow-up offers after good deliveries
4. Reduce dependence on SP and on a small group of sellers

## Limitations

- The dataset has no cost data, so profit cannot be calculated
- It covers 2016 to 2018 only; the complete months are January 2017 to August 2018
- The link between late delivery and low reviews is a correlation, not proof of a single cause

## Repository Contents

- `Olist_BI_NTI_Final_Project.pptx`: project presentation
- `screenshots/`: dashboard pages

## Tools
Power BI, Power Query, DAX
## Author
**Sara Atef**, Business Information Systems student
LinkedIn:https://www.linkedin.com/in/sara-atef-bis
**Sara Atef**, Business Information Systems student
LinkedIn: ADD-YOUR-LINK-HERE
