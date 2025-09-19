# 04 Joining Data in SQL
### 1. INNER JOIN
- Returns only records with matching keys in both tables.
- Adds columns from the second table to the first.
- Syntax:  
  `SELECT * FROM table1 INNER JOIN table2 ON table1.id = table2.id;`

### 2. OUTER JOINS
- **LEFT JOIN**: All records from left table + matching records from right table; unmatched right table fields = NULL.
- **RIGHT JOIN**: All records from right table + matching records from left table; unmatched left table fields = NULL.
- **FULL JOIN**: All records from both tables; unmatched fields = NULL.
- **CROSS JOIN**: All possible combinations of two tables.
- **SELF JOIN**: A table joined with itself; requires aliasing to differentiate left and right copies.

### 3. Set Theory Operations
- **UNION**: Combines two tables, removes duplicates.
- **UNION ALL**: Combines two tables, keeps duplicates.
- **INTERSECT**: Returns only records present in both tables.
- **EXCEPT**: Returns records in the first table not present in the second.

   #### Important Notes:
   - Number of columns and data types must match for set operations.
   - INTERSECT and EXCEPT do not allow duplicate records.
   - Field names in the result follow the first SELECT statement.

### 4. Subqueries
- Nested queries used to filter, aggregate, or temporarily store results.
- **WHERE clause**: For semi joins (`IN`) and anti joins (`NOT IN`).
- **SELECT clause**: For derived columns, like counting related records.
- **FROM clause**: Treat subquery as a temporary table to join or select from.


## Summary
- Joins are primarily **additive**, expanding columns.
- Set operations are **stacking operations**, combining or comparing records.
- Subqueries allow **filtering, aggregation, and temporary tables** without explicit joins.
- Knowing when to use joins, set operations, or subqueries is key for flexible and efficient SQL queries.

#### Practice Recommendations
- Mix INNER, LEFT, RIGHT, and FULL JOINs in queries.
- Use UNION, INTERSECT, and EXCEPT to compare datasets.
- Apply semi joins and anti joins with subqueries for filtering.
- Experiment with subqueries in SELECT and FROM for aggregation tasks.

