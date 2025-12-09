Machine Learning for Mean-Reversion Trading: Gold vs DXY
Project Overview
This project explores whether machine learning can predict mean-reversion opportunities between Gold prices and the US Dollar Index (DXY). Because these two assets often move inversely, temporary divergences in their relationship can create profitable trading setups if correctly identified.
The project focuses on feature engineering, binary classification modeling, and trading strategy backtesting to determine whether model-driven signals can outperform a simple buy-and-hold gold strategy.
Objective
Detect when Gold/DXY spread is likely to mean-revert within the next N days.
Use XGBoost classification to predict reversion signals.
Evaluate predictions via performance metrics and a backtested trading strategy.
Dataset
Historical financial time-series data containing:
Gold price (USD per ounce)
US Dollar Index (DXY)
Both were processed and converted into structured ML-ready format.
 Technologies Used
Python, Pandas, NumPy, yfinance 
TA-Lib / ta (technical indicators)
XGBoost
Matplotlib, Plotly
Scikit-learn

 Feature Engineering
Key engineered features include:
Percentage returns: gold_ret, dxy_ret
Technical indicators: SMA 5/20, RSI 14, Bollinger Bands
Spread and ratio metrics: ratio, ratio_z, z-score normalization
Lagged features for historical pattern capture
These features enable the model to understand price momentum, volatility conditions, and relative value deviations between assets.

 Target Definition
We designed a binary target:
1 = Expected mean reversion
0 = Continued divergence
Reversion is based on whether ratio_z moves back toward zero within N days.

 Model Development
Model: XGBoost binary classifier
Train-test split with shuffle=False to respect time-order
Evaluation metrics:
Accuracy
AUC
Precision / Recall / F1
Classification report

Trading Strategy and Backtest
A simple strategy was implemented:
Go long Gold when model predicts reversion (signal=1)
Stay flat when signal=0
Performance evaluation metrics:
Cumulative Returns
CAGR & Sharpe Ratio
Volatility & Max Drawdown
Trade-by-trade PnL analysis
Comparison was made vs a Buy & Hold Gold baseline.

 Visualizations
Equity curves (strategy vs benchmark)
Drawdown chart
Trade PnL bar chart
Gold vs DXY dual-axis correlation visualization
Interactive charts were built using Plotly.

 Key Insights
ML-driven signals outperformed simple buy-and-hold in test period
Controlled drawdowns and better stability compared to baseline
Trade-by-trade analysis revealed consistency and robustness


Future Improvements
Add short positions for long/short spread strategy
Include macroeconomic indicators (rates, inflation, VIX, yields)
Hyperparameter tuning & SHAP feature importance
Deployment via Streamlit dashboard for real-time monitoring

 Conclusion
This project demonstrates how machine learning can successfully model mean-reversion behavior between Gold and DXY, providing useful trading signals that outperform naïve passive strategies. It highlights the importance of feature engineering, realistic backtesting, and risk management in quantitative finance.


 Author
Priyanka Meena— Data Science & Quantitative Trading Enthusiast
Feel free to connect for collaboration or feedback.

