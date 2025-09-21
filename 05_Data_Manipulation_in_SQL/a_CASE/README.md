# a CASE

- CASE is SQL’s version of “IF this THEN that”.
- Structure:  
  - `WHEN` → test a condition.  
  - `THEN` → return a value if condition is TRUE.  
  - `ELSE` → return a default value if none of the conditions match.  
  - `END` → closes the CASE.  
- Always give the CASE statement an **alias**.
- Evaluates into a single column in the query.


## Basic CASE WHEN
- Example: Categorize matches as **home win**, **away win**, or **tie**.
- Multiple `WHEN … THEN` clauses allowed.
- Else clause ensures completeness, e.g., “ELSE tie”.

#### Practice  

- Identify the home team as Bayern Munich, Schalke 04, or neither
```sql
SELECT 
	CASE
                WHEN hometeam_id = 10189 THEN 'FC Schalke 04'
                WHEN hometeam_id = 9823 THEN 'FC Bayern Munich'
                ELSE 'Other' 
        END AS home_team,
	COUNT(id) AS total_matches
FROM matches_germany
GROUP BY home_team;
```

- Comparison using CASE
```sql
SELECT 
	date,
	-- Identify home wins, losses, or ties
	CASE WHEN home_goal > away_goal THEN 'Home win!'
        WHEN home_goal < away_goal THEN 'Home loss :(' 
        ELSE 'Tie' END AS outcome
FROM matches_spain;
```


## CASE WHEN with Multiple Conditions
- Use logical operators like `AND` or `OR` inside `WHEN`.
- Example: Categorize Chelsea matches.  
  - `WHEN hometeam_id = Chelsea AND home_goal > away_goal` → "Chelsea home win".  
  - `WHEN awayteam_id = Chelsea AND away_goal > home_goal` → "Chelsea away win".  
  - `ELSE` → "Loss or tie".


## Importance of ELSE
- Without filtering, ELSE may miscategorize rows unrelated to your team of interest.
- Use a **WHERE clause** to limit rows (e.g., matches where Chelsea played).
- ELSE can also return **NULL** to ignore irrelevant rows.

#### Practice  

- CASE statement identifying who won each match
```sql
SELECT 
	date,
	CASE WHEN hometeam_id = 8634 THEN 'FC Barcelona' 
         ELSE 'Real Madrid CF' END as home,
	CASE WHEN awayteam_id = 8634 THEN 'FC Barcelona' 
         ELSE 'Real Madrid CF' END as away,
	-- Identify possible home match outcomes
CASE WHEN home_goal > away_goal AND hometeam_id = 8634 THEN 'Barcelona win!'
WHEN home_goal < away_goal AND awayteam_id = 8633 THEN 'Real Madrid win!'
ELSE 'Tie!' END AS outcome

FROM matches_spain
WHERE hometeam_id = 8634 AND awayteam_id = 8633;
```

## Filtering with CASE
- You can filter rows based on the result of a CASE statement.  
- Example: Keep only rows where CASE result IS NOT NULL.  
- Lets you avoid explicit filtering on team IDs.
#### Practice
```sql
SELECT 
	season,
    date,
	home_goal,
	away_goal
FROM matches_italy
WHERE 
	-- Find games where home_goal is more than away_goal
	CASE WHEN hometeam_id = 9857 AND home_goal > away_goal THEN 'Bologna Win'
		-- Find games where away_goal is more than home_goal
        WHEN awayteam_id = 9857 AND away_goal > home_goal THEN 'Bologna Win' 
        -- Exclude games not won by Bologna
		END IS NOT NULL;
```
> In essence, you can use the CASE statement as a filtering column like any other column in your database. The only difference is that you don't alias the statement in WHERE.


## CASE with Aggregates

### COUNT
- Place CASE inside COUNT to count only rows that meet conditions.  
- Example: Count Liverpool’s home and away wins by season.

### SUM
- Return a numerical value in THEN clause, and SUM over it.  
- Example: Total goals scored by Liverpool in each season.

### AVG
- Same pattern as SUM, but for averages.  
- Example: Average goals per match for Liverpool.
- Use `ROUND(value, decimals)` for readability.

### Percentages
- Use CASE with `AVG` for percentages:
  - `WHEN win → 1`  
  - `WHEN loss → 0`  
  - `ELSE NULL`  
- AVG of 1s and 0s = win percentage.

#### Practice  

- COUNT using CASE WHEN
```sql
SELECT 
	c.name AS country,
    -- Count matches in 2012/13
	COUNT(CASE WHEN m.season = '2012/2013' THEN m.id END) AS matches_2012_2013,
    -- Count matches in 2013/14
	COUNT(CASE WHEN m.season = '2013/2014' THEN m.id END) AS matches_2013_2014
FROM country AS c
LEFT JOIN match AS m
ON c.id = m.country_id
GROUP BY country;
```

- Filtering and Totalling using CASE WHEN
```sql
SELECT season,
	-- SUM the home goals
    SUM( CASE WHEN hometeam_id = 8560 THEN home_goal END) AS home_goals,
    -- SUM the away goals
    SUM( CASE WHEN awayteam_id = 8560 THEN away_goal END) AS away_goals
FROM match
-- Group the results by season
GROUP BY season
```

- Calculating Percent with CASE and AVG
```sql
SELECT 
    c.name AS country,
    -- % of tied games in 2013/2014
    AVG(CASE 
            WHEN m.season = '2013/2014' AND m.home_goal = m.away_goal THEN 1
            WHEN m.season = '2013/2014' AND m.home_goal != m.away_goal THEN 0
        END) AS ties_2013_2014,  -- Ensure alias matches the required format
    -- % of tied games in 2014/2015
    AVG(CASE 
            WHEN m.season = '2014/2015' AND m.home_goal = m.away_goal THEN 1
            WHEN m.season = '2014/2015' AND m.home_goal != m.away_goal THEN 0
        END) AS ties_2014_2015  -- Ensure alias matches the required format
FROM country AS c
LEFT JOIN matches AS m
ON c.id = m.country_id
GROUP BY country;

```

## Chapter Notes
- CASE is versatile:  
  - Creates new columns with conditional logic.  
  - Works with text, numbers, or NULLs.  
  - Can be used inside aggregate functions (COUNT, SUM, AVG).  
  - Can serve as a filter in WHERE.
