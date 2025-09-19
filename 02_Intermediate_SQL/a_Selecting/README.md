# a Selecting

This section focuses on selecting data from tables using SQL, counting records, handling duplicates, and understanding query execution.

## Key Concepts

- **Queries:** Requests for data from a database.
- **COUNT():** Returns the number of records in a field or table. Can be combined with `DISTINCT` to count unique values.
- **SELECT DISTINCT:** Returns unique values from a field.
- **Aliasing:** Use `AS` to rename fields in the result set for clarity.
- **Processing order:** SQL processes `FROM` first, then `SELECT`, and finally any result refinements like `LIMIT`.
- **Debugging:** Common errors include missing commas, misspelled keywords, or incorrect capitalization.

## Practice Examples

- Count total records in the people table:  
```
SELECT COUNT(*) AS count_records 
FROM people
```
- Count records with a birthdate: 
``` 
SELECT COUNT(birthdate) AS count_birthdate 
FROM people
```
- Count records for multiple fields (language, country):  
```
SELECT 
   COUNT(language) AS count_languages, 
   COUNT(country) AS count_countries 
FROM films
```
- Return unique values (countries):  
```
SELECT DISTINCT country FROM films
```
- Count unique countries:  
```
SELECT COUNT(DISTINCT country) AS count_distinct_countries 
FROM films
```
