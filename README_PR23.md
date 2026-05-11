# PR23 - Time Series Decomposition and Stationarity Analysis

## Practical Aim
To perform time series analysis on hourly sensor readings by loading CSV data, testing stationarity using the Augmented Dickey-Fuller (ADF) test, decomposing the series into trend/seasonal/residual components, and summarizing the readings.

## Dataset
- **File expected by notebook:** `PR23.csv`
- **Columns:**
  - `timestamp`: Hourly date-time value
  - `reading`: Numeric sensor/measurement value
- **Sample size:** 72 hourly records
- **Visible sample from notebook output:**

| timestamp | reading |
|---|---:|
| 2024-05-01 00:00:00 | 22.1 |
| 2024-05-01 01:00:00 | 22.4 |
| 2024-05-01 02:00:00 | 22.9 |
| 2024-05-01 03:00:00 | 23.5 |
| 2024-05-01 04:00:00 | 24.1 |

## Tools and Libraries Used
- Python
- Pandas
- Matplotlib
- Statsmodels
- Jupyter Notebook / Google Colab
- Excel
- Power BI

## Methodology
1. Import required libraries.
2. Load `PR23.csv` using Pandas.
3. Parse the `timestamp` column as date-time and set it as the DataFrame index.
4. Display the first five records.
5. Apply the Augmented Dickey-Fuller stationarity test.
6. Decompose the time series using additive decomposition with period 24.
7. Plot observed, trend, seasonal, and residual components.
8. Generate summary statistics.

## Key Notebook Output
- **ADF p-value:** 0.2323
- Since the p-value is greater than 0.05, the time series is likely non-stationary and contains a trend/seasonal pattern.

## Summary Statistics from Notebook
| Metric | Reading |
|---|---:|
| Count | 72 |
| Mean | 25.188889 |
| Standard Deviation | 1.840358 |
| Minimum | 22.100000 |
| 25% Quartile | 23.500000 |
| Median | 25.250000 |
| 75% Quartile | 26.900000 |
| Maximum | 28.000000 |

## Result
The practical successfully performs time series decomposition and stationarity testing. The decomposition plot helps identify the observed values, trend, seasonality, and residual noise. The ADF test result shows that the series is not strongly stationary because the p-value is above 0.05.

## Conclusion
This practical demonstrates how to analyze time-based data using Python. The reading values show a daily seasonal pattern and likely trend. Time series decomposition and ADF testing are useful for understanding patterns before forecasting or advanced modeling.
