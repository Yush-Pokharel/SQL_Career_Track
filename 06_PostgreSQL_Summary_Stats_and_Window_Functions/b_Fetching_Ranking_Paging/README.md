# b Fetching Ranking Paging

- Window functions can fetch values from different rows, rank rows based on values, and split data into pages.

- Useful for comparing previous/next values, ranking by metrics, and paginating data for analysis or APIs.

## 1. Fetching
- Fetching functions allow retrieving values from other rows relative to the current row or absolute positions in a partition.
- **Relative functions:** `LAG`, `LEAD`
- **Absolute functions:** `FIRST_VALUE`, `LAST_VALUE`
- Partitioning can control which rows are considered related.

#### LAG
- Returns the value of a column n rows before the current row.
- Example: Determine previous year’s champion using `LAG(Champion, 1)`.
- Returns NULL if there is no previous row.

#### LEAD
- Returns the value of a column n rows after the current row.
- Example: Fetch the next two Olympic host cities using `LEAD(City, 1)` and `LEAD(City, 2)`.
- Returns NULL if there are no following rows.

### Practice 
- Future Gold Medalist
```sql
WITH Discus_Medalists AS (
  SELECT DISTINCT
    year,
    Athlete
  FROM Summer_Medals
  WHERE Medal = 'Gold'
    AND Event = 'Discus Throw'
    AND Gender = 'Women'
    AND Year >= 2000)

SELECT
  -- For each year, fetch the current and future medalists
  year,
  athlete,
  LEAD(athlete , 3) OVER (ORDER BY year ASC) AS Future_Champion
FROM Discus_Medalists
ORDER BY Year ASC;
```

#### FIRST_VALUE and LAST_VALUE
- **FIRST_VALUE:** Returns the first value in a partition or table.
- **LAST_VALUE:** Returns the last value, often requires `RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.
- Example: Fetch first and last host cities of the Olympics in a partition.

### Practice 
- First athlete by name
```sql
WITH All_Male_Medalists AS (
  SELECT DISTINCT
    Athlete
  FROM Summer_Medals
  WHERE Medal = 'Gold'
    AND Gender = 'Men')

SELECT
  -- Fetch all athletes and the first athlete alphabetically
  athlete,
  FIRST_VALUE(athlete) OVER (
    ORDER BY athlete ASC
  ) AS First_Athlete
FROM All_Male_Medalists;
```

- Last country by name
```sql
WITH Hosts AS (
  SELECT DISTINCT Year, City
    FROM Summer_Medals)

SELECT
  Year,
  City,
  -- Get the last city in which the Olympic games were held
  LAST_VALUE(city) OVER (
   ORDER BY year ASC
   RANGE BETWEEN
     UNBOUNDED PRECEDING AND
     UNBOUNDED FOLLOWING
  ) AS Last_City
FROM Hosts
ORDER BY Year ASC;
```

#### Partitioning with Fetching Functions
- `PARTITION BY` splits rows into logical groups for window functions.
- Example: Partition by Event so that LAG/LEAD only fetches previous/next row within the same event.
- ROW_NUMBER, FIRST_VALUE, LAST_VALUE reset within each partition.

## 2. Ranking
- Ranking functions assign numerical ranks to rows based on ordering criteria.
- Common ranking functions:
  - `ROW_NUMBER()`: Unique numbers for all rows.
  - `RANK()`: Same number for ties; skips ranks after ties.
  - `DENSE_RANK()`: Same number for ties; no skipped ranks.
#### Practice
- Ranking athletes by medals earned
```sql
WITH Athlete_Medals AS (
  SELECT
    Athlete,
    COUNT(*) AS Medals
  FROM Summer_Medals
  GROUP BY Athlete)

SELECT
  Athlete,
  Medals,
  -- Rank athletes by the medals they've won
  RANK() OVER (ORDER BY medals DESC) AS Rank_N
FROM Athlete_Medals
ORDER BY Medals DESC;
```
#### ROW_NUMBER
- Assigns a unique sequential number to each row.
- Useful for ordering rows regardless of repeated values.

#### RANK
- Assigns the same rank to rows with equal values.
- Skips the next rank after ties.

#### DENSE_RANK
- Assigns the same rank to rows with equal values.
- Does not skip ranks; next rank follows immediately after a tie.
#### Practice
- Ranking athletes from multiple countries
```sql
WITH Athlete_Medals AS (
  SELECT
    Country, Athlete, COUNT(*) AS Medals
  FROM Summer_Medals
  WHERE
    Country IN ('JPN', 'KOR')
    AND Year >= 2000
  GROUP BY Country, Athlete
  HAVING COUNT(*) > 1)

SELECT
  Country,
  -- Rank athletes in each country by the medals they've won
  Athlete,
  DENSE_RANK() OVER (PARTITION BY country
                ORDER BY Medals DESC) AS Rank_N
FROM Athlete_Medals
ORDER BY Country ASC, RANK_N ASC;
```

#### Ranking with Partitioning
- Use `PARTITION BY` to rank rows within specific groups.
- Example: Rank athletes separately by country so that ranks are independent across partitions.

## 3. Paging
- Paging splits data into roughly equal chunks for easier analysis or API responses.
- Window function: `NTILE(n)` divides rows into n approximately equal groups.

#### NTILE
- Takes a number `n` and splits rows into n pages.
- Useful for quartiles, top/middle/bottom thirds, or other chunked analysis.
- Example: Split 67 Olympic disciplines into 15 pages (~4–5 rows per page).

#### Top, Middle, Bottom Thirds
- Use NTILE(3) to divide rows into thirds based on a metric, such as medals awarded.
- Assigns 1 to top third, 2 to middle, 3 to bottom.
- Can be combined with aggregation to calculate averages per third.

#### Practice 
- Paging events
```sql
WITH Events AS (
  SELECT DISTINCT Event
  FROM Summer_Medals)
  
SELECT
  --- Split up the distinct events into 111 unique groups
  Event,
  NTILE(111) OVER (ORDER BY Event ASC) AS Page
FROM Events
ORDER BY Event ASC;
```
- Top, middle, and bottom thirds
```sql
WITH Athlete_Medals AS (
  SELECT Athlete, COUNT(*) AS Medals
  FROM Summer_Medals
  GROUP BY Athlete
  HAVING COUNT(*) > 1),
  
  Thirds AS (
  SELECT
    Athlete,
    Medals,
    NTILE(3) OVER (ORDER BY Medals DESC) AS Third
  FROM Athlete_Medals)
  
SELECT
  -- Get the average medals earned in each third
  third,
  avg(medals) AS Avg_Medals
FROM Thirds
GROUP BY Third
ORDER BY Third ASC;
```
