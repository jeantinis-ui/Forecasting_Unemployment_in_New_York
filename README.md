# Forecasting_Unemployment_in_New_York
This project forecasts the monthly unemployment rate (percent of the labor force) for New York City using R and the fpp2 package. The data covers January 1976 to December 2019.
## Method
The series is explored with a time series plot, summary statistics, a boxplot and an STL decomposition. Five forecasting techniques are then compared: Naive, Simple Moving Averages, Simple Exponential Smoothing, Holt-Winters and ARIMA. Each model includes residual analysis (residual plot, histogram, fitted vs. residuals, actual vs. residuals, ACF and Ljung-Box test), five accuracy measures (ME, RMSE, MAE, MPE, MAPE) and a 12-month forecast. ARIMA is also forecast 24 months ahead. A hold-out test (training on 1976-2017, testing on 2018-2019) checks how well each method forecasts months it has not seen.
## Key Findings
Unemployment moves in long business cycles, rising quickly in recessions and falling slowly in recoveries. It ranged from 11.5% (1992) to a record low of 3.8% (2019). The series is not meaningfully seasonal because it is published seasonally adjusted. ARIMA gives the best in-sample fit and captures the month-to-month momentum that Naive and Simple Smoothing miss. All models learn only from past values, so they cannot foresee shocks such as a pandemic or financial crisis.
## Files 
Forecasting_NY_Unemployment.Rmd: the full analysis in R Markdown
Data_NewYorkEdited.csv: monthly labor force data for New York City
## How to Run
Install the fpp2 package, update the file path in the import step, and knit the Rmd in RStudio.
