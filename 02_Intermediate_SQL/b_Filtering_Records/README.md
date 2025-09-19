# b Filtering Records

This section covers filtering data in SQL using `WHERE`, handling multiple criteria, working with text, patterns, and managing missing values (`NULL`).

## Key Concepts

- **WHERE with comparison operators:**  
  Filter numbers or dates using: `>`, `<`, `>=`, `<=`, `=`, `<>` (not equal).  

- **Filtering strings:**  
  Use single quotes around string values: `WHERE country = 'Japan'`.

- **Multiple criteria:**  
  - `AND`: both conditions must be true.  
  - `OR`: at least one condition must be true.  
  - `BETWEEN`: filter a range inclusively.

- **Pattern matching:**  
  - `LIKE`: find patterns using `%` (zero or more characters) or `_` (single character).  
  - `NOT LIKE`: exclude a pattern.  
  - `IN`: filter multiple specific values without chaining OR.

- **Combining filters:**  
  Multiple operators can be combined with parentheses to control execution order.

- **NULL values:**  
  - `NULL` represents missing or unknown values.  
  - `IS NULL`: find missing values.  
  - `IS NOT NULL`: exclude missing values.  
  - `COUNT(field)` and `COUNT(*) WHERE IS NOT NULL` both count non-missing values.

## Practice Examples

- Filter numbers:  
```
SELECT film_id, imdb_score 
FROM reviews 
WHERE imdb_score > 7.0  
```
```
SELECT film_id, facebook_likes 
FROM reviews 
WHERE facebook_likes < 1000 LIMIT 10  
```
- Filter text:  
```
SELECT COUNT(language) AS count_spanish 
FROM films 
WHERE language = 'Spanish'  
```
- Multiple criteria with AND/OR:  
```
SELECT title, release_year 
FROM films 
WHERE language = 'German' AND release_year < 2000  
```
```
SELECT title, release_year 
FROM films 
WHERE release_year = 1990 OR release_year = 1999  
```
```
SELECT title, release_year 
FROM films 
WHERE release_year BETWEEN 1990 AND 2000  
```
- Pattern matching:  
```
SELECT name 
FROM people 
WHERE name LIKE 'B%'  
```
```
SELECT name 
FROM people 
WHERE name NOT LIKE 'A%'  
```
- Using IN:  
```
SELECT title, release_year 
FROM films 
WHERE release_year IN (1990, 2000) 
   AND duration > 120  
```
```
SELECT title, certification, language 
FROM films  
WHERE language IN ('English', 'Italian', 'Greek') 
   AND certification IN ('R', 'NC-17')  
```
- Combining filters (complex query example):  
```
SELECT COUNT(DISTINCT title) AS nineties_english_films_for_teens  
FROM films  
WHERE release_year BETWEEN 1990 AND 1999  
   AND language = 'English'  
   AND certification IN ('G', 'PG', 'PG-13')  
```
- Handling NULL:  
```
SELECT COUNT(*) FROM people WHERE birthdate IS NULL
```
```  
SELECT COUNT(*) FROM people WHERE birthdate IS NOT NULL
```
