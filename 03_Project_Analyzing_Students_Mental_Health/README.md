# 03 Project Analyzing Students Mental Health

### Context

Does going to university in a different country affect your mental health? A Japanese international university surveyed its students in 2018 and published a study the following year, approved by several ethical and regulatory boards.  

The study found that:  
- International students have a higher risk of mental health difficulties than the general population.  
- Social connectedness (belonging to a social group) and acculturative stress (stress associated with joining a new culture) are predictive of depression.  

This project explores the `students` dataset to examine if similar trends hold for international students, and whether the length of stay (`stay`) contributes to mental health scores.



### Dataset Description

| Field Name      | Description                                       |
|-----------------|--------------------------------------------------|
| `inter_dom`     | Types of students (international or domestic)   |
| `japanese_cate` | Japanese language proficiency                     |
| `english_cate`  | English language proficiency                      |
| `academic`      | Current academic level (undergraduate or graduate) |
| `age`           | Current age of student                            |
| `stay`          | Current length of stay in years                   |
| `todep`         | Total score of depression (PHQ-9 test)           |
| `tosc`          | Total score of social connectedness (SCS test)   |
| `toas`          | Total score of acculturative stress (ASISS test) |



### Goal

Explore how the length of stay (`stay`) impacts the average mental health diagnostic scores of international students.



### Problem Breakdown

**Step 1 — Requirements**  
- Return a table with **9 rows** and **5 columns**.  
- Columns should be aliased as: `stay`, `count_int`, `average_phq`, `average_scs`, `average_as`.  
- Average columns contain the mean of `todep` (PHQ-9), `tosc` (SCS), and `toas` (ASISS), rounded to 2 decimal places.  
- `count_int` counts the number of international students per `stay`.  
- Sort results by `stay` in descending order.

**Step 2 — Inspect the data**  
```sql
    SELECT * 
    FROM students;
```
**Step 3 — Solution Query**  
```sql
    SELECT 
        stay, 
        COUNT(inter_dom) AS count_int,
        ROUND(AVG(todep), 2) AS average_phq, 
        ROUND(AVG(tosc), 2) AS average_scs, 
        ROUND(AVG(toas), 2) AS average_as
    FROM students
    WHERE inter_dom = 'Inter'
    GROUP BY stay
    ORDER BY stay DESC
    LIMIT 9;
```


### Explanation

- `COUNT(inter_dom)` counts international students for each `stay`.  
- `AVG(todep)`, `AVG(tosc)`, `AVG(toas)` compute average PHQ-9, SCS, and ASISS scores, rounded to 2 decimals.  
- `WHERE inter_dom = 'Inter'` filters only international students.  
- `GROUP BY stay` aggregates data by length of stay.  
- `ORDER BY stay DESC` sorts from longest to shortest stay.  
- `LIMIT 9` ensures the output has nine rows.



### Outcome

Running this query produces a table that allows analysis of:  
- Whether longer or shorter stays affect depression (`average_phq`).  
- The impact of social connectedness (`average_scs`) and acculturative stress (`average_as`) over time.  


Results:
<img width="1182" height="396" alt="image" src="https://github.com/user-attachments/assets/40561951-f122-4162-a2cc-90b01226b31a" />
