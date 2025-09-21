# b Date Time Functions
## Adding and Subtracting Date / Time Data

| Operation Type                       | Example                                    | Result Type / Notes                                      |
|--------------------------------------|--------------------------------------------|---------------------------------------------------------|
| Subtracting dates                     | `'2025-09-21'::DATE - '2025-09-18'::DATE` | 3 (integer, days)                                      |
| Adding integer to DATE                | `'2025-09-21'::DATE + 3`                   | `2025-09-24` (adds 3 days)                             |
| Adding integer to TIMESTAMP           | `'2025-09-21 14:00'::TIMESTAMP + 3`       | `2025-09-21 14:00:03`? (use INTERVAL for clarity)      |
| AGE function                          | `AGE('2025-09-21', '2025-09-18')`         | `'3 days'` (INTERVAL)                                  |
| Using INTERVAL                        | `'2025-09-21 14:00'::TIMESTAMP + INTERVAL '3 days'` | `'2025-09-24 14:00'`                                     |
| Multiplying / dividing INTERVAL       | `INTERVAL '7 days' * 3`                    | `'21 days'`                                            |

> **Tip:** DATE arithmetic returns integers (days), TIMESTAMP arithmetic returns INTERVALs.

#### Practice 
- Adding and Subtracting
```sql
SELECT f.title, f.rental_duration,
    -- Calculate the number of days rented
    r.return_date - r.rental_date AS days_rented
FROM film AS f
     INNER JOIN inventory AS i ON f.film_id = i.film_id
     INNER JOIN rental AS r ON i.inventory_id = r.inventory_id
ORDER BY f.title;
```
- Using `AGE()`
```sql
SELECT f.title, f.rental_duration,
    -- Calculate the number of days rented
	AGE(r.return_date, r.rental_date) AS days_rented
FROM film AS f
	INNER JOIN inventory AS i ON f.film_id = i.film_id
	INNER JOIN rental AS r ON i.inventory_id = r.inventory_id
ORDER BY f.title;
```
- `INTERVAL` Arithematic
```sql
SELECT
	f.title,
 	-- Convert the rental_duration to an interval
    INTERVAL '1 day' * f.rental_duration,
 	-- Calculate the days rented as we did previously
    r.return_date - r.rental_date AS days_rented
FROM film AS f
    INNER JOIN inventory AS i ON f.film_id = i.film_id
    INNER JOIN rental AS r ON i.inventory_id = r.inventory_id
-- Filter the query to exclude outstanding rentals
WHERE r.return_date IS NOT NULL
ORDER BY f.title;
```
## Functions for Retrieving Current Date / Time

| Function                   | Example Output                           | Notes |
|-----------------------------|-----------------------------------------|-------|
| `NOW()`                     | `2025-09-21 14:33:12.123456+00`        | Current timestamp with timezone, microsecond precision |
| `NOW()::TIMESTAMP`          | `2025-09-21 14:33:12.123456`           | Remove timezone using cast |
| `CAST(NOW() AS TIMESTAMP)`  | Same as above                            | SQL-standard way of casting |
| `CURRENT_TIMESTAMP`         | Same as `NOW()`                           | Can include precision parameter |
| `CURRENT_DATE`              | `2025-09-21`                             | Date only, no time |
| `CURRENT_TIME`              | `14:33:12+00`                             | Time only, with timezone |

> Casting allows conversion between types, e.g., timestamp → date or timestamp → time.

#### Practice 
- Using `CURRENT_TIMESTAMP`  
```sql
SELECT
	CURRENT_TIMESTAMP(0)::timestamp AS right_now,
    interval '5 days' + CURRENT_TIMESTAMP(0) AS five_days_from_now;
```

## Extracting and Transforming Date / Time Data

### EXTRACT and DATE_PART

| Function       | Syntax Example                                  | Description |
|----------------|------------------------------------------------|-------------|
| `EXTRACT`      | `EXTRACT(QUARTER FROM payment_date)`           | Returns the numeric value of the specified subfield |
| `DATE_PART`    | `DATE_PART('quarter', payment_date)`           | Equivalent to EXTRACT; first parameter is a string |

**Use Case:** Aggregate revenue by quarter:

| Year | Quarter | Total Amount |
|------|---------|--------------|
| 2025 | 1       | 12,500       |
| 2025 | 2       | 18,300       |

> Numeric references in `GROUP BY` can simplify queries when using functions in `SELECT`.

### DATE_TRUNC

| Function           | Syntax Example                                 | Result |
|-------------------|------------------------------------------------|--------|
| `DATE_TRUNC`       | `DATE_TRUNC('year', payment_date)`            | `2025-01-01 00:00:00` |
| `DATE_TRUNC`       | `DATE_TRUNC('month', payment_date)`           | `2025-09-01 00:00:00` |

- Truncates timestamp or interval to the specified precision.
- Returns a TIMESTAMP or INTERVAL, not a numeric value.
- Useful for grouping timestamps at specific granularity (year, month, day).

#### Practice
- Using `EXTRACT`
```sql
SELECT 
  -- Extract day of week from rental_date
  Extract(dow from rental_date) AS dayofweek 
FROM rental 
LIMIT 100;
```
- Using `DATE_TRUC`
```sql

SELECT 
  DATE_TRUNC('day', rental_date) AS rental_day,
  -- Count total number of rentals 
  COUNT(*) AS rentals 
FROM rental
GROUP BY 1;
```
## All Combined
**TASK :**
- Extract a data set that could be used to determine what day of the week customers are most likely to rent a DVD and the likelihood that they will return the DVD late.
```sql
SELECT 
  -- Extract the day of week date part from the rental_date
  EXTRACT(dow FROM rental_date) AS dayofweek,
  AGE(return_date, rental_date) AS rental_days
FROM rental AS r 
WHERE 
  -- Use an INTERVAL for the upper bound of the rental_date 
  rental_date BETWEEN CAST('2005-05-01' AS DATE)
   AND CAST('2005-05-01' AS DATE) + INTERVAL '90 day';
```
