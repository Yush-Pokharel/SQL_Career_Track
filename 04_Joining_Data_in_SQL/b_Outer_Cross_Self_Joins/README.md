# b Outer Cross Self Joins
## LEFT and RIGHT JOINs

### LEFT JOIN
- LEFT JOIN returns all records from the left_table and matching records from right_table. Non-matching right_table values appear as nulls.
- Useful when you want all records from one table even if there’s no match in the other.
- Syntax: `LEFT JOIN` or `LEFT OUTER JOIN`
- Example with world leaders: Include all countries with prime ministers, presidents if they exist, and nulls if they don’t.

### RIGHT JOIN
- RIGHT JOIN returns all records from right_table and matching records from left_table. Non-matching left_table values appear as nulls.
- Less common than LEFT JOIN because a RIGHT JOIN can always be rewritten as a LEFT JOIN.
- Syntax: `RIGHT JOIN` or `RIGHT OUTER JOIN`
- Example: Right join prime_ministers on the left with presidents on the right. Nulls appear where countries have presidents but no prime ministers.

#### Practice:

**Example 1 — INNER JOIN cities and countries**
```sql
    SELECT 
        c1.name AS city,
        code,
        c2.name AS country,
        region,
        city_proper_pop
    FROM cities AS c1
    INNER JOIN countries AS c2
    ON c1.country_code = c2.code
    ORDER BY code DESC;  
```
**Example 2 — LEFT JOIN cities and countries**
```sql
    SELECT 
        c1.name AS city, 
        code, 
        c2.name AS country,
        region, 
        city_proper_pop
    FROM cities AS c1
    LEFT JOIN countries AS c2
    ON c1.country_code = c2.code
    ORDER BY code DESC;  
```

#### OUTER JOIN with Aggregates

LEFT JOIN is often combined with aggregate functions to summarize data even when some records have missing matches.  

**Step 1 — Filter for Year 2010**
```sql
    SELECT name, region, gdp_percapita
    FROM countries AS c
    LEFT JOIN economies AS e
    USING(code)
    WHERE year = 2010;  
```
**Step 2 — Calculate Average GDP per Capita by Region**
```sql
    SELECT region, AVG(gdp_percapita) AS avg_gdp
    FROM countries AS c
    LEFT JOIN economies AS e
    USING(code)
    WHERE year = 2010
    GROUP BY region;  
```
**Step 3 — Order by Highest Average GDP and Limit Results**
```sql
    SELECT region, AVG(gdp_percapita) AS avg_gdp
    FROM countries AS c
    LEFT JOIN economies AS e
    USING(code)
    WHERE year = 2010
    GROUP BY region
    ORDER BY AVG(gdp_percapita) DESC
    LIMIT 10;  
```

### FULL JOIN
- FULL JOIN returns all records from both tables, with nulls for non-matching fields.
- Combines the results of LEFT JOIN and RIGHT JOIN.
- Syntax: `FULL JOIN` or `FULL OUTER JOIN`
- Example: Show all countries, indicating which have presidents, prime ministers, or both. Nulls appear where no match exists.

#### **Practice:**  
**Example 1 — Full Join Countries and Currencies**
```sql
    SELECT name AS country, code, region, basic_unit
    FROM countries
    FULL JOIN currencies
    USING (code)
    WHERE region = 'North America' OR name IS NULL
    ORDER BY region;  
```
Returns all North American countries and any currency entries that don't have a matching country.  


**Chaining Full Joins**

You can chain multiple FULL JOINs in a single query to combine more than two tables.  

**Example 2 — Full Join Countries, Languages, and Currencies**
```sql
    SELECT 
        c1.name AS country, 
        region, 
        l.name AS language,
        basic_unit, 
        frac_unit
    FROM countries AS c1
    FULL JOIN languages AS l
    USING(code)
    FULL JOIN currencies AS c2
    USING(code)
    WHERE region LIKE 'M%esia';  
```


## CROSS JOIN
- CROSS JOIN returns all possible combinations of two tables (Cartesian product).
- Syntax: `CROSS JOIN` (no ON or USING needed)
- Example: Pair all prime ministers in Asia with all presidents in South America using a CROSS JOIN and a WHERE clause to filter regions.

#### **Practice:**  
**Example — Current Languages in Two Countries**
```sql
    SELECT c.name AS country, l.name AS language
    FROM countries AS c
    INNER JOIN languages AS l
    ON c.code = l.code
    WHERE c.code IN ('PAK','IND')
      AND l.code IN ('PAK','IND');  
```
This query returns only the languages that currently match the country codes `'PAK'` and `'IND'`.  


**Cross Join: Potential Languages Over History**

- **CROSS JOIN** returns the **Cartesian product** of two tables.  
- Use it to explore **all possible combinations**, such as languages that could have been spoken historically in two countries.  

**Example — All Possible Language Combinations**
```sql
    SELECT c.name AS country, l.name AS language
    FROM countries AS c
    CROSS JOIN languages AS l
    WHERE c.code IN ('PAK','IND')
      AND l.code IN ('PAK','IND');  
```
This query pairs every selected country with every selected language, showing all potential historical language combinations.  


## Self Joins
- A self join joins a table to itself, often to compare values within the same table.
- Requires aliasing the table for left and right sides.
- Example: Pair countries in the same continent using the prime_ministers table.
  - First, join on continent.
  - Then exclude self-pairs using a condition like `p1.country <> p2.country`.

#### **Practice:**  
- **SELF JOIN** allows you to compare rows within the same table.  
- Example use case: comparing **population sizes of countries between two years**.  


**Step 1 — Basic Self Join**

- Perform an **INNER JOIN** of the `populations` table with itself on `country_code`.  
- Use aliases `p1` and `p2` to distinguish the two instances.  
- Select the country code and population size from both years.  
```sql
    SELECT 
        p1.country_code, 
        p1.size AS size2010, 
        p2.size AS size2015
    FROM populations AS p1
    INNER JOIN populations AS p2
    USING(country_code);  
```

**Step 2 — Filter for Specific Years**

- To compare **2010 and 2015**, extend the `WHERE` clause to include only records where `p1.year = 2010` and `p2.year = 2015`.  
```sql
    SELECT 
        p1.country_code, 
        p1.size AS size2010, 
        p2.size AS size2015
    FROM populations AS p1
    INNER JOIN populations AS p2
    ON p1.country_code = p2.country_code
    WHERE p1.year = 2010
      AND p2.year = 2015;  
```
This query returns the population change per country over five years.  
