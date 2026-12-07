
# Data_Digger - MySQL Database Project

## 📌 Project Overview

Data_Digger is a beginner-friendly MySQL database project designed to manage customers, orders, products, and order details.

This project demonstrates basic SQL operations, including database creation, table creation, inserting records, updating data, deleting records, filtering, sorting, and aggregate functions.

## 🗄️ Database Name

`Data_Digger`

## 📊 Database Tables

This database contains four tables:

### 1. CUSTOMERS

Stores customer information.

| Column | Data Type | Description |
|---|---|---|
| C_ID | INTEGER | Primary Key, Auto Increment |
| NAME | VARCHAR(20) | Customer Name |
| EMAIL | VARCHAR(50) | Customer Email |
| ADDRESS | VARCHAR(100) | Customer Address |

### 2. ORDERS

Stores customer order information.

| Column | Data Type | Description |
|---|---|---|
| O_ID | INTEGER | Primary Key, Auto Increment |
| C_ID | INTEGER | Foreign Key |
| ORDER_DATE | DATE | Order Date |
| TOTAL_AMOUNT | INTEGER | Total Order Amount |

### 3. PRODUCTS

Stores product information.

| Column | Data Type | Description |
|---|---|---|
| P_ID | INTEGER | Primary Key, Auto Increment |
| P_NAME | VARCHAR(20) | Product Name |
| PRICE | INTEGER | Product Price |
| STOCK | INTEGER | Available Stock |

### 4. ORDER_DETAILS

Stores individual product details for each order.

| Column | Data Type | Description |
|---|---|---|
| Od_ID | INTEGER | Primary Key, Auto Increment |
| O_ID | INTEGER | Order ID |
| P_ID | INTEGER | Product ID |
| QUANTITY | INTEGER | Product Quantity |
| SUB_TOTAL | INTEGER | Subtotal Amount |

## 🔗 Database Relationships

- CUSTOMERS → ORDERS
- ORDERS → ORDER_DETAILS
- PRODUCTS → ORDER_DETAILS

Relationships are maintained using primary keys and foreign keys.

## ⚙️ SQL Concepts Used

### Database Operations
- CREATE DATABASE
- USE DATABASE
- CREATE TABLE

### Data Manipulation Language (DML)
- INSERT
- UPDATE
- DELETE

### Data Query Language (DQL)
- SELECT
- WHERE
- BETWEEN
- ORDER BY

### Aggregate Functions
- MAX()
- MIN()
- AVG()
- SUM()
- COUNT()

### Grouping and Filtering
- GROUP BY
- HAVING
- LIMIT

### Constraints
- PRIMARY KEY
- FOREIGN KEY
- NOT NULL
- AUTO_INCREMENT

## 💻 Sample SQL Queries

### 1. Display All Customers

```sql
SELECT * FROM CUSTOMERS;
```

### 2. Find Customer by Name

```sql
SELECT *
FROM CUSTOMERS
WHERE NAME = 'Alice';
```

### 3. Display Orders Between Dates

```sql
SELECT *
FROM ORDERS
WHERE ORDER_DATE BETWEEN '2026-11-01' AND '2026-11-30';
```

### 4. Find Maximum Order Amount

```sql
SELECT MAX(TOTAL_AMOUNT) AS MAXIMUM_AMOUNT
FROM ORDERS;
```

### 5. Find Average Order Amount

```sql
SELECT AVG(TOTAL_AMOUNT) AS AVERAGE_AMOUNT
FROM ORDERS;
```

### 6. Display Products in Descending Price Order

```sql
SELECT *
FROM PRODUCTS
ORDER BY PRICE DESC;
```

### 7. Calculate Total Revenue

```sql
SELECT SUM(SUB_TOTAL) AS TOTAL_REVENUE
FROM ORDER_DETAILS;
```

### 8. Find Total Quantity of a Product

```sql
SELECT P_ID, SUM(QUANTITY) AS TOTAL_QUANTITY
FROM ORDER_DETAILS
WHERE P_ID = 203
GROUP BY P_ID;
```

## 🛠️ Technologies Used

- MySQL
- SQL
- MySQL Workbench (Optional)

## 🚀 How to Run the Project

1. Install MySQL Server on your system.
2. Open MySQL Workbench or MySQL Command Line.
3. Create a new SQL query.
4. Copy the SQL commands from the project.
5. Execute the SQL script.
6. Use the following command to access the database:

```sql
USE Data_Digger;
```

Data_Digger/
│
├── README.md
└── Data_Digger.sql
└── output.txt

![📸 Project Output](output.txt)

7. Run SELECT queries to view the records.

## 🎯 Learning Objectives

- Understand relational database concepts.
- Learn how to create and manage tables.
- Practice CRUD operations.
- Understand primary and foreign keys.
- Work with aggregate functions.
- Learn data filtering and sorting.
- Practice SQL queries using real-world examples.

## 👨‍💻 Author

**Data_Digger Project**

A beginner-level SQL database project created for learning and practicing MySQL concepts.

## 📄 License

This project is open for educational and learning purposes.
