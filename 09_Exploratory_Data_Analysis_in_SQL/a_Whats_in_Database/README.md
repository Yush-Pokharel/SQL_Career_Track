# a Whats in Database

## 1. `COUNT` missing values

> Which column of fortune500 has the most missing values? To find out, you'll need to check each column individually, although here we'll check just two: ticker and industry.
```sql
-- Count the number of null values in the ticker column
SELECT count(*) - count(ticker) AS missing
  FROM fortune500;
```
```sql
-- Count the number of null values in the industry column
SELECT COUNT(*) - COUNT(industry) AS missing
FROM fortune500;
```
## 2. `JOIN` tables
> INNER JOIN
```sql
SELECT company.name
-- Table(s) to select from
  FROM company
       INNER JOIN fortune500
       ON company.ticker=fortune500.ticker;
```
## 3. Reading an ER Diagram
> What is the most common stackoverflow tag_type? What companies have a tag of that type?

> To generate a list of such companies, you'll need to join three tables together.
```sql
-- Count the number of tags with each type
SELECT type, COUNT(tag) AS count
  FROM tag_type
 -- To get the count for each type, what do you need to do?
 GROUP BY type
 -- Order the results with the most common tag types listed first
 ORDER BY 1 DESC;
```
## 4. `COALESCE` NULL values
> In the fortune500 data, industry contains some missing values. Use coalesce() to use the value of sector as the industry when industry is NULL. Then find the most common industry.

```sql
-- Use coalesce
SELECT COALESCE(industry, sector, 'Unknown') AS industry2,
       -- Don't forget to count!
       COUNT(*) 
  FROM fortune500 
-- Group by what? (What are you counting by?)
 GROUP BY industry2
-- Order results to see most common first
ORDER BY 2 DESC
-- Limit results to get just the one value you want
LIMIT 1
```

## 5. Effects of Casting
> When you cast data from one type to another, information can be lost or changed. See how the casting changes values and practice casting data using the CAST() function and the :: syntax.
> ``` 
> SELECT CAST(value AS new_type);
> 
> SELECT value::new_type;
> ```
a. 
```sql
-- Select the original value
SELECT profits_change, 
	   -- Cast profits_change
       CAST(profits_change AS INTEGER) AS profits_change_int
  FROM fortune500;
```
b.
```sql
-- Divide 10 by 3
SELECT 10/3, 
       -- Cast 10 as numeric and divide by 3
       10::NUMERIC/3;
```
c.
```sql
SELECT '3.2'::NUMERIC,
       '-123'::NUMERIC,
       '1e3'::NUMERIC,
       '1e-3'::NUMERIC,
       '02314'::NUMERIC,
       '0002'::NUMERIC;
```

## 6. Summarize the distribution of numeric values
> Was 2017 a good or bad year for revenue of Fortune 500 companies? Examine how revenue changed from 2016 to 2017 by first looking at the distribution of revenues_change and then counting companies whose revenue increased.


```sql
-- Select the count of each value of revenues_change
SELECT revenues_change, count(*)
  FROM fortune500
 GROUP BY revenues_change
 -- order by the values of revenues_change
 ORDER BY revenues_change;
```
