# Inflation Across Morocco: A Statistical Analysis of Consumption Categories and Geographic Differences

**Research Project**  
**Study period:** January 2017 – August 2026  
**Geographic coverage:** 18 Moroccan cities and the national aggregate  
**Data source:** High Commission for Planning (HCP), Morocco

---

## Abstract

This study investigates inflation trends in Morocco using monthly Consumer Price Index (CPI) data published by the High Commission for Planning (HCP), covering January 2017 to August 2026. It examines national price movements, differences across consumption categories, geographic variation across 18 Moroccan cities, and the sensitivity of geographic findings to alternative inflation measures.

The methodology combines exploratory data analysis, descriptive statistics, non-parametric hypothesis testing, fixed-effects regression, and regression diagnostics. The results show that the national General CPI increased by approximately 19.84% between August 2017 and August 2026. Substantial differences were also observed across consumption categories. A Friedman test identified differences in the rankings of year-over-year inflation across cities; however, no individual city pair remained statistically significant after Holm correction. A month-over-month robustness analysis did not reproduce the same geographic finding.

The regression analysis showed improved in-sample fit after including city indicators, but diagnostic results revealed autocorrelation and heteroscedasticity. Consequently, regression significance claims are not treated as reliable evidence. The study highlights the importance of selecting appropriate inflation measures and interpreting statistical results in the context of their assumptions.

## 1. Introduction

Inflation measures changes in the prices of goods and services over time. Although national inflation indicators provide an overall picture of price movements, inflation does not necessarily affect all consumption categories or geographic areas in the same way.

Differences in food, transportation, housing, healthcare, and other consumption categories can produce different price trajectories. Similarly, national averages may conceal variation across cities.

This project uses official Moroccan CPI data to investigate these differences through statistical analysis and data visualization.

### 1.1 Research Questions

The study addresses five questions:

1. How has the national CPI evolved between 2017 and 2026?
2. Which consumption categories experienced the largest cumulative price increases?
3. Which categories exhibited the greatest volatility in year-over-year inflation?
4. Are there differences in year-over-year inflation rankings across Moroccan cities?
5. Do the geographic findings remain consistent when inflation is measured month over month?

## 2. Dataset and Data Preparation

### 2.1 Data Source

The dataset was obtained from the Moroccan Open Data Portal and is produced by the High Commission for Planning.

**Dataset:** Monthly Consumer Price Index, base 100: 2017.

Source: https://data.gov.ma/data/fr/dataset/data_i4166

The HCP CPI measures changes in consumer prices for a representative basket of goods and services consumed by Moroccan households. Its methodology uses a chained Laspeyres index. The CPI covers urban households and is published monthly for 18 cities.

The official methodological documentation describes a basket containing 546 articles and 1,391 product varieties.

### 2.2 Dataset Structure

The original Excel dataset contains:

- 2,744 data rows and 118 columns, excluding the two introductory rows.
- 19 geographic areas: 18 cities and the national aggregate.
- 148 distinct CPI category labels.
- 116 monthly observations, from January 2017 to August 2026.
- No missing numerical CPI observations.
- No duplicate geographic-area/category combinations.

The index uses 2017 as its reference base (2017 = 100).

The dataset contains official CPI index values rather than individual household transaction prices or household expenditure records. Therefore, this project analyzes price-index movements and does not directly estimate the inflation experienced by individual households.

### 2.3 Data Transformation

The original dataset was structured in wide format, with each month represented by a separate column.

It was transformed into long format, producing four principal variables:

- `city`: geographic area.
- `category`: CPI consumption category.
- `date`: monthly observation date.
- `cpi`: CPI index value.

The transformed dataset contains 318,304 observations.

This structure facilitates grouping, filtering, time-series analysis, and comparisons across cities and consumption categories.

### 2.4 Inflation Measures

Two inflation measures were calculated.

**Year-over-year inflation (YoY)**

\[
YoY_t=\left(\frac{CPI_t}{CPI_{t-12}}-1\right)\times100
\]

This measures the percentage change compared with the same month in the previous year.

