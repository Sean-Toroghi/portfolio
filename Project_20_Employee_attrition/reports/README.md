# Employee Attrition: Exploratory Data Analysis

**Portfolio report** | Based on saved Kaggle notebook outputs | Code omitted

## Executive Summary

The analysis covers **699,689 training records** and **299,867 test records**. The training attrition rate is **17.79%**. A raw-feature LightGBM baseline achieved **0.83701 holdout ROC-AUC**. These are saved notebook results, not independently rerun estimates.

## Key Findings

1. **Class imbalance:** 17.79% of training records are positive for attrition. Evaluate with stratified folds, PR-AUC, precision, recall and calibration alongside ROC-AUC.

2. **Strongest target associations:** Spearman correlations are engagement **-0.3691**, burnout **+0.3689**, manager support **-0.2830**, work-life balance **-0.2402**, and weekly overtime **+0.2177**. These are associations, not causes.

3. **Data quality:** The saved analysis reports **0 duplicate feature rows**, **0 constant columns**, and an ID-only AUC of **0.4994**.

4. **Train/test shift:** Adversarial-validation AUC is **0.5014**, indicating little detectable separation in this test. This does not guarantee future stability.

5. **Correlated features:** Years at company vs total working years **0.787**, job level vs monthly income **0.764**, and age vs total working years **0.758**.

6. **Baseline:** LightGBM raw-feature holdout ROC-AUC **0.83701** (best iteration 390). Cross-validation and external validation remain necessary.

## Visual Analysis and Saved Outputs

### Target Class Balance

![Target Class Balance](figures/eda_plot_01.png)

**Saved numerical output:**

```text
positive rate: 0.1779 | imbalance ratio: 4.62

```

### Numerical Distributions by Attrition

![Numerical Distributions by Attrition](figures/eda_plot_02.png)

### Numerical Skewness and Outliers

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>skew</th>
      <th>kurtosis</th>
      <th>outliers_%</th>
      <th>n_unique</th>
      <th>min</th>
      <th>max</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>years_since_promotion</th>
      <td>1.169</td>
      <td>2.071</td>
      <td>2.214</td>
      <td>112</td>
      <td>0.0</td>
      <td>11.1</td>
    </tr>
    <tr>
      <th>overtime_hours_per_week</th>
      <td>1.133</td>
      <td>1.888</td>
      <td>2.494</td>
      <td>320</td>
      <td>0.0</td>
      <td>34.8</td>
    </tr>
    <tr>
      <th>business_travel_days_per_year</th>
      <td>1.011</td>
      <td>-0.416</td>
      <td>0.002</td>
      <td>39</td>
      <td>0.0</td>
      <td>38.0</td>
    </tr>
    <tr>
      <th>monthly_income</th>
      <td>0.766</td>
      <td>0.721</td>
      <td>1.952</td>
      <td>5446</td>
      <td>1500.0</td>
      <td>21073.0</td>
    </tr>
    <tr>
      <th>stock_option_level</th>
      <td>0.721</td>
      <td>-0.172</td>
      <td>4.905</td>
      <td>4</td>
      <td>0.0</td>
      <td>3.0</td>
    </tr>
    <tr>
      <th>num_prior_companies</th>
      <td>0.587</td>
      <td>0.311</td>
      <td>5.846</td>
      <td>9</td>
      <td>0.0</td>
      <td>8.0</td>
    </tr>
    <tr>
      <th>commute_minutes</th>
      <td>-0.434</td>
      <td>-0.892</td>
      <td>0.000</td>
      <td>72</td>
      <td>0.0</td>
      <td>71.0</td>
    </tr>
    <tr>
      <th>last_review_score</th>
      <td>-0.310</td>
      <td>-0.315</td>
      <td>0.718</td>
      <td>65</td>
      <td>2.9</td>
      <td>10.0</td>
    </tr>
    <tr>
      <th>total_working_years</th>
      <td>-0.289</td>
      <td>-0.077</td>
      <td>0.229</td>
      <td>285</td>
      <td>0.0</td>
      <td>30.4</td>
    </tr>
    <tr>
      <th>job_level</th>
      <td>0.268</td>
      <td>-0.557</td>
      <td>0.000</td>
      <td>5</td>
      <td>1.0</td>
      <td>5.0</td>
    </tr>
    <tr>
      <th>work_life_balance_score</th>
      <td>-0.252</td>
      <td>0.350</td>
      <td>1.564</td>
      <td>90</td>
      <td>1.0</td>
      <td>9.9</td>
    </tr>
    <tr>
      <th>age</th>
      <td>0.204</td>
      <td>-0.334</td>
      <td>0.120</td>
      <td>44</td>
      <td>21.0</td>
      <td>64.0</td>
    </tr>
    <tr>
      <th>years_at_company</th>
      <td>-0.190</td>
      <td>-0.242</td>
      <td>0.148</td>
      <td>182</td>
      <td>0.0</td>
      <td>18.1</td>
    </tr>
    <tr>
      <th>manager_support_score</th>
      <td>-0.174</td>
      <td>-0.158</td>
      <td>0.369</td>
      <td>91</td>
      <td>1.0</td>
      <td>10.0</td>
    </tr>
    <tr>
      <th>burnout_score</th>
      <td>0.165</td>
      <td>0.079</td>
      <td>0.738</td>
      <td>91</td>
      <td>1.0</td>
      <td>10.0</td>
    </tr>
    <tr>
      <th>performance_rating</th>
      <td>-0.161</td>
      <td>-0.545</td>
      <td>0.000</td>
      <td>4</td>
      <td>2.0</td>
      <td>5.0</td>
    </tr>
    <tr>
      <th>engagement_score</th>
      <td>-0.111</td>
      <td>-0.125</td>
      <td>0.378</td>
      <td>91</td>
      <td>1.0</td>
      <td>10.0</td>
    </tr>
    <tr>
      <th>perceived_ai_job_risk</th>
      <td>-0.109</td>
      <td>-0.125</td>
      <td>0.225</td>
      <td>91</td>
      <td>1.0</td>
      <td>10.0</td>
    </tr>
    <tr>
      <th>salary_hike_pct</th>
      <td>-0.098</td>
      <td>0.118</td>
      <td>0.839</td>
      <td>218</td>
      <td>0.0</td>
      <td>22.6</td>
    </tr>
    <tr>
      <th>training_hours</th>
      <td>-0.090</td>
      <td>-0.127</td>
      <td>0.066</td>
      <td>50</td>
      <td>0.0</td>
      <td>49.0</td>
    </tr>
  </tbody>
