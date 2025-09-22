# c More Distributions and CLT

## 1. The Binomial Distribution

### Coin Flipping Example
- A coin has **two outcomes**: heads or tails, each with probability 0.5.  
- Binary outcomes can be represented as 1/0, success/failure, or win/loss.  

### Multiple Coin Flips
- Track outcomes for multiple flips (e.g., 1 = heads, 0 = tails).  
- **Binomial distribution** describes the probability of a number of successes in a sequence of independent events.  

**Parameters:**
- \( n \) = total number of trials  
- \( p \) = probability of success  

**Example: 10 Coin Flips**
- Most likely outcome: 5 heads  
- Probability of ≤7 heads: 94.5%  
- Probability of ≥8 heads: 5.5%  

**Expected Value:**
\[
E(X) = n \cdot p
\]  
- For 10 flips: \( 10 \cdot 0.5 = 5 \) heads  

**Independence Requirement:**
- Each trial must be independent.  
- Sampling without replacement violates independence → binomial distribution not applicable.

**Applications:**
- Clinical trials (drug success/failure)  
- Sports betting (win/loss outcomes)  


## 2. The Normal Distribution

### Key Properties
- **Continuous distribution** with a bell-shaped curve  
- Symmetrical around the mean  
- Area under curve = 1  
- Probability never exactly zero (tails extend infinitely)  
- Described by **mean** (\(\mu\)) and **standard deviation** (\(\sigma\))  

### Areas under the Curve
- 68% within 1σ  
- 95% within 2σ  
- 99.7% within 3σ → **68-95-99.7 rule**

### Real-World Applications
- Many datasets resemble normal distribution (e.g., exam scores, blood pressure)  
- Required for hypothesis testing

### Skewness
- Positive skew (right tail) → tail on right  
- Negative skew (left tail) → tail on left  

### Kurtosis
- Leptokurtic: High peak, small SD  
- Mesokurtic: Normal distribution  
- Platykurtic: Low peak, large SD  



## 3. Central Limit Theorem (CLT)

- Sampling distribution of a statistic (e.g., mean) approaches normality as sample size increases.  
- Example: Rolling a die 5 times repeatedly → distribution of sample means approaches normal curve.  
- Works for **mean, standard deviation, proportions**  
- **Benefit:** Estimate population statistics from smaller samples  

**Requirements:**
- Random, independent samples  
- Sample size ≥30 recommended  


## 4. The Poisson Distribution

### Poisson Process
- Average number of events known over a time period, but events occur randomly.  
- Examples:  
  - Animal adoptions per week  
  - Restaurant visitors per hour  
  - Website visits per day  

### Poisson Distribution
- Discrete probability distribution  
- **Parameter:** \( \lambda \) = average number of events (also expected value)  
- Most likely number of events = \( \lambda \)  
- Shape changes with different \( \lambda \) values  

### Examples
- Average 20 patrons per hour:
  - Probability of exactly 13 patrons = 2.71%  
  - Probability of ≥25 patrons = 11%  

### Central Limit Theorem
- Sample means of a Poisson distribution → approximately normal distribution for large sample sizes  



### Summary Table of Distributions

| Distribution | Type       | Parameters            | Example                       | Key Notes |
|--------------|------------|---------------------|--------------------------------|-----------|
| Binomial     | Discrete   | n, p                | Coin flips, drug trials        | Requires independent trials |
| Normal       | Continuous | μ, σ                | Exam scores, blood pressure    | Bell-shaped, 68-95-99.7 rule |
| Poisson      | Discrete   | λ                   | Number of arrivals/events      | Counts events over fixed period; CLT applies for sample means |

