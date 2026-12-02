## E-commerce Checkout Optimization | A/B Testing & Product Analytics

## 1. Project overview

This project evaluates whether a redesigned e-commerce checkout experience improves purchase conversion and revenue.

The analysis covers the full experimentation process, from data validation and exploratory analysis to statistical testing, revenue driver analysis and business impact estimation. The aim is not only to determine whether the new checkout performs better, but also to understand what drives the improvement and whether the results support a full rollout.

## 2. Business objectives

- Determine whether the redesigned checkout improves user conversion
- Assess whether higher conversion translates into higher revenue per user
- Identify conversion bottlenecks and other growth opportunities
- Estimate the potential business impact and risks of a full rollout

## 3. Key results

| Metric | Control (A) | Treatment (B) | Relative uplift | P-value |
|---|---:|---:|---:|---:|
| User conversion rate | 9.97% | 11.11% | +11.41% | 0.0241 |
| Revenue per user | 5.76 | 6.66 | +15.55% | 0.0122 |
| Checkout completion rate | 57.96% | 64.56% | +11.39% | — |
| Session conversion rate | 4.90% | 5.42% | +10.65% | — |

Both user conversion rate and revenue per user improved significantly at the 5% significance level when tested individually, without adjustment for multiple comparisons.

The increase in revenue mainly comes from converting more users into paying customers, followed by higher spending per purchasing session. Purchase frequency among paying customers remains relatively unchanged.

### Estimated business impact

Based on the observed treatment effects, a full rollout is estimated to generate the following benefits over a comparable two-month period with 14,830 users:

| Business outcome | Estimated impact | 95% confidence interval |
|---|---:|---:|
| Additional converted users | +169 | [22, 315] |
| Incremental revenue | +13,287 | [2,895, 23,679] |
| Revenue uplift | +15.55% | — |

These estimates compare a full treatment scenario against a full control scenario. If the redesigned checkout remains equally effective, revenue could be approximately 15.55% higher than it would have been without the redesign.

The actual benefits will depend on future user volume, customer behaviour and sustained treatment effectiveness. Implementation costs and profit margins also need to be considered before determining the financial value of the rollout.

## 4. Dataset

