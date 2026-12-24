# SQL CRUD Operations

## Project Overview

This project focuses on understanding how to create, manage, and retrieve information from a database using SQL.

Through these exercises, I practiced working with a `books` table by inserting records, retrieving information, updating existing data, and deleting records based on specific conditions.

I also explored how to filter, sort, group, and summarize data using SQL queries.

The goal was to strengthen my understanding of CRUD operations and learn how to manage database records efficiently.

## Project Information

- **Program:** Holberton School, Full-Stack Software Engineering
- **Topic:** SQL CRUD Operations, Filtering, Sorting, Aggregation, and Grouping
- **Tools Used:** SQLite 3

## Project Files

| File | Description |
|------|-------------|
| [README.md](README.md) | Overview and documentation of the project |
| [0-create_table.sql](0-create_table.sql) | Create the `books` table with a primary key and required columns |
| [1-insert_data.sql](1-insert_data.sql) | Insert five books into the table |
| [2-select_all.sql](2-select_all.sql) | Retrieve all columns and records |
| [3-select_columns.sql](3-select_columns.sql) | Retrieve book titles and prices |
| [4-filter_by_genre.sql](4-filter_by_genre.sql) | Display titles and authors of Tech books |
| [4-filter_by_price.sql](4-filter_by_price.sql) | Find books priced above 20 |
| [4-filter_with_and.sql](4-filter_with_and.sql) | Find Tech books priced above 30 |
| [4-filter_with_or.sql](4-filter_with_or.sql) | Find Fantasy books or books priced below 10 |
| [5-update_by_id.sql](5-update_by_id.sql) | Update the price of the book with ID 3 |
| [5-update_by_condition.sql](5-update_by_condition.sql) | Increase stock by 5 for books published before 2000 |
| [5-update_with_and.sql](5-update_with_and.sql) | Apply a 10% discount to Tech books with more than 5 in stock |
| [6-delete_by_id.sql](6-delete_by_id.sql) | Delete the book with ID 8 |
| [6-delete_by_condition.sql](6-delete_by_condition.sql) | Delete books with no stock |
| [6-delete_with_and.sql](6-delete_with_and.sql) | Delete books published before 1950 and priced below 9 |
| [7-order_by_price_asc.sql](7-order_by_price_asc.sql) | Sort books from cheapest to most expensive |
| [7-order_by_year_desc.sql](7-order_by_year_desc.sql) | Sort books from newest to oldest |
| [7-limit_results.sql](7-limit_results.sql) | Retrieve the three cheapest books |
| [7-order_and_limit.sql](7-order_and_limit.sql) | Retrieve the five books with the highest stock |
| [8-count_books.sql](8-count_books.sql) | Count the total number of books |
| [8-average_price.sql](8-average_price.sql) | Calculate the average book price |
| [8-max_stock.sql](8-max_stock.sql) | Find the highest stock value |
| [8-total_stock.sql](8-total_stock.sql) | Calculate the total number of units in stock |
| [8-min_price.sql](8-min_price.sql) | Find the lowest book price |
| [9-count_by_genre.sql](9-count_by_genre.sql) | Count books in each genre |
| [9-average_price_by_genre.sql](9-average_price_by_genre.sql) | Calculate the average price per genre |
| [9-total_stock_by_genre.sql](9-total_stock_by_genre.sql) | Calculate total stock per genre |
| [9-count_by_author.sql](9-count_by_author.sql) | Count books written by each author |
| [10-select_tech_books.sql](10-select_tech_books.sql) | Find Tech books published in 2000 or later |
| [10-increase_stock.sql](10-increase_stock.sql) | Increase stock by 3 for books with fewer than 5 units |
| [10-delete_zero_stock.sql](10-delete_zero_stock.sql) | Remove books that are out of stock |
| [10-cheapest_available.sql](10-cheapest_available.sql) | Retrieve the four cheapest books currently in stock |
| [10-stock_by_genre.sql](10-stock_by_genre.sql) | Calculate total stock per genre |
| [10-average_price_by_genre.sql](10-average_price_by_genre.sql) | Calculate average book price per genre |

## Usage

Run these commands inside the directory containing the SQL files.

The exercises use SQLite 3 and a database containing the `books` table.

