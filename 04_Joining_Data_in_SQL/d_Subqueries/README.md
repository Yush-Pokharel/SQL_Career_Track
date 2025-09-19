# d Subqueries

- Subqueries (nested queries) are queries embedded within another SQL query.
- Useful for filtering, aggregating, or deriving temporary results.
- Can be used in `WHERE`, `SELECT`, or `FROM` clauses.


## Semi Joins
- Return rows from the first table where a condition is met in a second table.
- Use `WHERE IN (subquery)` instead of a JOIN.

#### Practice 
- **Example**: Presidents of countries that gained independence before 1800.
```sql
SELECT country, continent, president
FROM presidents
WHERE country IN (
    SELECT country
    FROM states
    WHERE indep_year < 1800
);
```
Only countries in the subquery result are included.


## Anti Joins
- Return rows from the first table where a condition is **not** met in a second table.
- Use `WHERE NOT IN (subquery)`.
- **Example**: Countries in the Americas founded after 1800.
```sql
SELECT country, continent, president
FROM presidents
WHERE continent = 'Americas'
  AND country NOT IN (
      SELECT country
      FROM states
      WHERE indep_year < 1800
  );
```
## Subqueries in WHERE
- Most common use for filtering.
- Syntax:
```sql
SELECT some_field
FROM some_table
WHERE some_field IN (
    SELECT some_numeric_field
    FROM other_table
    WHERE ...
);
```
Data types of the field and subquery result must match.

#### Practice  
- **Example**: To get the urban area population for capital cities only.
```sql
SELECT name, country_code, urbanarea_pop
FROM cities
WHERE name IN (
    SELECT capital
    FROM countries )
```


## Subqueries in SELECT
- Useful for aggregations across related tables without explicit joins.
- **Example**: Count monarchs per continent.
``` sql
SELECT DISTINCT continent,
       (SELECT COUNT(*)
        FROM monarchs m
        WHERE m.continent = s.continent) AS monarch_count
FROM states s;
```
- Requires aliasing for the subquery result (`monarch_count`).

#### Practice 
**Step 1 — Using LEFT JOIN with GROUP BY**

- **LEFT JOIN** can be combined with `GROUP BY` to aggregate related data.  
- **Example**: Count the number of cities per country and return the top nine.  
```sql
    SELECT countries.name AS country, COUNT(*) AS cities_num
    FROM countries
    LEFT JOIN cities
    ON countries.code = cities.country_code
    GROUP BY country
    ORDER BY cities_num DESC, country
    LIMIT 9;  
```
This query counts all cities for each country, including countries with zero cities.


**Step 2 — Using a Nested Subquery**

- The same result can be obtained with a **nested query** in the `SELECT` clause.  
- **Example**: Count cities per country using a correlated subquery.  
```sql
    SELECT countries.name AS country,
      (SELECT COUNT(name)
       FROM cities
       WHERE country_code = countries.code) AS cities_num
    FROM countries
    ORDER BY cities_num DESC, country
    LIMIT 9;  
```
The subquery calculates the count of cities for each country individually.


## Subqueries in FROM
- Treat subquery as a temporary table.
- **Example**: Continents with monarchs and most recent independence year.
```sql
SELECT DISTINCT m.continent, sub.most_recent
FROM monarchs m,
     (SELECT continent, MAX(indep_year) AS most_recent
      FROM states
      GROUP BY continent) sub
WHERE m.continent = sub.continent
ORDER BY m.continent;
```
- Can include multiple tables in `FROM`.
- Use `DISTINCT` to remove duplicates.

---

# Calculating City Percentages and Filtering with Subqueries

**Determining Top Capital Cities by City Population Percentage**

- **Goal:** Find the top 10 capital cities in Europe and the Americas by `city_perc`.  
- **city_perc** calculates the proper population as a percentage of the metro area population:

   > city_perc = city_proper_pop / metroarea_pop * 100  


### Solution:
- Calculate `city_perc` and Filter Capitals
- Select city name, country code, proper population, metro area population, and calculated `city_perc`.  
- Filter cities to only capitals in Europe or continents ending with 'America'.  
- Exclude NULL `metroarea_pop` values.  
- Order by `city_perc` descending and return the top 10.  
```sql
    SELECT 
        name, 
        country_code, 
        city_proper_pop,
        metroarea_pop,
        (city_proper_pop / metroarea_pop * 100) AS city_perc
    FROM cities
    WHERE metroarea_pop IS NOT NULL
      AND name IN 
          (SELECT countries.capital
           FROM countries
           WHERE continent = 'Europe' OR continent LIKE '%America')
    ORDER BY city_perc DESC
    LIMIT 10;  
```
