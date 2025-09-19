# b Querying

### Why Use SQL?
SQL lets us **ask questions across relational tables**.  
- Example: Find which books James checked out in 2022.  
- Example: Compare salaries across Marketing and Accounting departments.  

SQL is ideal for **large datasets** where spreadsheets struggle, e.g., website traffic, product sales, customer reviews.

--

### Keywords
- **SELECT** → indicates which fields to retrieve  
- **FROM** → indicates which table the fields come from  

**Example:**
```
SELECT name  
FROM patrons;  

- To select multiple fields:  
SELECT card_num, name  
FROM patrons;  

- To select all fields:  
SELECT *  
FROM patrons;  
```

### SQL Strengths
SQL is most useful when **large amounts of data from multiple related areas** are stored in a relational database.

--

### Aliasing
- Rename columns in result sets using **AS**.  
- Example: Rename `name` to `first_name`:  
```
SELECT name AS first_name  
FROM employees;  
```

### DISTINCT Records
- **DISTINCT** returns unique values.  
- Example: List unique years employees were hired:  
```
SELECT DISTINCT year_hired  
FROM employees;  
```

- For multiple fields, DISTINCT ensures unique combinations:  
```
SELECT DISTINCT dept_id, year_hired  
FROM employees;  
```

### Views
- A **view** is a saved SQL query acting like a virtual table.  
- Views **do not store data**, only the query code.  
- Create a view:  
```
CREATE VIEW employee_hire_years AS  
SELECT dept_id, year_hired  
FROM employees;  
```

- Query a view like a normal table:  
```
SELECT *  
FROM employee_hire_years;  
```
--

### Practice: Querying Books Table

**Books Table Fields:**  
id, title, author, year, genre

**Tasks:**
1. Select only the `title` field: 
``` 
SELECT title  
FROM books;  
```
2. Select `title` and `author`:  
```
SELECT title, author  
FROM books;  
```
3. Select all fields:  
```
SELECT *  
FROM books;  
```
--

### Using DISTINCT with Books
1. Unique authors:  
```
SELECT DISTINCT author AS unique_author  
FROM books;  
```
2. Unique author and genre combinations:  
```
SELECT DISTINCT author, genre  
FROM books;  
```

**Create a view for future use:**  
```
CREATE VIEW library_authors AS  
SELECT DISTINCT author AS unique_author  
FROM books;  
```
--

### SQL Flavors
- SQL has multiple flavors, all following universal standards (ISO, ANSI).  
- Extra features in each flavor create differences.  

**Popular SQL Flavors:**  
1. **PostgreSQL** – free, open-source, widely used, originated at UC Berkeley.  
2. **SQL Server (T-SQL)** – Microsoft product, integrates with MS ecosystem.  

**Example Difference: Limit results**
- PostgreSQL: 
``` 
SELECT name, id  
FROM employees  
LIMIT 2;  
```

- SQL Server:  
```
SELECT TOP 2 name, id  
FROM employees;  
```

**Choosing a Flavor:**  
- Minor differences between flavors.  
- Learn fundamentals first; adapting to another flavor is easy.
