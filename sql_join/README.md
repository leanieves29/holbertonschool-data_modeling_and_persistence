# SQL Joins and Relationships

## Project Overview

This project focuses on understanding how SQL tables connect and how to retrieve information from multiple related tables.

Through these exercises, I practiced writing SQL queries to work with books, authors, students, courses, instructors, enrollments, registrations, and assignments.

The goal was to strengthen my understanding of database relationships and learn how to combine, filter, and organize data using SQL.

## Project Information

- **Program:** Holberton School, Full-Stack Software Engineering
- **Topic:** SQL Joins, Relationships, Junction Tables, Subqueries, and Grouping
- **Tools Used:** SQLite 3

## Project Files

| File | Description |
|------|-------------|
| [README.md](README.md) | Overview and documentation of the project |
| [1-books-with-authors.sql](1-books-with-authors.sql) | Retrieve each book with its author |
| [2-authors-with-books.sql](2-authors-with-books.sql) | Retrieve every author, including those without books |
| [3-students-and-courses.sql](3-students-and-courses.sql) | Display students and their enrolled courses |
| [4-courses-and-students.sql](4-courses-and-students.sql) | Display every course, including courses without students |
| [5-students-with-enrollments.sql](5-students-with-enrollments.sql) | Find students with at least one enrollment |
| [6-courses-above-average.sql](6-courses-above-average.sql) | Find courses with more enrollments than average |
| [7-course-enrollment-count.sql](7-course-enrollment-count.sql) | Count enrollments for each course |
| [8-courses-and-instructors.sql](8-courses-and-instructors.sql) | Display each course with its instructor |
| [9-instructors-and-courses.sql](9-instructors-and-courses.sql) | Display every instructor, including those without courses |
| [10-students-and-registered-courses.sql](10-students-and-registered-courses.sql) | Retrieve students and their registered courses |
| [11-course-registration-count.sql](11-course-registration-count.sql) | Count registrations for each course |
| [12-students-with-registrations.sql](12-students-with-registrations.sql) | Find students registered in at least one course |
| [13-courses-above-average-assignments.sql](13-courses-above-average-assignments.sql) | Find courses with more assignments than average |
| [14-courses-and-assignments.sql](14-courses-and-assignments.sql) | Display every course, including those without assignments |
| [15-instructors-with-active-courses.sql](15-instructors-with-active-courses.sql) | Find instructors with at least one registered student |

## Usage

Run these inside `sql_join/`. The databases are provided by the course and are not included in this repository.

Tasks 1 to 7 use `library.db`:

```bash
sqlite3 library.db < 1-books-with-authors.sql
```

Tasks 8 to 15 use `academy.db`:

```bash
sqlite3 academy.db < 8-courses-and-instructors.sql
```

## Key Concepts

### 1. SQL Joins

SQL joins allow me to combine information from different tables using related columns.

I learned that:

- **INNER JOIN** returns records that have matching values in both tables.
- **LEFT JOIN** returns all records from the left table, even when there is no matching record in the right table.

### 2. Database Relationships

I practiced understanding how tables are connected through primary keys and foreign keys.

These relationships make it possible to organize information without repeating the same data unnecessarily.

### 3. Junction Tables

Junction tables help manage many-to-many relationships.

For example, a student can enroll in multiple courses, and a course can have multiple students.

A junction table connects students and courses through their IDs.

### 4. Subqueries

Subqueries allow me to use the result of one SQL query inside another query.

I practiced using them to identify courses with enrollment or assignment counts above the average.

### 5. Grouping and Aggregation

I practiced using:

- **GROUP BY** to organize records into groups.
- **COUNT()** to calculate the number of related records.
- **HAVING** to filter grouped results.
- **AVG()** to calculate average values.
- **DISTINCT** to remove duplicate values from query results.

These operations help transform database records into useful summaries.

## What I Learned

This project helped me understand that SQL is not only about retrieving information from one table.

Real databases often store related information across multiple tables.

By using joins, I can connect those tables and answer more complex questions.

I also learned the importance of choosing the correct join.

For example, INNER JOIN is useful when I only need matching records, while LEFT JOIN is useful when I need to include records that do not have a match.

Working with grouping and subqueries helped me understand how SQL can summarize information and compare results.

## Author

**Lea** · [GitHub: leanieves29](https://github.com/leanieves29)

Holberton School · Full-Stack Software Engineering
