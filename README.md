# 🍕 Pizza Hut Sales Analysis using SQL

A SQL project that analyzes pizza sales data to answer common business questions about orders, revenue, popular pizzas, and customer ordering patterns.

## 📌 Project Overview

This project uses **MySQL** to explore a pizza store's sales database. The queries cover basic aggregations, multi-table joins, grouping, subqueries, and time-based analysis to extract useful business insights.

## 🗂️ Database Schema

The database has 4 tables:

| Table | Key Columns | Description |
|-------|-------------|-------------|
| `orders` | `order_id`, `order_date`, `order_time` | One row per order placed |
| `orders_details` | `order_details_id`, `order_id`, `pizza_id`, `quantity` | Items inside each order |
| `pizzas` | `pizza_id`, `pizza_type_id`, `size`, `price` | Pizza variants with size and price |
| `pizza_types` | `pizza_type_id`, `name`, `category` | Pizza names and categories |

**Relationships**

```
orders (order_id) ──< orders_details (order_id)
orders_details (pizza_id) >── pizzas (pizza_id)
pizzas (pizza_type_id) >── pizza_types (pizza_type_id)
```

## ❓ Questions Answered

1. Total number of orders placed
2. Total revenue generated from pizza sales
3. Highest-priced pizza
4. Most common pizza size ordered
5. Top 5 most ordered pizza types with quantities
6. Total quantity ordered for each pizza category
7. Distribution of orders by hour of the day
8. Category-wise distribution of pizzas
9. Average number of pizzas ordered per day
10. Top 3 pizza types by revenue

## 🛠️ SQL Concepts Used

- `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`
- Aggregate functions: `COUNT()`, `SUM()`, `AVG()`, `ROUND()`
- `INNER JOIN` across 2–3 tables
- `GROUP BY`
- Subqueries (derived tables)
- Date/time function: `HOUR()`

## 🚀 How to Run

1. Install **MySQL** and MySQL Workbench (or any MySQL client).
2. Create a database and import the 4 tables (`orders`, `orders_details`, `pizzas`, `pizza_types`) from the dataset CSV files.
3. Open `pizzaHut.sql` in your SQL client.
4. Run the queries one by one and check the output.

## 📁 Repository Structure

```
├── pizzaHut.sql    # All SQL queries
└── README.md       # Project documentation
```

## 💡 Key Insights You Can Get

- Which pizza sizes and categories sell the most
- Best-selling pizzas by quantity and by revenue
- Peak ordering hours of the day
- Daily average demand, useful for inventory planning
