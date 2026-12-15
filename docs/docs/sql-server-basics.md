SQL Server – Basic Database Operations

Overview

Microsoft SQL Server is a relational database management system used to store, manage, and retrieve structured data.

This document demonstrates basic SQL Server knowledge and common database operations relevant to IT support and operational environments.

Core SQL Skills

- Understanding relational databases and tables
- Writing basic SELECT queries
- Filtering records using WHERE
- Sorting results using ORDER BY
- Updating records using UPDATE
- Understanding primary keys and relationships
- Basic awareness of database troubleshooting

Sample SQL Queries

1. Retrieve Records

SELECT *
FROM Customers;

2. Filter Records

SELECT *
FROM Customers
WHERE Status = 'Active';

3. Sort Records

SELECT *
FROM Customers
ORDER BY CreatedDate DESC;

4. Update a Record

UPDATE Customers
SET Status = 'Inactive'
WHERE CustomerID = 1001;

Practical Applications in IT Operations

SQL knowledge can support IT operations through:

- Reviewing application data
- Investigating basic data-related issues
- Understanding database structures
- Supporting troubleshooting activities
- Working with application support teams

Current Skill Level

Basic practical knowledge of SQL Server, including SELECT and UPDATE queries, with a focus on refreshing and improving database skills.

Future Learning Goals

- JOIN operations
- GROUP BY and aggregate functions
- INSERT and DELETE
- Database relationships
- SQL Server Management Studio (SSMS)
- Basic database backup and restore concepts

---

This document is part of a professional IT operations portfolio and uses fictional examples for demonstration purposes.
