# AIxTech Crypto Trading System v195-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (TEMA proxy, Vortex Indicator proxy, Chande Momentum Oscillator/CMO proxy, enhanced multi-horizon confluence including 200-bar, improved anomaly with TEMA/Vortex divergence), adaptive thresholds, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v194 and prior + modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over v194:

- Added TEMA (Triple EMA) proxy for lower-lag trend detection
- Added Vortex Indicator proxy for trend direction strength
- Added Chande Momentum Oscillator (CMO) proxy for momentum extremes
- Extended multi-horizon trend confluence to include 200-bar
- Enhanced anomaly detection with TEMA and Vortex divergence proxies
- Strengthened zero-trust security: expanded secret redaction (additional AI/Grok Imagine, more L2s/chains/wallets, Solana MEV/Jito), more frequent key rotation stub (every 10 events), enhanced AuditLog integrity checks
- Synthetic data mode by default for CI and safe development
- Modular structure for extensibility

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
PYTHONPATH=src python -m crypto_trading demo --asset-class layer2
PYTHONPATH=src python -m crypto_trading demo --asset-class meme
PYTHONPATH=src python -m crypto_trading demo --asset-class high_vol
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
