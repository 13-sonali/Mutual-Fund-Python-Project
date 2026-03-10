# 📈 Mutual Fund Plan with Python

This project creates a data-driven mutual fund investment plan using Nifty 50 stock price data. The analysis identifies stocks that provide high return on investment (ROI) with lower volatility (risk) and allocates investment ratios for a balanced portfolio.

---

## 📁 Project Files

nifty50_closing_prices.csv  
Dataset containing daily closing prices of 49 Nifty 50 stocks.

mutual_fund_plan.ipynb  
Jupyter Notebook containing the full analysis and mutual fund investment plan.

---

## 🎯 Project Objective

The objective of this project is to analyze Nifty 50 stocks and identify companies that offer:

- High Return on Investment (ROI)
- Low Volatility (Risk)

Based on these factors, selected stocks are used to design a monthly SIP investment strategy.

---

## 🔍 Analysis Steps

### 1. Data Loading and Cleaning
- Loaded the CSV dataset using pandas
- Converted the Date column into DateTime format
- Checked and handled missing values

### 2. Stock Price Trend Analysis
- Visualized the closing prices of 49 Nifty 50 companies over time

### 3. Risk and Return Metrics
Calculated the following metrics:

Volatility  
Standard deviation of closing prices used as a risk measure.

Growth Rate  
Average daily percentage change in stock prices.

ROI  
(Final Price - Initial Price) / Initial Price × 100

### 4. Mutual Fund Stock Selection
Stocks were selected based on:

- ROI greater than the median ROI
- Volatility lower than the median volatility

### 5. Investment Ratio Allocation
Used inverse volatility weighting to assign higher investment to lower risk stocks.  
Total allocation distributed to equal 100%.

### 6. SIP Return Projection
Monthly investment: ₹5,000 with 10% yearly increase.

Estimated Returns:

1 Year → ~₹64,000  
5 Years → ~₹13,00,000  
10 Years → ~₹72,90,000

---

## 📊 Visualizations

The project includes:

- Nifty 50 stock price trend visualization
- Risk comparison of selected companies
- ROI comparison across companies
- SIP growth projection

---

## 🛠️ Libraries Used

Python  
Pandas  
NumPy  
Plotly  

---

## 🚀 How to Run

1. Install required libraries:

pip install pandas numpy plotly

2. Place the dataset file in the same folder as the notebook.

3. Open mutual_fund_plan.ipynb in Jupyter Notebook or Google Colab.

4. Load the dataset in the notebook:

data = pd.read_csv("nifty50_closing_prices.csv")

5. Run all cells to see the analysis.

