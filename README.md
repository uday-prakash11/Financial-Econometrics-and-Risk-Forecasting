
# Financial Econometrics & Risk Forecasting Using R

<p align="center">
  <strong>Financial Time-Series Analysis | Econometric Modeling | Volatility Analysis | Risk Forecasting</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-R-blue?logo=r" />
  <img src="https://img.shields.io/badge/Domain-Financial%20Econometrics-green" />
  <img src="https://img.shields.io/badge/Focus-Time%20Series%20Analysis-orange" />
  <img src="https://img.shields.io/badge/Analysis-Risk%20Forecasting-purple" />
</p>

## 1. Project Overview

Financial Econometrics & Risk Forecasting Using R is an empirical research project focused on the application of statistical and econometric techniques to economic and financial time-series data.

The project comprises three applied studies covering economic time-series stationarity, seasonal unit-root testing, financial volatility modeling, forecasting and Value-at-Risk (VaR) estimation.

Using R programming, the studies investigate time-series properties, evaluate econometric model specifications, examine volatility dynamics and estimate financial risk measures.

The primary objective is to demonstrate how statistical modeling and econometric methods can support evidence-based financial analysis and risk assessment.

## 2. Research Objectives

- Examine the stationarity and persistence properties of economic time series.
- Investigate seasonal patterns in financial market indices.
- Apply ARMA and SARIMA models to financial and economic observations.
- Analyze volatility persistence using FI-GARCH models.
- Develop return and volatility forecasts.
- Estimate financial market risk using alternative Value-at-Risk methods.
- Evaluate model adequacy through statistical diagnostics.

## 3. Research Studies

### Project 1: Economic Time-Series Analysis & Unit-Root Testing

This study examines an annual Brazilian economic time series obtained through the Quandl/BCB interface.

**Analytical Methods:**
- Time-series visualization
- Autoregressive regression analysis
- Augmented Dickey-Fuller (ADF) unit-root testing
- Testing with trend, drift and no deterministic terms
- First-difference analysis

**Research Objective:**

To investigate the stationarity and persistence characteristics of an economic time series.

### Project 2: Seasonal Unit Roots & SARIMA Modeling

This study analyzes two Tehran Stock Exchange industry indices representing leather products and petroleum products.

Daily observations are transformed into monthly and quarterly frequencies for seasonal analysis.

**Analytical Methods:**
- Financial time-series transformation
- Frequency conversion
- Daily, monthly and quarterly trend analysis
- HEGY seasonal unit-root testing
- Seasonal ARIMA (SARIMA) model specification

**Research Objective:**

To examine seasonal characteristics in financial market indices and investigate suitable seasonal time-series specifications.

### Project 3: Financial Volatility Modeling & Value-at-Risk Forecasting

This study examines daily returns of a financial-institutions index to investigate return behavior, volatility dynamics and financial risk.

**Analytical Methods:**
- Logarithmic return calculation
- Long-memory diagnostics
- ARMA model selection using information criteria
- Residual diagnostics
- ARCH-effect testing
- FI-GARCH volatility modeling
- Return and volatility forecasting
- Modified, Gaussian and historical Value-at-Risk estimation

**Research Objective:**

To analyze financial volatility and evaluate alternative approaches to market risk measurement.

## 4. Econometric & Statistical Techniques

| Research Area | Methods |
|---|---|
| Stationarity Analysis | ADF Unit-Root Test |
| Seasonal Analysis | HEGY Test |
| Time-Series Modeling | ARMA, SARIMA |
| Volatility Modeling | FI-GARCH |
| Model Selection | AIC and BIC |
| Statistical Diagnostics | Residual and ARCH Tests |
| Financial Risk | Value-at-Risk (VaR) |
| Data Transformation | Log Returns and Differencing |
| Forecasting | Return and Volatility Forecasting |

## 5. Technology Stack

**Programming Language**
- R

**Statistical & Econometric Analysis**
- Time-Series Analysis
- Unit-Root Testing
- Regression Modeling
- Volatility Modeling
- Financial Risk Estimation

**Data Management**
- Excel
- Time-Series Data Transformation
- Financial Data Processing

**Research Reporting**
- R Markdown
- LaTeX
- PDF Research Reports

## 6. Repository Structure

```text
Financial-Econometrics-R/
│
├── README.md
├── requirements.R
│
├── data/
│   ├── leather.xlsx
│   ├── oil.xlsx
│   ├── index.xlsx
│   └── sarmaye.xlsx
│
├── R/
│   ├── project2_unit_root.R
│   ├── project3_seasonal_unit_roots_sarima.R
│   └── project4_arma_figarch_var.R
│
└── reports/
    ├── project2/
    ├── project3/
    └── project4/
```

The reports directory contains research reports in R Markdown/LaTeX formats and generated PDF documents where available.

## 7. Installation & Execution

### Prerequisites

- R programming environment
- RStudio (recommended)
- Required R packages

### Step 1: Clone the Repository

```bash
git clone https://github.com/omidkrc/financial-econometrics-forecasting-R.git
```

### Step 2: Open the Project Directory

```r
setwd("Financial-Econometrics-R")
```

### Step 3: Install Required Packages

```r
source("requirements.R")
```

### Step 4: Execute the Research Scripts

**Economic Unit-Root Analysis**

```r
source("R/project2_unit_root.R")
```

**Seasonal Unit Roots and SARIMA**

```r
source("R/project3_seasonal_unit_roots_sarima.R")
```

**ARMA, FI-GARCH and VaR Analysis**

```r
source("R/project4_arma_figarch_var.R")
```

### API Configuration

The first research study requires a Quandl API key.

Configure it through an environment variable:

```r
Sys.setenv(QUANDL_API_KEY = "your-api-key")
```

Do not publish API keys or credentials in the repository.

## 8. Key Research Skills Demonstrated

- Financial and economic data analysis
- Statistical hypothesis testing
- Econometric model specification
- Time-series stationarity analysis
- Seasonal modeling and forecasting
- Financial volatility analysis
- Risk measurement and VaR estimation
- Model diagnostics and interpretation
- Reproducible research using R

## 9. Research Relevance

The techniques explored in this project are relevant to empirical research in:

- Financial and banking-sector analysis
- Economic time-series modeling
- Financial market risk assessment
- Volatility and uncertainty analysis
- Economic forecasting
- Statistical research and policy analysis

The project provides practical exposure to the statistical methods used to investigate financial and economic phenomena.