</table>

**Saved numerical output:**

```text
skewed non-negative (log/sqrt candidates): ['years_since_promotion', 'overtime_hours_per_week', 'business_travel_days_per_year']
low-cardinality numerics (treat as ordinal/categorical too): ['job_level', 'stock_option_level', 'num_prior_companies', 'performance_rating']

```

### Categorical Feature Attrition Rates

![Categorical Feature Attrition Rates](figures/eda_plot_03.png)

**Saved numerical output:**

```text
chi-square p-values: {'gender': 2.35e-05, 'marital_status': 3.63e-06, 'education_level': 0.00285, 'department': 1.33e-17, 'job_role': 7.33e-71, 'work_mode': 0.0, 'uses_ai_tools_at_work': 0.0786}

```

### Numerical Features and Attrition Rate Curves

![Numerical Features and Attrition Rate Curves](figures/eda_plot_04.png)

### Univariate Feature Signal

![Univariate Feature Signal](figures/eda_plot_05.png)

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>auc</th>
      <th>abs_signal</th>
      <th>mutual_info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>engagement_score</th>
      <td>0.2215</td>
      <td>0.2785</td>
      <td>0.0804</td>
    </tr>
    <tr>
      <th>burnout_score</th>
      <td>0.7784</td>
      <td>0.2784</td>
      <td>0.0789</td>
    </tr>
    <tr>
      <th>manager_support_score</th>
      <td>0.2864</td>
      <td>0.2136</td>
      <td>0.0476</td>
    </tr>
    <tr>
      <th>work_life_balance_score</th>
      <td>0.3188</td>
      <td>0.1812</td>
      <td>0.0345</td>
    </tr>
    <tr>
      <th>overtime_hours_per_week</th>
      <td>0.6643</td>
      <td>0.1643</td>
      <td>0.0263</td>
    </tr>
    <tr>
      <th>performance_rating</th>
      <td>0.3755</td>
      <td>0.1245</td>
      <td>0.0234</td>
    </tr>
    <tr>
      <th>salary_hike_pct</th>
      <td>0.3773</td>
      <td>0.1227</td>
      <td>0.0128</td>
    </tr>
    <tr>
      <th>years_since_promotion</th>
      <td>0.5859</td>
      <td>0.0859</td>
      <td>0.0085</td>
    </tr>
    <tr>
      <th>perceived_ai_job_risk</th>
      <td>0.5785</td>
      <td>0.0785</td>
      <td>0.0078</td>
    </tr>
    <tr>
      <th>work_mode</th>
      <td>0.5784</td>
      <td>0.0784</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>commute_minutes</th>
      <td>0.5729</td>
      <td>0.0729</td>
      <td>0.0098</td>
    </tr>
    <tr>
      <th>last_review_score</th>
      <td>0.4350</td>
      <td>0.0650</td>
      <td>0.0028</td>
    </tr>
    <tr>
      <th>monthly_income</th>
      <td>0.4593</td>
      <td>0.0407</td>
      <td>0.0002</td>
    </tr>
    <tr>
      <th>job_level</th>
      <td>0.4616</td>
      <td>0.0384</td>
      <td>0.0036</td>
    </tr>
    <tr>
      <th>years_at_company</th>
      <td>0.4659</td>
      <td>0.0341</td>
      <td>0.0028</td>
    </tr>
    <tr>
      <th>total_working_years</th>
      <td>0.4745</td>
      <td>0.0255</td>
      <td>0.0013</td>
    </tr>
    <tr>
      <th>age</th>
      <td>0.4751</td>
      <td>0.0249</td>
      <td>0.0000</td>
    </tr>
    <tr>
      <th>num_prior_companies</th>
      <td>0.5243</td>
      <td>0.0243</td>
      <td>0.0040</td>
    </tr>
    <tr>
      <th>job_role</th>
      <td>0.5159</td>
      <td>0.0159</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>training_hours</th>
      <td>0.5128</td>
      <td>0.0128</td>
      <td>0.0000</td>
    </tr>
    <tr>
      <th>stock_option_level</th>
      <td>0.4893</td>
      <td>0.0107</td>
      <td>0.0032</td>
    </tr>
    <tr>
      <th>department</th>
      <td>0.5077</td>
      <td>0.0077</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>business_travel_days_per_year</th>
      <td>0.5069</td>
      <td>0.0069</td>
      <td>0.0000</td>
    </tr>
    <tr>
      <th>marital_status</th>
      <td>0.5036</td>
      <td>0.0036</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>education_level</th>
      <td>0.5026</td>
      <td>0.0026</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>

