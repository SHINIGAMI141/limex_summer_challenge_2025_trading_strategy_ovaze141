Trading Strategy Documentation
1. Hypothesis

The strategy is based on the hypothesis that stocks with strong relative strength (RSI > 60 on both daily and hourly timeframes) will continue trending upward in the short term.

2. Research Process

Universe: Russell 2000 stocks.

Screening: Used TradingView screeners to identify stocks where:

Daily RSI > 60

Hourly RSI > 60

Exit strategy: Combination of fixed stop-loss, partial profit-taking, and trailing stop.

Iteration:

Phase 1: Pure momentum trading.

Phase 2: Reallocation into diversified assets to improve Sharpe ratio.

3. Data Sources

Russell 2000 components.

TradingView: used for RSI-based stock screening.

Competition-provided API: used for trailing exit alerts.

Indicators: RSI (Relative Strength Index), EMA (Exponential Moving Average).

4. Trading Rules

Entry Criteria

Go long when:

Daily RSI > 60

Hourly RSI > 60

Exit Criteria

OCO exit orders placed at the same time as trade entry:

Stop-loss: Exit full position at -5%.

Profit target: Sell 50% at +8% gain.

Trailing stop (after partial profit):

API alert triggered when the close of a 30-min candle fell below EMA-20, used to exit the remaining 50%.

5. Implementation & Tracking

TradingView was used to screen Russell 2000 stocks for RSI conditions.

Used the competition-provided API to get alerts to exit the trailing stocks.

Built a custom Python script to:

Continuously monitor 30-min candles for closes below EMA-20.

This workflow combined manual screening (via TradingView) with automated exit condition monitoring (via Python + API).

6. Portfolio Adjustments

Initial Sharpe ratio: -6 (momentum-only).

Midway adjustments: diversified allocations into:

Low volatility equity

Short-term treasuries

Total bond market

Balanced funds

Long-term treasuries

Gold/commodities

Select equities

Resulting Sharpe ratio: -3.6.

7. Results

All trade logs and allocation adjustments are documented here:
[Google Sheet: Trades & Allocations](https://docs.google.com/spreadsheets/d/1B3LWB_jAges2q0prgd1_-zFOHvGeHsSvJatcaADn7hQ/edit?usp=sharing)

Metrics tracked:

Sharpe ratio (improvement from -6 → -3.6).

Individual trade performance.

Asset allocation breakdown.

8. Conclusions

Momentum-only signals worked for entry but had poor risk-adjusted returns.

Diversification into bonds, commodities, and low-volatility assets improved Sharpe ratio significantly.

Emphasized the importance of balancing returns with volatility control.

9. Future Improvements

Backtest multiple RSI thresholds and EMA periods: Optimize entry and exit parameters for different market conditions.

Implement volatility-adjusted trailing stops: Use ATR or other volatility metrics to make exits adaptive.

Apply systematic position sizing and risk parity earlier: Allocate capital based on risk, not just returns, to improve Sharpe ratio from the start.

Extend validation across different market conditions: Test strategy robustness in trending, sideways, and volatile markets.

Make more detailed trade logs: Record additional metrics such as intraday price action, entry/exit times, partial exits, and trailing stop triggers to allow deeper analysis and strategy refinement.

10. References

RSI and EMA technical indicators.

Competition API documentation.

TradingView stock screener.
