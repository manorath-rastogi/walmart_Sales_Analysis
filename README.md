# 🛒 Walmart Sales Analysis & Forecasting

A comprehensive data science project performing exploratory data analysis (EDA), time series decomposition, and predictive modeling on Walmart weekly sales data across multiple store locations.

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-walmart_Sales_Analysis-black.svg)](https://github.com/manorath-rastogi/walmart_Sales_Analysis)

---

## 📌 Project Overview

This project delivers a complete end-to-end machine learning pipeline for analyzing and forecasting Walmart sales. It combines **exploratory data analysis**, **time series analysis**, and **multiple predictive models** to understand sales patterns and predict future performance.

### 🎯 Objectives
- Analyze historical sales patterns across stores
- Identify key drivers of sales (holidays, temperature, fuel price, CPI, unemployment)
- Build and compare multiple forecasting models
- Provide actionable insights for inventory management and business planning

---

## 📊 Dataset Overview

**Walmart Weekly Sales Data (2010-2012)**
- **45 Walmart Stores** across different locations
- **142 weeks** of historical data
- **Date Range**: February 5, 2010 - October 26, 2012

### Features
| Feature | Description |
|---------|-------------|
| `Store` | Store identifier (1-45) |
| `Date` | Week start date |
| `Weekly_Sales` | Sales amount for the week |
| `Holiday_Flag` | Whether the week contains a holiday (0=No, 1=Yes) |
| `Temperature` | Temperature in that week (°F) |
| `Fuel_Price` | Fuel price per gallon ($) |
| `CPI` | Consumer Price Index |
| `Unemployment` | Unemployment rate (%) |

---

## 🔍 Analysis Sections

### 1. Data Exploration & Preprocessing
- Load and validate dataset
- Explore data structure, types, and missing values
- Generate summary statistics
- Convert dates to datetime format

### 2. Store Performance Analysis
- Total sales rankings by store
- Best and worst performing stores
- Store-level insights and trends

### 3. Temporal Analysis
- Average weekly sales over time
- Holiday vs Non-holiday sales comparison
- Sales patterns and seasonality

### 4. Correlation Analysis
- Feature relationship heatmap
- Identify key predictors of sales
- Multicollinearity analysis

### 5. Time Series Decomposition
- Trend analysis with rolling averages
- Seasonal pattern identification
- Anomaly detection

### 6. Predictive Modeling
- Train and evaluate multiple models
- Hyperparameter tuning
- Model comparison and selection

---

## 🛠️ Tech Stack

### Core Libraries

| Library | Purpose | Version |
|---------|---------|---------|
| **pandas** | Data manipulation & analysis | Latest |
| **numpy** | Numerical computing | Latest |
| **matplotlib** | Data visualization | Latest |
| **seaborn** | Statistical visualization | Latest |
| **scikit-learn** | ML algorithms & preprocessing | Latest |
| **xgboost** | Gradient boosting | Latest |
| **lightgbm** | Light gradient boosting | Latest |
| **statsmodels** | Time series & statistical models | Latest |
| **tensorflow/keras** | Deep learning framework | Latest |

### Environment
- **Platform**: Google Colab / Jupyter Notebook
- **Language**: Python 3.7+
- **Version Control**: Git & GitHub

---

## 🤖 Machine Learning Models

### Implemented Models

| Model | Algorithm | Use Case | Complexity |
|-------|-----------|----------|-----------|
| **Linear Regression** | Linear | Baseline predictions | Low |
| **Random Forest** | Ensemble (Bagging) | Non-linear patterns | Medium |
| **XGBoost** | Gradient Boosting | High-performance predictions | High |
| **LightGBM** | Gradient Boosting | Fast & efficient predictions | High |
| **LSTM** | Deep Learning | Sequential/temporal patterns | Very High |
| **ARIMA** | Time Series | Seasonal forecasting | Medium |

### Model Evaluation Metrics

- **MAE (Mean Absolute Error)**: Average absolute prediction error
- **RMSE (Root Mean Squared Error)**: Penalizes larger errors
- **R² Score**: Proportion of variance explained (0-1)

---

## 📁 Project Structure

```
walmart_Sales_Analysis/
├── README.md                           # Project documentation
├── requirements.txt                    # Python dependencies
├── walmart_Sales_Analysis.ipynb        # Main Jupyter notebook
├── LICENSE                             # MIT License
└── [Dataset CSV file]                  # Walmart sales data
```

---

## 🚀 Quick Start

### Prerequisites
- Python 3.7 or higher
- Jupyter Notebook or Google Colab
- Git (for version control)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/manorath-rastogi/walmart_Sales_Analysis.git
   cd walmart_Sales_Analysis
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   
   Or install individually:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm statsmodels tensorflow
   ```

3. **Run the notebook**
   - **Local Jupyter**: `jupyter notebook walmart_Sales_Analysis.ipynb`
   - **Google Colab**: Upload the notebook and run cells sequentially

### Using Google Colab

Simply upload the notebook to [Google Colab](https://colab.research.google.com/) and run all cells. The notebook handles library installations automatically.

---

## 📈 Key Insights

### Sales Patterns
✅ **Holiday Impact**: Sales spike during holiday weeks compared to regular weeks  
✅ **Seasonal Trends**: Clear seasonal patterns with peaks around major holidays  
✅ **Store Variation**: Significant performance differences across stores  
✅ **Economic Correlation**: Temperature and fuel prices show correlation with sales  

### Performance Findings
- **Best Performers**: Certain stores consistently outperform others
- **Model Comparison**: Gradient boosting models (XGBoost, LightGBM) typically outperform traditional models
- **Predictability**: Recent sales history and seasonal patterns are the strongest predictors

---

## 🔧 Workflow

```mermaid
graph LR
    A[Data Loading] --> B[EDA & Visualization]
    B --> C[Data Preprocessing]
    C --> D[Feature Engineering]
    D --> E[Model Training]
    E --> F[Model Evaluation]
    F --> G[Forecasting]
    G --> H[Insights & Reports]
```

1. **Data Loading**: Import Walmart sales CSV
2. **EDA**: Explore data distributions and relationships
3. **Preprocessing**: Clean data and handle missing values
4. **Feature Engineering**: Create relevant features for modeling
5. **Model Training**: Train multiple algorithms
6. **Evaluation**: Compare models using metrics
7. **Forecasting**: Generate sales predictions
8. **Insights**: Extract actionable business intelligence

---

## 💡 Use Cases

- 📦 **Inventory Management**: Forecast demand to optimize stock levels
- 💰 **Financial Planning**: Predict revenue for budget allocation
- 🎯 **Marketing Strategy**: Plan promotions based on forecasted sales
- 📊 **Performance Analysis**: Benchmark store performance
- 🔮 **Risk Assessment**: Identify underperforming stores early

---

## 📊 Results

The analysis generates:
- ✅ Sales rankings for all stores
- ✅ Holiday vs non-holiday comparison
- ✅ Correlation matrices and heatmaps
- ✅ Trend visualizations with rolling averages
- ✅ Forecasted sales for future weeks
- ✅ Model performance comparisons

---

## 📝 Workflow in Notebook

1. **Cells 1-3**: Import libraries and install packages
2. **Cells 4-5**: Load and explore dataset
3. **Cells 6-10**: EDA including visualizations
4. **Cells 11-15**: Store analysis and holiday comparison
5. **Cells 16-18**: Correlation and time series analysis
6. **Cells 19-26**: Model training and evaluation
7. **Cells 27+**: Forecasting and final insights

---

## ⚡ Performance Optimization

- **Vectorization**: Uses NumPy and Pandas for efficient operations
- **Model Selection**: Gradient boosting for faster training and better accuracy
- **Feature Engineering**: Only includes most impactful features
- **Parallel Processing**: Leverages multi-core processors for model training

---

## 📋 Requirements

All required packages are listed in `requirements.txt`. See [Installation](#installation) section above for setup instructions.

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Suggestions for Enhancement
- Add more advanced time series models (Prophet, SARIMA)
- Implement ensemble methods combining multiple models
- Add interactive dashboards with Plotly/Streamlit
- Deploy as a web service

---

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Manorath Rastogi**
- GitHub: [@manorath-rastogi](https://github.com/manorath-rastogi)

---

## 🙏 Acknowledgments

- Dataset: Walmart Weekly Sales Data (Public)
- Inspired by retail analytics and time series forecasting best practices
- Built with the Python data science ecosystem

---

## 📞 Support & Contact

For questions, issues, or suggestions:
- Open an [Issue](https://github.com/manorath-rastogi/walmart_Sales_Analysis/issues)
- Create a [Discussion](https://github.com/manorath-rastogi/walmart_Sales_Analysis/discussions)
- Reach out via GitHub

---

## 📚 Further Reading

- [Time Series Forecasting Guide](https://machinelearningmastery.com/time-series-forecasting/)
- [XGBoost Documentation](https://xgboost.readthedocs.io/)
- [Scikit-learn Guide](https://scikit-learn.org/stable/)

---

**Last Updated**: 2026  
**Status**: Active & Maintained ✅
