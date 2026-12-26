# E-Commerse-A-B-Testing
E-commerce A/B Testing Analysis using Python, Pandas and Statistical Hypothesis Testing

## Project Overview
This project evaluates the performance of a newly designed e-commerce landing page against the existing landing page using A/B testing and statistical hypothesis testing.

The objective is to determine whether the new landing page improves customer conversion rates and whether the observed difference is statistically significant.

## Business Problem
An e-commerce company wants to understand whether replacing its existing landing page with a new design can improve customer purchase conversions.

The experiment divides users into two groups:
- **Control Group:** Users shown the existing landing page.
- **Treatment Group:** Users shown the newly designed landing page.

## Dataset
The dataset contains user-level experimental data with the following attributes:

| Column | Description |
|---|---|
| user_id | Unique user identifier |
| timestamp | Time of experiment activity |
| group | Control or treatment |
| landing_page | Old or new landing page |
| converted | Purchase conversion indicator (0/1) |

- Original records: 294,480
- Cleaned records: 286,690
- Final columns: 5

## Methodology

1. Data cleaning and validation
2. Exploratory Data Analysis (EDA)
3. Conversion Rate and KPI calculation
4. Hypothesis formulation
5. Two-Proportion Z-Test
6. P-value and statistical significance analysis
7. 95% Confidence Interval calculation
8. Business insights and recommendations

## Key Results

| Metric | Control | Treatment |
|---|---:|---:|
| Total Users | 143,293 | 143,397 |
| Conversions | 17,220 | 17,025 |
| Conversion Rate | 12.017% | 11.873% |

### Statistical Findings
- Z-statistic: 1.1945
- P-value: 0.2323
- Significance level: 0.05
- Relative conversion change: -1.20%
- 95% Confidence Interval: [-0.3821, +0.0927] percentage points

### Conclusion
The existing landing page achieved a slightly higher observed conversion rate than the new landing page.

However, the difference was not statistically significant (p-value > 0.05). Therefore, there is insufficient evidence to conclude that the new landing page improves or reduces conversion performance.

The recommendation is to retain the existing landing page for now and investigate further opportunities for conversion improvement.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Google Colab / Jupyter Notebook

## Project Deliverables
- Data cleaning and analysis notebook
- Exploratory data analysis
- Statistical hypothesis testing
- Data visualizations
- Business recommendations
- Final project report

## Author
Hemant Kumar Bunkar  
B.Tech Mechanical Engineering, IIT Roorkee
