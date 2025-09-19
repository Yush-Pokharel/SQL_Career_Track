# a Intro Inner Joins

### Introduction to INNER JOIN
- INNER JOIN is one of the two most common joins in SQL (along with LEFT JOIN).
- Matches rows from two tables where a specified key field has the same value in both tables.
- Example tables: left_table and right_table with fields:
  - id (key)
  - left_val / right_val
- Key: A column or combination of columns that uniquely identifies a record in a table.

### The ins and outs of INNER JOINs
1. Join can be on key or any other field.
2. INNER JOIN returns only records with matching values in both tables.
3. Visualizing: Only matching ids appear in the result (e.g., ids 1 and 4).


### Leadership database schema
- Tables used in examples:
  - presidents
  - prime_ministers
  - monarchs
  - states (independence years)
  - prime_minister_terms (years of office)


### Querying tables
- Select all fields: SELECT * FROM presidents;
- Example of prime_ministers table.
- Goal: Identify countries with both a president and a prime minister.
- SQL is preferred over manual visual inspection for larger tables.


### First INNER JOIN
- Syntax:
```sql
SELECT p1.country, p1.continent, p2.prime_minister
FROM presidents AS p1
INNER JOIN prime_ministers AS p2
ON p1.country = p2.country;
```
- Notes:
  - Alias tables to shorten query.
  - Use table.column format when fields exist in both tables.
  - USING(column) can simplify queries when column names match.

**Practice:**  

**Aliased Joins**
- Examine the inflation rate in 2010 and 2015 using `countries` and `economies` tables.  
```sql
    -- Select fields with aliases  
    SELECT c.code AS country_code, name, year, inflation_rate  
    FROM countries AS c  
    -- Join to economies (alias e)  
    INNER JOIN economies AS e  
    -- Match on code field using table aliases  
    ON c.code = e.code  
```

**USING in Action**
- When the join columns have the same name in both tables, you can use the `USING` clause instead of `ON`.  
```sql
    SELECT c.name AS country, l.name AS language, official  
    FROM countries AS c  
    INNER JOIN languages AS l  
    -- Match using the code column  
    USING(code)  
```


### Defining relationships

#### One-to-many
- One entity associated with multiple others.
- Example: One author → many books, one director → many movies.

#### One-to-one
- Unique pairings between entities.
- Example: Individual → one set of fingerprints.

#### Many-to-many
- Multiple entities associated with multiple others.
- Example: Languages and countries.
- Belgium: French, German, Dutch; Dutch is official in both Netherlands and Belgium.

--

### Multiple joins
- SQL allows combining multiple joins in a single query.
- Chain joins to combine more tables.
- Example: 
   - Presidents + Prime Ministers + Prime Minister Terms
  - First INNER JOIN: Presidents + Prime Ministers
  - Second INNER JOIN: Add Prime Minister Terms
  - Result: Only records matching all joins appear.

#### Key points:
- Syntax for second join is identical to the first.
- Can join on multiple fields with AND in ON clause.
- Example: 
   - Join on id AND date to refine results.

**Practice:**  

- Do an INNER JOIN of `countries AS c` (left) with `populations AS p` (right) on `code`.  
   - Select the country name and fertility rate.  
```sql
    SELECT c.name, p.fertility_rate  
    FROM countries AS c  
    INNER JOIN populations AS p  
    ON c.code = p.country_code 
```

- Chain an INNER JOIN to `economies AS e` on `code`.  
   - Select `name`, `year`, `fertility_rate`, and `unemployment_rate`.  
```sql

    SELECT name, e.year, fertility_rate, unemployment_rate  
    FROM countries AS c  
    INNER JOIN populations AS p  
    ON c.code = p.country_code  
    INNER JOIN economies AS e  
    ON c.code = e.code  
```

#### Issue: Multi-Year Mismatch

- **Problem**: Without joining on `year`, records may cross-pair years incorrectly.  
- Example: results for Albania from the previous query:

| name    | year | fertility_rate | unemployment_rate |
|---------|------|----------------|-----------------|
| Albania | 2015 | 1.663          | 17.1            |
| Albania | 2010 | 1.663          | 14              |
| Albania | 2015 | 1.793          | 17.1            |
| Albania | 2010 | 1.793          | 14              |

Instead of four records, we should have **two**, one per year.  

**Solution**: 

JOIN on both `code` and `year` to ensure matching records for the same year.  
```sql
    SELECT name, e.year, fertility_rate, unemployment_rate  
    FROM countries AS c  
    INNER JOIN populations AS p  
    ON c.code = p.country_code  
    INNER JOIN economies AS e  
    ON c.code = e.code  
       AND p.year = e.year  
```
