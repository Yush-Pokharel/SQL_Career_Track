# d Plotting

# Polar Coordinates
## Pie Plots
- A **pie plot** = bar plot in **polar coordinates**.  
- Bar lengths converted into angles.
- <img width="723" height="560" alt="image" src="https://github.com/user-attachments/assets/ad7974a7-abd7-47e4-89ec-498b32bea52c" />
- Problem: **harder to interpret** than bar plots.  
  - Example: ESPN athletes by sport → easy to count in bar plot, hard in pie plot.  
- Research: bar plots are **almost always easier** to read than pie plots.  

## When to Use Polar Coordinates
- Almost **never recommended**.  
- Exception: when data has a **natural circularity** (time of day, compass directions).  

## Rose Plots
- Example: **animal activity histogram** from Panama camera traps.
- <img width="911" height="553" alt="image" src="https://github.com/user-attachments/assets/5648c747-7a1e-41f3-9886-92c338e1c547" />
- Problem: nocturnal paca activity split at midnight.  
- Fix: convert histogram to polar coordinates → **rose plot**.
- <img width="911" height="553" alt="image" src="https://github.com/user-attachments/assets/821e7d48-ff3d-475c-896e-f1dbfd36c730" />
- Rose plot = x-axis converted to angle, bar height remains length.  
- Makes paca’s activity look like one continuous burst, not two.  


# Axes of Evil

## Nonsense Bar Lengths
- Fundamental rule: **bar length must match value**.  
- Example: political poll infographic exaggerated differences.
- <img width="1287" height="521" alt="image" src="https://github.com/user-attachments/assets/ac2e6ff9-2071-4cde-be6e-0f916ae33ce6" />
- Corrected plot → small actual difference visible.  

## Truncated Axes in Stacked Bars
- Example: phone OS market share.
- <img width="1225" height="534" alt="image" src="https://github.com/user-attachments/assets/0f0f2804-ba78-4cba-af2a-1e51908cf741" />
- Y-axis started at **75% instead of 0%** → misleading.  
- Correct plot: Android much larger than iOS, not equal.  

## Dual Axes Problems
- Plot with **two y-axes** (life expectancy vs. HDI).
- <img width="1234" height="552" alt="image" src="https://github.com/user-attachments/assets/5d526826-d162-4c90-9deb-694dd5a64120" />
- Depending on right-hand axis scaling, apparent correlation changes.  
- Misleading because audience focuses on trend, not axis details.  
- **Better solution:** separate panels for each metric.
- <img width="1234" height="552" alt="image" src="https://github.com/user-attachments/assets/18a8e606-570e-4ae9-ba1a-aab69552e3b5" />


# Sensory Overload

## Two Measures of a Good Plot
1. How many insights does it provide?  
2. How quickly can the audience grasp them? (~20s in meetings).  

## Chartjunk
- Anything that **distracts from insights**.  
- Example: skeuomorphism (shadows, 3D effects, decorations).  

## Bad Examples
- **Pictures instead of bars** (BBC plot): ambiguous and confusing.  
- **Fox News bar plot**: truncated y-axis, shadow implying growth, unnecessary 3D bars.  
- **3D bar plots** (from dataisugly): no added information, harder to read.
- <img width="660" height="486" alt="image" src="https://github.com/user-attachments/assets/81c228ad-8c11-408d-8e97-93393cb82385" />


## Color & Over-design
- Example: German Federal Council plot.
- <img width="660" height="486" alt="image" src="https://github.com/user-attachments/assets/2f41cfbf-3292-4d94-a236-721c48dbb894" />
- Stripes, hatching, and excessive colors made it unreadable.  
- Simpler design (no hatching, cleaner colors) → insights easier.  


# Key Takeaways
- **Avoid pie plots** → use bar plots unless circular data.  
- **Rose plots** are a niche but valid use of polar coordinates.  
- **Axes should start at zero** in bar plots.  
- **Avoid dual axes** → split into multiple panels.  
- **No chartjunk**: avoid 3D, shadows, skeuomorphism, excessive colors.  
- A good plot is **clear, quick, and insight-rich**.  
