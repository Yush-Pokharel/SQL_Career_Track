# d Sorting and Grouping

This section covers sorting results with `ORDER BY`, grouping data with `GROUP BY`, filtering grouped data with `HAVING`, and combining these concepts for more complex queries.



## Sorting Results

- **Purpose:** Organize data in a specific sequence for easier interpretation.
- **Keyword:** `ORDER BY`
  - Default: ascending order (ASC)
  - Can specify descending order with `DESC`
  - Can sort by multiple fields (secondary fields act as tie-breakers)
  - Can sort on fields not included in `SELECT`, but including them is recommended for clarity.

### Examples:

- **Single-field sorting:**
SELECT name FROM people
ORDER BY name;

SELECT title, duration FROM films
ORDER BY duration DESC;

- **Multiple-field sorting:**
SELECT release_year, duration, title FROM films
ORDER BY release_year, duration;

SELECT certification, release_year, title FROM films
ORDER BY certification ASC, release_year DESC;

- **Order of execution:** `FROM → WHERE → SELECT → ORDER BY → LIMIT`

--

## Grouping Data

- **Purpose:** Summarize data for specific groups using aggregate functions.
- **Keyword:** `GROUP BY`
  - Often used with `COUNT()`, `AVG()`, `SUM()`, `MIN()`, `MAX()`.
  - Can group by one or multiple fields.
  - Cannot select non-grouped, non-aggregated fields without error.

### Examples:

- **Single-field grouping:**
SELECT release_year, COUNT(*) AS film_count
FROM films
GROUP BY release_year;

SELECT release_year, AVG(duration) AS avg_duration
FROM films
GROUP BY release_year;

- **Multiple-field grouping:**
SELECT release_year, country, MAX(budget) AS max_budget
FROM films
GROUP BY release_year, country
ORDER BY release_year, country;

- **Combining GROUP BY with ORDER BY:**  
  Always write `ORDER BY` after `GROUP BY`. You can reference aliases in `ORDER BY`.

--

## Filtering Grouped Data

- **Keyword:** `HAVING`
  - Filters results **after grouping**, unlike `WHERE` which filters individual rows.
  - Use when filtering on aggregate values.

### Examples:

- **Filter groups based on aggregated count:**
```
SELECT country, COUNT(DISTINCT certification) AS certification_count
FROM films
GROUP BY country
HAVING COUNT(DISTINCT certification) > 10;
```
- **Filter and sort together:**
```
SELECT country, ROUND(AVG(budget),2) AS average_budget
FROM films
GROUP BY country
HAVING AVG(budget) > 1000000000
ORDER BY average_budget DESC;
```

- **Complex query combining filters, grouping, and sorting:**
```
SELECT release_year, 
       ROUND(AVG(budget),2) AS avg_budget, 
       ROUND(AVG(gross),2) AS avg_gross
FROM films
WHERE release_year > 1990
GROUP BY release_year
HAVING AVG(budget) > 60000000
ORDER BY avg_gross DESC
LIMIT 1;
```
--

## Key Points

- **ORDER BY:** Sorts the final result; can use ASC or DESC.
- **GROUP BY:** Summarizes data into groups; must aggregate non-grouped fields.
- **HAVING:** Filters aggregated/grouped results.
- **Execution order:**  
  `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`
- **Aliases:** Can be used in `SELECT` and `ORDER BY`, not in `WHERE` or `HAVING`.
