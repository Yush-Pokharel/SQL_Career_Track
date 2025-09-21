# 05 Data Manipulation in SQL

## 1. CASE  
- Applies conditional logic within queries.  
- Works like IF-THEN-ELSE statements to return different values.  
- Can be used in SELECT, WHERE, and ORDER BY clauses.  


## 2. Subqueries  
- Nested queries used inside SELECT, FROM, or WHERE clauses.  
- Types:  
  - In WHERE: Semi joins (IN) and Anti joins (NOT IN).  
  - In SELECT: Derived columns (counts, averages).  
  - In FROM: Temporary tables for further querying.  


## 3. Correlated Subqueries & CTEs  
- Correlated Subqueries: Reference the outer query; executed row-by-row.  
- CTEs: Defined with WITH; simplify complex queries by breaking them into steps.  
- Recursive CTEs handle hierarchical or sequential data.
>[ Includes a CASE Study ]


## 4. Window Functions  
- Perform calculations across sets of rows without collapsing results.  
- Types:  
  - Ranking: ROW_NUMBER, RANK, DENSE_RANK.  
  - Aggregates: SUM, AVG, MIN, MAX.  
  - Navigation: LEAD, LAG, FIRST_VALUE, LAST_VALUE.  

## Summary  
CASE applies conditional logic inside queries.  
Subqueries add filtering, derived values, and temporary tables.  
Correlated Subqueries are row-based; CTEs improve readability and modularity.  
Window Functions allow advanced analysis while preserving row-level detail.  

### Practice Recommendations  
Use CASE for conditional grouping and sorting.  
Filter with subqueries using IN, EXISTS, and NOT IN.  
Break complex queries into steps with CTEs.  
Experiment with ranking and navigation using window functions.  
