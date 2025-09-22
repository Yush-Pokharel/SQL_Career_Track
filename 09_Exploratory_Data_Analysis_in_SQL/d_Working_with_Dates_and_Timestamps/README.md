# d Working with Dates and Timestamps

## 1. Date comparisons
> When working with timestamps, sometimes you want to find all observations on a given day. However, if you specify only a date in a comparison, you may get unexpected results. This query:
> ```sql
> SELECT count(*) 
>   FROM evanston311
>  WHERE date_created = '2018-01-02';
> ```
> returns 0, even though there were 49 requests on January 2, 2018.
> 
> This is because dates are automatically converted to timestamps when compared to a timestamp. The time fields are all set to zero:
> ```sql
> SELECT '2018-01-02'::timestamp;
>  2018-01-02 00:00:00
>  ```
> When working with both timestamps and dates, you'll need to keep this in mind.

- Count the number of Evanston 311 requests created on January 31, 2017 by casting date_created to a date.

 ```sql
 -- Count requests created on January 31, 2017
 SELECT count(*) 
   FROM evanston311
  WHERE date_created::DATE = '2017/01/31';
 ```


## 2. Date arithematic
> You can add time to dates or timestamps using intervals. An interval is specified with a number of units and the name of a datetime field. For example:
> 
> '3 days'::interval
> '6 months'::interval
> '1 month 2 years'::interval
> '1 hour 30 minutes'::interval

- Subtract the minimum date_created from the maximum date_created.
 ```sql
-- Subtract the min date_created from the max
SELECT MAX(date_created) - MIN(date_created)
  FROM evanston311; 
 ```

- Using now(), find out how old the most recent evanston311 request was created.
 ```sql
-- How old is the most recent request?
SELECT NOW()- MAX(date_created)
  FROM evanston311;
 ```

- Adding 100 daysto current timestamp
 ```sql
-- Add 100 days to the current timestamp
SELECT now() + '100 days'::interval;

 ```

## 3. Date parts: `date_part()`
> The `date_part()` function is useful when you want to aggregate data by a unit of time across multiple larger units of time
- How many requests are created in each of the 24 months during 2016-2017?
```sql
-- Extract the month from date_created and count requests
SELECT date_part('month', date_created) AS month, 
       count(*)
  FROM evanston311
 -- Limit the date range
WHERE date_created >= '2016-01-01'
  AND date_created < '2018-01-01'
 -- Group by what to get monthly counts?
 GROUP BY month;
```
- During what hours are requests usually completed? Count requests completed by hour.
```sql
-- Count requests completed by hour
SELECT date_part('hour', date_completed) AS hour,
       count(*)
  FROM evanston311
GROUP BY hour;
```


## 4. `EXTRACT`ing Day of Week
```sql
-- Select name of the day of the week the request was created 
SELECT TO_CHAR(date_created, 'day') AS day, 
       AVG(date_completed - date_created) AS duration
  FROM evanston311 
 -- Group by the name of the day of the week and 
 -- integer value of day of week the request was created
 GROUP BY day, EXTRACT(DOW FROM date_created)
 -- Order by integer value of the day of the week 
 -- the request was created
 ORDER BY EXTRACT(DOW FROM date_created);

```


## 5. Date truncation
> Using date_trunc(), find the average number of Evanston 311 requests created per day for each month of the data. Ignore days with no requests when taking the average.

```sql
-- Aggregate daily counts by month
SELECT date_trunc('month', day) AS month,
       AVG(count)
  -- Subquery to compute daily counts
  FROM (SELECT date_trunc('day', date_created) AS day,
               COUNT(*) AS count
          FROM evanston311
         GROUP BY date_trunc('day', date_created)) AS daily_count
 GROUP BY date_trunc('month', day)
 ORDER BY month;

```


## 6. Finding missing dates
> The generate_series() function can be useful for identifying missing dates.
> 
> Recall:
> 
> generate_series(from, to, interval)
> where from and to are dates or timestamps, and interval can be specified as a string with a number and a unit of time, such as '1 month'.
> 
> Are there any days in the Evanston 311 data where no requests were created?

```sql
SELECT day
-- 1) Subquery to generate all dates
-- from min to max date_created
  FROM (SELECT generate_series(
                MIN(date_created),
                MAX(date_created),
                '1 day'
               )::date AS day
          -- What table is date_created in?
          FROM evanston311) AS all_dates
-- 4) Select dates (day from above) that are NOT IN the subquery
 WHERE day NOT IN
       -- 2) Subquery to select all date_created values as dates
       (SELECT date_created::date
          FROM evanston311);

```

## 7. Custom Aggregation Periods
> **Target** - - Find the median number of Evanston 311 requests per day in each six month period from 2016-01-01 to 2018-06-30. 


