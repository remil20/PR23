# Power BI Dashboard Guide - PR23 Time Series Analysis

## Files to Import
Use `PR23_powerbi_dataset.csv` as the main dataset.

## Recommended Dashboard Pages

### Page 1: Time Series Overview
**Visuals:**
1. Card - Total Records
2. Card - Average Reading
3. Card - Minimum Reading
4. Card - Maximum Reading
5. Line Chart - Reading over Timestamp
6. Date/Time Slicer - Timestamp filter

### Page 2: Statistical Summary
**Visuals:**
1. Table - Summary statistics
2. Card - ADF p-value = 0.2323
3. Text box - Interpretation: p-value > 0.05 means the series is likely non-stationary.

## Suggested DAX Measures

```DAX
Total Records = COUNTROWS(PR23_powerbi_dataset)

Average Reading = AVERAGE(PR23_powerbi_dataset[reading])

Minimum Reading = MIN(PR23_powerbi_dataset[reading])

Maximum Reading = MAX(PR23_powerbi_dataset[reading])

ADF P Value = 0.2323
```

## Dashboard Conclusion
The PR23 dataset contains hourly readings with visible trend and seasonality. The ADF p-value is 0.2323, so the time series is likely non-stationary and should be transformed before forecasting.