**Month-over-month inflation (MoM)**

\[
MoM_t=\left(\frac{CPI_t}{CPI_{t-1}}-1\right)\times100
\]

This measures the percentage change compared with the immediately preceding month.

These measures capture different time horizons and are analyzed separately.

## 3. Statistical Methodology

### 3.1 Exploratory Data Analysis

The exploratory analysis examined:

- National inflation trends.
- CPI evolution across consumption categories.
- Geographic variation in inflation.
- Distributions and variability of monthly inflation.
- Correlations between city-level inflation series.

Time-series plots, bar charts, boxplots, and correlation heatmaps were used to identify patterns and guide the statistical analysis.

### 3.2 Descriptive Statistics

Mean, median, standard deviation, minimum, and maximum values were calculated to summarize inflation behavior.

Standard deviation was used to measure variability in monthly inflation rates. A higher standard deviation indicates greater fluctuations over the observed period.

Cumulative CPI changes were also calculated to compare long-term price movements across categories.

### 3.3 Friedman Test for Geographic Comparison

The Friedman test was used to investigate whether year-over-year inflation rankings differed across the 18 cities.

The comparison used 12 monthly observations per city, covering September 2025 to August 2026. Months were treated as matched blocks, with cities as the repeated treatments.

The hypotheses were:

- **H₀:** The cities do not exhibit systematic differences in their ranked inflation values.
- **H₁:** At least one city differs in its ranked inflation values.

Kendall's W was calculated as an effect-size measure.

An important assumption of the conventional Friedman test is that the blocks are independent. However, consecutive monthly YoY observations are temporally dependent because their twelve-month comparison windows overlap. The resulting Friedman p-value is therefore interpreted as exploratory rather than definitive inferential evidence.

### 3.4 Pairwise Wilcoxon Signed-Rank Tests

Following the overall Friedman test, pairwise Wilcoxon signed-rank tests were conducted to investigate individual city comparisons.

There were 153 possible city pairs.

The Holm correction was applied to adjust for multiple testing and control the family-wise error rate.

These pairwise results are subject to the same temporal-dependence limitation as the overall comparison.

### 3.5 Fixed-Effects Regression

Two regression specifications were estimated:

**Model A — Month Fixed Effects**

This model included month indicators to account for common time-related variation.

**Model B — City and Month Fixed Effects**

This model included both city and month indicators to examine whether geographic indicators improved in-sample model fit.

The models were compared using their R-squared values.

Because the residual diagnostics identified autocorrelation and heteroscedasticity, the conventional OLS ANOVA p-value was not treated as reliable inferential evidence. The regression was therefore used as an exploratory model comparison rather than a confirmatory statistical test.

### 3.6 Robustness Analysis

The geographic comparison was repeated using month-over-month inflation.

The Friedman test was applied using the same 18 cities and twelve-month period.

The objective was to investigate whether the geographic pattern observed with YoY inflation was also present using a shorter-term inflation measure.

### 3.7 Regression Diagnostics

The regression diagnostics included:

- Durbin–Watson statistic.
- Ljung–Box autocorrelation test.
- Breusch–Pagan heteroscedasticity test.
- Shapiro–Wilk residual normality test.
- Residual-versus-fitted visualization.
- Design-matrix rank inspection.

These procedures were used to evaluate the assumptions and limitations of the regression model.

## 4. Results

### 4.1 National Inflation Trends

Between August 2017 and August 2026, the national General CPI increased by approximately 19.84%.

The year-over-year inflation series showed a substantial acceleration during 2022 and early 2023, followed by a decline in subsequent periods.

![National inflation trend](figures/01_national_inflation_trend.png)

*Figure 1. Evolution of national year-over-year inflation in Morocco, 2018–2026.*

### 4.2 Differences Across Consumption Categories

The comparison between general inflation and food inflation illustrates that consumption categories can experience different inflation trajectories.

Food and non-alcoholic beverages showed stronger fluctuations than the national General CPI during several periods, particularly around 2022 and 2023.

