# Inflation Across Morocco: A Statistical Analysis

A Python-based statistical analysis of inflation trends across Moroccan consumption categories and geographic areas, using official Consumer Price Index (CPI) data published by Morocco's High Commission for Planning (HCP).

## Project Overview

This project investigates how consumer prices have evolved in Morocco between January 2017 and August 2026.

It focuses on three main dimensions:

- **National inflation trends:** Understanding the evolution of the national Consumer Price Index.
- **Consumption categories:** Comparing cumulative CPI changes and inflation volatility across selected categories.
- **Geographic differences:** Examining inflation patterns across 18 Moroccan cities using statistical comparisons and robustness checks.

The project combines data preparation, exploratory data analysis, statistical hypothesis testing, regression modeling, and diagnostic analysis.

## Research Questions

1. How has the national CPI evolved between 2017 and 2026?
2. Which consumption categories experienced the largest cumulative price increases?
3. Which categories exhibited the greatest inflation volatility?
4. Are there differences in year-over-year inflation across Moroccan cities?
5. Do geographic findings remain consistent when using month-over-month inflation?

## Dataset

**Source:** High Commission for Planning (HCP), Morocco  
**Dataset:** Monthly Consumer Price Index (Base 100: 2017)  
**Coverage:** January 2017 – August 2026  
**Geographic coverage:** 18 cities and the national aggregate

Official dataset:  
https://data.gov.ma/data/fr/dataset/data_i4166

The original dataset is provided in Excel format and contains monthly CPI observations for multiple geographic areas and consumption categories.

The analysis transforms the original wide-format data into a long-format dataset for statistical processing.

**Important scope limitation:** The dataset contains official CPI indices, not individual household transactions or household expenditure records. The project therefore studies price-index movements and does not claim to measure individual household inflation.

## Methods and Technologies

### Data Processing
- Python
- pandas
- NumPy
- openpyxl

### Data Visualization
- Matplotlib

### Statistical Analysis
- SciPy
- statsmodels

### Statistical Methods
- Descriptive statistics
- Year-over-year (YoY) inflation
- Month-over-month (MoM) inflation
- Friedman test
- Kendall's W effect size
- Pairwise Wilcoxon signed-rank tests
- Holm multiple-testing correction
- Fixed-effects regression
- Ljung–Box autocorrelation test
- Breusch–Pagan heteroscedasticity test
- Shapiro–Wilk normality test
- Durbin–Watson statistic

Statistical findings are interpreted in light of the assumptions and limitations of each method. In particular, consecutive YoY observations have overlapping comparison windows, and the regression diagnostics indicate temporal dependence and heteroscedasticity.

## Repository Structure

```text
morocco-inflation-explorer/
│
├── data/
│   ├── raw/
│   │   ├── i_i4166_data.xlsx
│   │   └── i_i4166_metadata.xlsx
│   │
│   └── processed/
│       └── morocco_cpi_long.csv
│
├── notebooks/
│   └── 01_data_understanding.ipynb
│
├── reports/
│   ├── figures/
│   │   ├── 01_national_inflation_trend.png
│   │   ├── 02_general_vs_food_inflation.png
│   │   ├── 03_city_inflation_comparison.png
│   │   ├── 04_city_inflation_distributions.png
│   │   ├── 05_city_inflation_correlations.png
│   │   ├── 06_cpi_evolution_by_category.png
│   │   └── 07_annual_category_comparison.png
│   │
│   ├── final_research_report.md
│   └── statistical_findings.csv
│
├── src/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/morocco-inflation-explorer.git
cd morocco-inflation-explorer
```

### 2. Create a virtual environment

For Windows PowerShell:

```powershell
python -m venv .venv
```

### 3. Activate the environment

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

`notebooks/01_data_understanding.ipynb`

Run the notebook cells sequentially to reproduce the data preparation, statistical analysis, and visualizations.

## Main Outputs

The project produces:

- A transformed CPI dataset in long format.
- Exploratory data analysis and visualizations.
- Statistical hypothesis-testing results.
- Regression and diagnostic results.
- A CSV summary of statistical findings.
- A final research report.

The seven generated figures are stored in `reports/figures/`.

## Key Findings

The analysis identified the following results:

- The national General CPI increased by approximately **19.84%** between August 2017 and August 2026.
- Alcohol, tobacco and related products recorded the highest cumulative CPI increase among the selected main categories, approximately **50.75%**.
- Food and non-alcoholic beverages exhibited the greatest volatility among the selected categories, with a standard deviation of approximately **5.664 percentage points** in monthly YoY inflation.
- The YoY Friedman test identified exploratory evidence of differences in geographic inflation rankings.
- No individual city pair remained statistically significant after Holm correction.
- The MoM robustness test did not identify statistically significant geographic differences.
- Regression diagnostics identified autocorrelation and heteroscedasticity, limiting conventional OLS inference.

See `reports/final_research_report.md` for the full methodology, results, interpretations, and limitations.

## Limitations

This project uses CPI indices rather than individual household transaction data.

The geographic statistical comparison covers a twelve-month period, and consecutive YoY observations have overlapping comparison windows. Regression diagnostic results also indicate violations of conventional OLS assumptions.

Therefore, the results are interpreted as exploratory statistical findings rather than causal conclusions.

## Author

**Chaimae Aboulrhit**  
Computer Science Graduate | Data Science and Statistical Analysis

