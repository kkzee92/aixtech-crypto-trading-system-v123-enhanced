# Trading Strategies per Asset Class (Enhanced)

Multi-factor adaptive signals combining:
- RSI, MACD histogram, Bollinger %B, Stochastic, Williams %R
- ATR, ADX proxy, Ichimoku cloud proxy
- Multi-horizon EMAs (9/21/50/200)
- OBV-style volume slope and volume delta
- Adaptive volatility thresholds and regime detection

Asset-class specific weighting and threshold multipliers:
- Major/Spot: balanced weights
- High-vol / Small-alt: higher stoch/RSI, wider thresholds
- Stable: high BB weight, tight thresholds
- Perp: higher MACD weight
- DeFi: balanced with slight BB emphasis

Signals are paper-only with mandatory risk/security gates (anomaly, rate limit, circuit breaker, position size stubs).

All strategies research-oriented; backtest carefully with realistic costs.
