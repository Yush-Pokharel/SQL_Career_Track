# 07 Functions for Manipulating Data in PostgreSQL

### 1. Common Data Types  
PostgreSQL supports numeric, text, boolean, date/time, and JSON types.  
Type conversion (CAST, ::) allows flexible operations.  
Choosing the right type improves accuracy and performance.  

### 2. Date & Time Functions  
Functions: NOW(), CURRENT_DATE, AGE(), EXTRACT().  
Operations include intervals, differences, and formatting.  
Essential for scheduling, reporting, and time-based analysis.  

### 3. Parsing & Manipulating Text  
String functions: LENGTH, UPPER/LOWER, TRIM, SUBSTRING.  
Pattern matching: LIKE, ILIKE, SIMILAR TO, and REGEXP.  
Useful for cleaning, formatting, and extracting text data.  

### 4. Full-Text Search & Extensions  
Full-text search with to_tsvector() and to_tsquery().  
Enables language-aware searching and ranking of text.  
PostgreSQL extensions (PostGIS, hstore, etc.) extend database capabilities.  

## Summary  
PostgreSQL offers strong support for data types, text, and time operations.  
Date/time functions handle calculations and formatting.  
Text parsing enables flexible cleaning and matching.  
Full-text search and extensions add advanced capabilities beyond SQL basics.  

### Practice Recommendations  
Use proper data types for efficiency and precision.  
Apply date/time functions for time-based analytics.  
Leverage string functions for text cleaning and extraction.  
Experiment with full-text search and extensions for advanced use cases.  
