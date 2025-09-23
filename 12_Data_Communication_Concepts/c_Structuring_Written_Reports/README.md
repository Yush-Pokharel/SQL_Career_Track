# c Structuring Written Reports

## 1. Types of Reports
| Report Type | Purpose | Length | Structure | Audience |
|-------------|--------|--------|-----------|---------|
| **Informational** | Provide factual information without analysis | Short | Flexible | Anyone needing facts |
| **Analytical** | Provide analysis and recommendations | Varies | Strict | Decision-makers or stakeholders |
| **Final** | Detailed analysis, findings, visuals | Long | Strict | Technical audience |
| **Summary** | Key findings and recommendations | Short (<5 pages) | Strict | Decision-makers without technical need |


## 2. Report Structure
**Applicable to analytical, final, and summary reports:**

1. **Introduction**
   - Purpose of the report
   - Context: why the analysis was performed
   - Analysis questions

2. **Body**
   - **Data Section:** Description of relevant data (tables, key metrics)
   - **Method Section:** Methods used (e.g., NLP, machine learning models)
   - **Analysis Section:** Selected data and visualizations (e.g., word frequency plots)
   - **Results Section:** Key outcomes (e.g., “30% of negative ratings mention ‘delayed shipping’”)

3. **Conclusion**
   - Restate analysis questions
   - Summarize key results
   - Recommendations

**Business Adaptation:**  
- Use the **1-3-25 rule**: 1-page abstract, 3 pages executive summary, 25 pages detailed report.  
- Tailor sections to the audience (executive vs. technical stakeholders).



## 3. Reproducibility and References

### Reproducibility vs. Replicability
- **Reproducibility:** Same results using same dataset, code, and environment.  
- **Replicability:** Similar results using same approach but different environment or data.

### Best Practices
- Document scripts and environment packages.
- Use version control (e.g., Git).
- Avoid manual data edits; maintain raw and intermediate datasets.
- Set random seeds for reproducibility in ML workflows.
- Ensure interpretability of models for stakeholders.
- Cite all external work properly.

### References
- Use in-text citations (e.g., APA: Author, Year) or hyperlinks in business context.
- Tools: EndNote, Mendeley, RefWorks, etc.



## 4. Writing Precise and Clear Reports
- Avoid **empty phrases** (“It should be pointed out that…”)  
- Use **concrete nouns** instead of ambiguous pronouns  
- Prefer **active voice** in business contexts  
- Eliminate **redundant adjectives/adverbs** (“new”, “done previously”)  
- Fix **run-on sentences** using proper clauses



## 5. Case Study: Credit Risk Report

### Scenario
- Predicting likelihood of customer default on loans for **Loanme Bank**.
- Data: age, income, loan amount, employment history.
- Goal: assist decision-makers in evaluating automated loan rejection.

### Steps
1. **Story & Narrative**
   - Increase in defaulting customers over 5 years.
   - Factors: unemployment periods, younger age, lower income.
   - Model predicts defaults with 95% accuracy; next step: trial run.

2. **Audience Persona**
   - Finance department director (non-technical stakeholder).
   - Needs key findings and recommendations to make decisions.

3. **Data & Statistics**
   - Aggregate metrics: median age, median income.
   - Track change over time: percentage of defaults.

4. **Visuals**
   - Boxplot: age/income vs. default condition.
   - Line plot: change in defaulting customers over time.

5. **Format**
   - Written **summary report**, analytical type.
   - Include introduction, body with key findings, results, conclusion, and recommendations.
