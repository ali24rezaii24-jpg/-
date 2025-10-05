# HTF Scalping Indicator for Gold/Forex

## Overview
This Pine Script indicator is designed for 1-minute scalping on gold and forex markets using Higher Time Frame (HTF) analysis. It combines multiple timeframes to provide high-probability scalping signals.

## Features

### 🎯 Core Functionality
- **Multi-Timeframe Analysis**: Analyzes 5m, 15m, and 1h timeframes for trend confirmation
- **Scalping Signals**: Provides precise entry signals for 1-minute scalping
- **Risk Management**: Built-in stop loss and take profit calculations
- **Support/Resistance**: Dynamic S/R levels from higher timeframes
- **Visual Alerts**: Clear signal arrows and trend indicators

### 📊 Technical Indicators Used
- **EMA (8, 21)**: Fast and slow moving averages for trend direction
- **RSI (14)**: Momentum oscillator for overbought/oversold conditions
- **MACD**: Trend and momentum confirmation
- **Bollinger Bands**: Volatility and price extremes
- **ATR**: Volatility measurement for risk assessment

### ⚙️ Customizable Parameters

#### HTF Analysis
- **HTF 1**: Primary timeframe (default: 5m)
- **HTF 2**: Secondary timeframe (default: 15m)  
- **HTF 3**: Major timeframe (default: 1h)

#### Scalping Settings
- **Scalping MA Length**: EMA period (default: 21)
- **Signal Sensitivity**: Signal filtering (0.1-2.0)
- **Minimum Pip Movement**: Minimum price movement required

#### Risk Management
- **Stop Loss**: Configurable in pips (default: 5 pips)
- **Take Profit**: Configurable in pips (default: 10 pips)
- **Enable/Disable**: Toggle SL/TP on/off

## How to Use

### 1. Installation
1. Copy the Pine Script code from `htf_scalping_indicator.pine`
2. Open TradingView and go to Pine Editor
3. Paste the code and click "Add to Chart"
4. Apply to 1-minute chart for gold (XAUUSD) or forex pairs

### 2. Signal Interpretation

#### Long Signals (Green Arrow Up)
- Price above fast EMA
- RSI between 50-70 (not overbought)
- MACD histogram positive and increasing
- HTF trend is bullish
- Price not near upper Bollinger Band

#### Short Signals (Red Arrow Down)
- Price below fast EMA
- RSI between 30-50 (not oversold)
- MACD histogram negative and decreasing
- HTF trend is bearish
- Price not near lower Bollinger Band

### 3. HTF Trend Analysis
- **Green Triangle Up**: HTF trend is bullish
- **Red Triangle Down**: HTF trend is bearish
- **No Triangle**: HTF trend is neutral

### 4. Support/Resistance Levels
- **Red Lines**: Resistance levels from HTF analysis
- **Green Lines**: Support levels from HTF analysis
- **Solid Lines**: Primary S/R from 5m timeframe
- **Dashed Lines**: Secondary S/R from 15m timeframe

### 5. Information Table
The indicator displays a real-time information table showing:
- Current HTF trend status
- RSI value
- MACD histogram value
- ATR (volatility)
- Price position relative to EMA
- Current signal status

## Recommended Settings

### For Gold (XAUUSD)
- Minimum Pip Movement: 3.0
- Stop Loss: 5-8 pips
- Take Profit: 10-15 pips
- Signal Sensitivity: 0.5-0.7

### For Major Forex Pairs (EURUSD, GBPUSD, etc.)
- Minimum Pip Movement: 2.0
- Stop Loss: 3-5 pips
- Take Profit: 6-10 pips
- Signal Sensitivity: 0.4-0.6

## Alerts
The indicator includes built-in alerts for:
- Long signal detection
- Short signal detection
- HTF trend changes
- Support/resistance breaks

## Strategy Version
The code includes a commented strategy version for backtesting. To use:
1. Uncomment the strategy section at the bottom
2. Change `indicator()` to `strategy()`
3. Adjust position sizing and risk parameters

## Best Practices

### ✅ Do's
- Always check HTF trend alignment before taking signals
- Use proper risk management (1-2% risk per trade)
- Monitor the information table for confirmation
- Wait for clear signals, don't force trades
- Consider market session times (London/NY overlap is best)

### ❌ Don'ts
- Don't trade against HTF trend
- Don't ignore stop losses
- Don't overtrade during low volatility
- Don't chase signals after they've already moved significantly
- Don't trade during major news events without proper risk management

## Risk Disclaimer
This indicator is for educational purposes only. Past performance does not guarantee future results. Always use proper risk management and never risk more than you can afford to lose.

## Support
For questions or improvements, please refer to the Pine Script documentation or TradingView community forums.

---
**Happy Trading! 📈**