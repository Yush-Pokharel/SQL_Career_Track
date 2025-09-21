# c Correlated Nested CTEs

This section covers advanced query techniques where queries are nested within others.  
- **Correlated subqueries** depend on the outer query and run row-by-row.  
- **Nested subqueries** allow multi-step logical transformations.  
- **Common Table Expressions (CTEs)** improve readability and performance by organizing subqueries outside the main query.  
Together, these tools let you structure complex analyses and simplify difficult queries.


## 1. Correlated Subqueries
- **Definition:** A subquery that references columns from the outer query.  
- **Execution:** Evaluated once for every row in the outer query.  
- **Example use case:** Checking if a team scored the maximum number of goals by comparing each row to an aggregate.  
- **Difference from simple subqueries:**  
  - Simple subquery → executed once, independent of outer query.  
  - Correlated subquery → executed repeatedly, depends on outer query.  
- **Performance consideration:** Often slower because it runs multiple times, but useful when joins cannot achieve the same result.  

### Practice 
- Basic Correlated Subqueries 
```sql
SELECT 
	main.country_id,
    main.date,
    main.home_goal,
    main.away_goal
FROM match AS main
WHERE 
	-- Filter the main query by the subquery
	(home_goal + away_goal) > 
        (SELECT AVG((sub.home_goal + sub.away_goal) * 3)
         FROM match AS sub
         -- Join the main query to the subquery in WHERE
         WHERE main.country_id = sub.country_id);
```

- Correlated subquery with multiple conditions
```sql
SELECT 
	main.country_id,
    main.date,
    main.home_goal,
    main.away_goal
FROM match AS main
WHERE 
	-- Filter for matches with the highest number of total goals scored
	(home_goal + away_goal) = 
        (SELECT MAX(sub.home_goal + sub.away_goal)
         FROM match AS sub
         -- Join the main query to the subquery in WHERE
         WHERE main.country_id = sub.country_id
               AND main.season = sub.season);
```


## 2. Nested Subqueries
- **Definition:** A subquery inside another subquery (multi-level).  
- **Purpose:** Break down a complex analysis into smaller steps, where the output of one query becomes the input of another.  
- **Examples:**  
  - Inner query → calculate monthly goals.  
  - Middle query → average the monthly totals.  
  - Outer query → compare those averages to league-wide performance.  
- **Key point:** Nested subqueries may be correlated or uncorrelated, depending on how they reference the outer query.  
- **Benefit:** Allow layering of logic without writing extremely long single queries.  
### Practice 
- Basic Nested Subqueries 
```sql
SELECT 
    season,
    MAX(home_goal + away_goal) AS max_goals,
    (SELECT MAX(home_goal + away_goal) 
     FROM match 
     WHERE season = main.season
     -- Subquery to get the max goals in a Premier League match for the same season
AND country_id IN (SELECT country_id FROM league WHERE name = 'England Premier League')    ) AS pl_max_goals
FROM match AS main
GROUP BY season;
```
- Nest a subquery in FROM
```sql
SELECT
	c.name AS country,
    -- Calculate the average matches per season
AVG(outer_s.matches) AS avg_seasonal_high_scores FROM country AS c
-- Left join outer_s to country
LEFT JOIN (
  SELECT country_id, season,
         COUNT(id) AS matches
  FROM (
    SELECT country_id, season, id
	FROM match
	WHERE home_goal >= 5 OR away_goal >= 5) AS inner_s
  -- Close parentheses and alias the subquery
  GROUP BY country_id, season) AS outer_s
ON c.id = outer_s.country_id
GROUP BY country;
```


## 3. Common Table Expressions (CTEs)
- **Definition:** A temporary, named result set defined with `WITH` that can be referenced in the main query.  
- **Syntax:**  
  `WITH cte_name AS (subquery) SELECT ... FROM cte_name`  
- **Benefits:**  
  - Improves **readability** by moving subqueries outside the main query.  
  - Improves **performance** since the CTE is evaluated once and reused.  
  - **Organizes** multi-step queries logically (each step can be its own CTE).  
  - Later CTEs can reference earlier ones → builds queries progressively.  
  - Supports **recursive CTEs** (e.g., hierarchical or tree-structured data).  
#### Practice
- Organizing with CTEs
```sql
-- Set up your CTE
WITH match_list AS (
  -- Select the league, date, home, and away goals
    SELECT 
  		l.name AS league, 
     	m.date, 
  		m.home_goal, 
  		m.away_goal,
      (m.home_goal + m.away_goal) AS total_goals

    FROM match AS m

    LEFT JOIN league as l ON m.country_id = l.id)


-- Select the league, date, home, and away goals from the CTE
SELECT league, date, home_goal, away_goal
FROM match_list
-- Filter by total goals
WHERE total_goals >= 10;
```
- CTEs with Subqueries
```sql
-- Set up your CTE
WITH match_list AS (
    SELECT 
  		country_id,
  	   (home_goal + away_goal) AS goals
    FROM match
  	-- Create a list of match IDs to filter data in the CTE
    WHERE id IN (
       SELECT id
       FROM match
       WHERE season = '2013/2014' AND EXTRACT(MONTH FROM date) = '08'))
-- Select the league name and average of goals in the 08
SELECT 
	l.name,
    AVG(goals)
FROM league AS l
-- Join the CTE onto the league table
LEFT JOIN match_list ON l.id = match_list.country_id
GROUP BY l.name;
```
- Getting team name with Subqueries
```sql
WITH home AS (
  SELECT m.id, m.date, 
  		 t.team_long_name AS hometeam, m.home_goal
  FROM match AS m
  LEFT JOIN team AS t 
  ON m.hometeam_id = t.team_api_id),
-- Declare and set up the away CTE
away AS (
  SELECT m.id, m.date, 
  		 t.team_long_name AS awayteam, m.away_goal
  FROM match AS m
  LEFT JOIN team AS t 
  ON m.awayteam_id = t.team_api_id)
-- Select date, home_goal, and away_goal
SELECT 
	home.date,
    home.hometeam,
    away.awayteam,
    home.home_goal,
    away.away_goal
-- Join away and home on the id column
FROM home
INNER JOIN away
ON home.id = away.id;
```

## 4. Choosing Between Them
- **Joins:** Best when combining multiple tables directly.  
- **Correlated Subqueries:** Best when evaluating row-by-row conditions that joins cannot handle cleanly.  
- **Nested Subqueries:** Best when breaking complex multi-step logic into layers.  
- **CTEs:** Best for organizing long queries, improving readability, and reusing logic.  

