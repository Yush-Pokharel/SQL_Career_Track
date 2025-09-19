# a Relational Database
### What is SQL?
SQL (Structured Query Language) is the most widely used language for communicating with data in databases. It allows us to **access, organize, and analyze large amounts of data** through queries.



### What is a Database?
A **database** is an organized collection of data stored in tables.  
Example: A **library database** may include:
- **Books table** → stores book details  
- **Patrons table** → stores information about members  
- **Checkouts table** → tracks which patron checked out which book  

Databases are more powerful and secure than spreadsheets, handling larger data volumes with encryption and multi-user access.



### Tables, Rows, and Columns
- **Table** → a collection of data (e.g., patrons)  
- **Row (Record)** → an individual observation (e.g., Jasmin’s info)  
- **Column (Field)** → a specific attribute (e.g., name, card_num)  

📌 **Naming Conventions**:  
- lowercase names  
- underscores instead of spaces (card_num)  
- singular field names (name, not names)  



### Keys & Relationships
- **Primary Key (Unique Identifier)** → uniquely identifies each record.  
  Example: card_num in the patrons table.  
- **Relationships**: Tables connect through shared fields.  
  - checkouts.card_num → patrons.card_num  
  - checkouts.book_id → books.book_id  

This relational structure avoids duplicate data and allows powerful queries.



### Database Advantages
- Multiple users can query at the same time.  
- Queries **do not change data**; they only retrieve or present it.  
- Easier to analyze compared to one giant table or spreadsheets.


### Data Storage
- Databases are stored on **servers** (powerful computers) that handle many requests at once.  
- Data access is performed over networks.  


### Data Types in SQL
When creating tables, each field must be assigned a data type:

1. **Strings (VARCHAR)** – for text data  
   Example: name VARCHAR(100) → "Maham", "James"

2. **Integers (INT)** – for whole numbers  
   Example: card_num INT

3. **Floats (NUMERIC)** – for decimal values  
   Example: fines NUMERIC(5,2)



### Schema
A **schema** is the blueprint of a database. It shows:
- Tables included  
- Relationships between tables  
- Data types of each field  

📌 Example Library Schema:
- patrons (card_num INT, name VARCHAR, join_year INT, fines NUMERIC)  
- books (book_id INT, title VARCHAR, author VARCHAR, genre VARCHAR)  
- checkouts (checkout_id INT, card_num INT, book_id INT, checkout_date DATE)  



### Code Snippets

**Create Patrons Table**
```
CREATE TABLE patrons (  
    card_num INT PRIMARY KEY,  
    name VARCHAR(100),  
    join_year INT,  
    fines NUMERIC(5,2)  
);
```

## Practice Questions

<details>
<summary><b>Identify Keys</b></summary>

+ **Question:** In the patrons table, which field can serve as a primary key: name or card_num? Why?

+ **Answer:** card_num, because it is unique to each patron while names may repeat.
</details>
