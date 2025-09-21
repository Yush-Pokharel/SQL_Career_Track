# a Intro to Window Functions
- Window functions perform operations across a set of rows related to the current row.
- Unlike aggregate functions with GROUP BY, window functions keep all rows in the output while performing calculations.
- Useful for calculating running totals, moving averages, fetching previous/next row values, ranking, and other advanced analyses.

- Without window functions, calculating running totals or fetching previous rows requires long, complex queries with multiple self-joins and subqueries.
- Window functions simplify this process using one extra function.
- Example datasets:
  - US gold medals since 2004 (running totals)
  - Discus Throw champions (fetching previous and current champions)


## 1. Row Numbers
- Assigns a number to each row, referencing its position rather than its values.
- Allows fetching a specific row by index.
- Basic window function: `ROW_NUMBER() OVER ()`

#### Practice
- Numbering Rows
```sql
SELECT
  *,
  -- Assign numbers to each row
  ROW_NUMBER() OVER() AS Row_N
FROM Summer_Medals
ORDER BY Row_N ASC;
```
- Numbering Olympic games 
```sql
SELECT
  Year,

  -- Assign numbers to each year
  ROW_NUMBER() OVER() AS Row_N
FROM (
  SELECT DISTINCT year 
  FROM Summer_Medals
  ORDER BY Year ASC
) AS Years
ORDER BY Year ASC;
```

## 2. Anatomy of a Window Function
**OVER Clause:**  
Defines the function as a window function.
- Can include subclauses:
  - `ORDER BY`
  - `PARTITION BY`
  - `ROWS` or `RANGE` with `PRECEDING`, `FOLLOWING`, or `UNBOUNDED`
- Example: `ROW_NUMBER() OVER (ORDER BY Year DESC)`

### ORDER BY in Window Functions
- Orders rows in the window for function computation.
- Can sort by multiple columns.
- ORDER inside `OVER` affects function calculation first; ORDER outside affects final output sorting.
- Example: Reverse row numbering, sort by year and event.

#### Practice
- Numbering Olympic games in DESCending ORDER
```sql
SELECT
  Year,
  -- Assign the lowest numbers to the most recent years
  ROW_NUMBER() OVER (ORDER BY  year DESC) AS Row_N
FROM (
  SELECT DISTINCT Year
  FROM Summer_Medals
) AS Years
ORDER BY Year;
```

### Fetching Previous Rows
- **LAG(column, n)**: Returns the value of a column n rows before the current row.
- Useful for determining reigning champions or comparing previous and current row values.
- Requires ordering with `ORDER BY` and optional partitioning.

#### Practice
- Reigning weightlifting champions
```sql
WITH Weightlifting_Gold AS (
  SELECT
    -- Return each year's champions' countries
    Year,
    Country AS champion
  FROM Summer_Medals
  WHERE
    Discipline = 'Weightlifting' AND
    Event = '69KG' AND
    Gender = 'Men' AND
    Medal = 'Gold'
)

SELECT
  Year, Champion,
  -- Fetch the previous year's champion
  LAG(Champion, 1) OVER
    (ORDER BY year ASC) AS Last_Champion
FROM Weightlifting_Gold
ORDER BY Year ASC;
```

## 3. PARTITION BY
- Splits the table into partitions for the window function, similar to GROUP BY.
- Operations apply separately within each partition.
- Resets functions like `ROW_NUMBER()` to 1 at the start of each partition.
- Can partition by multiple columns for complex grouping.
- Example: Partition by Event for champions, by Year and Country for gold medal row numbers.

#### Practice
- Reigning champions by Gender
```sql
WITH Tennis_Gold AS (
  SELECT DISTINCT
    Gender, Year, Country
  FROM Summer_Medals
  WHERE
    Year >= 2000 AND
    Event = 'Javelin Throw' AND
    Medal = 'Gold')

SELECT
  Gender, Year,
  Country AS Champion,
  -- Fetch the previous year's champion by gender
  LAG(country , 1) OVER (PARTITION BY gender
            ORDER BY year ASC) AS Last_Champion
FROM Tennis_Gold
ORDER BY Gender ASC, Year ASC;
```
