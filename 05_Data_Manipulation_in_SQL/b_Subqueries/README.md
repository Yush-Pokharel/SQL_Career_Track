# b Subqueries
- A **subquery** is a query nested inside another query.  
- Always written inside parentheses and executed before the outer query.  
- Can return:
  - A single value (scalar).  
  - A list of values.  
  - A table of results.  
- Used in `WHERE`, `FROM`, or `SELECT` clauses depending on the purpose.  
- Helps reshape, summarize, or filter data for more complex analysis.


## Why Use Subqueries?
- Compare summarized values to detailed data.  
  - Example: Liverpool’s performance vs overall league average.  
- Restructure data for complex analysis.  
  - Example: Highest monthly average of goals scored.  
- Combine data without joins.  
  - Example: Get both home and away team names into one result.  

## Simple Subqueries
- A query nested inside another query that can run on its own.  
- Evaluated once, then used by the outer query.  
- Example: Filter matches where home goals > overall average.  
- Subquery runs first, producing the average, then the outer query compares.  

## Subqueries in WHERE
- Useful for filtering based on calculated values.  
- Example: Matches in 2012/2013 season where home goals > average.  
- Can also generate **lists with IN**.  
  - Example: Teams in Poland’s league by comparing IDs.  

#### Practice  

- Filtering using **scalar** subqueries
```sql
SELECT 
	-- Select the date, home goals, and away goals scored
    date,
	home_goal,
	away_goal
FROM matches_2013_2014
-- Filter for matches where total goals exceeds 3x the average
WHERE (home_goal + away_goal) > 
       (SELECT 3 * AVG(home_goal + away_goal)
        FROM matches_2013_2014); 
```
- Filtering using subqueries with a List
```sql
SELECT team_long_name, team_short_name
FROM team
WHERE team_api_id NOT IN 
	(SELECT DISTINCT hometeam_id
	 FROM match)
```
- Filtering using more complex subqueries condition
```sql
SELECT
	-- Select the team long and short names
	team_long_name,
	team_short_name
FROM team
-- Filter for teams with 8 or more home goals
WHERE team_api_id IN
	  (SELECT hometeam_id
       FROM match
       WHERE home_goal >= 8);
```
## Subqueries in FROM
- Return multiple columns for reshaping data.  
- Useful for:  
  - Pre-filtering before calculations.  
  - Aggregates of aggregates (e.g., top 3 teams by average home goals).  
- Must assign an **alias**.  
- Can JOIN subqueries together or with existing tables.  

#### Practice  
- Joining Subqueries in FROM
```sql
SELECT
    c.name AS country_name,
    COUNT(sub.id) AS matches
FROM country AS c
INNER JOIN (
    SELECT country_id, id
    FROM match
    WHERE (home_goal + away_goal) >= 10
) AS sub
ON c.id = sub.country_id
GROUP BY country_name;
```

- Complex Joining Subqueries in FROM
```sql
SELECT
	-- Select country, date, home, and away goals from the subquery
    country,
    date,
    home_goal,
    away_goal
FROM 
	-- Select country name, date, home_goal, away_goal, and total goals in the subquery
	(SELECT c.name AS country, 
     	    m.date, 
     		m.home_goal, 
     		m.away_goal,
           (m.home_goal + m.away_goal) AS total_goals
    FROM match AS m
    LEFT JOIN country AS c
    ON m.country_id = c.id) AS subq
-- Filter by total goals scored in the main query
WHERE total_goals >= 10

```

## Subqueries in SELECT
- Return a single value to add into every row of the outer query.  
- Useful for:  
  - Adding overall totals or averages into detailed datasets.  
  - Performing row-level comparisons (e.g., deviation from average).  
- Must return **exactly one value**, otherwise query errors.  
- Filters should be applied in both subquery and main query when needed.  

#### Practice  

- Subqueries to SELECT Clause
```sql
SELECT 
	l.name AS league,

    ROUND(AVG(m.home_goal + m.away_goal), 2) AS avg_goals,

    (SELECT ROUND(AVG( home_goal + away_goal), 2) 
     FROM match
     WHERE season = '2013/2014') AS overall_avg


FROM league AS l
LEFT JOIN match AS m
ON l.country_id = m.country_id

WHERE season = '2013/2014'
GROUP BY league;
```

- Calculations in SELECT using Subqueries
```sql
SELECT
	-- Select the league name and average goals scored
	l.name AS league,
	ROUND(AVG(m.home_goal + m.away_goal),2) AS avg_goals,
    -- Subtract the overall average from the league average
	ROUND(AVG(m.home_goal + m.away_goal) -
		(SELECT AVG(home_goal + away_goal)
		 FROM match 
         WHERE season = '2013/2014'),2) AS diff
FROM league AS l
LEFT JOIN match AS m
ON l.country_id = m.country_id
-- Only include 2013/2014 results
WHERE season = '2013/2014'
GROUP BY l.name;
```

## Subqueries Everywhere & Best Practices
- Multiple subqueries can exist in `SELECT`, `FROM`, and `WHERE` simultaneously.  
- Best practices:  
  - **Format queries** with proper alignment.  
  - **Annotate queries** with comments (`--` or `/* ... */`).  
  - **Indent** subqueries and long CASE statements.  
  - Avoid unnecessary subqueries (they consume computing power).  
  - Always filter in both subqueries and main queries for accuracy.  