![General versus food inflation](figures/02_general_vs_food_inflation.png)

*Figure 2. Comparison of national general and food year-over-year inflation.*

#### 4.2.1 Cumulative CPI Changes

Between August 2017 and August 2026, alcohol, tobacco and related products recorded the highest cumulative CPI increase among the selected main categories, approximately 50.75%.

The national General CPI increased by approximately 19.84%.

These results indicate that cumulative price movements differed substantially across consumption categories.

#### 4.2.2 CPI Evolution Over Time

The selected CPI categories followed distinct trajectories throughout the study period.

![CPI evolution by category](figures/06_cpi_evolution_by_category.png)

*Figure 3. Evolution of CPI indices across selected consumption categories, 2017–2026. Reference base: 2017 = 100.*

#### 4.2.3 Annual Category Comparison

Annual changes in average CPI indices provide another perspective on price movements across consumption categories.

![Annual category comparison](figures/07_annual_category_comparison.png)

*Figure 4. Annual changes in average CPI indices across selected consumption categories, 2018–2025.*

#### 4.2.4 Inflation Volatility

Food and non-alcoholic beverages exhibited the greatest volatility in monthly year-over-year inflation among the selected main categories, with a standard deviation of approximately 5.664 percentage points.

This highlights the distinction between cumulative price increases and short-term inflation volatility.

A category can experience substantial cumulative price growth without necessarily having the highest month-to-month or year-over-year volatility.

### 4.3 Geographic Differences in Inflation

The analysis covered 18 Moroccan cities:

Agadir, Al Hoceima, Béni Mellal, Casablanca, Dakhla, Errachidia, Fès, Guelmim, Kénitra, Laâyoune, Marrakech, Meknès, Oujda, Rabat, Safi, Settat, Tanger, and Tétouan.

#### 4.3.1 Latest Year-over-Year Inflation by City

The comparison of year-over-year inflation rates in August 2026 revealed differences between geographic areas.

Some cities recorded positive inflation rates, while others recorded negative rates during the same month.

These values describe the latest observed monthly rates and should not be interpreted as long-term rankings of city living costs.

![City inflation comparison](figures/03_city_inflation_comparison.png)

*Figure 5. Year-over-year General CPI inflation across Moroccan cities, August 2026.*

#### 4.3.2 Distribution of Inflation Across Cities

Boxplots were used to examine the distribution of monthly year-over-year inflation observations across cities over the twelve-month comparison period.

The distributions differed in their central values, spread, and observed extremes.

![City inflation distributions](figures/04_city_inflation_distributions.png)

*Figure 6. Distribution of monthly year-over-year inflation by city, September 2025–August 2026.*

#### 4.3.3 Correlation Between City Inflation Series

A correlation matrix was calculated to examine relationships between city-level year-over-year inflation series.

Several cities displayed relatively strong positive correlations, suggesting that their inflation movements often followed similar patterns during the selected period.

Correlation measures co-movement and does not establish causality.

![City inflation correlations](figures/05_city_inflation_correlations.png)

*Figure 7. Correlation matrix of year-over-year inflation across Moroccan cities.*

### 4.4 Friedman Test: Year-over-Year Inflation

The Friedman test produced:

| Statistic | Result |
|---|---:|
| Chi-square statistic | 76.1637 |
| P-value | 1.8259 × 10⁻⁹ |
| Kendall's W | 0.3734 |

Under the conventional Friedman reference distribution, the null hypothesis was rejected.

The result indicates differences in the ranked year-over-year inflation values across cities during the selected period. Kendall's W of 0.3734 indicates a moderate degree of concordance in the rankings.

However, the twelve monthly observations are temporally dependent because consecutive YoY values use overlapping twelve-month windows. The conventional p-value may therefore overstate the strength of the evidence.

The finding should be interpreted as exploratory evidence of geographic variation, not definitive proof of persistent differences between cities.

### 4.5 Pairwise City Comparisons

The pairwise Wilcoxon signed-rank tests examined all 153 city pairs.

After Holm correction:

