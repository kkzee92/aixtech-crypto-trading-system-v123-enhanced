# AIxTech Crypto Trading System v123-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class (RSI, MACD, Bollinger %B, Stochastic, Williams %R, ATR, ADX proxy, Ichimoku cloud proxy, multi-horizon EMA, OBV-style volume proxies, volume delta, adaptive volatility/regime thresholds, liquidity weighting), advanced multi-type anomaly detection, and strengthened zero-trust cyber and data security architecture. Research and educational purposes only. Builds on v123 and prior versions + agent harness patterns.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over v123:

- Refined asset-class strategies with improved adaptive weighting, multi-horizon confirmation, volume profile proxies, better regime detection (vol + trend + ADX + Ichimoku)
- Advanced risk gates with expanded anomaly vetoes (price, volume, residual, entropy, spectral)
- Strengthened zero-trust security: expanded secret redaction, HMAC-signed Merkle audit logs, adaptive rate limiting, circuit breakers, input validation stubs
- Support for more asset classes: major, mid_alt, small_alt, large_alt, defi, stable, high_vol, perp, yield
- Synthetic data mode by default for CI and safe development

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
