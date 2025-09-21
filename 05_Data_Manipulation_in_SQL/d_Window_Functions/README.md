# d Window Functions

- This chapter introduces **window functions**, a powerful SQL feature for calculating aggregates, rankings, and running totals without grouping away non-aggregate values.  
- Window functions operate **over an existing result set** using the `OVER` clause, making queries simpler, faster, and more flexible.  
- **PARTITION BY** for subgroup calculations, **sliding windows** for row-relative calculations.

## 1. The Limitation of Aggregates
- Standard aggregate functions (e.g., `AVG`, `SUM`) require grouping all non-aggregate columns.  
- This means you cannot directly compare aggregates to raw row-level data without grouping or subqueries.  
- Example problem: comparing the goals in each match to the **overall average goals**.


## 2. Introducing Window Functions
- **Definition:** Functions that calculate values across a set of rows related to the current row.  
- **Syntax:** `function_name(...) OVER (...)`  
- **Benefit:** No need to collapse rows with `GROUP BY`.  
- **Use cases:**  
  - Compare row values against an average.  
  - Calculate running totals.  
  - Generate rankings.  
  - Find moving averages.  

## 3. The OVER Clause
- Core to all window functions.  
- Tells SQL to calculate the function **over the current result set**.  
- Example: `AVG(home_goal + away_goal) OVER()` → passes the overall average goals to each row.  
- Simpler and faster than using a subquery in `SELECT`.

#### Practice 
- Basic OVER 
```sql
SELECT 
	-- Select the id, country name, season, home, and away goals
	m.id, 
    c.name AS country, 
    m.season,
	m.home_goal,
	m.away_goal,
    -- Use a window to include the aggregate average in each row
	AVG(m.home_goal + m.away_goal) OVER()  AS overall_avg
FROM match AS m
LEFT JOIN country AS c ON m.country_id = c.id;
```

## 4. Ranking with Window Functions
- `RANK()` assigns ordered numbers to rows based on a column.  
- Syntax: `RANK() OVER (ORDER BY column DESC)`  
- Identical values share the same rank, and the next rank is skipped.  
- Can be ascending or descending (`ASC` / `DESC`).  
- Example: ranking matches by total goals scored.  

#### Practice 
- RANKing OVER AVG goals
```sql
SELECT 
	-- Select the league name and average goals scored
	l.name AS league,
    AVG(m.home_goal + m.away_goal) AS avg_goals,
    -- Rank each league according to the average goals
    RANK() OVER(ORDER BY AVG(m.home_goal + m.away_goal)) AS league_rank
FROM league AS l
LEFT JOIN match AS m 
ON l.id = m.country_id
WHERE m.season = '2011/2012'
GROUP BY l.name
-- Order the query by the rank you created
ORDER BY league_rank;
```

> Key Considerations
> - Window functions are calculated **after the query is executed** (except the final `ORDER BY`).  
> - They do not filter rows; they only add calculated columns.  
> - Supported in PostgreSQL, Oracle, MySQL; not available in SQLite.


## 6. Window Partitions
- **PARTITION BY:** Breaks results into subgroups before applying the function.  
- Example: `AVG(home_goal) OVER (PARTITION BY season)` → calculates season-specific averages.  
- Supports multiple columns: `PARTITION BY season, country`.  
- Useful when comparing results within categories (e.g., per season, per country).  
- Can be used with aggregates, ranks, and sliding windows.  

#### Practice 
- PARTIITION BY a Column
```sql
SELECT
	date,
	season,
	home_goal,
	away_goal,
	CASE WHEN hometeam_id = 8673 THEN 'home' 
		 ELSE 'away' END AS warsaw_location,
    -- Calculate the average goals scored partitioned by season
    AVG(home_goal) OVER(PARTITION BY season) AS season_homeavg,
    AVG(away_goal) OVER(PARTITION BY season) AS season_awayavg
FROM match
-- Filter the data set for Legia Warszawa matches only
WHERE 
	hometeam_id = 8673 
    OR awayteam_id = 8673
ORDER BY (home_goal + away_goal) DESC;
```

## 7. Sliding Windows
- **Definition:** Functions that calculate values relative to the current row.  
- **Syntax:** `ROWS BETWEEN <start> AND <end>` inside the `OVER` clause.  
- **Keywords:**  
  - `n PRECEDING` / `n FOLLOWING` → include n rows before/after.  
  - `UNBOUNDED PRECEDING` / `UNBOUNDED FOLLOWING` → include all rows from start/end.  
  - `CURRENT ROW` → stop at the current row.  
- **Examples:**  
  - Running totals of goals across a season.  
  - Rolling averages over the last 3 matches.  
  - Comparing each match to previous and next matches.  

#### Practice 
- SLIDE to left
```sql
SELECT
	date,
	season,
	home_goal,
	away_goal,
	CASE WHEN hometeam_id = 8673 THEN 'home' 
		 ELSE 'away' END AS warsaw_location,
    -- Calculate the average goals scored partitioned by season
    AVG(home_goal) OVER(PARTITION BY season) AS season_homeavg,
    AVG(away_goal) OVER(PARTITION BY season) AS season_awayavg
FROM match
-- Filter the data set for Legia Warszawa matches only
WHERE 
	hometeam_id = 8673 
    OR awayteam_id = 8673
ORDER BY (home_goal + away_goal) DESC;
```
- SLIDE to right
```sql
SELECT 
	date,
	home_goal,
	away_goal,
    -- Create a running total and running average of home goals
    SUM(home_goal) OVER(ORDER BY date 
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
    AVG(home_goal) OVER(ORDER BY date 
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_avg
FROM match
WHERE 
	hometeam_id = 9908 
	AND season = '2011/2012';
```
# Case Study: Bringing It All Together
- **Question:** Who defeated Manchester United in the 2013/2014 season?  
- **Approach:**  
  - Use a **CTE** to extract matches played by Manchester United.  
  - Use a **CASE statement** to categorize outcomes (win/loss).  
  - Use a **window function** (`RANK`) to rank losses by margin.  
