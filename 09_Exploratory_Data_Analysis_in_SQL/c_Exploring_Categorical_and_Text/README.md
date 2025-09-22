# c Exploring Categorical Data and Unstructured Text

## 1. Trimming
> Some of the street values in evanston311 include house numbers with # or / in them. In addition, some street values end in a ..

> Remove the house numbers, extra punctuation, and any spaces from the beginning and end of the street values as a first attempt at cleaning up the values.
```sql
SELECT distinct street,
       -- Trim off unwanted characters from street
       trim(street, '0123456789 #/.') AS cleaned_street
  FROM evanston311
 ORDER BY cleaned_street;
```


## 2. Exploring unstructured text
> The description column of evanston311 has the details of the inquiry, while the category column groups inquiries into different types. How well does the category capture what's in the description?

> Find inquires that mention trash or garbage in the description without trash or garbage being in the category. What are the most frequent categories for such inquiries?

**a. Using `ILIKE` to count rows where description contains 'trash' `OR` 'garbage'**
```sql
-- Count rows
SELECT count(*)
  FROM evanston311
 -- Where description includes trash or garbage
 WHERE description ILIKE '%trash%'
    OR description ILIKE '%garbage%';
```
**b. 'category' values are in title case, using `LIKE` to find 'category' with 'Trash' `OR` 'Garbage'**
```sql
-- Select categories containing Trash or Garbage
SELECT category
  FROM evanston311
 -- Use LIKE
 WHERE category ILIKE '%trash%'
    OR category ILIKE '%garbage%';
```
**c. `COUNT` rows where description includes 'trash' `OR` 'garbage' but category does not**
```sql
-- Count rows
SELECT Count(*)
  FROM evanston311 
 -- description contains trash or garbage (any case)
 WHERE ( description ILIKE '%trash%'
    OR description ILIKE '%garbage%')
 -- category does not contain Trash or Garbage
   AND category NOT LIKE '%Trash%'
   AND category NOT LIKE '%Garbage%';
```

**d. Find the most common categories for rows with a description about trash that don't have a trash-related category.**
```sql
-- Count rows with each category
SELECT category, count(*)
  FROM evanston311 
 WHERE (description ILIKE '%trash%'
    OR description ILIKE '%garbage%') 
   AND category NOT LIKE '%Trash%'
   AND category NOT LIKE '%Garbage%'
 -- What are you counting?
 GROUP BY category
 ORDER BY count DESC
 LIMIT 10;
```


## 3. `CONCAT` strings

```sql
-- Concatenate house_num, a space, and street and trim spaces from the start of the result
SELECT TRIM(LEADING FROM CONCAT(house_num, ' ',street)) AS address
  FROM evanston311;
```


## 4. Split strings on delimiter

>  The street suffix is the part of the street name that gives the type of street, such as Avenue, Road, or Street. In the Evanston 311 data, sometimes the street suffix is the full word, while other times it is the abbreviation.

> Extract just the first word of each street value to find the most common streets regardless of the suffix.
```sql
-- Select the first word of the street value
SELECT split_part(street, ' ', 1) AS street_name, 
       count(*)
  FROM evanston311
 GROUP BY street_name
 ORDER BY count DESC
 LIMIT 20;
```


## 5. Shorten long strings
> To indicate that more data is available, concatenate '...' to the end of any shortened description. To do this, you can use a CASE WHEN statement to add '...' only when the string length is greater than 50.

> Select the first 50 characters of description when description starts with the word "I".

```sql
-- Select the first 50 chars when length is greater than 50
SELECT CASE WHEN length(description) > 50
            THEN LEFT(description, 50) || '...'
       -- otherwise just select description
       ELSE description
       END
  FROM evanston311
 -- limit to descriptions that start with the word I
 WHERE description LIKE 'I %'
 ORDER BY description;
```


## 6. Group and recode values
> There are almost 150 distinct values of evanston311.category. But some of these categories are similar, with the form "Main Category - Details". We can get a better sense of what requests are common if we aggregate by the main category.

> To do this, create a temporary table recode mapping distinct category values to new, standardized values. Make the standardized values the part of the category before a dash ('-'). 

> Then the evanston311 table can be joined to recode to group requests by the new standardized category values.

```sql
-- Fill in the command below with the name of the temp table
DROP TABLE IF EXISTS recode;

-- Create and name the temporary table
CREATE TEMP TABLE recode AS
-- Write the select query to generate the table with distinct values of category and standardized values
  SELECT DISTINCT category, 
         TRIM(split_part(category, '-', 1)) AS standardized
    -- What table are you selecting the above values from?
    FROM evanston311;
    
-- Look at a few values before the next step
SELECT DISTINCT standardized 
  FROM recode
 WHERE standardized LIKE 'Trash%Cart'
    OR standardized LIKE 'Snow%Removal%';
```

## 7. Creating table with indicator variables
> Determine whether medium and high priority requests in the evanston311 data are more likely to contain requesters' contact information: an email address or phone number.
> - Emails contain an @.
> - Phone numbers have the pattern of three characters, dash, three characters, dash, four characters. 

```sql
-- To clear table if it already exists
DROP TABLE IF EXISTS indicators;

-- Create the indicators temp table
CREATE TEMP TABLE indicators AS
  -- Select id
  SELECT id, 
         -- Create the email indicator (find @)
         CAST (description LIKE '%@%' AS integer) AS email,
         -- Create the phone indicator
         CAST (description LIKE '%___-___-____%' AS integer) AS phone 
    -- What table contains the data? 
    FROM evanston311;

-- Inspect the contents of the new temp table
SELECT *
  FROM indicators;
```
