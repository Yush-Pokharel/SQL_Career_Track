# c Aggregate Functions

This section covers summarizing data with aggregate functions, combining them with filtering, rounding numbers, performing arithmetic, and best practices for aliasing.

## Key Concepts

- **Summarizing data:**  
  Aggregate functions calculate a single value from multiple records:  
  - `COUNT()` – number of non-missing values  
  - `SUM()` – total of numerical values  
  - `AVG()` – average of numerical values  
  - `MIN()` – smallest value (numeric, string, or date)  
  - `MAX()` – largest value (numeric, string, or date)  

- **Non-numerical data:**  
  - `COUNT`, `MIN`, `MAX` can be used with strings or dates.  
  - `AVG` and `SUM` require numerical fields.

- **Aliasing:**  
  Use `AS` to give a meaningful name to results, especially when using multiple aggregate functions or arithmetic.

- **Filtering subsets:**  
  Combine aggregate functions with `WHERE` to summarize filtered data, e.g., `AVG(budget) WHERE release_year >= 2010`.

- **Rounding numerical results:**  
  - `ROUND(number, decimals)` rounds to specified decimal places.  
  - Omitting decimals rounds to whole numbers.  
  - Negative decimals round to places left of the decimal.

- **Arithmetic operations:**  
  - Basic operations: `+`, `-`, `*`, `/`.  
  - Use parentheses to clarify order.  
  - Integer division returns integer; use decimals for precision.  
  - Aggregate functions operate vertically (columns), arithmetic operates horizontally (rows).  

- **Order of execution with aliases:**  
  Aliases in `SELECT` cannot be used in `WHERE` because `WHERE` executes first.  
  SQL does not execute statements in the order they are written. Understanding execution order is crucial when using aliases or combining functions:  

  1. **FROM** – SQL first identifies the table(s) to query.  
  2. **WHERE** – Next, it filters rows based on the conditions specified.  
  3. **SELECT** – Then, it calculates or selects columns, including aggregate functions and arithmetic. Aliases are assigned **at this stage**.  
  4. **LIMIT / ORDER BY** – Finally, it applies any limits or ordering to the results.  

**Implication:** 

      You **cannot reference an alias in the WHERE clause** because the alias doesn’t exist yet when WHERE is processed.


## Practice Examples

- Aggregate functions: 

```
SELECT AVG(budget) AS avg_budget FROM films  
```
```
SELECT SUM(budget) AS total_budget FROM films  
```
```
SELECT MIN(budget) AS min_budget FROM films  
```
```
SELECT MAX(budget) AS max_budget FROM films  
```
```
SELECT COUNT(budget) AS count_budgets FROM films  

```
- Combining with WHERE:  
```
SELECT AVG(budget) AS avg_budget_2010_plus FROM films WHERE release_year >= 2010  
```
```
SELECT SUM(budget) AS total_budget_2010 FROM films WHERE release_year = 2010  
```

- Rounding results:  
```
SELECT ROUND(AVG(budget), 2) AS avg_budget_rounded FROM films  
```
```
SELECT ROUND(SUM(budget)) AS total_budget_rounded FROM films  

```
- Arithmetic example with alias:  
```
SELECT (gross - budget) AS profit FROM films  
```
- Combining multiple MAX or other functions with aliases:  
```
SELECT MAX(budget) AS max_budget, MAX(gross) AS max_gross FROM films
```