**a. Use generate_series() to create bins of 6 month intervals. Recall that the upper bin values are exclusive, so the values need to be one day greater than the last day to be included in the bin.**
```sql
-- Generate 6 month bins covering 2016-01-01 to 2018-06-30

-- Create lower bounds of bins
SELECT generate_series('2016-01-01',  -- First bin lower value
                       '2018-01-01',  -- Last bin lower value
                       '6 months'::interval) AS lower,
-- Create upper bounds of bins
       generate_series('2016-07-01',  -- First bin upper value
                       '2018-07-01',  -- Last bin upper value
                       '6 months'::interval) AS upper;

```

**b. Count the number of requests created per day. Remember to not count(*), or you will risk counting NULL values. Include days with no requests by joining evanston311 to a daily series from 2016-01-01 to 2018-06-30.**
```sql
-- Count number of requests made per day
SELECT day, COUNT(evanston311.*) AS count
-- Use a daily series from 2016-01-01 to 2018-06-30 
-- to include days with no requests
  FROM (SELECT generate_series('2016-01-01',  -- series start date
                               '2018-06-30',  -- series end date
                               '1 day'::interval)::date AS day) AS daily_series
       LEFT JOIN evanston311
       -- match day from above (which is a date) to date_created
       ON day = date_created::date
 GROUP BY day;
```

**c. Assign each daily count to a single 6 month bin by joining bins to daily_counts.
Compute the median value per bin using percentile_disc().**
```sql
-- Bins from Step 1
WITH bins AS (
     SELECT generate_series('2016-01-01',
                            '2018-01-01',
                            '6 months'::interval) AS lower,
            generate_series('2016-07-01',
                            '2018-07-01',
                            '6 months'::interval) AS upper),
-- Daily counts from Step 2
     daily_counts AS (
     SELECT day, count(date_created) AS count
       FROM (SELECT generate_series('2016-01-01',
                                    '2018-06-30',
                                    '1 day'::interval)::date AS day) AS daily_series
            LEFT JOIN evanston311
            ON day = date_created::date
      GROUP BY day)
-- Select bin bounds 
SELECT lower, 
       upper, 
       -- Compute median of count for each bin
       percentile_disc(0.5) WITHIN GROUP (ORDER BY count) AS median
  -- Join bins and daily_counts
  FROM bins
       LEFT JOIN daily_counts
       -- Where the day is between the bin bounds
       ON day >= lower
          AND day < upper
 -- Group by bin bounds
 GROUP BY lower, upper
 ORDER BY lower;
```

## 8. Monthly average with missing dates
- Find the average number of Evanston 311 requests created per day for each month of the data.

```sql
-- generate series with all days from 2016-01-01 to 2018-06-30
WITH all_days AS 
     (SELECT generate_series('2016-01-01',
                             '2018-06-30',
                             '1 day'::interval) AS date),
     -- Subquery to compute daily counts
     daily_count AS 
     (SELECT date_trunc('day', date_created) AS day,
             count(*) AS count
        FROM evanston311
       GROUP BY day)
-- Aggregate daily counts by month using date_trunc
SELECT date_trunc('month', all_days.date) AS month,
       -- Use coalesce to replace NULL count values with 0
       avg(coalesce(daily_count.count, 0)) AS average
  FROM all_days
       LEFT JOIN daily_count
       -- Joining condition
       ON all_days.date = daily_count.day
 GROUP BY month
 ORDER BY month;
```

## 9. Longest gap `BETWEEN` requests
- What is the longest time between Evanston 311 requests being submitted?
```sql
-- Compute the gaps
WITH request_gaps AS (
        SELECT date_created,
               -- use lag to get previous date
               LAG(date_created) OVER (ORDER BY date_created) AS previous,
               -- compute gap as date_created minus previous
               date_created - LAG(date_created) OVER (ORDER BY date_created) AS gap
          FROM evanston311)
-- Select the row with the maximum gap
SELECT *
  FROM request_gaps
-- Subquery to select maximum gap from request_gaps
 WHERE gap = (SELECT MAX(gap)
                FROM request_gaps);
```

# All together
## Target -
> Requests in category "Rodents- Rats" average over 64 days to resolve. Why?
> 
> Investigate in 4 steps:
> 
> Why is the average so high? Check the distribution of completion times. Hint: date_trunc() can be used on intervals.
> 
> See how excluding outliers influences average completion times.
> 
> Do requests made in busy months take longer to complete? Check the correlation between the average completion time and requests per month.
> 
> Compare the number of requests created per month to the number completed.
```sql
-- Compute monthly counts of requests created
WITH created AS (
       SELECT date_trunc('month', date_created) AS month,
              count(*) AS created_count
         FROM evanston311
        WHERE category='Rodents- Rats'
        GROUP BY month),
-- Compute monthly counts of requests completed
      completed AS (
       SELECT date_trunc('month', date_completed) AS month,
              count(*) AS completed_count
         FROM evanston311
        WHERE category='Rodents- Rats'
        GROUP BY month)
-- Join monthly created and completed counts
SELECT created.month, 
       created_count, 
       completed_count
  FROM created
       INNER JOIN completed
       ON created.month = completed.month
 ORDER BY created.month;
```
