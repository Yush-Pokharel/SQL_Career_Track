# b Simple SQL for Decisions

## Answering using `GROUP BY`
**?** Conduct an analysis to see when the first customer accounts were created for each country.
```sql
SELECT country, -- For each country report the earliest date when an account was created
	MIN(date_account_start) AS first_account
FROM customers
GROUP BY country
ORDER BY 2 ASC;
```
<img width="785" height="173" alt="image" src="https://github.com/user-attachments/assets/888c58d7-fe77-4625-bdcb-12af8ab8df91" />

**?** Average movie ratings
> For each movie the average rating, the number of ratings and the number of views has to be reported. Generate a table with meaningful column names.
```sql
SELECT movie_id, 
       AVG(rating) AS avg_rating,
       COUNT(rating) AS number_ratings,
       COUNT(*) AS number_renting
FROM renting
GROUP BY movie_id
ORDER BY 2 DESC; -- Order by average rating in decreasing order
```
<img width="785" height="173" alt="image" src="https://github.com/user-attachments/assets/c310e129-dac4-4798-b74a-b256491bcca1" />

**?** Average rating per customer
> For each movie the average rating, the number of ratings and the number of views has to be reported. Generate a table with meaningful column names.
```sql
SELECT customer_id, -- Report the customer_id
      AVG(rating),  -- Report the average rating per customer
      COUNT(rating),  -- Report the number of ratings per customer
      COUNT(*)  -- Report the number of movie rentals per customer
FROM renting
GROUP BY customer_id
HAVING COUNT(*) > 7 -- Select only customers with more than 7 movie rentals
ORDER BY 2; -- Order by the average rating in ascending order
```
<img width="785" height="173" alt="image" src="https://github.com/user-attachments/assets/e980cc15-79be-456a-acf2-4f8f7d5402a3" />


## Answering by `JOIN`ing
**?** Joining renting and customers
```sql
SELECT * -- Join renting with customers
FROM renting AS r
LEFT JOIN customers AS c
ON c.customer_id = r.customer_id;
```

**?** Aggregating revenue, rentals and active customers
> The management of MovieNow wants to report key performance indicators (KPIs) for the performance of the company in 2018. They are interested in measuring the financial successes as well as user engagement. Important KPIs are, therefore, the revenue coming from movie rentals, the number of movie rentals and the number of active customers.
```sql
SELECT 
	SUM(m.renting_price), 
	COUNT(*), 
	COUNT(DISTINCT r.customer_id)
FROM renting AS r
LEFT JOIN movies AS m
ON r.movie_id = m.movie_id
-- Only look at movie rentals in 2018
WHERE EXTRACT(YEAR FROM date_renting) = 2018;
```

**?** You are asked to give an overview of which actors play in which movie.
```sql
SELECT m.title, -- Create a list of movie titles and actor names
       a.name
FROM actsin AS ai
LEFT JOIN movies AS m
ON m.movie_id = ai.movie_id
LEFT JOIN actors AS a
ON a.actor_id = ai.actor_id;
```
<img width="785" height="348" alt="image" src="https://github.com/user-attachments/assets/d5e37b30-978c-4b32-9fe1-27cf33b8f119" />


## Answering with Subqueries
**?** How much income did each movie generate? 
```sql
SELECT title, -- Report the income from movie rentals for each movie 
       SUM(renting_price) AS income_movie
FROM
       (SELECT m.title,  
               m.renting_price
       FROM renting AS r
       LEFT JOIN movies AS m
       ON r.movie_id=m.movie_id) 
AS rm
GROUP BY title
ORDER BY 2 DESC; -- Order the result by decreasing income
```
<img width="785" height="174" alt="image" src="https://github.com/user-attachments/assets/50ad7b5f-8c78-4c6f-be7d-1b2badf36c7e" />

**?** Age of actors from the USA [Max and Min]
```sql
SELECT gender, -- Report for male and female actors from the USA 
       MAX(year_of_birth), -- The year of birth of the oldest actor
       MIN(year_of_birth) -- The year of birth of the youngest actor
FROM

(
   SELECT *
   FROM actors
   WHERE nationality = 'USA'
)

AS  a  -- Give the table the name a
GROUP BY gender;
```
<img width="785" height="174" alt="image" src="https://github.com/user-attachments/assets/a65f3592-c717-4d0f-86ef-638995f64c55" />


## Answering with customer groups

**?** Indentify favorite movies for a group of customers
> Which is the favorite movie on MovieNow? Answer this question for a specific group of customers: for all customers born in the 70s.
```sql
SELECT m.title, 
COUNT(*),
AVG(r.rating)
FROM renting AS r
LEFT JOIN customers AS c
ON c.customer_id = r.customer_id
LEFT JOIN movies AS m
ON m.movie_id = r.movie_id
WHERE c.date_of_birth BETWEEN '1970-01-01' AND '1979-12-31'
GROUP BY m.title
HAVING COUNT(*) > 1 -- Remove movies with only one rental
ORDER BY 3; -- Order with highest rating first
```


**?** KPIs per country
> This time you have to prepare a similar report with KPIs for each country separately. Your manager is interested in the total number of movie rentals, the average rating of all movies and the total revenue for each country since the beginning of 2019.
```sql
SELECT 
	c.country,                         -- For each country report
	COUNT(*) AS number_renting,        -- The number of movie rentals
	AVG(r.rating) AS average_rating,   -- The average rating
	SUM(m.renting_price) AS revenue            -- The revenue from movie rentals
FROM renting AS r
LEFT JOIN customers AS c ON c.customer_id = r.customer_id
LEFT JOIN movies AS m ON m.movie_id = r.movie_id
WHERE r.date_renting >= '2019-01-01'
GROUP BY c.country;
```









