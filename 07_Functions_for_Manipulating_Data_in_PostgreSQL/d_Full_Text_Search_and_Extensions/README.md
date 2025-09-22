# d Full Text Search and Extensions
- Full-text search for more powerful and flexible text searching.  
- Extending PostgreSQL with **user-defined data types and functions**.  

- Leveraging **extensions** to enhance search and analysis (e.g., fuzzy matching, trigram similarity).  



## 1. The LIKE Operator

- **Purpose:** Allows searching for a pattern in a column using **wildcards**.  
- **Wildcards:**
  - **`_` (underscore):** Matches exactly one character.
  - **`%` (percent):** Matches zero or more characters of variable length.
- **Examples:**
  - `LIKE 'ELF%'` matches titles starting with "ELF".
  - `LIKE '%ELF'` matches titles ending with "ELF".
- **Limitations:**
  - Case-sensitive (searching `"elf"` won’t match `"ELF"`).
  - Does not handle variations, stemming, or fuzzy matches.



### a. LIKE vs Full-Text Search

- **LIKE:** Basic, case-sensitive, pattern matching.  
- **Full-Text Search:**  
  - Case-insensitive.  
  - Accounts for word variations.  
  - Provides natural language queries.  
  - Supports **stemming**, **fuzzy matching**, and **ranking results by similarity**.  
- **Key Functions:**
  - **`to_tsvector()`**: Converts text to a `tsvector` (sorted, normalized list of words → called *lexemes*).  
  - **`to_tsquery()`**: Converts a query string into a searchable form.  
  - **Match Operator (`@@`)**: Compares `tsvector` and `tsquery` for matches.  


### b. What is Full-Text Search?

- A method to perform **natural language queries** over text data.  
- Features:
  - **Stemming**: Identifies word roots (“running” → “run”).  
  - **Fuzzy Matching**: Handles spelling errors and variations.  
  - **Ranking**: Orders results by relevance/similarity to query.  
- Even basic queries using `to_tsvector`, `to_tsquery`, and `@@` can be very powerful.


#### Practice 
- Selecting word containing GOLD
```sql
SELECT *
FROM film
-- Select only records that contain the word 'GOLD'
WHERE title LIKE '%GOLD%';
```


- TSVECTOR
```sql
-- Select the film description as a tsvector
SELECT to_tsvector(description)
FROM film;
```
- Basic full-text search
```sql
-- Select the title and description
SELECT title, description
FROM film
-- Convert the title to a tsvector and match it against the tsquery 
WHERE to_tsvector(title) @@ to_tsquery('elf');
```
## 2. Extending PostgreSQL

### a. Customizing PostgreSQL
PostgreSQL allows creating **custom data types, functions, and operators** to extend functionality.


### b. User-Defined Data Types

- **Definition:** Created using `CREATE TYPE`.  
- **Example:** Enumerated types (ENUMs) for fixed lists (e.g., days of the week).  
- **System Tables:**
  - **`pg_type`**: Stores all data types (built-in + user-defined).  
    - `typname` → data type name.  
    - `typcategory` → type category (e.g., `E` for ENUM).  
  - **`INFORMATION_SCHEMA.COLUMNS`**: Lists columns with user-defined data types.  
    - `udt_name` shows the custom type name.  


### c. User-Defined Functions

- **Definition:** Custom functions written using `CREATE FUNCTION`.  
- **Purpose:** Similar to stored procedures; bundle multiple SQL statements into one callable function.  
- **Example:** A function `squared(i)` that returns the square of an integer.  
- **In Sakila Database:**  
  - **`get_customer_balance`**: Returns balance for a customer at a given date.  
  - **`inventory_held_by_customer`**: Returns rentals not yet returned.  
  - **`inventory_in_stock`**: Checks if an inventory item is available.  

#### Practice 
- User-defined data types
```sql
-- Create an enumerated data type, compass_position
CREATE TYPE compass_position AS ENUM (
  	-- Use the four cardinal directions
  	'North', 
  	'South',
  	'East', 
  	'West'
);
```
- Getting info about user-defined data types
```sql
-- Select the column name, data type and udt name columns
SELECT column_name, data_type, udt_name
FROM INFORMATION_SCHEMA.COLUMNS 

-- Filter by the rating column in the film table
WHERE table_name ='film' AND column_name='rating';
```
## 3.  PostgreSQL Extensions

### a. Introduction
- PostgreSQL has a rich **extension framework**.  
- Extensions extend the database with specialized features.  
- Most PostgreSQL distributions come bundled with widely used extensions.  


### b. Common Extensions

- **PostGIS**: Spatial/location queries.  
- **PostPic**: Image processing within the database.  
- **fuzzystrmatch**: Fuzzy string matching functions.  
- **pg_trgm**: String similarity using trigram matching.  


### c. Managing Extensions

- **Available Extensions:**  
  - Query `pg_available_extensions` to list installable extensions.  
- **Enabled Extensions:**  
  - Query `pg_extension` to see active extensions.  
- **Load Extensions:**  
  - Use `CREATE EXTENSION` (with `IF NOT EXISTS`) to enable.  
  - Example: Loading `fuzzystrmatch` alongside built-in `plpgsql`.


### d. Fuzzy String Matching (fuzzystrmatch)

- **Levenshtein Function:**  
  - Calculates the **edit distance** between two strings (minimum edits to transform one string into another).  
  - Example: `"GUMBO"` → `"GAMBOL"` requires 2 edits (replace `U` with `A`, add `L`).  
  - Useful for **user input searches** and **NLP analysis**.


### e. String Similarity with Trigrams (pg_trgm)

- **Trigrams:** Groups of 3 consecutive characters in a string.  
- **Similarity Function:**  
  - Compares two strings based on overlapping trigrams.  
  - Returns value between **0** (no match) and **1** (perfect match).  
  - Example: `"GUMBO"` vs `"GAMBOL"` → similarity score ≈ **0.1818**.  
- Useful for **approximate matches** and **ranking results by similarity**.

#### Practice
- Enabling extensions
```sql
-- Enable the pg_trgm extension
CREATE EXTENSION IF NOT EXISTS pg_trgm;
```
- Measuring similarity
```sql
-- Select the title and description columns
SELECT 
  title, 
  description, 
  -- Calculate the similarity
  similarity(title, description)
FROM 
  film
```
- Levenshtein distance examples
```sql 
-- Select the title and description columns
SELECT  
  title, 
  description, 
  -- Calculate the levenshtein distance
  levenshtein(title, 'JET NEIGHBOR') AS distance
FROM 
  film
ORDER BY 3
```
