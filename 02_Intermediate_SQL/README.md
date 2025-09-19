# 02 Intermediate SQL

This module builds on basic SQL by teaching you how to filter, summarize, sort, and group data to gain deeper insights.


## 1. Selecting Data

- **Purpose:** Extract specific data from a database to answer questions.
- **Keywords & Concepts:**
  - `SELECT`: Choose fields/columns.
  - `DISTINCT`: Remove duplicates.
  - `COUNT()`: Count records.
  - Query execution order: `FROM → WHERE → SELECT → ORDER BY → LIMIT`.
- **Tips:**
  - Debug errors by checking syntax and field names.
  - Follow SQL style and formatting best practices.
  - Non-standard fields may require special handling or functions.


## 2. Filtering Records

- **Purpose:** Narrow down results based on conditions.
- **Keywords & Operators:**
  - `WHERE` – Filters records.
  - `AND` / `OR` – Combine multiple conditions.
  - `BETWEEN` – Range filtering.
  - `LIKE` / `NOT LIKE` – Pattern matching for text.
  - `IN` – Match a list of values.
  - `IS NULL` / `IS NOT NULL` – Handle missing values.
- **Tips:**
  - Filtering numbers vs text may require different operators.
  - Combine filtering with `SELECT` to get precise results.
  - Always consider NULLs in your dataset.


## 3. Aggregate Functions

- **Purpose:** Summarize data vertically to gain insights.
- **Functions:**
  - `COUNT()`: Number of records (any data type).
  - `SUM()`: Total of numerical field.
  - `AVG()`: Average of numerical field.
  - `MIN()` / `MAX()`: Minimum / maximum of field (numbers, strings, or dates).
- **Additional Tools:**
  - `ROUND()`: Round numerical results (optionally negative for left-of-decimal rounding).
  - Arithmetic in queries: `+`, `-`, `*`, `/`.
  - Aliasing with `AS` for readability.
- **Combining with WHERE:**
  - Filter subsets before aggregation using `WHERE`.
- **Tips:**
  - Aggregate functions operate **vertically**, arithmetic operates **horizontally**.
  - Always alias calculated fields to improve clarity.


## 4. Sorting and Grouping

### Sorting

- **Keyword:** `ORDER BY`
  - Ascending by default (`ASC`), descending with `DESC`.
  - Can sort by multiple fields (secondary fields act as tie-breakers).
- **Execution order:** Happens after `SELECT`.

### Grouping

- **Keyword:** `GROUP BY`
  - Summarizes data for each group.
  - Often combined with aggregate functions.
  - Can group by one or multiple fields.
  - Non-aggregated fields must be included in `GROUP BY`.
- **Filtering grouped data:** `HAVING` (filters groups based on aggregate values).
- **Combining:**  
  `GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`
- **Examples:**
  - Count films per year:
    ```sql
    SELECT release_year, COUNT(*) AS film_count
    FROM films
    GROUP BY release_year;
    ```
  - Average duration per year with filter:
    ```sql
    SELECT release_year, AVG(duration) AS avg_duration
    FROM films
    GROUP BY release_year
    HAVING AVG(duration) > 120;
    ```
  - Top average budget country:
    ```sql
    SELECT country, ROUND(AVG(budget),2) AS average_budget
    FROM films
    GROUP BY country
    HAVING AVG(budget) > 1000000000
    ORDER BY average_budget DESC;
    ```


## Key Takeaways

- **Filtering:** `WHERE` for individual rows, `HAVING` for aggregated groups.
- **Summarizing:** Aggregate functions provide insight into the dataset.
- **Sorting:** `ORDER BY` organizes results for easier interpretation.
- **Grouping:** `GROUP BY` combined with aggregates reveals patterns and trends.
- **Execution order is crucial:** `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.
- **Aliases improve readability** and make results easier to understand.


## Practical Tips

- Use multiple fields in `ORDER BY` and `GROUP BY` to resolve ties.
- Always handle NULLs explicitly to avoid unexpected results.
- Round numerical outputs for easier interpretation when working with currency or measurements.
- Combine filters, grouping, and sorting to answer complex business questions in a single query.
