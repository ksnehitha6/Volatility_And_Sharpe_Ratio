
# Project 02 — Volatility and Sharpe Ratio

## Objective
Calculate annualized returns, volatility and Sharpe ratios for five stocks and investigate the effect of changing the historical starting date.

## Dataset
- Source: Yahoo Finance
- Stocks: AAPL, JNJ, JPM, KO, XOM
- Period: 2006–2025
- Price observations: 5,031 per stock
- Valid daily returns: 5,030 per stock
- Price type: Adjusted closing prices

## Assumptions
- 252 trading days per year
- Constant illustrative annual risk-free rate: 3%
- All comparison periods end in December 2025

## Methodology
1. Download and validate historical prices.
2. Calculate daily returns.
3. Calculate annualized arithmetic returns.
4. Calculate annualized volatility.
5. Calculate Sharpe ratios.
6. Repeat the calculations using four starting dates.
7. Visualize and compare the results.

## Key Formulas

Daily Return = (Current Price - Previous Price) / Previous Price
Annualized Return = Average Daily Return × 252
Annualized Volatility = Daily Standard Deviation × sqrt(252)
Sharpe Ratio = (Annualized Return - Risk-Free Rate) / Annualized Volatility

## Concept Notes

### Annualized Return
Expresses the average return on an annual basis. We use arithmetic annualization, not compounded returns.

### Annualized Volatility
Expresses daily return variability on an annual basis.

We multiply daily standard deviation by the square root of 252 rather than by 252 because variance adds across time under the usual uncorrelated-return and constant-variance assumptions.

### Risk-Free Rate
The return on a theoretically risk-free investment. Short-term Treasury bills are commonly used as a proxy.

### Excess Return
The return generated above the assumed risk-free rate.
Excess Return = Investment Return - Risk-Free Rate

### Sharpe Ratio
The Sharpe ratio measures how much extra return an investment generates for each unit of volatility.
A higher return does not necessarily produce a higher Sharpe ratio because the investment may also have higher volatility.
The Sharpe ratio is unitless, not a percentage.

### Example

| Metric | Stock A | Stock B |
|---|---:|---:|
| Annualized Return | 20% | 12% |
| Risk-Free Rate | 2% | 2% |
| Excess Return | 18% | 10% |
| Volatility | 30% | 10% |
| Sharpe Ratio | 0.60 | 1.00 |

Stock A generates higher returns.

However, Stock B has a higher Sharpe ratio because it generates more excess return per unit of volatility.

### Important Points

- Higher returns do not necessarily mean a higher Sharpe ratio.
- With positive excess returns, lower volatility increases the
  Sharpe ratio if everything else remains constant.
- A negative Sharpe ratio means returns are below the risk-free rate.
- A Sharpe ratio of zero means returns equal the risk-free rate.
- The Sharpe ratio is a number, not a percentage.

## Results — Sharpe Ratio

| Stock | 2006–25 | 2011–25 | 2016–25 | 2021–25 |
|---|---:|---:|---:|---:|
| AAPL | 0.8214 | 0.8191 | 0.8835 | 0.5858 |
| JNJ | 0.4311 | 0.5456 | 0.4745 | 0.4106 |
| JPM | 0.4554 | 0.6138 | 0.7148 | 0.8835 |
| KO | 0.4300 | 0.3880 | 0.3769 | 0.4380 |
| XOM | 0.2841 | 0.2865 | 0.3480 | 0.9663 |

## Key Findings
- AAPL recorded the highest Sharpe ratio in the first three comparison periods.
- XOM recorded the highest Sharpe ratio in 2021–2025.
- JPM exhibited lower volatility and higher annualized returns in the five-year period than the 20-year period.
- Results are sensitive to the selected historical period.

## Limitations
- The assumed 3% risk-free rate is not the actual historical risk-free rate.
- Annualized arithmetic returns do not represent compounded annual growth rates.
- Comparison periods overlap.
- The five stocks are a selected sample, not the entire market.
- Historical performance does not guarantee future performance.

## Conclusion
The Sharpe ratio provides a standardized measure of historical risk-adjusted performance. However, changing the starting date can materially affect volatility, return and Sharpe ratio estimates.

## Libraries
yfinance, pandas, numpy, matplotlib
