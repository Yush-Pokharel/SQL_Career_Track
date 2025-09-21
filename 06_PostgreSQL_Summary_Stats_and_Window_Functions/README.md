# 06 PostgreSQL Summary Stats and Window Functions

### 1. Intro to Window Functions  
- Perform calculations across a set of rows related to the current row.  
- Do not collapse rows like aggregates.  
- Used for analytics, ranking, and cumulative calculations.  

### 2. Fetching, Ranking, and Paging  
- ROW_NUMBER: Assigns sequential numbers to rows.  
- RANK / DENSE_RANK: Rank rows with or without gaps.  
- Paging: Use ROW_NUMBER with LIMIT/OFFSET or window functions to extract subsets.  

### 3. Aggregate Windows and Frames  
- Windowed aggregates: SUM, AVG, MIN, MAX over partitions.  
- Frames define the subset of rows a window function considers (ROWS BETWEEN, RANGE BETWEEN).  
- Cumulative and moving calculations possible without collapsing data.  

### 4. Beyond Window Functions  
- LEAD / LAG: Access following or preceding row values.  
- FIRST_VALUE / LAST_VALUE: Get extreme values within a window.  
- Ntile: Divide rows into buckets for distribution analysis.  
- Useful for trend analysis, cohort studies, and advanced reporting.  

## Summary  
- Window functions enhance row-level analytics without collapsing rows.  
- Ranking, paging, and frame-based aggregates support detailed analysis.  
- Navigation functions enable comparison across rows.  
- Extends SQL beyond basic aggregation for analytics and reporting.  

### Practice Recommendations  
- Use ROW_NUMBER, RANK, and DENSE_RANK for ordering and paging.  
- Experiment with frames for cumulative or moving aggregates.  
- Apply LEAD, LAG, and FIRST/LAST_VALUE for row comparisons.  
- Combine window functions with aggregates for advanced analytics.  
