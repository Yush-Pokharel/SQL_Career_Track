# d Correlations and Hypothesis Testing
## 1. Hypothesis Testing

### Introduction
- Hypothesis testing allows **comparison between populations** using statistical methods.  
- Common applications: business decisions, website changes, medication effectiveness.

### History
- Origins in the 18th century; early studies on birth ratios (slightly more male births than female).

### Null and Alternative Hypotheses
- **Null hypothesis (H₀):** Assumes no difference between populations.  
- **Alternative hypothesis (H₁ or Hₐ):** Suggests a difference exists.  
- Example: Vitamin C supplements → H₀: no effect on gender birth ratio; H₁: gender ratio affected by supplementation.

### Workflow
1. Define populations and variables.  
2. Formulate null and alternative hypotheses.  
3. Collect sample data.  
4. Perform statistical tests.  
5. Draw conclusions about the population.

### Sample Size Considerations
- Larger samples → sample means approach population means (CLT).  
- Benchmark using similar peer-reviewed studies.

### Independent vs. Dependent Variables
- **Independent:** Controlled factor (e.g., vitamin C supplementation).  
- **Dependent:** Expected to change due to independent variable (e.g., gender birth ratio).  
- On graphs: x-axis = independent, y-axis = dependent.



## 2. Experiments

### Overview
- Experiments test the effect of a **treatment** (independent variable) on a **response** (dependent variable).  
- Widely used in research and industry for actionable insights.

### Controlled Experiments
- Participants assigned to **treatment** or **control** group randomly.  
- Groups must be comparable to avoid biased results (e.g., age differences).

### Gold Standard: Randomized Controlled Trials (RCTs)
- **Randomization:** Randomly assign participants → reduces bias.  
- **Blinding:** Participants unaware of treatment group → avoids placebo effect.  
- **Double-blind:** Even administrators unaware → prevents bias in analysis.  
- Industry equivalent: **A/B testing** (usually two groups only).

---

## 3. Correlation

### Measuring Relationships
- Scatter plots visualize relationships between two variables.  
- **Pearson correlation coefficient (r):** Measures linear relationship strength (-1 to 1).  

### Interpreting r
- **Strength:**  
  - 0.8–1.0 → very strong  
  - 0.5–0.79 → moderate  
  - 0.2–0.49 → weak  
  - ~0 → no relationship  
- **Direction:**  
  - Positive r → variables increase together  
  - Negative r → one variable increases while the other decreases  

### Key Notes
- Only for **linear relationships**.  
- Correlation **does not imply causation**.  
- Watch for **confounding variables** (factors affecting observed relationship).



## 4. Interpreting Hypothesis Test Results

### Sampling and Sample Means
- Collect sample data (e.g., life expectancy in Chicago vs. Bangkok).  
- Use **sampling with replacement** to estimate population parameters.  
- Repeated sampling → sampling distribution of the mean.

### p-Value
- Probability of observing a result **at least as extreme as the sample**, assuming H₀ is true.  
- Example: P(sample mean ≥ 82 | population mean = 79.3) = 0.037 (3.7%).

### Significance Level (α)
- Threshold for false rejection of H₀.  
- Common: α = 0.05 → 5% chance of type I error.  
- If p ≤ α → reject H₀ → results **statistically significant**.

### Type I & Type II Errors
- **Type I error:** Reject H₀ when true  
- **Type II error:** Accept H₀ when false  
- Correct decisions:  
  - Accept H₀ when true  
  - Reject H₀ when false

### Drawing Conclusions
- Compare p-value with α.  
- Example: If overlap of distributions < 0.05 → reject H₀.  
- Conclude: Chicago life expectancy > Bangkok with statistical confidence.
