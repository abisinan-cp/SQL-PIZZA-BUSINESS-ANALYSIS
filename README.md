# Pizza Place Sales: SQL Business Analysis

A MySQL project that analyses one full year of orders from a pizza restaurant. It covers schema design, data cleaning, 15 business queries (basic, intermediate and advanced) and the insights and recommendations that follow from them.

**Author:** Abisinan | Data Analyst Student, Route Upskill Academy
**Project:** SQL Project, submitted 21 December 2026

---

## Table of Contents
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Schema](#schema)
- [Data Cleaning](#data-cleaning)
- [Queries](#queries)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Tools Used](#tools-used)
- [Acknowledgements](#acknowledgements)

---

## Problem Statement

A pizza restaurant records every order it takes but has not looked at the patterns in that data. This project uses SQL to answer questions such as:

- When are customers ordering (hour, weekday, month)?
- Which sizes, categories and pizzas earn the most?
- How big is a typical order, and what is it worth?
- Where are the opportunities to grow revenue?

## Dataset

- **Source:** Maven Analytics, *Pizza Place Sales* (Data Playground)
  - Maven Analytics Data Playground: https://mavenanalytics.io/data-playground
  - Also available on Kaggle: https://www.kaggle.com/datasets/mysarahmadbhat/pizza-place-sales
- **Period:** 1 January 2015 to 31 December 2015 (358 trading days)
- **Size:** 4 related tables, **48,620 order lines**, 21,350 orders, 32 pizza types in 96 size variants
- **Nature of data:** fictitious restaurant, published by Maven Analytics for practice

| Table | Rows | Description |
|---|---|---|
| `orders` | 21,350 | One row per order: order id, date, time |
| `order_details` | 48,620 | One row per pizza line in an order: pizza, quantity |
| `pizzas` | 96 | Each pizza in each size, with its price |
| `pizza_types` | 32 | Pizza name, category and ingredients |

## Schema

<img width="1520" height="943" alt="er_diagram" src="https://github.com/user-attachments/assets/c76de643-9a87-4856-9a2e-4d2be3383b87" />


```mermaid
erDiagram
    pizza_types ||--o{ pizzas : "comes in sizes"
    pizzas ||--o{ order_details : "is ordered in"
    orders ||--|{ order_details : "contains"

    pizza_types {
        varchar pizza_type_id PK
        varchar name
        varchar pizza_name
        varchar category
        varchar ingredients
    }
    pizzas {
        varchar pizza_id PK
        varchar pizza_type_id FK
        varchar size
        decimal price
    }
    orders {
        int order_id PK
        date order_date
        time order_time
    }
    order_details {
        int order_details_id PK
        int order_id FK
        varchar pizza_id FK
        int quantity
    }
```

</details>

**Constraints used:** primary keys on every table, foreign keys between all related tables, `NOT NULL` on every column, `CHECK` constraints for `price > 0`, `quantity > 0` and valid sizes (`S`, `M`, `L`, `XL`, `XXL`). Revenue is calculated as `quantity * price`.

## Data Cleaning

All cleaning is done in SQL (`cleaning.sql`):

- **Quality checks:** NULLs in key columns, duplicate rows, orphan rows (order lines without an order or pizza), orders with no pizzas, invalid prices and quantities, and the date range. All checks came back clean.
- **Encoding fix:** `pizza_types.csv` was not UTF-8 (a curly quote in an ingredient name). It was converted to UTF-8 before loading.
- **Text cleanup:** spaces trimmed in text columns.
- **Readable names:** menu names carry a "The ... Pizza" wrapper, so a new `pizza_name` column was added (for example, "The Hawaiian Pizza" becomes "Hawaiian").

## Queries

15 queries in `queries.sql`, each with the business question in a comment above it.

| Level | Queries | Concepts |
|---|---|---|
| **Basic** | Q1 to Q6 | Aggregates, `GROUP BY`, `ORDER BY`, `LIMIT`, `JOIN` |
| **Intermediate** | Q7 to Q14 | Multi-table `JOIN`s, `CASE WHEN`, date functions, subqueries (Q7, Q12) |
| **Advanced** | Q15 | Two CTEs and a window function (7-day moving average) |

| # | Business question |
|---|---|
| Q1 | What are total revenue, orders, pizzas sold and average order value? |
| Q2 | What period does the data cover and how many orders per day? |
| Q3 | How many pizza types are in each category? |
| Q4 | What is the price range for each size? |
| Q5 | Which 5 pizzas sell the most? |
| Q6 | What are the 10 biggest orders by number of pizzas? |
| Q7 | Which category earns the most revenue, and what is its share? |
| Q8 | Which size sells and earns the most? |
| Q9 | How do orders and revenue change month by month? |
| Q10 | Which day of the week is busiest? |
| Q11 | Which hours of the day are busiest? |
| Q12 | How are orders split by size (1, 2-3, 4+ pizzas) and what is each group worth? |
| Q13 | How much revenue comes from budget, standard and premium pizzas? |
| Q14 | Do weekends earn more per day than weekdays? |
| Q15 | What are the 10 best days, and how do they compare with their 7-day average? |

## Key Findings

**Overall:** $817,860 revenue from 21,350 orders and 49,574 pizzas, an average order value of $38.31 and about 60 orders per trading day.

1. **Two daily rushes drive the business.** 12-1 PM and 5-7 PM bring about 45% of all orders (9,710 of 21,350). 12 PM is the single busiest hour with 2,520 orders. Orders after 9 PM are under 9% of the total. *(Q11)*
2. **Friday is the busiest day, Sunday the quietest.** Friday has 3,538 orders ($136K) against 2,624 on Sunday, which is 26% fewer. Weekdays earn $2,344 a day while weekends earn $2,138, about 9% less. *(Q10, Q14)*
3. **Large pizzas carry the revenue.** Large brings in $375K (46% of revenue) and sells the most units (18,956). XL and XXL together earn only 1.8% of revenue, and only 28 XXL pizzas were sold all year. *(Q8)*
4. **Bigger orders are worth far more.** Orders of 4 or more pizzas are 18% of orders but 39% of revenue, averaging $83 against $17 for a single pizza. Single-pizza orders are 38% of orders but only 16% of revenue. *(Q12)*
5. **Revenue dips in the autumn and spikes on holidays.** July is the best month ($72.6K) and September and October the weakest (about $64K, roughly 12% below July). The best days are 26-27 November (about $4.4K each, nearly double the average day of $2,285). *(Q9, Q15)*
6. **Sales are spread evenly across the menu.** The four categories each earn 24-27% of revenue (Classic 26.9%, Supreme 25.5%, Chicken 24.0%, Veggie 23.7%). The top five pizzas are close together, from Classic Deluxe (2,453 sold) to Thai Chicken (2,371). Premium pizzas ($20+) bring in 39% of revenue. *(Q5, Q7, Q13)*

## Recommendations

1. **Staff and prepare for the rush.** Put the strongest crew on and pre-prep dough and toppings before 12 PM and 5 PM, the two windows that bring about 45% of orders. Use Friday as the model for planning, since it is the busiest day.
2. **Lift small orders with bundles.** Single-pizza orders are 38% of orders but only 16% of revenue. "Add a second pizza" offers and family bundles that move an order from 1 pizza to 2-3 pizzas would raise its value from about $16.52 to $38.61.
3. **Fill the quiet times.** Run weekend promotions and campaigns for September and October. Weekends earn about 9% less per day, and those two months are about 12% below July. Also review the XL and XXL sizes, which earn only 1.8% of revenue.

## Repository Structure

```
pizza-place-sales-sql-analysis/
├── README.md
├── data/                      # the 4 CSV files (orders, order_details, pizzas, pizza_types)
├── schema.sql                 # creates the database and tables with constraints
├── insert_data.sql            # inserts pizza_types, pizzas and orders
├── insert_order_details.sql   # inserts the 48,620 order lines
├── cleaning.sql               # data quality checks and cleaning
├── queries.sql                # the 15 business queries
└── er_diagram.png             # schema diagram
```

## How to Run

1. Open MySQL Workbench and connect to a local MySQL 8.x server.
2. Run the files in this order (File > Run SQL Script):
   1. `schema.sql`
   2. `insert_data.sql`
   3. `insert_order_details.sql` (ends with a row-count check: 32, 96, 21,350 and 48,620)
   4. `cleaning.sql`
   5. `queries.sql`

## Tools Used

- **MySQL 8.x** and **MySQL Workbench** for the database, cleaning and queries
- **SQL concepts:** joins, aggregates, `CASE WHEN`, subqueries, CTEs, window functions
- **GitHub** for version control
- **PowerPoint** for the presentation

## Acknowledgements

- Dataset: Maven Analytics, *Pizza Place Sales*.
- The README layout was inspired by [thedatanook/Mavens-Pizza-Sales-Insight](https://github.com/thedatanook/Mavens-Pizza-Sales-Insight), another analysis of the same dataset. The queries, findings and recommendations in this repository come from my own SQL analysis.
