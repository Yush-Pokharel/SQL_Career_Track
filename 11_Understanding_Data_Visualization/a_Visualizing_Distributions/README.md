# a Visualizing Distributions

## A Plot Tells a Thousand Words
- Visualization is a powerful way to make sense of data.  
- Course focus: choosing appropriate plots, interpreting common plot types (histograms, box plots, scatter plots, line plots, bar plots), and avoiding pitfalls.  
- Data comes from many fields → visualization helps uncover insights.  



## Three Ways of Getting Insights
1. **Summary statistics**  
   - Measures of central tendency: mean, median  
   - Measures of spread: standard deviation  
2. **Statistical models**  
   - Linear regression, logistic regression  
   - Model relationships between variables  
3. **Visualization**  
   - Plots: scatter plots, histograms, etc.  
   - Focus of this course → most intuitive for pattern recognition  



## The Datasaurus Dozen
- Collection of 13 datasets (e.g., *away*, *bullseye*).  
- Each dataset: two variables (x, y).  
- All have the same mean (x, y) and same standard deviation.  
- Yet scatter plots reveal drastically different shapes (e.g., dinosaur, circles, lines).  
- **Lesson:** Numerical summaries can hide important patterns → always plot your data.  



## Continuous vs. Categorical Variables
- **Continuous variables:** numerical, arithmetic possible (e.g., height, revenue).  
- **Categorical variables:** classified into groups, usually text (e.g., eye color, country).  
- **Flexible cases:**  
  - Age → continuous (exact years), or categorical (age groups).  
  - Time → continuous, or categorical (months of the year).  
- Choice depends on the **question being asked**.  



# Histograms

## When to Use
- Input: **1 continuous variable**.  
- Purpose: explore the shape of its distribution.  
- Questions answered:  
  - Range (lowest to highest)  
  - Common values  
  - Frequency of values  

## Example: Kings & Queens of England/Britain
- Dataset: ages at accession to the throne.
  <img width="1078" height="611" alt="image" src="https://github.com/user-attachments/assets/0ced9f50-6e56-425d-8d88-9a0390b99638" />

- X-axis = age (binned), Y-axis = count of monarchs.  
- Insight: no monarchs began ruling between ages 45–50.  

## Binwidth Selection
- Strongly affects histogram appearance.  
- Too small (1 year) → noisy.  
- Too large (25 years) → oversimplified.  
- Best practice: experiment with multiple binwidths.  

## Interpreting Histograms
1. **Modality:** number of peaks  
   - Unimodal (1 peak), Bimodal (2 peaks), etc.  
2. **Skewness:** symmetry of distribution  
   - Left-skewed: outliers on the left  
   - Right-skewed: outliers on the right  
3. **Kurtosis:** extreme values/outliers  
   - Mesokurtic: normal bell curve  
   - Leptokurtic: narrow peak, many outliers  
   - Platykurtic: wide peak, few outliers  



# Box Plots


## Problem with Histograms
<img width="1135" height="631" alt="image" src="https://github.com/user-attachments/assets/d3ee6bd1-b563-4d35-818f-a9bb613c1fb2" />


- Comparing many groups → cluttered/messy histograms.  
- Example: monarch ages by royal house → multiple histograms become unreadable.  

## Solution: Box Plots
- Efficient way to compare distributions across categories.  
- Splits continuous variable (e.g., age) by categorical variable (e.g., house).  

## Elements of a Box Plot
1. **Median (mid-line):** half values above, half below.  
2. **Box (IQR):** between lower quartile (25%) and upper quartile (75%).  
   - IQR = interquartile range.  
3. **Whiskers:** extend to 1.5 × IQR, limited to data points.  
   - Values beyond whiskers = outliers.  

## Example: Monarchs by House
<img width="716" height="576" alt="image" src="https://github.com/user-attachments/assets/67e38c90-b2ba-4301-8194-230c1beda389" />


- Houses ordered historically.  
- Trend: monarch accession ages increase over time.  
- Special cases:  
  - Godwin & Blois: single kings → line only.  
  - Anjou: only 3 kings → box with one whisker.  
  - Denmark: outlier (Sweyn at 53 years, 11th century).  


# <img width="1343" height="676" alt="image" src="https://github.com/user-attachments/assets/0e3060ac-dc5a-4fbc-8672-aa493f4ace87" />


