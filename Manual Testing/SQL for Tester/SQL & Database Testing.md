---
sort: 2
navTitle: SQL & Database Testing
---

# SQL & Database Testing

## 1. Why do testers need SQL?

SQL lets testers verify that application actions are saved correctly,
validate relationships and constraints, inspect backend state, and diagnose
data-related defects.

## 2. How do you retrieve all records from a table?

Use `SELECT * FROM table_name;`. In real testing, I limit results and select
only needed columns to avoid reading or exposing sensitive data.

## 3. How do you filter records?

Use `SELECT * FROM Orders WHERE Status = 'Shipped';`. WHERE applies conditions
and helps isolate records related to a test.

## 4. How do you count records?

Use `SELECT COUNT(*) FROM Orders;`. COUNT verifies record totals after create,
delete, or import operations.

## 5. How do you join two tables?

For example:

```sql
SELECT o.OrderID, c.Name
FROM Orders o
JOIN Customers c ON o.CustomerID = c.CustomerID;
```

Joins verify relationships and data shown to users.

## 6. What is the difference between INNER JOIN and LEFT JOIN?

INNER JOIN returns matching records from both tables. LEFT JOIN returns every
record from the left table and matching records from the right table, with NULL
when no match exists.

## 7. How do you verify an inserted record?

Identify the unique record with an expected ID or safe test identifier, then
query the table and compare required fields, defaults, timestamps, and related
records.

## 8. How do you verify an updated record?

Before executing the update, record the original values. After the action, query
the record and confirm only intended fields changed.

## 9. How do you verify a deleted record?

Check whether the application performs a hard delete or soft delete. I verify
the record's state, referential constraints, and any audit or history record.

## 10. What is referential integrity?

Referential integrity ensures relationships between tables remain valid.
Foreign keys usually prevent a record being inserted with an invalid parent or
deleted while dependent records rely on it.
