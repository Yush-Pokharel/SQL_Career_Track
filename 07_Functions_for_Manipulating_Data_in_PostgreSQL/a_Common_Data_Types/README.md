# a Common Data Types
## Common Data Types

PostgreSQL supports a robust set of native data types:

| Type Category       | Examples                       | Notes |
|--------------------|--------------------------------|-------|
| Text               | CHAR, VARCHAR, TEXT            | Fixed or variable length character data; TEXT has unlimited length |
| Numeric            | INT, DECIMAL                   | Integers or floating point numbers with precision |
| Date & Time        | DATE, TIME, TIMESTAMP, INTERVAL | Store dates, times, timestamps, and periods of time |
| Arrays             | Any native type with `[]`      | Multi-dimensional, variable-length arrays |

### Determining Column Types from Existing Tables

Query `INFORMATION_SCHEMA` to get column types. Example output from `film` table:

| Column Name       | Data Type |
|------------------|-----------|
| title            | VARCHAR   |
| description      | TEXT      |
| release_year     | INT       |
| special_features | ARRAY     |

#### Practice
- Getting information about your database
```sql
 -- Select all columns from the TABLES system database
 SELECT * 
 FROM INFORMATION_SCHEMA.TABLES
 -- Filter by schema
 WHERE table_schema = 'public';
```
- Determining data types
```sql
-- Get the column name and data type
SELECT
 	column_name, 
    data_type
-- From the system database information schema
FROM INFORMATION_SCHEMA.COLUMNS 
-- For the customer table
WHERE table_name = 'customer';
```

## Date and Time Data Types

### TIMESTAMP
- Contains date and time with microsecond precision.
- Example: `2025-09-21 14:33:12.123456`
- Useful for exact points in time like payments or updates.

### DATE and TIME
- **DATE**: stores only date, e.g., `2025-09-21`
- **TIME**: stores only time, e.g., `14:33:12`
- Often extracted from TIMESTAMP when full datetime precision is unnecessary.

### INTERVAL
- Represents a period of time (years, months, days, hours, seconds)
- Example: Adding `INTERVAL '3 days'` to `rental_date` to calculate expected return dates.

### Notes
- TIMESTAMP and TIME can be stored with or without timezone. Default is **without time zone**.

#### Practice
- Interval data types
```sql
SELECT
 	-- Select the rental and return dates
	rental_date,
	return_date,
 	-- Calculate the expected_return_date
	rental_date + INTERVAL '03 DAYS' AS expected_return_date
FROM rental;
```

## Working with ARRAYs

Arrays are similar to programming language arrays and can be multi-dimensional.

### Creating an ARRAY Table

| Column Name  | Data Type        | Description                     |
|--------------|-----------------|---------------------------------|
| student_id   | INT             | Unique ID for student           |
| email        | TEXT[][]        | Nested array: type and address  |
| test_scores  | INT[]           | Array of numeric test scores    |

### Example Records

| student_id | email                                 | test_scores    |
|------------|---------------------------------------|---------------|
| 1          | {{'work','abc@example.com'}}          | {78, 85, 92}  |
| 2          | {{'work'}}                             | {90, 88}      |

### Accessing ARRAYs
- Indexing starts at 1.
- Example: `email[1][1]` → first element of the first nested array.

### Searching ARRAYs
- Use standard `WHERE` with array index: `WHERE email[1]='work'`

### ARRAY Functions and Operators

| Function / Operator | Description |
|--------------------|-------------|
| `ANY`              | Checks if any element of the array matches a value |
| `@>` (contains)    | Checks if array contains a value or sub-array |

**Example:**

| Query                   | Result |
|-------------------------|--------|
| `email[2]='other'`      | NULL for second record (no second email) |
| `email @> '{"other"}'`  | Returns records containing 'other' in any position |

#### Practice 
- Accessing data in an ARRAY
```sql
-- Select the title and special features column 
SELECT 
  title, 
  special_features 
FROM film
-- Use the array index of the special_features column
WHERE special_features[2] = 'Deleted Scenes';
```
```sql
-- Select the title and special features column 
SELECT 
  title, 
  special_features 
FROM film
-- Use the array index of the special_features column
WHERE special_features[1] = 'Trailers';
```
- Searching ARRAY with ANY
```sql
SELECT
  title, 
  special_features 
FROM film 
-- Modify the query to use the ANY function 
WHERE 'Trailers' = ANY (special_features);
```

- Searching ARRAY with @>
> WHERE array_name @> ARRAY['search text'] :: type[]
```sql
SELECT 
  title, 
  special_features 
FROM film 
-- Filter where special_features contains 'Deleted Scenes'
WHERE special_features @> ARRAY['Deleted Scenes'];
```
