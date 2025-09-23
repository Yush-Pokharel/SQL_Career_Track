# c Color and Shape
# Visualizing in Higher Dimensions (?)

## Challenge
- Visualizing more than **two variables**.  
- Example: UN dataset → life expectancy vs. schooling & GNI.  
- <img width="1097" height="580" alt="image" src="https://github.com/user-attachments/assets/1d134be2-24dd-4d94-835d-6fc9caaca28c" />


## 3D Scatter Plots
- Tempting but ineffective → hard to interpret on 2D screens.  
- Rotating can help, but most angles unhelpful.  


## Beyond x and y
- Additional encodings possible for scatter plots:  
  - **Color**  
  - **Size**  
  - **Transparency**  
  - **Shape**  

## Color
- <img width="629" height="554" alt="image" src="https://github.com/user-attachments/assets/da5b8358-4829-4392-a3c0-99636c8a5d28" />
- Life expectancy mapped to **color scale**.  
- Blue → short lifespan, yellow → long lifespan.  
- Insights:  
  - Yellow cluster = long schooling + high GNI = high life expectancy.  
  - Bonus: reveals correlation between schooling & GNI.  
- Limitation: difficult to read exact values (±5 years margin).  

## Size
- <img width="629" height="554" alt="image" src="https://github.com/user-attachments/assets/bfe5bb9e-0e52-4de5-a70a-3df30f510c42" />
- Larger points = larger values.  
- Problems:  
  - Bigger looks “more important.”  
  - Precision worse than color.  
  - Overlap hides points.  

## Transparency
- <img width="629" height="554" alt="image" src="https://github.com/user-attachments/assets/19484a4a-3449-4160-addb-57538e708abd" />
- Similar to size.  
- Low transparency attracts attention.  
- Hard to extract precise values.  

## Shape
- <img width="629" height="554" alt="image" src="https://github.com/user-attachments/assets/3c4c1871-0728-407a-86cc-8e36ba8c955b" />
- Requires binning into groups (e.g., 50–60 yrs, 60–70 yrs).  
- Issues:  
  - Shapes have no natural order.  
  - Viewer must memorize mapping.  
  - High cognitive load.  

## Panels (Facets)
- <img width="629" height="554" alt="image" src="https://github.com/user-attachments/assets/2526b5be-3d46-4aa3-8ecc-3100cd6ae48d" />
- Divide dataset into subsets.  
- Example: life expectancy ranges in separate panels.  
- Benefits: trends across groups visible.  
- Limitation: more panels = harder comparison, more eye movement.  

## Line Plots
- Aesthetics beyond x & y:  
  - **Color** (most common).  
  - **Line thickness**.  
  - **Transparency**.  
  - **Linetype** (dashed, dotted).  
- Example: tech adoption lines in USA.
- <img width="1053" height="563" alt="image" src="https://github.com/user-attachments/assets/e61b07bf-47e5-43f0-a08f-076dd5672dba" />
- Problem: linetypes hard to distinguish, even with 4 series.  



# Using Color
## RGB Colorspace
- Defined by **Red, Green, Blue intensity**.  
- Common in programming for screen displays.  

## CMYK Colorspace
- Defined by **Cyan, Magenta, Yellow, Black**.  
- Used in printing for best fidelity.  

## Choosing Plotting Palettes
- Example: LA home prices with bad colors.
- <img width="664" height="530" alt="image" src="https://github.com/user-attachments/assets/7a94d415-78d9-4df8-b7c4-a8ddc26db3aa" />
- Issues:  
  - Yellow hard to see → viewer ignores.  
  - Blue & purple too similar → perceived as same.  
  - Yellow stands out too much → looks “different.”  



## HCL Colorspace
- Best for data visualization.
- <img width="1030" height="548" alt="image" src="https://github.com/user-attachments/assets/1764fc59-bf5b-4bad-963b-34db53dad28b" />
- Components:  
  - **Hue**: rainbow color.  
  - **Chroma**: intensity (grey → vivid).  
  - **Luminance**: brightness (black → white).  



## Three Types of Color Scales

### Qualitative
- <img width="1110" height="239" alt="image" src="https://github.com/user-attachments/assets/47213a17-4d07-4f84-9609-8ec2d7b168ff" />
- For **unordered categories**.  
- Vary hue, keep chroma & luminance fixed.  
- Example: Tech adoption (fridge, stove, etc.)
- <img width="996" height="539" alt="image" src="https://github.com/user-attachments/assets/508b5616-4509-4e62-8048-adec111b98c2" />


### Sequential
- <img width="1092" height="166" alt="image" src="https://github.com/user-attachments/assets/a43a53ab-7120-45b2-a252-6b78c8c7c81d" />
- For **ordered data**.  
- Vary luminance/chroma, keep hue fixed.  
- Example: Fruit & veg consumption (0 → 5+).
- <img width="977" height="544" alt="image" src="https://github.com/user-attachments/assets/dffd3798-b432-4b99-82e0-3ba2dc31aad6" />
- Continuous variables → use scales like **Viridis** (colorblind-friendly).  

### Diverging
- <img width="1120" height="243" alt="image" src="https://github.com/user-attachments/assets/eb7076cb-fe05-4c08-a1d9-38274f9262c6" />
- For values above/below a **midpoint**.  
- Neutral color (white/gray) in middle.  
- Bold colors diverge on both sides.  
- Example: Malaysian green tech survey (Strongly Disagree → Neutral → Strongly Agree).
- <img width="582" height="538" alt="image" src="https://github.com/user-attachments/assets/0d9c2d32-a395-4b6d-a689-1f3d55235d0f" />


# Plotting Many Variables at Once
## Pair Plots
- <img width="767" height="658" alt="image" src="https://github.com/user-attachments/assets/f53bee2b-2e70-4318-9aec-8deaf764e711" />
- Work up to ~10 variables.  
- Show both **distributions** & **pairwise relationships**.  
- Diagonal = distributions:  
  - Categorical → bar plots.  
  - Continuous → histograms.  
- Off-diagonal = pairwise relationships:  
  - Continuous vs. continuous → scatter + correlation.  
  - Categorical vs. continuous → box plot + split histograms.  


## Correlation Heatmaps
- <img width="762" height="585" alt="image" src="https://github.com/user-attachments/assets/846d486f-1df8-4d47-b816-e001c98ebbc4" />
- Compact form of pair plots (only correlations).  
- Designed for **continuous variables**.  
- Example: Customer satisfaction survey (features with strong positive correlations = vibrant red).  



## Parallel Coordinates Plots
- <img width="1302" height="452" alt="image" src="https://github.com/user-attachments/assets/cc7f96b5-736c-43d1-8bab-77821bb46da8" />
- For **lots of continuous variables** (10–20+).  
- Each variable = vertical axis, values normalized (min–max).  
- Each line = one entity.  
- Example: UN dataset (HDI, GNI, life expectancy, schooling).  
- Splitting by continent reveals patterns (e.g., Europe = high metrics, Africa = mixed).  
- Scales well for many variables.  


