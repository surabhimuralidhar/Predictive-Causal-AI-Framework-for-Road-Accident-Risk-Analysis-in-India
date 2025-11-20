# Predictive-Causal-AI-Framework-for-Road-Accident-Risk-Analysis-in-India
🗳️ Causal Impact of Vote-Buying on Election Outcomes (India, 2012)

This project applies causal inference to analyze whether vote-buying practices influence election results across Indian states in 2012.
Using state-level datasets, the project performs data cleaning, merging, exploratory analysis, and advanced causal modeling with matching, CATE, bootstrapped ATE, and sensitivity analysis.

📌 Project Objectives

Merge and clean multiple 2012 datasets related to elections, socio-economic factors, and vote-buying.

Perform exploratory data analysis with visualizations.

Build a causal model to estimate:

ATE (Average Treatment Effect)

CATE (Conditional ATE by state)

Conduct bootstrap confidence intervals for ATE.

Perform sensitivity analysis (threshold-based & robustness checks).

Identify top states most affected by vote-buying (visualized).

Discuss limitations, assumptions, and policy impact.

🧠 Methodology
1. Data Preparation

Load multiple CSV datasets.

Clean column names, normalize formats, and merge on State/UT.

Produce a final cleaned dataset merged_2012.csv.

2. Exploratory Data Analysis

Correlation matrix heatmap

Scatter plots (vote-buying vs turnout, margins, etc.)

Distribution plots for treatment/outcome variables

Top 10 states visualized by CATE

3. Causal Modeling

Implemented using CausalML:

Propensity Score Matching (PSM)

Meta-Learners (S-, T-, X-Learner)

Bootstrap ATE with confidence intervals

CATE (state-level heterogeneity)

4. Sensitivity Analysis

Different thresholds for defining high vs low vote-buying.

Robustness checks across multiple model configurations.



📊 Key Results

ATE: Estimated average effect of vote-buying on electoral outcomes

CATE: Top states where vote-buying had the strongest estimated influence

CI Bounds: Bootstrap-based 95% confidence intervals

Sensitivity findings: How results change when treatment threshold varies

📦 Installation
git clone <repo_url>
cd vote-buying-causal-analysis
pip install -r requirements.txt

▶️ Running the Analysis

Open notebooks in order:

01_data_cleaning.ipynb

02_eda.ipynb

03_causal_inference.ipynb

04_sensitivity_analysis.ipynb

The merged dataset will be automatically generated.

🛠️ Tech Stack

Python

Pandas, NumPy

Matplotlib, Seaborn

CausalML

Scikit-learn

⚠️ Limitations

Observational data cannot guarantee causality without strong assumptions.

Possible unobserved confounders (e.g., political alliances, campaign intensity).

State-level aggregation may hide district-level variation.

Treatment definition (vote-buying intensity thresholds) may be subjective.

📘 Documentation & References

CausalML by Uber AI

Pearl’s Causal Inference Framework

Indian Election Commission datasets
