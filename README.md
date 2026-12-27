# SQL Project: Food Delivery Analytics

## Overview

This project analyzes a fictional food delivery platform using **PostgreSQL** and **SQL**. It covers relational database schema design, CSV data loading, null-value checks, and 20 business-focused SQL queries examining customer behavior, restaurant revenue, delivery performance, and rider efficiency.

---

## Project Highlights

- Designed and managed a normalized PostgreSQL database (`food_delivery_db`)
- Modeled 5 core tables: `customers`, `restaurants`, `orders`, `riders`, and `deliveries`
- Loaded structured CSV datasets respecting foreign-key import order
- Performed null-value checks and basic data cleaning
- Solved **20 business analysis problems** using joins, CTEs, subqueries, aggregations, window functions (`RANK`, `DENSE_RANK`, `LAG`), date/time calculations, and conditional logic (`CASE WHEN`)

---

## Dataset Summary

| File | Rows | Key Details |
| :--- | ---: | :--- |
| `customers.csv` | 33 | Customer IDs, names, and registration dates |
| `restaurants.csv` | 71 | Restaurants across 10 cities (`Bangalore`/`Bengaluru` both appear) with opening hours |
| `riders.csv` | 34 | Rider IDs, names, and signup dates |
| `orders.csv` | 10,000 | Orders from **2023-01-01 to 2024-01-25**, total value **₹3,228,216.00**, avg **₹322.82**, 23 unique menu items (`Completed`: 9,750, `Not Fulfilled`: 250) |
| `deliveries.csv` | 9,750 | Delivery tracking (`Delivered`: 8,953, `Not Delivered`: 543, `Order`: 254) |

---

## Database Structure

The database includes the following tables:

- `restaurants`: Restaurant details, city, and opening hours
- `customers`: Customer details and registration dates
- `orders`: Orders placed by customers (linked to `customers` and `restaurants`)
- `riders`: Rider details and signup dates
- `deliveries`: Delivery status, times, and assigned riders (linked to `orders` and `riders`)

### ER Diagram

![Database ER Diagram](./erd.png)

---

## Repository Contents

- [`schema.sql`](./schema.sql) — Database and table creation script (`food_delivery_db`)
- [`business_problems_solutions.sql`](./business_problems_solutions.sql) — Data checks and 20 SQL business analysis queries
- [`SETUP_GUIDE.md`](./SETUP_GUIDE.md) — Step-by-step setup instructions for PostgreSQL and pgAdmin 4
- [`erd.png`](./erd.png) — Entity-relationship diagram of the schema
- `customers.csv`, `restaurants.csv`, `riders.csv`, `orders.csv`, `deliveries.csv` — Fictional source datasets

---

## How to Run This Project

1. Clone or download this repository.
2. Open **pgAdmin 4** (or `psql`).
3. Create and connect to a database named `food_delivery_db`, then run [`schema.sql`](./schema.sql) to create the tables.
4. Import the CSV files in this order to satisfy foreign-key constraints:
   1. `customers.csv`
   2. `restaurants.csv`
   3. `orders.csv`
   4. `riders.csv`
   5. `deliveries.csv`
5. Run the queries in [`business_problems_solutions.sql`](./business_problems_solutions.sql) to explore the analysis.

For detailed instructions, see [`SETUP_GUIDE.md`](./SETUP_GUIDE.md).

---

## Sample Business Problems Solved

- Top 5 most frequently ordered dishes by a specific customer
- Most popular 2-hour ordering time slots
- Average order value (AOV) and high-value customer analysis
- Orders placed but not delivered
- Restaurant revenue rankings by city
- Customer churn (2023 vs. 2024) and cancellation rate comparisons
- Rider average delivery times, monthly earnings, and time-based ratings
- Monthly sales trends, restaurant growth ratios, and seasonal item popularity

See all 20 problems and SQL queries in [`business_problems_solutions.sql`](./business_problems_solutions.sql).

---

## Tools Used

- **PostgreSQL**
- **pgAdmin 4**
- **SQL**

---

## Notes / Possible Improvements

- Normalize duplicate city labels (`Bangalore` vs. `Bengaluru`) in `restaurants`
- Standardize queries in `business_problems_solutions.sql` with consistent date-window filters

---

## Credits & Disclaimer

- All data in this repository is **fictional** and provided solely for learning and portfolio purposes. It is not affiliated with any real food delivery platform.
