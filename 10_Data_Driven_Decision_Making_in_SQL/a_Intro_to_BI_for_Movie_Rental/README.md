# a Intro to BI for Movie Rental
This overall module covers the way learnt SQL can be applied to answer questions for Business Decision making through data stored in databases.


## Exploring a table
```sql
SELECT *  -- Select all
FROM renting;        -- From table renting
```
<img width="785" height="251" alt="image" src="https://github.com/user-attachments/assets/c39ac5fb-d4b2-4eeb-a8fa-fdb5f9465b48" />

```sql
SELECT movie_id,  -- Select all columns needed to compute the average rating per movie
       rating
FROM renting;
```
<img width="785" height="251" alt="image" src="https://github.com/user-attachments/assets/e8448b2b-303c-4de5-aac6-e4e6e7f22571" />


## Working with dates
**?** Which movies were rented on October 9th, 2018
```sql
SELECT *
FROM renting
WHERE date_renting = '2018/10/09'::TIMESTAMP; -- Movies rented on October 9th, 2018
```
<img width="785" height="144" alt="image" src="https://github.com/user-attachments/assets/f1022012-eacb-45a4-a1ca-b29a4aadc2e3" />

## Selecting movies
**?** Movies that are not dramas
```sql
SELECT *
FROM movies
WHERE genre <> 'Drama'; -- All genres except drama
```
<img width="785" height="144" alt="image" src="https://github.com/user-attachments/assets/70157db5-6a1b-461d-9978-7d380a48e27a" />


**?** Movies with title 'Showtime' and 'Love Actually' and 'The Fighter'
```sql
SELECT *
FROM movies
WHERE title IN ('Showtime', 'Love Actually', 'The Fighter'); -- Select all movies with the given titles
```
<img width="785" height="144" alt="image" src="https://github.com/user-attachments/assets/6a71de2c-8cb9-4e69-93da-a48717c09142" />

## Summarizing Information
**?** Number of customers from the 80s
```sql
SELECT COUNT(customers) -- Count the total number of customers
FROM customers
WHERE date_of_birth BETWEEN '1980-01-01' AND '1989-12-31';
```
**?** Number of countries where the Company has customers
```sql
SELECT COUNT(DISTINCT country)   -- Count the number of countries
FROM customers;
```
**?** Rating statistics of movie number 25
```sql
SELECT MIN(rating) AS min_rating,     -- Calculate the minimum rating
       MAX(rating) AS max_rating,     -- Calculate the maximum rating
       AVG(rating) AS avg_rating,     -- Calculate the average rating
       COUNT(rating) AS number_ratings -- Count the number of ratings
FROM renting
WHERE movie_id = 25;                  -- Select all records of the movie with ID 25
```
**?** Examining annual rental 
> You are asked to provide a report about the development of the company. Specifically, your manager is interested in the total number of movie rentals, the total number of ratings and the average rating of all movies since the beginning of 2019.

```sql
SELECT 
	COUNT(*) AS number_renting,
	AVG(rating) AS average_rating, 
    COUNT(rating) AS number_ratings -- Add the total number of ratings here.
FROM renting
WHERE date_renting >= '2019-01-01';
```
