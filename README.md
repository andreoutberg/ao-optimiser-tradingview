# AO Optimiser

[AO Optimiser](src/ao_optimiser.pine) is a Pine Script v6 strategy for exploring how signal filters and staged exits affect simulated trades in TradingView.

**Testing Mode defaults to on.** It bypasses the strategy filters, so trades shown with this setting enabled cannot tell you how the filters performed.

## Inspect a sample run

1. Open [the strategy source](src/ao_optimiser.pine), copy it into the TradingView Pine Editor, save it and add it to a chart.
2. Under **Signal Source**, choose **Demo Connector**. This generates sample signals from price changes. The default threshold is 1%.
3. Check the signal plots in the Data Window and simulated orders in Strategy Tester. **Enable Strategy Trades** controls order creation.
4. Switch off **Testing Mode** and compare the same symbol, timeframe and date range. Check the minimum trade history, TP1 success threshold and average drawdown limit when interpreting filtered results.

## Inputs and exits

- **Manual** and **External Indicator** both read the numeric **Manual/External Signal** field. Selecting External Indicator does not connect another script’s plot.
- The strategy declares a default order size of 10% of equity. Check the strategy properties before interpreting results.
- Long and short entries each have three exit orders with a shared stop level. The first two default to 33% each, with the final order covering the remainder.
- Alert settings include an enable switch and an hourly limit. Simulated orders and alerts do not establish that a broker executed a trade.

The [changelog](CHANGELOG.md) describes Optimised and Custom modes. The linked script exposes individual inputs instead. Use the source for current settings. Historical results do not establish future profitability.