The project uses the synthetic [Orion Shop Experiments dataset](https://www.orionstats.com/datasets/shop), which contains session-level e-commerce customer behaviour and transaction data.

- Total sessions: 31,553
- Unique users: 14,830
- Observation period: September–October 2025
- Experiment variants: control (A) and treatment (B)
- Device types: desktop, mobile and tablet
- Traffic sources: organic, paid search, social, email and direct
- Level of analysis: session and user

## 5. Analytical approach

### Data validation and preparation

- Check for missing values, duplicates, invalid values and logical inconsistencies
- Validate user assignment consistency and check for sample ratio mismatch (SRM)
- Prepare session-level and user-level datasets and reusable metric calculation functions

### Exploratory data analysis

- Analyze traffic composition, customer behaviour and conversion funnel performance
- Examine revenue distributions, purchase frequency and daily performance trends
- Identify potential conversion bottlenecks and growth opportunities

### Experiment design and statistical testing

- Define experiment hypotheses, primary and secondary metrics
- Perform sample size estimation and statistical power sensitivity analysis
- Apply a two-proportion z-test to evaluate user conversion
- Apply Welch's t-test to evaluate revenue per user

### Business impact analysis

- Decompose revenue uplift into conversion, purchase frequency and spending per purchasing session
- Explore treatment performance across device types
- Estimate the potential impact of a full rollout, including confidence intervals
- Develop rollout recommendations and identify areas for further experimentation

## 6. Key business insights

### Conversion funnel

The largest drop-off occurs between product viewing and adding items to the cart. This suggests an opportunity to investigate why users browse products without adding them to their carts.

Potential improvements, such as personalized product recommendations, could be evaluated through a separate A/B test.

### Checkout effectiveness

Checkout completion rate increased by 11.39% in the treatment group. Upstream funnel metrics remained relatively stable, suggesting that the overall conversion improvement was mainly associated with the checkout stage.

### Revenue drivers

Revenue per user increased by 15.55%. The revenue decomposition identifies three contributing factors:

- User conversion rate: +11.41%
- Revenue per purchasing session: +3.80%
- Purchasing sessions per converted user: −0.09%

The results suggest that the redesigned checkout generates more revenue mainly by converting more users into paying customers rather than increasing purchase frequency.

### Device-level performance

Mobile accounts for approximately 62.4% of total sessions and shows the strongest observed improvement across all three metrics.

| Metric uplift | Desktop | Mobile | Tablet |
|---|---:|---:|---:|
| Checkout completion rate | +9.6% | +12.7% | +10.7% |
| Session conversion rate | +2.7% | +17.8% | −9.6% |
| Revenue per session | +12.7% | +18.7% | −10.9% |

Desktop also shows positive results, although the conversion uplift is smaller.

Tablet performance is more mixed. Despite higher checkout completion, both session conversion and revenue per session declined. Further investigation is needed to understand whether this is related to user behaviour, usability issues or sampling variability.

These findings are exploratory.

### Customer retention

Converted users generate an average of only 1.04 purchasing sessions during the observation period.

Although two months of data is not enough to draw conclusions about long-term retention, the low repeat purchase frequency suggests that customer retention is worth exploring further through longer-term cohort analysis.

## 7. Business recommendations

Based on the experiment results, a phased rollout of the redesigned checkout is recommended, subject to implementation costs and operational readiness.

- Prioritize mobile and desktop for the initial rollout, as both show encouraging results and together account for approximately 95.2% of total sessions
- Investigate tablet-specific performance before expanding the rollout
- Monitor user conversion, revenue per user, checkout completion and operational guardrail metrics after rollout
- Investigate the product-view-to-add-to-cart drop-off and test potential improvements to product discovery
- Conduct longer-term cohort analysis to better understand repeat purchasing behaviour and identify retention opportunities

## 8. Tools and technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy and Statsmodels
- VsCode/Jupyter Notebook
- Git and GitHub

## 9. Repository structure

```
ecommerce-checkout-ab-testing/
├── data/
│   └── shop.xlsx
├── data_analysis.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## 10. Getting started

This project was developed using Python 3.11.

Clone the repository:

```
git clone https://github.com/sysim011/ecommerce-checkout-ab-testing.git
cd ecommerce-checkout-ab-testing
```

Install the required dependencies:

```
pip install -r requirements.txt
```

Open `data_analysis.ipynb` in Jupyter Notebook or VS Code and run the cells sequentially.

## 11. Limitations

- Synthetic data: the project demonstrates analytical methodology rather than actual commercial outcomes for a real business
- Short observation period: two months of data may not capture seasonality, long-term treatment effects or customer retention
- Planning assumptions: the baseline conversion rate and minimum detectable effect are based on illustrative assumptions
- Commercial significance: the observed conversion uplift of 1.14 percentage points is below the assumed planning target of 2 percentage points
- Multiple testing: secondary metric significance is assessed without adjustment for multiple comparisons
- Revenue driver analysis: the decomposition and funnel analysis help explain the observed results but do not independently establish causal mechanisms
- Segment analysis: device-level differences have not been statistically validated, and the tablet sample size is relatively small
- Missing guardrail metrics: payment failures, page latency, refunds and customer satisfaction cannot be assessed
- Missing financial data: implementation costs and profit margins are unavailable, limiting the assessment of profitability and ROI

## 12. Conclusion

The redesigned checkout achieved its main objective of improving user conversion, assuming valid randomization. The increase in revenue per user also suggests that the redesign has potential commercial value.

A phased rollout would be a reasonable next step, particularly for mobile and desktop, while tablet performance requires further investigation.

Beyond evaluating the experiment itself, this project explores why the treatment performs better, how the improvement could translate into business value and what other growth opportunities the platform could pursue.
