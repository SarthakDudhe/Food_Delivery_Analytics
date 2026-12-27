# Setup Guide: Food Delivery Analytics (PostgreSQL & pgAdmin 4)

Follow these steps to set up the database, import the CSV datasets, and run the SQL analysis locally.

## 1. Install PostgreSQL and pgAdmin 4

1. Download and install **PostgreSQL** from the official website.
2. During installation, set a password for the default `postgres` user.
3. Ensure **pgAdmin 4** is installed (it is bundled with the standard PostgreSQL installer).
4. Open **pgAdmin 4** and sign in using the password you set.

## 2. Create the Database

1. In pgAdmin 4, expand your server in the left sidebar.
2. Right-click **Databases** → **Create** → **Database...**
3. Enter `food_delivery_db` as the database name and keep the owner as `postgres`.
4. Click **Save**.

## 3. Create the Tables

1. Right-click `food_delivery_db` → **Query Tool**.
2. Open [`schema.sql`](./schema.sql).
3. Run the table creation statements (after connecting to `food_delivery_db`, skip the `CREATE DATABASE` line if you already created it in Step 2).
4. Confirm all five tables appear under **Schemas → public → Tables**:
   - `customers`
   - `restaurants`
   - `orders`
   - `riders`
   - `deliveries`

## 4. Import the CSV Files

Import the CSV files in the exact order below so all foreign-key constraints succeed:

1. `customers.csv` → `customers`
2. `restaurants.csv` → `restaurants`
3. `orders.csv` → `orders`
4. `riders.csv` → `riders`
5. `deliveries.csv` → `deliveries`

For each table in pgAdmin 4:

1. Right-click the table → **Import/Export Data...**
2. Toggle **Import**.
3. Select the matching `.csv` file.
4. Set **Format** to `csv` and enable **Header**.
5. Verify the column mapping matches the CSV headers, then click **OK**.

## 5. Run Data Checks and Analysis Queries

1. Open [`business_problems_solutions.sql`](./business_problems_solutions.sql) in the Query Tool connected to `food_delivery_db`.
2. Start with the `SELECT` and null-check queries at the top of the file to verify row counts and data completeness.
3. Run each of the 20 business analysis queries individually to inspect the outputs.
   - Note: Queries using `CURRENT_DATE` (Q.1 and Q.6) are relative to today's date; since `orders.csv` spans `2023-01-01` to `2024-01-25`, you may want to substitute a fixed date range when exploring historical results.