- Number of comparisons: 153.
- Statistically significant pairs: 0.
- Smallest adjusted p-value: 0.074707.

No individual city pair remained statistically significant at the 5% level after correction.

Therefore, the overall Friedman result does not provide sufficient adjusted evidence to identify a specific pair of cities as significantly different.

### 4.6 Fixed-Effects Regression

The two regression models produced the following results:

| Model | R-squared |
|---|---:|
| Month fixed effects | 0.4705 |
| City and month fixed effects | 0.6621 |

The model incorporating both city and month indicators achieved a higher R-squared value.

This represents improved in-sample fit after including geographic indicators.

However, the regression diagnostics identified autocorrelation and heteroscedasticity. In addition, the city-clustered covariance estimates presented numerical rank warnings.

Consequently, the conventional ANOVA p-value and individual city coefficient significance estimates are not treated as reliable evidence. The regression results are reported descriptively and should not be interpreted causally.

### 4.7 Robustness Check: Month-over-Month Inflation

The geographic comparison was repeated using month-over-month inflation.

The Friedman test produced:

| Statistic | Result |
|---|---:|
| Chi-square statistic | 7.8564 |
| P-value | 0.9695 |
| Kendall's W | 0.0385 |

The null hypothesis was not rejected.

The analysis did not identify statistically significant differences in the month-over-month inflation rankings across cities.

**Interpretation**

The YoY analysis identified exploratory evidence of geographic variation, whereas the MoM analysis did not.

These findings are not contradictory because the two measures capture different time horizons and types of price movement.

The distinction is important: geographic findings depend partly on the inflation measure being analyzed.

## 5. Regression Diagnostics

### 5.1 Residual Autocorrelation

The Durbin–Watson statistic was approximately 0.8038, indicating substantial positive residual autocorrelation.

The Ljung–Box test also produced very small p-values:

- Lag 6: approximately 4.93 × 10⁻²⁵.
- Lag 12: approximately 2.79 × 10⁻⁴¹.

These results indicate that the regression residuals are not independent over time.

### 5.2 Heteroscedasticity

The Breusch–Pagan test produced:

- LM statistic: 107.9232.
- LM p-value: approximately 2.54 × 10⁻¹¹.
- F statistic: 6.6691.
- F p-value: approximately 1.81 × 10⁻¹⁶.

The results provide evidence against the assumption of constant residual variance.

This means conventional OLS standard errors and related significance tests should be interpreted cautiously.

### 5.3 Residual Normality

The Shapiro–Wilk test produced:

- Statistic: 0.9884.
- P-value: approximately 0.0786.

At the 5% significance level, there was insufficient evidence to reject the null hypothesis of normally distributed residuals.

This does not prove that the residuals are perfectly normal. It means the test did not detect a statistically significant departure from normality.

### 5.4 Clustered Covariance Limitations

The city-clustered regression covariance estimates generated numerical rank warnings and implausibly small standard errors.

The resulting individual coefficient significance estimates and joint Wald statistic were therefore excluded from the substantive conclusions.

The regression remains useful for exploratory comparison of model fit, but not for making reliable claims about individual city effects.

### 5.5 Overall Diagnostic Implications

The diagnostic results show that the regression does not satisfy all conventional OLS assumptions.

In particular, autocorrelation and heteroscedasticity limit the reliability of conventional inferential statistics.

The regression findings are therefore interpreted as descriptive and exploratory rather than confirmatory.

## 6. Discussion

The results reveal several important aspects of inflation patterns in Morocco.

First, cumulative CPI changes differed considerably across consumption categories. Alcohol, tobacco and related products recorded the highest cumulative increase among the selected categories, while food and non-alcoholic beverages showed the greatest volatility in monthly year-over-year inflation.

Second, the geographic analysis identified differences in year-over-year inflation rankings across cities under the conventional Friedman test. However, the twelve-month comparison period and temporal dependence limit the strength of the inference. Furthermore, no individual city pair remained significant after multiple-testing correction.

