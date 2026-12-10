# SQL Subqueries: Worked Examples

Notes and runnable examples on **SQL subqueries**, using a model-car retailer database (`data.sqlite`) queried from Python with `sqlite3` and pandas.

## Patterns covered

| Pattern | Example in the notebook |
|---|---|
| Replace a `JOIN` with `WHERE … IN (subquery)` | US-based employees, via the offices table |
| Filter on an aggregate computed in a subquery | Employees in offices with 5+ staff (`GROUP BY … HAVING`) |
| Aggregate over an aggregate (subquery in `FROM`) | Average of each customer's average payment (\$31,490) |
| Match keys with different names across tables | `employeeNumber IN (SELECT salesRepEmployeeNumber …)` |

## Quick reference

```sql
-- Subquery as a filter
SELECT lastName, firstName
FROM employees
WHERE officeCode IN (SELECT officeCode FROM offices WHERE country = 'USA');

-- Subquery as a derived table
SELECT AVG(customerAvgPayment)
FROM (SELECT AVG(amount) AS customerAvgPayment
      FROM payments GROUP BY customerNumber);
```

See also [dsc-sql-subqueries-lab](https://github.com/Love-Reen/dsc-sql-subqueries-lab), which applies these patterns to harder questions.

*Flatiron School / Moringa School SQL lesson (code-along).*
