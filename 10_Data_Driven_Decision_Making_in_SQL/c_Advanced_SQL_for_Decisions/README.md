# c Advanced SQL for Decisions


## Answering using Nested Queries
**?** Your manager wants you to make a list of movies excluding those which are hardly ever watched. This list of movies will be used for advertising. List all movies with more than 5 views using a nested query which is a powerful tool to implement selection conditions.

```sql
SELECT *
FROM movies
WHERE movie_id IN -- Select movie IDs from the inner query
	(SELECT movie_id
	FROM renting
	GROUP BY movie_id
	HAVING COUNT(*) > 5)
```
<img width="785" height="253" alt="image" src="https://github.com/user-attachments/assets/64285740-c768-4fe5-86a6-740423f8b736" />


**?** Frequent customers
```sql
SELECT *
FROM customers
WHERE customer_id IN           -- Select all customers with more than 10 movie rentals
	(SELECT customer_id
	FROM renting
	GROUP BY customer_id
	HAVING COUNT(*)>10);
```
<img width="785" height="253" alt="image" src="https://github.com/user-attachments/assets/2119f0ff-b442-45ad-bc04-6594c9e3fc3e" />


**?** Movies with rating above average
> For the advertising campaign your manager also needs a list of popular movies with high ratings. Report a list of movies with rating above average.
```sql
SELECT title -- Report the movie titles of all movies with average rating higher than the total average
FROM movies
WHERE movie_id IN
	(SELECT movie_id
	 FROM renting
     GROUP BY movie_id
     HAVING AVG(rating) > 
		(SELECT AVG(rating)
		 FROM renting));
```

## Answering using correlated queries
**?** Analyzing customer behaviour
> A new advertising campaign is going to focus on customers who rented fewer than 5 movies. Use a correlated query to extract all customer information for the customers of interest.
```sql
-- Count movie rentals of customer 45
SELECT COUNT(*)
FROM renting AS r
WHERE customer_id = 45;
```

**?** Customers who gave low rating
```sql
SELECT *
FROM customers AS c
WHERE 4 > -- Select all customers with a minimum rating smaller than 4 
	(SELECT MIN(rating)
	FROM renting AS r
	WHERE r.customer_id = c.customer_id);
```
<img width="785" height="232" alt="image" src="https://github.com/user-attachments/assets/50b00677-6757-4bad-a286-6e7ebd5e0a26" />

**?** Movies and ratings with correlated queries
> Report a list of movies that received the most attention on the movie platform,
```sql
SELECT *
FROM movies AS m
WHERE 5 < (
    SELECT COUNT(*) 
    FROM renting AS r 
    WHERE r.movie_id = m.movie_id
    AND r.rating IS NOT NULL
);
```

## Answering with `EXISTS`
**?** Customers with at least one rating
```sql
SELECT *
FROM customers AS c  -- Select all customers
WHERE EXISTS (
    SELECT *
    FROM renting AS r
    WHERE r.rating IS NOT NULL 
    AND r.customer_id = c.customer_id
);
```

**?** Actors in comedies
> In order to analyze the diversity of actors in comedies, first, report a list of actors who play in comedies and then, the number of actors for each nationality playing in comedies.
```sql
SELECT a.nationality,  -- Report the nationality and number of actors for each nationality
COUNT(*) 
FROM actors AS a
WHERE EXISTS
	(SELECT ai.actor_id
	 FROM actsin AS ai
	 LEFT JOIN movies AS m
	 ON m.movie_id = ai.movie_id
	 WHERE m.genre = 'Comedy'
	 AND ai.actor_id = a.actor_id)
GROUP BY a.nationality;
```
<img width="785" height="232" alt="image" src="https://github.com/user-attachments/assets/a034ad11-9c31-49b0-b60f-68f593907426" />



## Answering with `UNION` and `INTERSECT`
**?** Customers with at least one rating
> `INTERSECT`
```sql
SELECT name, 
       nationality, 
       year_of_birth
FROM actors
WHERE nationality <> 'USA'
INTERSECT -- Select all actors who are not from the USA and who are also born after 1990
SELECT name, 
       nationality, 
       year_of_birth
FROM actors
WHERE year_of_birth > 1990;
```
> `UNION`
```sql
SELECT name, 
       nationality, 
       year_of_birth
FROM actors
WHERE nationality <> 'USA'
UNION -- Select all actors who are not from the USA and all actors who are born after 1990
SELECT name, 
       nationality, 
       year_of_birth
FROM actors
WHERE year_of_birth > 1990;
```

**?** Dramas with high ratings
```sql
SELECT *
FROM movies
WHERE movie_id IN (
    SELECT movie_id
    FROM movies
    WHERE genre = 'Drama'
    INTERSECT
    SELECT movie_id
    FROM renting
    GROUP BY movie_id
    HAVING AVG(rating) > 9
);
```