Third, the month-over-month robustness analysis did not reproduce the same geographic finding. This demonstrates the importance of considering the time horizon and construction of inflation measures before drawing conclusions.

Finally, the fixed-effects regression showed improved in-sample fit after including city indicators. Nevertheless, the diagnostic results and clustered covariance warnings prevent strong inferential or causal conclusions.

Taken together, these findings demonstrate why exploratory analysis, statistical testing, regression diagnostics, and robustness checks should be considered together rather than in isolation.

## 7. Limitations

The following limitations should be considered:

1. **CPI indices versus household transactions:** The dataset contains official CPI indices rather than individual household transaction prices or expenditure records. The study does not directly measure household-specific inflation.

2. **Household expenditure weights:** The project does not construct individual consumption-profile inflation measures. Such estimates would require appropriate expenditure weights and a clearly defined aggregation method.

3. **Geographic comparison period:** The principal geographic statistical comparison covers twelve months, from September 2025 to August 2026.

4. **Temporal dependence:** Consecutive year-over-year inflation observations are dependent because their twelve-month comparison windows overlap. This weakens the standard independence assumption behind the Friedman test.

5. **Pairwise statistical evidence:** No individual city pair remained significant after multiple-testing correction.

6. **Regression assumptions:** The diagnostic tests identified autocorrelation and heteroscedasticity, limiting conventional OLS inference.

7. **Clustered covariance estimation:** The city-clustered covariance estimates presented numerical rank limitations, so individual city coefficient significance was not used.

8. **Causal interpretation:** The analysis is observational and does not establish causal relationships.

## 8. Conclusion

This study provides a statistical investigation of inflation trends across consumption categories and geographic areas in Morocco using official CPI data covering January 2017 to August 2026.

The analysis identifies substantial differences in cumulative CPI movements across consumption categories. It also identifies exploratory evidence of differences in year-over-year inflation rankings across cities.

However, no individual city pair remained statistically significant after multiple-testing correction. Furthermore, the month-over-month robustness analysis did not reproduce the same geographic result.

The regression analysis showed improved in-sample fit after including geographic indicators, but diagnostic problems and covariance-estimation limitations prevent strong inferential conclusions.

Overall, the study demonstrates the importance of combining exploratory data analysis, descriptive statistics, non-parametric testing, regression modeling, and robustness checks when investigating economic data.

The results should be interpreted in the context of the dataset's geographic coverage, time period, statistical assumptions, and limitations.

## 9. Future Work

Potential extensions include:

- Extending geographic comparisons over a longer observation period.
- Incorporating official household expenditure weights.
- Constructing consumption-profile-specific inflation indices using appropriate expenditure weights.
- Investigating seasonal patterns and temporal dependence in greater depth.
- Exploring models designed to account for serial correlation and heteroscedasticity.
- Comparing official CPI trends with additional independent price datasets.
- Examining whether geographic differences persist across multiple periods and inflation measures.

## References

1. High Commission for Planning (HCP), Morocco. *Monthly Consumer Price Index (Base 100: 2017).* Moroccan Open Data Portal.  
   https://data.gov.ma/data/fr/dataset/data_i4166

2. High Commission for Planning (HCP), Morocco. *Methodological Note on the Consumer Price Index (Base 100: 2017).*  
   https://m.hcp.ma/Note-methodologique-sur-l-Indice-des-Prix-a-la-Consommation-Base-100-2017_a4095.html

3. International Monetary Fund. *Morocco: Consumer Price Index — Data Quality Assessment Framework.*  
   https://dsbb.imf.org/sdds/dqaf-base/country/MAR/category/CPI00

## Appendix: Reproducibility

The project repository contains:

- Original HCP CPI data and metadata files.
- The transformed CPI dataset.
- The data-analysis notebook.
- Statistical findings exported as a CSV file.
- Seven generated figures.
- Python dependencies listed in `requirements.txt`.

The analysis was implemented in Python using pandas, NumPy, Matplotlib, SciPy, and statsmodels.

The notebook documents the data preparation, calculations, statistical procedures, visualizations, and diagnostic analyses.