# US House Price Prediction with Machine Learning

This project uses Python to forecast housing market trends. By combining economic indicators from the US Federal Reserve with housing data from Zillow, the model predicts price movement (up/down) for the upcoming quarter.

## Project Workflow:
1. **Data Collection:** Fetching and merging datasets from FRED (interest rates, CPI, vacancy rates) and Zillow.
2. **Preprocessing:** Aligning time-series data with different frequencies (weekly vs. monthly) and handling missing values.
3. **Feature Engineering:** Creating yearly ratios and adjusted prices to account for inflation.
4. **Modeling:** Training a Random Forest model and implementing backtesting to ensure chronological integrity.
5. **Diagnostics:** Analyzing feature importance and visualizing prediction accuracy over time.

## Tech Stack:
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Lab