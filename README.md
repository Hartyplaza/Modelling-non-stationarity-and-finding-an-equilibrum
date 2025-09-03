Modeling Non-Stationarity and Cointegration with an Error Correction Model (ECM)

This notebook explores the concepts of non-stationarity, spurious regression, and cointegration using financial time series data for GOOGL and MSFT stock prices. It demonstrates how to identify non-stationary series, the pitfalls of regressing such series (spurious regression), and how cointegration indicates a genuine long-run equilibrium. Finally, it builds and interprets an Error Correction Model (ECM) to capture both the short-run dynamics and the long-run adjustment process between the cointegrated series.
Table of Contents

    Introduction to Non-Stationarity
        Definition and Illustration with Random Walk
        Spurious Regression: Problem and Illustration
        Cointegration: The Solution

    Data Loading and Visualization
        Downloading GOOGL and MSFT Stock Prices
        Visualizing Stock Prices to Observe Non-Stationarity

    Testing for Stationarity (ADF Test)
        Performing ADF test on individual series
        Interpreting ADF test results

    Demonstrating Spurious Regression
        Performing Linear Regression on Non-Stationary Series
        Analyzing Regression Results (High R-squared)
        Plotting and Testing Stationarity of Residuals

    Testing for Cointegration (Johansen Test)
        Differencing the Series
        Performing ADF test on differenced series (confirming stationarity)
        Performing Johansen Cointegration Test
        Interpreting Cointegration Test Results

    Building the Error Correction Model (ECM)
        Understanding the Long-Run Equilibrium
        Steps to Build the ECM
        Fitting the Long-Run Model
        Computing Short-Run Changes and Lagged Residuals
        Fitting the ECM

    Interpreting the ECM
        Analyzing ECM Coefficients (Short-run and Error Correction)
        Calculating and Interpreting Half-life of Deviations
        Understanding the Intercept and R-squared

    Visualizations
        Long-run Cointegration Relationship
        Cointegration Residuals
        ECM Actual vs Predicted Changes
        ECM Residuals

    Identifying Model Damage/Limitations
        Analysis of Residuals Over Time
        Discussion of Slow Mean Reversion
        Increasing Spread and Heteroskedasticity
        Inability to Capture Spikes

    Future Directions and Model Modifications
        Suggestions for Improving the Model (Rolling Window, Regularization, GARCH)

    Deployment and Use Cases
        Scenario Analysis and Stress Testing
        Market Monitoring
        Mean-Reversion Trading Strategy

How to Run the Notebook

    Clone this repository or download the notebook file.
    Open the notebook in Google Colab or a compatible Jupyter environment.
    Ensure you have the required libraries installed (as listed in the first code cell). If not, run the first code cell.
    Execute the cells sequentially to follow the analysis and model building process.

Libraries Used

    yfinance
    matplotlib
    seaborn
    pandas
    numpy
    statsmodels
    sklearn

Data

The notebook uses historical closing price data for GOOGL and MSFT stocks, which is downloaded directly using the yfinance library.
