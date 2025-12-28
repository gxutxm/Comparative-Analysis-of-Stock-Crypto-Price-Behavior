### **Comparative Analysis of Stock & Crypto Price Behavior Using Regression Models**

This project presents a comprehensive analysis of financial market data by examining historical prices of major stocks and a cryptocurrency. The goal is to understand market behavior and evaluate how different regression models capture price trends across assets.

The project follows a complete **data science workflow**, starting from raw data preprocessing and ending with model evaluation and comparative insights.

### Objectives

- Clean and preprocess raw financial time-series data
- Perform exploratory data analysis (EDA) on prices, volume, and returns
- Apply regression models to study price trends
- Compare linear and polynomial regression performance
- Analyze behavioral differences between stock and crypto markets

### Assets Analyzed

- **Stocks**: Apple (AAPL), Tesla (TSLA), NVIDIA (NVDA)
- **Cryptocurrency**: Solana (SOL)

### Tech Stack

- **Python**
- **Pandas, NumPy**
- **Matplotlib**
- **Scikit-learn**
- **Jupyter Notebook**

**Why Regression Models?**

Linear and polynomial regression models were chosen to establish a clear and interpretable baseline for understanding price trends in financial markets. Linear regression provides a simple benchmark to evaluate whether price movements exhibit approximately linear behavior over time, while polynomial regression allows the model to capture non-linear patterns commonly observed in real-world market data. By comparing these models, the project analyzes how increasing model complexity affects trend fitting and performance, making it easier to interpret results and understand the trade-off between simplicity and expressive power across different assets.

### Key Insights

- Polynomial regression (degree 3) consistently achieved higher R² scores than linear models
- Cryptocurrency data exhibited higher volatility compared to equities
- Volume–return relationships varied significantly across assets

### Future Improvements

- Incorporate time-series models (ARIMA, LSTM)
- Perform rolling-window predictions
- Add financial risk metrics (Sharpe ratio, drawdown)
- Deploy insights using a dashboard or API