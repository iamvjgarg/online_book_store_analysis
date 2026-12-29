# 📚 Online Bookstore Data Analysis – SQL

## 📌 Project Overview
A MySQL project that analyses an online bookstore's books, customers and orders. It answers 20 business questions about sales, customers, revenue and stock.

## 🗂️ Dataset
Three CSV files with 500 rows each. Orders run from December 2022 to December 2024.

| Table | Description | Key columns |
|---|---|---|
| `Books` | Book details, price and stock | `Book_ID` (primary key) |
| `Customers` | Customer contact details and location | `Customer_ID` (primary key) |
| `Orders` | Order date, quantity and amount | `Order_ID` (primary key), `Customer_ID` and `Book_ID` (foreign keys) |

> The data appears to be computer-generated sample data, so the findings show the analysis method and do not describe a real business.

## 🔍 Key Findings
- **Revenue:** total revenue is **$75,628.66** from 500 orders.
- **Bestselling genre:** Mystery sold the most copies (**504**), followed by Science Fiction (447) and Fantasy (446). Fiction sold the fewest (225).
- **Most ordered books:** **7 books tie** for first place, with 4 orders each.
- **Repeat customers:** **139 customers** placed at least 2 orders.
- **Top customer:** Kim Turner spent the most, at **$1,398.90**.
- **Stock shortage:** **30 books** have more copies ordered than in stock. The largest gap is *Pre-emptive intangible adapter*, which is short by 18 copies.
- **Out of stock:** **5 books** are listed with 0 stock.

## 💡 Recommendations
- Restock the 30 books where orders are higher than stock, starting with the largest gaps.
- Check stock before accepting an order, so that books are not oversold.
- Consider a loyalty offer for the 139 repeat customers.

## 📊 Questions Answered

**Basic queries** – `OnlineBookStoreBasic.sql`
1. All books in the Fiction genre
2. Books published after 1950
3. Customers from Canada
4. Orders placed in November 2023
5. Total stock of books
6. Most expensive book
7. Customers who ordered more than 1 book
8. Orders above $20
9. All available genres
10. Books with the lowest stock
11. Total revenue

**Advanced queries** – `OnlineBookStoreAdvanced.sql`
1. Total books sold in each genre
2. Average price of Fantasy books
3. Customers with at least 2 orders
4. Most frequently ordered books, including ties
5. Top 3 most expensive Fantasy books
6. Total books sold by each author
7. Cities where customers spent over $30 in total
8. Customer who spent the most
9. Stock remaining after all orders

## 🛠️ Tools and Skills
- MySQL and MySQL Workbench
- Database design with primary and foreign keys
- Filtering and sorting
- Joins (`JOIN`, `LEFT JOIN`)
- Aggregate functions with `GROUP BY` and `HAVING`
- Subqueries
- Handling missing values with `COALESCE`

## ▶️ How to Run
1. Open `OnlineBookStoreBasic.sql` in MySQL Workbench and run the `CREATE DATABASE`, `USE` and `CREATE TABLE` statements.
2. Import the CSV files into the matching tables in this order: `Books.csv`, `Customers.csv`, `Orders.csv`. Orders must be last because it depends on the other two tables.
3. Run the remaining queries in `OnlineBookStoreBasic.sql`.
4. Run `OnlineBookStoreAdvanced.sql`.

## 📁 Files
| File | Purpose |
|---|---|
| `Books.csv`, `Customers.csv`, `Orders.csv` | Source data |
| `OnlineBookStoreBasic.sql` | Database setup and 11 basic queries |
| `OnlineBookStoreAdvanced.sql` | 9 advanced queries |