- Demonstrates combining **CTEs, CASE, and window functions** for complex analysis.  

- Setting up home team CTE
> Your first task is to create the first query that filters for matches where Manchester United played as the home team. This will become a common table expression in a later exercise.

```sql
SELECT 
	m.id, 
    t.team_long_name,
    -- Identify matches as home/away wins or ties
	CASE WHEN m.home_goal > m.away_goal THEN 'MU Win'
		WHEN m.home_goal < m.away_goal THEN 'MU Loss'
        ELSE 'Tie' END AS outcome
FROM match AS m
-- Left join team on the home team ID and team API id
LEFT JOIN team AS t 
ON m.hometeam_id = t.team_api_id
WHERE 
	-- Filter for 2014/2015 and Manchester United as the home team
	season = '2014/2015'
	AND t.team_long_name = 'Manchester United';
```

- Setting up the away team CTE
```sql
SELECT 
	m.id, 
    t.team_long_name,
    -- Identify matches as home/away wins or ties
	CASE WHEN m.home_goal > m.away_goal THEN'MU Loss'
		WHEN m.home_goal < m.away_goal THEN 'MU Win'
        ELSE 'Tie' END AS outcome
-- Join team table to the match table
FROM match AS m
LEFT JOIN team AS t 
ON m.awayteam_id = t.team_api_id
WHERE 
	-- Filter for 2014/2015 and Manchester United as the away team
	season = '2014/2015'
	AND t.team_long_name = 'Manchester United';
```

- Putting CTEs together

> Now that you've created the two subqueries identifying the home and away team opponents, it's time to rearrange your query with the home and away subqueries as Common Table Expressions (CTEs). You'll notice that the main query includes the phrase, SELECT DISTINCT. Without identifying only DISTINCT matches, you might return a duplicate record for each game played.

> Continue building the query to extract all matches played by Manchester United in the 2014/2015 season.
```sql
-- Set up the home team CTE
WITH home AS (
  SELECT m.id, t.team_long_name,
	  CASE WHEN m.home_goal > m.away_goal THEN 'MU Win'
		   WHEN m.home_goal < m.away_goal THEN 'MU Loss' 
  		   ELSE 'Tie' END AS outcome
  FROM match AS m
  LEFT JOIN team AS t ON m.hometeam_id = t.team_api_id),
-- Set up the away team CTE
away AS (
  SELECT m.id, t.team_long_name,
	  CASE WHEN m.home_goal > m.away_goal THEN 'MU Loss'
		   WHEN m.home_goal < m.away_goal THEN 'MU Win' 
  		   ELSE 'Tie' END AS outcome
  FROM match AS m
  LEFT JOIN team AS t ON m.awayteam_id = t.team_api_id)
-- Select team names, the date and goals
SELECT DISTINCT
    m.date,
    home.team_long_name AS home_team,
    away.team_long_name AS away_team,
    m.home_goal,
    m.away_goal
-- Join the CTEs onto the match table
FROM match AS m
LEFT JOIN home ON m.id = home.id
LEFT JOIN away ON m.id = away.id
WHERE m.season = '2014/2015'
      AND (home.team_long_name = 'Manchester United' 
           OR away.team_long_name = 'Manchester United');
```

- Adding a Window Function

> Final component of the question left -- how badly did Manchester United lose in each match?

> - Set up the CTEs so that the home and away teams each have a name, ID, and score associated with them.
> - Select the date, home team name, away team name, home goal, and away goals scored in the main query.
> - Rank the matches and order by the difference in scores in descending order.

```sql
-- Set up the home team CTE
WITH home AS (
  SELECT m.id, t.team_long_name,
	  CASE WHEN m.home_goal > m.away_goal THEN 'MU Win'
		   WHEN m.home_goal < m.away_goal THEN 'MU Loss' 
  		   ELSE 'Tie' END AS outcome
  FROM match AS m
  LEFT JOIN team AS t ON m.hometeam_id = t.team_api_id),
-- Set up the away team CTE
away AS (
  SELECT m.id, t.team_long_name,
	  CASE WHEN m.home_goal > m.away_goal THEN 'MU Loss'
		   WHEN m.home_goal < m.away_goal THEN 'MU Win' 
  		   ELSE 'Tie' END AS outcome
  FROM match AS m
  LEFT JOIN team AS t ON m.awayteam_id = t.team_api_id)
-- Select team names, the date and goals
SELECT DISTINCT
    m.date,
    home.team_long_name AS home_team,
    away.team_long_name AS away_team,
    m.home_goal,
    m.away_goal
-- Join the CTEs onto the match table
FROM match AS m
LEFT JOIN home ON m.id = home.id
LEFT JOIN away ON m.id = away.id
WHERE m.season = '2014/2015'
      AND (home.team_long_name = 'Manchester United' 
           OR away.team_long_name = 'Manchester United');
```

## Summary
- Window functions let you:  
  - Compare row-level and aggregate data without grouping.  
  - Calculate subgroup values using `PARTITION BY`.  
  - Generate ranks, running totals, and moving averages.  
- They complement subqueries and CTEs by offering simpler, more efficient solutions for many problems.  

