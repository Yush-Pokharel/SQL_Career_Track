# c Parsing and Manipulating Text
## 1. String Operations
### a. String Concatenation

#### Concatenation Operator (`||`)
- Merges two or more strings into one combined string.
- Example: Combine `first_name` and `last_name` into `full_name`.

#### CONCAT() Function
- Built-in function for string concatenation.
- Accepts one or more parameters (columns or literal values).
- Produces the same result as the `||` operator.

#### Concatenating Non-String Data
- Non-string data can also be concatenated with string data.
- Works with both the `||` operator and `CONCAT()` function.


### b. Changing Case of Strings

#### UPPER()
- Converts all characters of a string to uppercase.

#### LOWER()
- Converts all characters of a string to lowercase.

#### INITCAP()
- Converts a string to title case (capitalizes the first letter of each word).

### c. Replacing Characters in a String

#### REPLACE()
- Finds a substring and replaces it with another.
- Takes three parameters:
  1. Source string
  2. Substring to find
  3. Replacement string
- Example: Replace `'A Astounding'` with `'An Astounding'`.

#### REVERSE()
- Accepts a string and returns it in reverse order.


#### Practice 
1. Concatenating Strings

a. Piping
```sql
-- Concatenate the first_name and last_name and email 
SELECT first_name || ' ' || last_name || ' <' || email || '>' AS full_email 
FROM customer
```

b. `CONCAT()`

```sql
-- Concatenate the first_name and last_name and email
SELECT CONCAT(first_name, ' ', last_name, ' <', email, '>') AS full_email 
FROM customer
```
2. Changing Case of String
```sql
SELECT 
  -- Concatenate the category name to coverted to uppercase
  -- to the film title converted to title case
  UPPER(c.name)  || ': ' || INITCAP(f.title) AS film_category, 
  -- Convert the description column to lowercase
  LOWER(f.description) AS description
FROM 
  film AS f 
  INNER JOIN film_category AS fc 
  	ON f.film_id = fc.film_id 
  INNER JOIN category AS c 
  	ON fc.category_id = c.category_id;
```

3. Replacing string data

```sql
SELECT 
  -- Replace whitespace in the film title with an underscore
  REPLACE(title,' ', '_') AS title
FROM film; 
```
## 2. Parsing String and Character Data

### a. Determining String Length

#### CHAR_LENGTH()
- Returns the number of characters in a string.

#### LENGTH()
- Equivalent to `CHAR_LENGTH()`, interchangeable in use.


### b. Finding Character Position

#### POSITION()
- Returns the number of characters before a search string (from left to right).

#### STRPOS()
- Equivalent to `POSITION()` but with a slightly different syntax.


### c. Extracting Substrings

#### LEFT()
- Extracts the first *n* characters of a string.

#### RIGHT()
- Extracts the last *n* characters of a string.

#### SUBSTRING()
- Extracts a substring from text.
- Parameters:
  1. Source string
  2. Starting position
  3. Length of substring
- Can also use `FROM` and `FOR` syntax for flexibility.
- Useful with other functions (e.g., `POSITION`, `CHAR_LENGTH`).

#### SUBSTR()
- Equivalent to `SUBSTRING()` but only uses comma-separated parameters.

#### Practice 
1. Length of String
```sql
SELECT 
  -- Select the title and description columns
  title,
  description,
  -- Determine the length of the description column
  LENGTH(description) AS desc_len
FROM film;
```

2. Truncating string
```sql
SELECT 
  -- Select the first 50 characters of description
  LEFT(description, 50) AS short_desc
FROM 
  film AS f; 
```


3. Extracting substrings
```sql
SELECT 
  -- Select only the street name from the address table
  SUBSTRING(address FROM POSITION(' ' IN address)+1 FOR LENGTH(address))
FROM 
  address;
```

4. String manipulation
```sql
SELECT
  -- Extract the characters to the left of the '@'
  LEFT(email, POSITION('@' IN email)-1) AS username,
  -- Extract the characters to the right of the '@'
  SUBSTRING(email FROM POSITION('@' IN email)+1 FOR LENGTH(email)) AS domain
FROM customer;
```

## 3. Truncating and Padding Strings

### a. Removing Whitespace

#### TRIM()
- Removes characters from the start, end, or both.
- Defaults to removing whitespace from both ends.

#### LTRIM()
- Removes characters from the start of a string.

#### RTRIM()
- Removes characters from the end of a string.


### b. Padding Strings

#### LPAD()
- Pads a string to the left with specified characters until it reaches the desired length.
- Defaults to padding with spaces if no character is provided.
- If the target length is shorter than the string, it truncates.

#### RPAD()
- Works like `LPAD()` but pads characters to the right.

#### Practice 
1. Padding
```sql
-- Concatenate the padded first_name and last_name 
SELECT 
	RPAD(first_name, LENGTH(first_name)+1) || last_name AS full_name
FROM customer;
```
2. Trim
```sql
-- Concatenate the uppercase category name and film title
SELECT 
  CONCAT(UPPER(c.name), ': ', f.title) AS film_category, 
  -- Truncate the description remove trailing whitespace
  TRIM(LEFT(f.description, 50)) AS film_desc
FROM 
  film AS f 
  INNER JOIN film_category AS fc 
  	ON f.film_id = fc.film_id 
  INNER JOIN category AS c 
  	ON fc.category_id = c.category_id;
```

## All together
> In this exercise, we are going to use the film and category tables to create a new field called film_category by concatenating the category name with the film's title. You will also practice how to truncate text fields like the film table's description column without cutting off a word.
```sql
SELECT 
  UPPER(c.name) || ': ' || f.title AS film_category, 
  -- Truncate the description without cutting off a word
  LEFT(description, 50 - 
    -- Subtract the position of the first whitespace character
    POSITION(
      ' ' IN REVERSE(LEFT(description, 50))
    )
  ) 
FROM 
  film AS f 
  INNER JOIN film_category AS fc 
  	ON f.film_id = fc.film_id 
  INNER JOIN category AS c 
  	ON fc.category_id = c.category_id;
```