### 1. Create the Database and Table

Create a SQLite database and execute the table creation script:

```bash
sqlite3 books.db < 0-create_table.sql
```

This creates the `books.db` database and its `books` table.

### 2. Insert Sample Data

Add the initial book records:

```bash
sqlite3 books.db < 1-insert_data.sql
```

### 3. Retrieve Data

Run a SELECT query to display the records:

```bash
sqlite3 -header -column books.db < 2-select_all.sql
```

### 4. Execute Other SQL Files

You can run individual queries using the same structure:

```bash
sqlite3 -header -column books.db < 4-filter_by_genre.sql
```

For queries that modify or delete records:

```bash
sqlite3 books.db < 5-update_by_id.sql
```

**Note:** UPDATE and DELETE statements modify the database. Run these exercises carefully because later queries may return different results after records have been changed or removed.

Tasks 4 to 10 were written for a `books_dataset.db` file provided by the course, which is not included here. With only the five sample books, some queries return different results or change nothing.

## Key Concepts

### 1. CRUD Operations

CRUD represents the four main operations used to manage database records.

I practiced using:

- **CREATE:** Add new records using `INSERT INTO`.
- **READ:** Retrieve information using `SELECT`.
- **UPDATE:** Modify existing records using `UPDATE`.
- **DELETE:** Remove records using `DELETE`.

I also used `CREATE TABLE` to build the table that stores these records.

These operations form the foundation of working with relational databases.

### 2. Filtering Data

Filtering allows me to retrieve specific records instead of displaying everything stored in a table.

I practiced using:

- **WHERE** to filter records based on conditions.
- **AND** to require multiple conditions to be true.
- **OR** to retrieve records when at least one condition is true.
- **Comparison operators** such as `=`, `>`, `<`, and `>=`.

For example, I used filtering to find Tech books above a certain price or books published during a specific period.

### 3. Updating and Deleting Records

I practiced modifying and removing database records based on specific conditions.

Using `UPDATE`, I changed book prices and stock quantities.

Using `DELETE`, I removed records that matched certain requirements.

I learned that the `WHERE` clause is especially important because it determines which records will be affected.

Without the correct conditions, an UPDATE or DELETE statement can modify or remove more records than intended.

### 4. Sorting and Limiting Results

Sorting allows me to organize query results in a specific order.

I practiced using:

- **ORDER BY** to sort records.
- **ASC** to sort values from lowest to highest.
- **DESC** to sort values from highest to lowest.
- **LIMIT** to restrict the number of returned records.

These operations helped me retrieve information such as the cheapest books, newest publications, and books with the highest stock.

### 5. Aggregate Functions

Aggregate functions allow me to summarize information stored in a table.

I practiced using:

- **COUNT()** to count records.
- **AVG()** to calculate average values.
- **MAX()** to find the highest value.
- **MIN()** to find the lowest value.
- **SUM()** to calculate totals.

These functions helped me analyze book prices, inventory quantities, and the total number of records.

### 6. Grouping Data

Grouping allows me to organize records based on shared values.

I practiced using:

- **GROUP BY** to organize records into categories.
- **COUNT()** with GROUP BY to count books per genre or author.
- **AVG()** with GROUP BY to calculate average prices per genre.
- **SUM()** with GROUP BY to calculate total stock per genre.

This helped me understand how SQL can summarize information across different categories.

## What I Learned

This project helped me understand how SQL is used to manage information throughout the lifecycle of a database record.

I learned that creating a table is only the beginning. Once the structure exists, I can insert information, retrieve specific records, update values, and remove records when necessary.

One important lesson was understanding how the `WHERE` clause controls which records are affected by a query.

For example, when updating stock or changing prices, I need to make sure the conditions match the intended records.

I also learned how sorting and limiting results can make information easier to analyze.

Using aggregate functions helped me move beyond retrieving individual records and start answering questions about the data as a whole.

For example, instead of looking at every book individually, I can calculate the average price, total inventory, or number of books in each genre.

Overall, this project strengthened my understanding of SQL CRUD operations and how to organize, manage, and analyze database information.

## Author

**Lea** · [GitHub: leanieves29](https://github.com/leanieves29)

Holberton School · Full-Stack Software Engineering
