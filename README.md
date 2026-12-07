Data Digger – MySQL Database Project
1. Project Overview

Project Name: Data_Digger
Database: MySQL
Description: Data Digger is a simple database management project created using MySQL. It manages customer information, orders, products, and order details.

This project demonstrates basic SQL operations such as:

CREATE DATABASE
CREATE TABLE
INSERT
SELECT
UPDATE
DELETE
WHERE
BETWEEN
ORDER BY
GROUP BY
HAVING
Aggregate Functions (MAX, MIN, AVG, SUM, COUNT)
Primary Key and Foreign Key

2. Create Database
CREATE DATABASE Data_Digger;
USE Data_Digger;

3. Create CUSTOMERS Table
sql
CREATE TABLE CUSTOMERS(
    C_ID INTEGER AUTO_INCREMENT PRIMARY KEY,
    NAME VARCHAR(20) NOT NULL,
    EMAIL VARCHAR(50) NOT NULL,
    ADDRESS VARCHAR(100) NOT NULL
);
Insert Customer Records

sql
INSERT INTO CUSTOMERS (C_ID, NAME, EMAIL, ADDRESS)
VALUES
(1, "Siya", "siya@gmail.com", "rajkot"),
(2, "Rajeshvari", "rajeshvari@gmail.com", "jamnagar"),
(3, "Gautam", "gautam@gmail.com", "mumbai"),
(4, "Mannya", "mannya@gmail.com", "morkanda"),
(5, "alpa", "alpa@gmail.com", "navanagna"),
(6, "Alice", "alice@gmail.com", "kolkata");
Display All Customers

sql
SELECT * FROM CUSTOMERS;
Update Customer Address

sql
UPDATE CUSTOMERS
SET ADDRESS = "surat"
WHERE C_ID = 1;
Delete Customer

sql
DELETE FROM CUSTOMERS
WHERE C_ID = 1;
Search Customer by Name

sql
SELECT * FROM CUSTOMERS
WHERE NAME = "Alice";

4. Create ORDERS Table
sql
CREATE TABLE ORDERS(
    O_ID INTEGER AUTO_INCREMENT PRIMARY KEY,
    C_ID INTEGER,
    ORDER_DATE DATE NOT NULL,
    TOTAL_AMOUNT INTEGER NOT NULL,
    FOREIGN KEY (C_ID) REFERENCES CUSTOMERS(C_ID)
);
Insert Order Records

sql
INSERT INTO ORDERS(O_ID, C_ID, ORDER_DATE, TOTAL_AMOUNT)
VALUES
(101, 2, "2026-11-16", 60000),
(102, 3, "2026-11-20", 45000),
(103, 4, "2026-11-23", 50000),
(104, 5, "2026-11-25", 75000),
(105, 6, "2026-11-10", 90000);
Display All Orders

sql
SELECT * FROM ORDERS;
Update Order Amount

sql
UPDATE ORDERS
SET TOTAL_AMOUNT = 60000
WHERE O_ID = 102;
Delete Order

sql
DELETE FROM ORDERS
WHERE O_ID = 103;
Find Orders Between Two Dates

sql
SELECT * FROM ORDERS
WHERE ORDER_DATE BETWEEN "2026-11-01" AND "2026-11-30";
Find Maximum Order Amount

sql
SELECT MAX(TOTAL_AMOUNT) AS MAXIMUM_AMOUNT
FROM ORDERS;
Find Minimum Order Amount

sql
SELECT MIN(TOTAL_AMOUNT) AS MINIMUM_AMOUNT
FROM ORDERS;
Find Average Order Amount

sql
SELECT AVG(TOTAL_AMOUNT) AS AVERAGE_AMOUNT
FROM ORDERS;

5. Create PRODUCTS Table
sql
CREATE TABLE PRODUCTS(
    P_ID INTEGER AUTO_INCREMENT PRIMARY KEY,
    P_NAME VARCHAR(20) NOT NULL,
    PRICE INTEGER NOT NULL,
    STOCK INTEGER NOT NULL
);

Insert Product Records

sql
INSERT INTO PRODUCTS(P_ID, P_NAME, PRICE, STOCK)
VALUES
(201, "RING", 500, 10),
(202, "NEKLESH", 1000, 5),
(203, "WATCH", 2500, 6),
(204, "PAYAL", 1200, 0),
(205, "EARRINGS", 700, 2);
Display All Products

