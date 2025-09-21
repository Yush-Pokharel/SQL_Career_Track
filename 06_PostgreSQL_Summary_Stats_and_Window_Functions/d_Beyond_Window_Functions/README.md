# d Beyond Window Functions
## 1. Pivoting

Pivoting transforms a table by converting unique values from one column into new columns, making the table easier to scan.  

**Before Pivoting: Gold Medals (2008 & 2012)**  

  | Country | Year | Awards |
  |---------|------|--------|
  | USA     | 2008 | 36     |
  | USA     | 2012 | 46     |
  | CHN     | 2008 | 51     |
  | CHN     | 2012 | 38     |
  | RUS     | 2008 | 23     |
  | RUS     | 2012 | 24     |

**After Pivoting by Year**  

  | Country | 2008 | 2012 |
  |---------|------|------|
  | USA     | 36   | 46   |
  | CHN     | 51   | 38   |
  | RUS     | 23   | 24   |

**Key Concept:** Pivoting makes vertically structured data horizontal, improving readability, especially for chronologically ordered columns.

#### Practice
- Basic Pivot
```sql
-- Create the correct extension to enable CROSSTAB
CREATE EXTENSION IF NOT EXISTS tablefunc;

SELECT * FROM CROSSTAB($$
  SELECT
    Gender, Year, Country
  FROM Summer_Medals
  WHERE
    Year IN (2008, 2012)
    AND Medal = 'Gold'
    AND Event = 'Pole Vault'
  ORDER By Gender ASC, Year ASC;
-- Fill in the correct column names for the pivoted table
$$) AS ct (Gender VARCHAR,
           "2008" VARCHAR,
           "2012" VARCHAR)

ORDER BY Gender ASC;
```

- Pivot with Ranking
```sql
-- Count the gold medals per country and year
SELECT
  country,
  year,
  COUNT(*) AS Awards
FROM Summer_Medals
WHERE
  Country IN ('FRA', 'GBR', 'GER')
  AND Year IN (2004, 2008, 2012)
  AND Medal = 'Gold'
GROUP BY country, year
ORDER BY Country ASC, Year ASC
```

## 2. ROLLUP and CUBE

These operations help calculate **group-level totals** and **grand totals**.  

**Example: Medal Counts by Country and Medal Type**  

  | Country | Medal  | Count |
  |---------|--------|-------|
  | China   | Gold   | 117   |
  | China   | Silver | 67    |
  | Russia  | Gold   | 45    |
  | Russia  | Silver | 33    |

### ROLLUP

- `ROLLUP(Country, Medal)` adds extra rows for hierarchical totals.  

  | Country | Medal  | Count |
  |---------|--------|-------|
  | China   | Gold   | 117   |
  | China   | Silver | 67    |
  | China   | NULL   | 184   |
  | Russia  | Gold   | 45    |
  | Russia  | Silver | 33    |
  | Russia  | NULL   | 78    |
  | NULL    | NULL   | 262   |

**Interpretation:**  
- `NULL` in Medal → Country-level total  
- `NULL` in both → Grand total  

### CUBE

- `CUBE(Country, Medal)` generates all possible group-level totals, including **Medal-level totals**.  

  | Country | Medal  | Count |
  |---------|--------|-------|
  | China   | Gold   | 117   |
  | China   | Silver | 67    |
  | China   | NULL   | 184   |
  | Russia  | Gold   | 45    |
  | Russia  | Silver | 33    |
  | Russia  | NULL   | 78    |
  | NULL    | Gold   | 162   |
  | NULL    | Silver | 100   |
  | NULL    | NULL   | 262   |

**Key Concept:**  
- Use **ROLLUP** for hierarchical totals (dates, categories)  
- Use **CUBE** for all possible totals, non-hierarchical  

#### Practice
- Country-level subtotals
```sql
-- Count the gold medals per country and gender
SELECT
  country,
  gender,
  COUNT(*) AS Gold_Awards
FROM Summer_Medals
WHERE
  Year = 2004
  AND Medal = 'Gold'
  AND Country IN ('DEN', 'NOR', 'SWE')
-- Generate Country-level subtotals
GROUP BY country, ROLLUP(gender)
ORDER BY Country ASC, Gender ASC;
```

- All group level subtotals
```sql
-- Count the medals per gender and medal type
SELECT
  gender,
  medal,
  COUNT(*) AS Awards
FROM Summer_Medals
WHERE
  Year = 2012
  AND Country = 'RUS'
-- Get all possible group-level subtotals
GROUP BY CUBE(gender, medal)
ORDER BY Gender ASC, Medal ASC;
```

## 3. Useful Functions

### COALESCE
- Replaces `NULL` values with a specified default.
- Example: Replace `NULL` in ROLLUP results  

  | Country | Medal      | Count |
  |---------|------------|-------|
  | China   | Gold       | 117   |
  | China   | Silver     | 67    |
  | China   | All Medals | 184   |
  | Russia  | Gold       | 45    |
  | Russia  | Silver     | 33    |
  | Russia  | All Medals | 78    |
  | Both Countries | All Medals | 262   |


### STRING_AGG
- Combines multiple row values into a single string with a separator.
- Example: Compress ranking results for 2012 Gymnastics  

  | Rank | Countries                   |
  |------|-----------------------------|
  | 1    | USA, CHN, RUS               |


**Key Concept:**  
- Reduces row count and presents data more compactly.  
- Often used with pivoted or aggregated data.

#### Practice
- Cleaning up results
```sql
SELECT
  -- Replace the nulls in the columns with meaningful text
  COALESCE(Country, 'All countries') AS Country,
  COALESCE(Gender, 'All genders') AS Gender,
  COUNT(*) AS Awards
FROM Summer_Medals
WHERE
  Year = 2004
  AND Medal = 'Gold'
  AND Country IN ('DEN', 'NOR', 'SWE')
GROUP BY ROLLUP(Country, Gender)
ORDER BY Country ASC, Gender ASC;
```

- Summarizing results
```sql
WITH Country_Medals AS (
  SELECT
    Country,
    COUNT(*) AS Medals
  FROM Summer_Medals
  WHERE Year = 2000
    AND Medal = 'Gold'
  GROUP BY Country)

  SELECT
    Country,
    -- Rank countries by the medals awarded
    RANK() OVER(ORDER BY medals DESC) AS Rank
  FROM Country_Medals
  ORDER BY Rank ASC;
```
