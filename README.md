# Trend-Based Trading Strategies

🚀 **Advanced algorithmic trading strategies for gold and silver mining stocks**

A comprehensive analysis and backtesting framework for trend-based trading strategies that identify and capitalize on gold/silver price movements to capture mining stock opportunities.

## 📊 Overview

This project focuses on **trend-based trading strategies** that:
- **Detect** significant upward trends in gold (GLD) or silver (SLV)
- **Execute** trades in mining stocks/ETFs when trends are detected
- **Optimize** entry/exit timing for maximum returns
- **Manage** risk through statistical analysis and backtesting

### Core Strategy Concept

- **Signal**: Detect significant upward trends in gold (GLD) or silver (SLV)
- **Action**: Buy mining stocks/ETFs when trends are detected
- **Exit**: Sell when trend ends or after optimal holding period
- **Goal**: Capture the lag between commodity prices and mining stocks

## 🎯 Features

### Analysis & Backtesting
- ✅ Comprehensive backtesting framework
- ✅ Trend detection and statistical analysis
- ✅ Entry/exit timing optimization
- ✅ Asset-specific strategy recommendations
- ✅ Portfolio construction insights
- ✅ Risk management guidelines
- ✅ Real-time signal generation

### Statistical Analysis
- **Granger Causality Tests**: Identify predictive relationships
- **Correlation Analysis**: Measure relationships between assets
- **Trend Detection**: Statistical significance testing
- **Performance Metrics**: Sharpe ratio, CAGR, max drawdown, hit rate

## 🛠️ Technology Stack

- **Python 3.x**
- **yfinance**: Stock/ETF price data from Yahoo Finance
- **pandas & numpy**: Data manipulation and numerical calculations
- **matplotlib**: Data visualization and charts
- **scipy & statsmodels**: Statistical analysis and testing
- **Jupyter Notebook**: Interactive analysis environment

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- pip or conda package manager

### Setup

1. **Clone the repository:**
```bash
git clone https://github.com/pabloapcv/Trend-based-strategies.git
cd Trend-based-strategies
```

2. **Install dependencies:**
```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install yfinance pandas numpy matplotlib scipy statsmodels jupyter
```

3. **Launch Jupyter Notebook:**
```bash
jupyter notebook trend_based_strategies.ipynb
```

## 📈 Usage

### Running the Analysis

1. Open the `trend_based_strategies.ipynb` notebook
2. Run cells sequentially to:
   - Download historical price data
   - Detect trends in gold/silver prices
   - Backtest trading strategies
   - Analyze performance metrics
   - Generate trading signals

### Key Functions

**Configuration (`BacktestConfig`)**:
- Sets trading parameters (start date, costs, short selling rules)
- Configures slippage and commission rates

**Data Functions**:
- `download_prices()`: Fetches historical price data from Yahoo Finance
- `to_returns()`: Converts prices into daily percentage returns

**Trend Detection (`detect_trends()`)**:
- Analyzes price movements over rolling windows (default: 63 days)
- Uses statistical tests to identify significant upward trends
- Flags trends that are both profitable (min 10% return) AND statistically significant

**Performance Metrics**:
- `max_drawdown()`: Worst peak-to-trough decline
- `sharpe()`: Risk-adjusted return (higher is better)
- `cagr()`: Compound annual growth rate
- `hit_rate()`: Percentage of winning trades

## 📊 Strategy Details

### Trend Detection Parameters
- **Window Size**: 63 days (~3 months rolling window)
- **Minimum Return**: 10% to qualify as a trend
- **Statistical Significance**: Required for trend validation

### Trading Rules
- **Entry**: When significant upward trend is detected
- **Exit**: When trend ends or optimal holding period reached
- **Risk Management**: Stop-loss and position sizing based on volatility

## 🔬 Analysis Components

1. **Trend Detection**: Statistical analysis of price movements
2. **Entry/Exit Optimization**: Timing analysis for maximum returns
3. **Asset-Specific Recommendations**: Tailored strategies for different mining stocks
4. **Portfolio Construction**: Multi-asset strategy optimization
5. **Risk Management**: Drawdown analysis and position sizing
6. **Signal Generation**: Real-time trading signal creation

## 📈 Performance Metrics

The framework calculates comprehensive performance metrics:
- **Sharpe Ratio**: Risk-adjusted returns
- **CAGR**: Compound annual growth rate
- **Max Drawdown**: Maximum peak-to-trough decline
- **Hit Rate**: Percentage of profitable trades
- **Win/Loss Ratio**: Average win vs average loss

## ⚠️ Disclaimer

This project is for **educational and research purposes only**. Trading involves substantial risk of loss. Past performance does not guarantee future results. Always do your own research and consider consulting with a financial advisor before making investment decisions.

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

---

**Built for quantitative trading analysis and algorithmic strategy development** 📊

