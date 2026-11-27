# Olist Store E-Commerce Analytics

End-to-end analysis of the Brazilian **Olist** e-commerce dataset (99,441 orders, 2016–2018). The 9 relational tables were loaded and joined with **MySQL**, and the results were turned into interactive dashboards in **Power BI, Tableau and Excel**.

---

## Business Problem

Olist connects small sellers across Brazil to customers through one marketplace. This project answers five business questions about **payments, customer satisfaction and delivery performance**, so the business can see when customers buy, how they pay, and how delivery speed affects reviews.

---

## Dataset

- **Source:** [E-Commerce Public Dataset by Olist ](https://drive.google.com/file/d/1SttiHWykTYPzkBKynSEjowJYnB5O16Jj/view?usp=drivesdk)
- **Format:** 9 CSV files, about 45 MB zipped
- **Period covered:** September 2016 – October 2018
- **Currency:** Brazilian Real (R$)

| Table | What it holds |
|---|---|
| `olist_orders_dataset` | Order status and purchase / delivery dates (99,441 orders) |
| `olist_customers_dataset` | Customer city, state and zip code |
| `olist_order_items_dataset` | Products, sellers, price and freight per order item (112,650 items) |
| `olist_order_payments_dataset` | Payment type, installments and payment value |
| `olist_order_reviews_dataset` | Review scores and comments |
| `olist_products_dataset` | Product category and size details |
| `olist_sellers_dataset` | Seller city, state and zip code |
| `olist_geolocation_dataset` | Latitude and longitude per zip code prefix |
| `product_category_name_translation` | Category names from Portuguese to English |

The raw CSV files are not stored in this repository because of GitHub's file size limit. Download them from the Kaggle link above.

---

## Data Model

`olist_orders_dataset` is the central table. The other tables connect to it through these keys:

- `orders` ↔ `customers` on `customer_id`
- `orders` ↔ `order_items`, `order_payments`, `order_reviews` on `order_id`
- `order_items` ↔ `products` on `product_id`, and ↔ `sellers` on `seller_id`
- `customers` and `sellers` ↔ `geolocation` on zip code prefix

---

## Tools Used

- **MySQL / MySQL Workbench:** loading the data and joining the tables
- **Power BI:** interactive dashboard
- **Tableau:** interactive dashboard
- **Excel:** pivot tables and charts

---

## Approach

1. Loaded all 9 CSV files into a MySQL database.
2. Joined orders, customers, items, products, sellers, payments and reviews into one analysis table, with one row per order item.
3. Summed payments and averaged reviews **per order** before joining, so order items were not counted twice.
4. Calculated the 5 KPIs below.
5. Built dashboards to present the results.

---

## KPIs and Results

| # | Business question | Result |
|---|---|---|
| 1 | Weekday vs weekend payment statistics | Weekdays: 76,593 orders, R$12.37M in payments, R$161.48 average per order. Weekends: 22,847 orders, R$3.64M, R$159.36 average per order. |
| 2 | Orders with review score 5 and payment type credit card | **43,981 orders** |
| 3 | Average delivery days for the `pet_shop` category | **11.37 days** (1,688 delivered orders) |
| 4 | Average price and payment value for customers in Sao Paulo | Average item price **R$107.53**, average payment value **R$135.83** (15,540 orders) |
| 5 | Relationship between shipping days and review scores | Correlation of **-0.33**: slower deliveries get lower reviews |

---

## Key Insights

- **Weekdays drive most of the business.** About 77% of orders and payments happen on weekdays, but the average order value is almost the same on weekends (R$159 vs R$161).
- **Credit cards dominate.** Credit cards are used in 76,795 of the 103,886 payment records, far ahead of boleto, vouchers and debit cards.
- **Delivery speed shapes customer satisfaction.** Orders with a 5-star review took about 10.7 days to arrive. Orders with a 1-star review took about 21.3 days, roughly twice as long.
- **Pet shop deliveries are slightly faster than average.** The average across all delivered orders is 12.56 days, against 11.37 days for `pet_shop`.
- **Health & beauty leads sales by category.** The top 5 categories by item revenue are health_beauty, watches_gifts, bed_bath_table, sports_leisure and computers_accessories.
- **Sao Paulo customers spend more per order than they pay per item.** The average payment value (R$135.83) is higher than the average item price (R$107.53), because payments include freight and multi-item orders.

---

## How to Reproduce

1. Download the dataset from link and extract the 9 CSV files.
2. Import them into MySQL (Workbench → Table Data Import Wizard).
3. Run `sql/olist_analysis.sql` to join the tables and calculate the KPIs.
4. Connect Power BI, Tableau or Excel to the MySQL tables or to the exported results to rebuild the dashboards.

---

## Author

Amruta Maske
B.E. Computer Engineering | Data Analytics Program, ExcelR Solutions