sql
SELECT * FROM PRODUCTS;
Sort Products by Price (Descending)

sql
SELECT * FROM PRODUCTS
ORDER BY PRICE DESC;
Update Product Price

sql
UPDATE PRODUCTS
SET PRICE = 1500
WHERE P_ID = 204;
Delete Products with Zero Stock

sql
DELETE FROM PRODUCTS
WHERE STOCK = 0;
Find Products Within a Price Range

sql
SELECT * FROM PRODUCTS
WHERE PRICE BETWEEN 500 AND 2000;
Find Maximum Price Product

sql
SELECT P_NAME, MAX(PRICE) AS MAXIMUM_PRICE
FROM PRODUCTS
GROUP BY P_NAME;
Find Minimum Price Product

sql
SELECT P_NAME, MIN(PRICE) AS MINIMUM_PRICE
FROM PRODUCTS
GROUP BY P_NAME;

6. Create ORDER_DETAILS Table
sql
CREATE TABLE ORDER_DETAILS(
    Od_ID INTEGER AUTO_INCREMENT PRIMARY KEY,
    O_ID INTEGER,
    P_ID INTEGER,
    QUANTITY INTEGER NOT NULL,
    SUB_TOTAL INTEGER NOT NULL
);
Insert Order Details

sql
INSERT INTO ORDER_DETAILS(Od_ID, O_ID, P_ID, QUANTITY, SUB_TOTAL)
VALUES
(301, 101, 201, 1, 10000),
(302, 102, 202, 2, 5000),
(303, 104, 203, 3, 60000),
(304, 105, 205, 4, 80000);
Display Order Details

sql
SELECT * FROM ORDER_DETAILS;
Calculate Total Revenue

sql
SELECT SUM(SUB_TOTAL) AS TOTAL_REVENUE
FROM ORDER_DETAILS;
Output: 155000

Find Top 3 Product Records by Maximum Subtotal

sql
SELECT P_ID, MAX(SUB_TOTAL) AS TOP3
FROM ORDER_DETAILS
GROUP BY P_ID
HAVING MAX(SUB_TOTAL)
LIMIT 3;
Count Order Details for Product ID 203

sql
SELECT P_ID, COUNT(*) AS QUANTITY
FROM ORDER_DETAILS
WHERE P_ID = 203;

7. Database Tables Summary
Table Name	Description
CUSTOMERS	Stores customer information
ORDERS	Stores customer order information
PRODUCTS	Stores product information
ORDER_DETAILS	Stores individual order details

8. Relationships
CUSTOMERS and ORDERS: Connected through C_ID.
ORDERS and ORDER_DETAILS: Connected through O_ID logically.
PRODUCTS and ORDER_DETAILS: Connected through P_ID logically.

9. Important SQL Concepts Used
SQL Concept	Purpose
CREATE	Creates database and tables
INSERT	Adds records
SELECT	Retrieves records
UPDATE	Modifies existing records
DELETE	Removes records
WHERE	Filters records
BETWEEN	Filters a range
ORDER BY	Sorts records
GROUP BY	Groups records
HAVING	Filters grouped results
MAX()	Finds maximum value
MIN()	Finds minimum value
AVG()	Calculates average
SUM()	Calculates total
COUNT()	Counts records

10. Conclusion
The Data_Digger project demonstrates the fundamental concepts of MySQL database management. It provides practical experience in creating databases, managing multiple tables, inserting and modifying records, filtering data, and using aggregate functions.

This project helps beginners understand relational databases and develop essential SQL skills.

Important corrections in your original SQL
I noticed a few things worth correcting:

UPDATE ORDERS WHERE O_ID = 2 matched zero rows because your order IDs are 101–105. Use O_ID = 102 if that is the intended record.

Your ORDER_DETAILS table should ideally have foreign keys referencing ORDERS(O_ID) and PRODUCTS(P_ID).

Your TOP3 query currently returns the first three product groups, not necessarily the top three subtotals. Better:


sql
SELECT P_ID, MAX(SUB_TOTAL) AS TOP3
FROM ORDER_DETAILS
GROUP BY P_ID
ORDER BY TOP3 DESC
LIMIT 3;
4. Your COUNT(*) query should ideally use GROUP BY P_ID or simply select COUNT(*) when counting one product.

Save the document as README.md in your project folder.



