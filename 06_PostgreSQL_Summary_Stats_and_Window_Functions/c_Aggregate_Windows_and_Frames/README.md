# c Aggregate Windows and Frames

- Aggregate functions like `SUM`, `MAX`, `MIN`, `AVG`, and `COUNT` can be used as window functions.

- Frames define which subset of rows a window function should operate on.
- Useful for cumulative totals, moving averages, and scoped maximums/minimums.

## 1.Aggregate Window Functions
- Aggregate functions can be applied across a window defined by `PARTITION BY` and `ORDER BY`.
- Example: Calculate running total of medals, max medals so far, or partition by country.

#### MAX Window Function
- Returns the maximum value in a window.
- With `ORDER BY` in the window, can calculate max medals earned so far.
- Example: Brazil’s medals in consecutive Olympic games show progressive max.

#### SUM Window Function
- Returns the sum of values in a window.
- Calculates cumulative sum (running total) when combined with `ORDER BY`.
- Example: Cumulative medals earned over consecutive Olympic games.

#### Partitioning with Aggregate Functions
- `PARTITION BY` splits rows into groups; each group has independent window calculations.
- Example: Partition by country so cumulative sums reset per country.

#### Practice
- Running totals of athlete medals
```sql
WITH Athlete_Medals AS (
  SELECT
    Athlete, COUNT(*) AS Medals
  FROM Summer_Medals
  WHERE
    Country = 'USA' AND Medal = 'Gold'
    AND Year >= 2000
  GROUP BY Athlete)

SELECT
  -- Calculate the running total of athlete medals
  athlete,
  medals,
  SUM(medals) OVER (ORDER BY athlete ASC) AS Max_Medals
FROM Athlete_Medals
ORDER BY Athlete ASC;
```
- Maximum country medals by year
```sql
WITH Country_Medals AS (
  SELECT
    Year, Country, COUNT(*) AS Medals
  FROM Summer_Medals
  WHERE
    Country IN ('CHN', 'KOR', 'JPN')
    AND Medal = 'Gold' AND Year >= 2000
  GROUP BY Year, Country)

SELECT
  -- Return the max medals earned so far per country
  country,
  year,
  medals,
  MAX(medals) OVER (PARTITION BY country
                ORDER BY year ASC) AS Max_Medals
FROM Country_Medals
ORDER BY Country ASC, Year ASC;
```
- Minimum country medals by year
```sql
WITH France_Medals AS (
  SELECT
    Year, COUNT(*) AS Medals
  FROM Summer_Medals
  WHERE
    Country = 'FRA'
    AND Medal = 'Gold' AND Year >= 2000
  GROUP BY Year)

SELECT
  year,
  Medals,
  MIN(Medals) OVER (ORDER BY year ASC) AS Min_Medals
FROM France_Medals
ORDER BY Year ASC;
```

## 2. Frames
- Frames define the subset of rows a window function operates on within a partition.
- Can be specified using `ROWS BETWEEN` or `RANGE BETWEEN` with `PRECEDING`, `CURRENT ROW`, or `FOLLOWING`.

#### ROWS BETWEEN
- Defines frame start and end relative to current row.
- Examples:
  - `ROWS BETWEEN 3 PRECEDING AND CURRENT ROW` → frame of 4 rows including current.
  - `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` → frame of 3 rows.
  - `ROWS BETWEEN 5 PRECEDING AND 1 PRECEDING` → frame of 5 rows.

#### MAX with Frame
- Without a frame: MAX calculates over all rows up to the current row.
- With a frame: MAX only considers rows within the frame, e.g., previous and current row.

#### Current and Following Rows
- Frame can look forward: `CURRENT ROW` to `1 FOLLOWING` to include next row(s).
- Example: First row’s max includes current and following row, last row has no following row.

#### Practice
- Moving maximum
```sql
WITH Scandinavian_Medals AS (
  SELECT
    Year, COUNT(*) AS Medals
  FROM Summer_Medals
  WHERE
    Country IN ('DEN', 'NOR', 'FIN', 'SWE', 'ISL')
    AND Medal = 'Gold'
  GROUP BY Year)

SELECT
  -- Select each year's medals
  year,
  medals,
  -- Get the max of the current and next years'  medals
  MAX(medals) OVER (ORDER BY year ASC
             ROWS BETWEEN CURRENT ROW
             AND 1 FOLLOWING) AS Max_Medals
FROM Scandinavian_Medals
ORDER BY Year ASC;
```

## 3. Moving Averages and Totals
- Aggregate window functions with frames can calculate moving averages and totals.
- Moving average: Average of the last n periods.
- Moving total: Sum of the last n periods.

#### Moving Average
- Define window to include previous n rows and current row.
- Example: 3-year moving average of US gold medals after 1980.

#### Moving Total
- Same as moving average but using `SUM`.
- Running total over current and previous n rows.

#### Practice
- Moving AVG
```sql
WITH Russian_Medals AS (
  SELECT
    Year, COUNT(*) AS Medals
  FROM Summer_Medals
  WHERE
    Country = 'RUS'
    AND Medal = 'Gold'
    AND Year >= 1980
  GROUP BY Year)

SELECT
  Year, Medals,
  --- Calculate the 3-year moving average of medals earned
  AVG(medals) OVER
    (ORDER BY Year ASC
     ROWS BETWEEN
     2 PRECEDING AND CURRENT ROW) AS Medals_MA
FROM Russian_Medals
ORDER BY Year ASC;
```
- Moving Total
```sql
WITH Country_Medals AS (
  SELECT
    Year, Country, COUNT(*) AS Medals
  FROM Summer_Medals
  GROUP BY Year, Country)

SELECT
  Year, Country, Medals,
  -- Calculate each country's 3-game moving total
  SUM(Medals) OVER
    (PARTITION BY country
     ORDER BY Year ASC
     ROWS BETWEEN
     2 PRECEDING AND CURRENT ROW) AS Medals_MA
FROM Country_Medals
ORDER BY Country ASC, Year ASC;
```
## 4. ROWS vs RANGE
- `ROWS BETWEEN`: Considers each row individually.
- `RANGE BETWEEN`: Treats duplicate values in `ORDER BY` as a single entity.
- Both can calculate running totals, but `ROWS` is more common in practice.
