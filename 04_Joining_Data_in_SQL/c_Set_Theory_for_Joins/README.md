# c Set Theory for Joins
- Set operations in SQL allow combining or comparing results from two queries.
- Main operators: `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`.
- Unlike joins, set operations stack or compare rows rather than merging tables on a key.


## UNION and UNION ALL
- **UNION** returns all distinct records from two tables.
- **UNION ALL** returns all records, including duplicates.
- Rules:
  - Both SELECT statements must have the same number of columns.
  - Corresponding columns must have compatible data types.
  - Result field names come from the first SELECT statement.

**Example:**  
Combine `monarchs` and `prime_ministers` tables into a single `leader` field, showing all leaders.

#### Practice  

**Step 1 — UNION to Combine Two Tables Without Duplicates**

- Select all fields from `economies2015` and `economies2019`.  
- Combine them using `UNION` to **remove duplicates**.  
```sql
    SELECT * 
    FROM economies2015
    UNION
    SELECT *
    FROM economies2019;  
```

**Step 2 — UNION on Specific Columns Across Tables**

- Select all pairs of `country_code` and `year` from `populations` and `economies`.  
- Use `UNION` to combine and remove duplicates.  
- Order results by `country_code` and `year`.  
```sql
    SELECT country_code, year
    FROM populations
    UNION
    SELECT code, year
    FROM economies
    ORDER BY country_code, year;  
```

## INTERSECT
- Returns only records present in both tables.
- Similar to INNER JOIN but compares entire rows rather than merging columns.
- Rules:
  - Both SELECT statements must have the same number of columns and compatible data types.
  - Only exact matches across all columns are returned.
- Example: Find countries that have both a prime minister and a president.
- Notes:
  - INTERSECT eliminates duplicates.
  - Selecting multiple columns requires exact matches in all fields to return a result.

#### Practice  
Finding Common Records Between Tables

- **INTERSECT** returns only the rows that appear in **both queries**.  
- Useful for identifying overlapping values between two datasets.  

**Example — Cities That Are Also Country Names**
```sql
    SELECT name
    FROM cities
    INTERSECT
    SELECT name
    FROM countries;  
```
This query returns all city names that are also listed as country names. 


## EXCEPT
- Returns records from the first table that do not exist in the second table.
- Rules:
  - Both SELECT statements must have the same number of columns and compatible data types.
- Example: Identify monarchs who do not also serve as prime ministers.
- Useful for filtering out overlapping records between two datasets.

#### Practice  
Returning Records Present in One Table but Not Another

- **EXCEPT** returns rows from the first query that **do not exist** in the second query.  
- Useful for identifying differences between datasets.  

**Example — Cities That Are Not Country Names**
```sql
    SELECT name
    FROM cities
    EXCEPT
    SELECT name 
    FROM countries
    ORDER BY name;  
```
This query returns all city names that do **not** appear as country names.
