# b Probability and Distributions

### What are Chances?
Chances refer to the **likelihood of an event happening**.  
- Common scenarios: probability of closing a sale, rain tomorrow, or winning a game.  
- **Probability** quantifies chance as a value between 0 (impossible) and 1 or 0–100% (certain).


## 1. Measuring Probability

**Formula:**  
$$
P(\text{event}) = \frac{\text{Number of ways the event can happen}}{\text{Total number of possible outcomes}}
$$


**Examples:**  
1. **Coin Flip:**  
   - Outcomes: Heads, Tails → 2 possible outcomes  
   - Probability of Heads = \( \frac{1}{2} = 50\% \)

2. **Random Salesperson Selection:**  
   - 4 names in a box → Probability of picking Brian = \( \frac{1}{4} = 25\% \)  
   - **Independent events:** Outcome of one event does not affect the other (sampling with replacement).  
   - Example: Brian’s probability for morning and afternoon meetings remains 25%.


## 2. Dependent Events and Conditional Probability

- **Dependent events:** Outcome of one affects the probability of another (sampling without replacement).  
- Example: Brian is picked first → Claire’s probability = \( \frac{1}{3} \approx 33\% \)  
- **Conditional Probability Formula:**  
$$
P(A \mid B) = \frac{P(A \cap B)}{P(B)}
$$

- Example: Probability an order is over $150 **given** it is a kitchen product = 11%  
- Switching the order: Probability a kitchen product **given** order > $150 = 3.3%

**Visualization: Venn Diagram**  
- Represents overlap and dependencies between events.


## 3. Probability Distributions

### Discrete Distributions
- **Discrete outcomes:** Countable values, e.g., rolling a die, selecting names.  
- **Uniform distribution:** All outcomes equally likely.  
- **Expected Value:** Mean of a distribution  
$$
E(X) = \sum x_i P(x_i)
$$

- Law of Large Numbers: Larger samples produce sample means closer to the theoretical mean.

**Example: Dice Roll**  
  | Outcome | Probability |
  |---------|------------|
  | 1       | 1/6        |
  | 2       | 1/6        |
  | 3       | 1/6        |
  | 4       | 1/6        |
  | 5       | 1/6        |
  | 6       | 1/6        |

Expected Value = 3.5

**Uneven Die Example:**  
- Adjusted probabilities change expected value and visual distribution.


### Continuous Distributions
- **Continuous outcomes:** Infinite possibilities, e.g., waiting times, heights.  
- **Uniform distribution:** Equal probability across a range.  
  - Example: Waiting 0–12 minutes for a bus → Probability of waiting 4–7 minutes = 25%  
$$
P(4 \le X \le 7) = \frac{7-4}{12} = \frac{3}{12} = 25\%
$$

- **Total area under curve = 1 → 100% probability**

**Other Continuous Distributions:**
1. **Bimodal:** Two peaks (e.g., paperback vs. hardback book prices).  
2. **Normal (Bell Curve):** Symmetrical around mean (e.g., blood pressure, retirement age).  
- Area under curve always = 1, representing all possible outcomes.


## Key Points
- **Independent events:** Outcome of one does not affect the other.  
- **Dependent events:** Outcome of one affects the other → conditional probability.  
- **Discrete distributions:** Countable outcomes.  
- **Continuous distributions:** Infinite outcomes.  
- **Visualizations:** Histograms for discrete, density curves for continuous.  
- **Expected Value:** Average outcome for planning and risk assessment.  

