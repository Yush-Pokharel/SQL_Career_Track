# d OLAP SQL Queries

## Answering using `CUBE`
**?** Groups of customers
```sql
SELECT gender,  -- Extract information of a pivot table of gender and country for the number of customers
	   country,
	   COUNT(*)
FROM customers
GROUP BY CUBE (gender, country)
ORDER BY country;
```
<img width="785" height="242" alt="image" src="https://github.com/user-attachments/assets/5db5e2b0-3522-43f7-acfc-91a7efabc945" />



**?** Categories of movies
```sql
SELECT year_of_release,
       genre,
       COUNT(*)
FROM movies
GROUP BY CUBE (genre, year_of_release)
ORDER BY year_of_release;
```
<img width="785" height="228" alt="image" src="https://github.com/user-attachments/assets/ad065be9-5702-4557-a28b-0d22a400cce0" />



**?** Analyzing average ratings
```sql
SELECT 
    c.country, 
    m.genre, 
    AVG(r.rating) AS avg_rating -- Calculate the average rating
FROM renting AS r
LEFT JOIN movies AS m
ON m.movie_id = r.movie_id
LEFT JOIN customers AS c
ON r.customer_id = c.customer_id
GROUP BY CUBE(c.country, m.genre); -- For all aggregation levels of country and genre
```
<img width="785" height="232" alt="image" src="https://github.com/user-attachments/assets/c99ff073-8629-4975-b664-0dab898ffc8f" />


## Answering with `ROLLUP`
**?** Number of customers
```sql
-- Count the total number of customers, the number of customers for each country, and the number of female and male customers for each country
SELECT country,
       gender,
       COUNT(*)
FROM customers
GROUP BY ROLLUP (country, gender)
ORDER BY country, gender;
```
<img width="785" height="173" alt="image" src="https://github.com/user-attachments/assets/8794cef4-f422-41aa-b7bd-17a7202f72b4" />


**?** Analyzing preference of genre across countries
```sql
-- Group by each county and genre with OLAP extension
SELECT 
	c.country, 
	m.genre, 
	AVG(r.rating) AS avg_rating, 
	COUNT(*) AS num_rating
FROM renting AS r
LEFT JOIN movies AS m
ON m.movie_id = r.movie_id
LEFT JOIN customers AS c
ON r.customer_id = c.customer_id
GROUP BY ROLLUP(c.country, m.genre)
ORDER BY c.country, m.genre;
```
<img width="785" height="255" alt="image" src="https://github.com/user-attachments/assets/6d9c7aea-c801-4664-a507-51a0108181b8" />


## Answering with `GROUPING SETS`
**?** Exploring nationality and gender of actors
> For each movie in the database, the three most important actors are identified and listed in the table actors. This table includes the nationality and gender of the actors. We are interested in how much diversity there is in the nationalities of the actors and how many actors and actresses are in the list.


```sql
SELECT 
	nationality,                 -- Select nationality of the actors
    gender,                      -- Select gender of the actors
    COUNT(*)     -- Count the number of actors
FROM actors
GROUP BY GROUPING SETS (
    (nationality), 
    (gender),       
    ()              
);
```
<img width="785" height="247" alt="image" src="https://github.com/user-attachments/assets/3c1da591-75be-4ecb-818e-a213b6238896" />



**?** Exploring rating by country and gender
> Investigate the average rating of customers aggregated by country and gender.
```sql
SELECT 
	c.country, 
    c.gender,
	AVG(r.rating)
FROM renting AS r
LEFT JOIN customers AS c
ON r.customer_id = c.customer_id
-- Report all info from a Pivot table for country and gender
GROUP BY GROUPING SETS (
    (c.country, c.gender),   -- Detail by country and gender
    (c.country),             -- Subtotal by country
    (c.gender),              -- Subtotal by gender
    ()                       -- Grand total
);
```
<img width="785" height="298" alt="image" src="https://github.com/user-attachments/assets/d2ff1891-eee5-4498-8bc2-93f7abdcdfac" />



# All together
**?** Customer Preference for Genres
> You just saw that customers have no clear preference for more recent movies over older ones. Now the management considers investing money in movies of the best rated genres.

```sql
SELECT genre,
	   AVG(rating) AS avg_rating,
	   COUNT(rating) AS n_rating,
       COUNT(*) AS n_rentals,     
	   COUNT(DISTINCT m.movie_id) AS n_movies 
FROM renting AS r
LEFT JOIN movies AS m
ON m.movie_id = r.movie_id
WHERE r.movie_id IN ( 
	SELECT movie_id
	FROM renting
	GROUP BY movie_id
	HAVING COUNT(rating) >= 3 )
AND r.date_renting >= '2018-01-01'
GROUP BY genre
ORDER BY avg_rating DESC;
; -- Order the table by decreasing average rating
```
<img width="785" height="255" alt="image" src="https://github.com/user-attachments/assets/4178ddd8-a923-4c56-b145-e2a054055d7c" />










