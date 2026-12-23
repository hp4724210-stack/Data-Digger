 
# 🗄️ SQL CUSTOMER & ORDER MANAGEMENT SYSTEM

<p align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E40AF,100:38BDF8&height=200&section=header&text=SQL%20DATABASE%20PROJECT&fontSize=35&fontColor=FFFFFF&animation=fadeIn&fontAlignY=35&desc=Customer%20%7C%20Orders%20%7C%20Products%20%7C%20Analytics&descAlignY=55&descSize=15" />

</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL-Database-blue?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-Compatible-orange?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Project-Database%20Management-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-purple?style=for-the-badge" />
</p>

---

## 📌 About The Project

The **SQL Customer & Order Management System** is a database management project designed to store, organize, update, delete, and analyze customer, order, and product information.

This project demonstrates practical SQL concepts using four interconnected database tables.

It helps understand how real-world business databases manage customer records, orders, products, and order details.

## 🎯 Project Objectives

- Create and manage relational database tables.
- Store customer information.
- Maintain customer order records.
- Manage product prices and stock.
- Connect tables using Primary Keys and Foreign Keys.
- Perform CRUD operations.
- Analyze data using SQL aggregate functions.
- Retrieve information using filtering and sorting.

## 🗂️ Database Structure

This project contains **4 Main Tables**:

| Table Name | Description |
|---|---|
| Customers | Stores customer information |
| Orders | Stores customer order information |
| Products | Stores product details and stock |
| OrderDetails | Stores individual order product details |

## 🏗️ Database Relationship

```text
          CUSTOMERS
              |
              | 1 : Many
              |
            ORDERS
              |
              | 1 : Many
              |
         ORDERDETAILS
              |
              | Many : 1
              |
           PRODUCTS
```

### Table Relationships

- Customers → Orders
- Orders → OrderDetails
- Products → OrderDetails

## 📋 SQL Concepts Used

### 1. Database & Table Creation
- CREATE DATABASE
- CREATE TABLE
- INT
- VARCHAR
- DECIMAL
- DATE

### 2. Constraints
- PRIMARY KEY
- FOREIGN KEY

### 3. CRUD Operations
- INSERT INTO
- SELECT
- UPDATE
- DELETE

### 4. Filtering & Sorting
- WHERE
- BETWEEN
- ORDER BY
- LIMIT
- CURRENT_DATE
- INTERVAL

### 5. Aggregate Functions
- COUNT()
- SUM()
- AVG()
- MAX()
- MIN()

### 6. Grouping
- GROUP BY
- ORDER BY

## 📊 Project Features

| Feature | Description |
|---|---|
| Customer Management | Add, update and delete customers |
| Order Management | Store and manage orders |
| Product Management | Manage prices and stock |
| Order Details | Track product quantities and subtotals |
| Price Analysis | Find highest and lowest prices |
| Sales Analysis | Calculate total and average order amounts |
| Stock Management | Identify products with zero stock |
| Data Filtering | Search records using conditions |

## 💻 SQL Query Examples

**1. Display All Customers**
```sql
SELECT * FROM Customers;
```

**2. Find Customers Named Alice**
```sql
SELECT * FROM Customers
WHERE Name = 'Alice';
```

**3. Display Orders of Customer 101**
```sql
SELECT * FROM Orders
WHERE Customer_id = 101;
```

**4. Display Products by Highest Price**
```sql
SELECT * FROM Products
ORDER BY Price DESC;
```

**5. Find Maximum Product Price**
```sql
SELECT MAX(Price) AS MostExpensive
FROM Products;
```

**6. Calculate Order Statistics**
```sql
SELECT
    MAX(Total_amount) AS HighestAmount,
    MIN(Total_amount) AS LowestAmount,
    AVG(Total_amount) AS AverageAmount
FROM Orders;
```

**7. Find Top 3 Best-Selling Products**
```sql
SELECT Product_id,
       SUM(Quantity) AS TotalQty
FROM OrderDetails
GROUP BY Product_id
ORDER BY TotalQty DESC
LIMIT 3;
```

## 📁 Project Structure

```text
SQL-Customer-Order-Management/
│
├── Customers.sql
├── Orders.sql
├── Products.sql
├── OrderDetails.sql
│
└── README.md
```

## 🛠️ Technologies Used

- SQL
- MySQL
- XAMPP
- phpMyAdmin

## 🎓 Learning Outcomes

After completing this project, I learned:

- How relational databases work.
- How to create and manage multiple tables.
- How to establish relationships between tables.
- How to perform CRUD operations.
- How to use SQL aggregate functions.
- How to filter, sort and group database records.
- How to manage business-related database information.

## 🚀 Future Improvements

- Add Customer Order Reports.
- Implement JOIN operations.
- Add Sales and Revenue Analysis.
- Create an Inventory Management System.
- Add Stored Procedures and Views.
- Build a Web-Based Database Management Interface.


<a href="https://drive.google.com/file/d/1OCQhAmlg_yz5jI001St4HeDnYeGchNYj/view?usp=sharing" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/▶-Watch%20Demo%20Video-181717?style=for-the-badge&logo=github&logoColor=white" alt="Watch Demo Video" />
</a>

## 👨‍💻 Author

**Harshil Patel**

🎓 Diploma in Information Technology  
💻 Interested in AI/ML, Python, SQL & Data Analytics

<p align="center">
  <b>⭐ If you like this project, don't forget to star the repository!</b>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,50:1E40AF,100:0F172A&height=100&section=footer" />
</p>