### Correlations and Multicollinearity

![Correlations and Multicollinearity](figures/eda_plot_06.png)

**Saved numerical output:**

```text
Strongest feature-feature correlations:

```

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>level_0</th>
      <th>level_1</th>
      <th>rho</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>90</th>
      <td>years_at_company</td>
      <td>total_working_years</td>
      <td>0.787</td>
    </tr>
    <tr>
      <th>20</th>
      <td>job_level</td>
      <td>monthly_income</td>
      <td>0.764</td>
    </tr>
    <tr>
      <th>5</th>
      <td>age</td>
      <td>total_working_years</td>
      <td>0.758</td>
    </tr>
    <tr>
      <th>23</th>
      <td>job_level</td>
      <td>years_at_company</td>
      <td>0.721</td>
    </tr>
    <tr>
      <th>24</th>
      <td>job_level</td>
      <td>total_working_years</td>
      <td>0.656</td>
    </tr>
    <tr>
      <th>183</th>
      <td>manager_support_score</td>
      <td>engagement_score</td>
      <td>0.649</td>
    </tr>
    <tr>
      <th>0</th>
      <td>age</td>
      <td>job_level</td>
      <td>0.645</td>
    </tr>
    <tr>
      <th>41</th>
      <td>monthly_income</td>
      <td>years_at_company</td>
      <td>0.622</td>
    </tr>
    <tr>
      <th>4</th>
      <td>age</td>
      <td>years_at_company</td>
      <td>0.611</td>
    </tr>
    <tr>
      <th>160</th>
      <td>overtime_hours_per_week</td>
      <td>work_life_balance_score</td>
      <td>-0.583</td>
    </tr>
    <tr>
      <th>42</th>
      <td>monthly_income</td>
      <td>total_working_years</td>
      <td>0.583</td>
    </tr>
    <tr>
      <th>189</th>
      <td>burnout_score</td>
      <td>engagement_score</td>
      <td>-0.566</td>
    </tr>
  </tbody>
</table>

**Saved numerical output:**

```text
Correlation with target:

```

### Pairwise Interactions

![Pairwise Interactions](figures/eda_plot_07.png)

![Pairwise Interactions](figures/eda_plot_08.png)

### Train vs Test Shift

![Train vs Test Shift](figures/eda_plot_09.png)

**Saved numerical output:**

```text
max categorical share difference: {'gender': 0.0014, 'marital_status': 0.0006, 'education_level': 0.0005, 'department': 0.0013, 'job_role': 0.0008, 'work_mode': 0.0013}

```

### LightGBM Baseline

**Saved numerical output:**

```text
Raw-feature LightGBM holdout AUC: 0.83701 (best iteration 390)

```

![LightGBM Baseline](figures/eda_plot_10.png)

## Modeling Recommendations

- Use stratified cross-validation and include PR-AUC and threshold-sensitive metrics.

- Compare nonlinear transformations for years since promotion, overtime hours and travel days.

- Evaluate categorical encodings for job level, stock option level, prior companies and performance rating.

- Benchmark engineered interactions under identical folds and test calibration and subgroup behavior.

## Conclusion and Limitations

Engagement, burnout, managerial support, work-life balance and overtime are promising predictive signals in this dataset. The observed relationships are not causal evidence, and the saved holdout score does not establish generalization. Results are reproduced from the supplied executed notebook without rerunning the analysis.
