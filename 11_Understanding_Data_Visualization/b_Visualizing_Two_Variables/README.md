# b Visualizing Two Variables

# Scatter Plots

## When to Use
- Use when you have **two continuous variables**.  
- Purpose: understand their relationship (e.g., does one increase as the other increases?).  

## Example: LA County Home Prices
<img width="1323" height="590" alt="image" src="https://github.com/user-attachments/assets/b7e7d2d0-daaa-4841-bace-1b0be09d2a50" />

- Dataset: number of bedrooms, sale price (millions), area (sq. ft).  
- Scatter plot of **price vs. area**.  
- Problem: points cluster bottom-left → hard to read.  
- Fix: apply **logarithmic scales** → spreads points more evenly.  

## Correlation
- Measures how well a straight line fits points.  
- **Positive correlation:** values increase together.  
- **Negative correlation:** one increases as the other decreases.  
- **No correlation:** variables unrelated.  
- Reminder: Datasaurus Dozen → same correlation, different shapes → correlation only useful with linear relationships.  

## Adding Trend Lines
<img width="768" height="543" alt="image" src="https://github.com/user-attachments/assets/dcf3f394-277b-4c23-ad6b-829a6bead89e" />

- Straight line helps test linear relationships.  
- On log-log scales: linear trend fits price vs. area → log(area) ↑ ⇒ log(price) ↑ linearly.  
- If straight line fits poorly → use **smooth curve**.  
- Example: price increases **faster than linear** as area grows.  



# Line Plots

## Relation to Scatter Plots
- Close relative, but connects **consecutive points**.  

## Example: COVID-19 Cases (2020)
<img width="671" height="531" alt="image" src="https://github.com/user-attachments/assets/7100c4db-8928-4a53-8c15-c6f171963471" />

- Scatter plot of cumulative cases vs. date.  
- Connecting points with a line makes it clearer → line plot preferred.  

## When to Use
- Same as scatter plots **+ consecutive data points connected**.  
- Most common when x-axis = **time/dates**, but not always required.  

## Comparing Multiple Lines
<img width="719" height="526" alt="image" src="https://github.com/user-attachments/assets/53685532-b572-42e2-96e2-df16980328ea" />

- Multiple series in one plot → compare trends.  
- Example: COVID cases in China vs. rest of world.  

## Trend Lines
<img width="726" height="545" alt="image" src="https://github.com/user-attachments/assets/04a5b4ff-ef67-409a-b409-b7ffc18d3163" />

- Add regression line for comparison.  
- China cases → linear fit post-quarantine.  
- Rest of world → exponential fit (log scale reveals better model).  

## Time Doesn’t Always Mean Line Plot
- Example: hip-hop song ratings vs. year.
- <img width="726" height="545" alt="image" src="https://github.com/user-attachments/assets/671714b5-cbc5-4ecf-9951-8c33971463c1" />
- Songs independent → scatter plot better.


# Bar Plots

## When to Use
- Best for **categorical variables** → counts or percentages.  
- Bars extend to zero → zero must be meaningful.  
- Sometimes used with other metrics (e.g., means).  

## Example: ESPN 2017 Famous Athletes
<img width="726" height="545" alt="image" src="https://github.com/user-attachments/assets/43506a3e-a4b2-45d0-bad0-49dab6b57cb7" />

- Categories = countries, metric = count of athletes.  
- Horizontal bars preferred over vertical for readability.  
- Sorting by count clarifies rankings (e.g., Spain & India tied).  

## Stacked Bars
- Use when percentages add up to 100%.  
- Example: fruit & veg portions in UK children (2001–2018).
- <img width="1001" height="530" alt="image" src="https://github.com/user-attachments/assets/08f9e20f-2748-47a6-96a2-61febc7264b6" />

## Bar vs. Box Plot
<img width="1298" height="528" alt="image" src="https://github.com/user-attachments/assets/8e85aab9-3793-4f39-89ba-33bbe1485cd0" />

- Both: categories on one axis, numeric values on other.  
- **Box plot:** shows spread (distribution).  
- **Bar plot:** shows single metric relative to zero (e.g., count, mean).  

# Dot Plots

## When to Use
- Alternative to bar plots.
- <img width="1309" height="662" alt="image" src="https://github.com/user-attachments/assets/6d4e40c5-2992-447e-8069-db99bc42cd1e" />
- Advantages:  
  - Work with **logarithmic scales**.  
  - Plot multiple metrics per category.  

## Example: Nearby Stars
- Dataset: star distance (ly) & mass (solar masses).  
- Bar plot of masses → huge range, many tiny bars.  
- Fix: **dot plot** → each point where bar top would be.  

## Log Scales
- Useful for comparisons like “how many times heavier”.  
- Not possible with bar plots (must start at zero), but possible with dot plots.  

## Sorting
<img width="420" height="571" alt="image" src="https://github.com/user-attachments/assets/61ab2ed7-31db-4299-8382-3afcb7dd6535" />

- Order matters.  
- Sorting from heaviest → lightest star helps answer questions easily.  

