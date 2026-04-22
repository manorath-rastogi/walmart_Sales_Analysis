# Walmart Sales Analysis and Forecasting

## Overview

This project performs comprehensive analysis and forecasting of Walmart weekly sales data across 45 stores. The analysis includes exploratory data analysis (EDA), store performance evaluation, and predictive modeling using various machine learning and time series techniques.

## Features

- **Data Exploration**: Comprehensive EDA including sales trends, holiday impacts, and store performance
- **Store Analysis**: Identification of top and bottom performing stores historically and in future predictions
- **Predictive Modeling**: Multiple models including Linear Regression, Random Forest, XGBoost, LightGBM, LSTM, and ARIMA
- **Time Series Forecasting**: Sales predictions for upcoming weeks and months
- **Feature Engineering**: Advanced features including lags, rolling statistics, and seasonal components
- **Model Comparison**: Detailed evaluation and comparison of all models using MAE, RMSE, MAPE, and R² metrics

## Dataset

The dataset contains weekly sales data for 45 Walmart stores from 2010-02-05 to 2012-10-26, including:
- Weekly sales figures
- Holiday flags
- Temperature, fuel price, CPI, and unemployment data
- Store identifiers

**Note**: The original dataset is not included in this repository. You will need to provide your own Walmart sales dataset in CSV format.

## Requirements

```
numpy
pandas
matplotlib
seaborn
scikit-learn
xgboost
lightgbm
tensorflow
statsmodels
```

## Installation

1. Clone this repository
2. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the Jupyter notebook `walmart_Sales_Analysis.ipynb`
4. Upload your dataset when prompted in the notebook

## Usage

1. **Data Loading**: The notebook uses Google Colab file upload functionality. Replace this with local file loading if running locally.

2. **Exploratory Analysis**: Run cells 1-12 to explore the data, visualize trends, and analyze store performance.

3. **Model Training**: Execute cells 13-21 to train and compare different models.

4. **Forecasting**: Run cells 22-26 to generate future sales predictions.

## Models Implemented

- **Linear Regression**: Baseline model with feature scaling
- **Random Forest**: Ensemble method with 300 trees
- **XGBoost**: Gradient boosting with optimized hyperparameters
- **LightGBM**: Fast gradient boosting implementation
- **LSTM**: Deep learning sequence model for time series
- **ARIMA**: Traditional time series forecasting (1,1,1) order

## Key Findings

- Holiday weeks show significantly higher sales compared to non-holiday weeks
- Store performance varies widely, with Store 20 historically performing best
- Recent sales history and seasonal patterns are the strongest predictors
- XGBoost typically performs best among tabular models
- Macroeconomic factors (CPI, unemployment) have limited predictive power

## Future Predictions

The notebook generates:
- Next week sales predictions for all 45 stores
- Next 4-week sales forecasts
- Identification of best and worst performing stores in upcoming periods

## Model Performance

Models are evaluated using:
- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- Mean Absolute Percentage Error (MAPE)
- R² Score

## Contributing

Feel free to fork this repository and submit pull requests with improvements or additional analysis.

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Dataset source: Walmart sales data (publicly available)
- Built with Python data science stack
- Inspired by retail analytics and time series forecasting best practices
