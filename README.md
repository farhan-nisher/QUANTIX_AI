# QUANTIX AI

**Institutional-grade market analysis, backtesting and trading-journal platform: research tooling, not a signal service.**

> ⚠️ QUANTIX AI is a research and education tool. It does **not** predict markets, does **not** give financial advice, and does **not** place trades. Read the [Disclaimer](#disclaimer).

---

## Overview

QUANTIX AI helps a discretionary or systematic trader answer three questions with evidence instead of opinion:

1. **What is the market doing right now?** Multi-timeframe structure, liquidity, Smart-Money-Concepts zones, key levels and regime, built from closed candles only.
2. **Is there a trade that meets my rules?** The entry analyzer returns either a fully specified setup (entry zone, stop, invalidation, three targets, position size, transparent quality checklist) or exactly:
   `NO TRADE — Current market conditions do not meet the strategy requirements.`
3. **Has this ever worked?** An event-driven backtester with fees, slippage and funding, out-of-sample and walk-forward testing, confidence intervals and sample-size warnings. It will not call a strategy "better" on weak evidence.

A trading journal closes the loop: it records your real trades and screenshots, then finds repeated mistakes, your best sessions and your best strategies.

## Key Features

| Area | Features |
|---|---|
| **Market data** | Binance spot & USD-M perpetuals (no key), Twelve Data for forex / XAU/USD / indices (key), optional CCXT exchanges, CSV import. Closed-candle cache in PostgreSQL. **Validation report** for every dataset: duplicates, gaps, bad OHLC, unclosed candles, zero volume, extreme moves, coverage %. Gaps are reported, never filled. |
| **Charting** | TradingView lightweight-charts with EMAs, VWAP, key levels, BOS/CHOCH markers, order blocks and FVG zones; live price via WebSocket (polled from the provider). |
| **Analysis** | Causal indicators (EMA, RSI, ATR, MACD, Bollinger, VWAP, volume profile), confirmed swings, HH/HL/LH/LL, BOS/CHOCH/MSS, liquidity sweeps, equal highs/lows, FVGs, order blocks, mitigation, displacement, premium/discount, daily/weekly levels, trend & volatility regimes, HTF/LTF conflict detection, bull/bear scenarios. Optional LLM narrative that only rewrites computed facts. |
| **Strategies** | 11 built-ins: S/R breakout, S/R breakdown, double top, double bottom, EMA crossover, RSI reversal, liquidity sweep, BOS/CHOCH, order-block retest, fair-value gap, multi-timeframe confluence. A **custom rule builder** with a validated grammar (no code execution). |
| **Backtesting** | Next-bar execution, limit orders with expiry, stop-first intrabar rule, gap fills, fees per side, slippage, funding, risk-based sizing with leverage cap. Win rate with Wilson CI, profit factor, expectancy (currency and R with bootstrap CI), max DD, Sharpe, streaks, condition breakdown, reliability level. Train/test split and walk-forward. |
| **Strategy lab** | Run strategy × timeframe grids, compare runs statistically, see which differences are real. |
| **Risk** | Position-size calculator (account, risk %, entry, stop, leverage cap). |
| **Journal** | Trade CRUD, screenshot uploads (verified and re-encoded), win rate, PF, R, holding time, sessions, strategies, consistency, weekly/monthly reports. Detects: no stop-loss, oversized risk, low planned R:R, losses beyond stop, overtrading, possible revenge trading. |
| **Security** | bcrypt + JWT, per-user data isolation, Pydantic validation, rate limiting, secrets only on the server, dependency and secret scanning in CI. |

## Architecture

```
Next.js 14 frontend ──REST + WebSocket──▶ FastAPI backend ──▶ PostgreSQL
                                               │  ├──▶ Redis (optional rate-limit store)
                                               │  ├──▶ Binance / Twelve Data / CCXT
                                               │  └──▶ OpenAI or Ollama (optional)
                                               └── analysis · strategies · backtest · trade_setup · journal
```

Look-ahead protection, execution rules and the security model are described in [docs/architecture.md](docs/architecture.md). Metric formulas and statistical rules are in [docs/backtesting.md](docs/backtesting.md).

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Framer Motion, lightweight-charts, Recharts, Vitest |
| Backend | Python 3.11+, FastAPI, SQLAlchemy 2 (async), Alembic, Pydantic v2, NumPy, pandas, httpx, PyJWT, bcrypt, Pillow |
| Data | PostgreSQL 16, Redis 7 (optional) |
| AI (optional) | OpenAI-compatible API or local Ollama, used only to phrase computed analysis |
| DevOps | Docker, docker compose, GitHub Actions (ruff, pytest, pip-audit, ESLint, tsc, Vitest, npm audit, gitleaks) |

Indicators and the backtest engine are implemented directly in NumPy/pandas (no TA-Lib, VectorBT or scikit-learn) so every calculation is inspectable and covered by look-ahead tests.

## Installation

**Prerequisites:** Docker + docker compose, **or** Python 3.11+, Node 20+ and PostgreSQL 14+.

```bash
git clone https://github.com/<you>/quantix-ai.git
cd quantix-ai
cp .env.example .env          # then edit it (see below)
```

### Option A: Docker (recommended)
```bash
docker compose up --build
# frontend: http://localhost:3000   API: http://localhost:8000/api/v1   docs: http://localhost:8000/docs
```

### Option B: Local
```bash
scripts/setup.sh              # venv, npm install, env check, database migration
scripts/dev.sh                # starts backend (:8000) and frontend (:3000)
```

## Environment Setup

All configuration is in `.env` (Docker) or `backend/.env` (local). **Never commit these files.** They are in `.gitignore`.

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | ✅ | `postgresql+asyncpg://user:pass@host:5432/quantix` |
| `SECRET_KEY` | ✅ | ≥ 32 random chars: `python -c "import secrets;print(secrets.token_urlsafe(48))"` |
| `POSTGRES_PASSWORD` | Docker | Database password used by compose |
| `TWELVEDATA_API_KEY` | for forex/gold/indices | Free tier available at twelvedata.com |
| `BINANCE_BASE_URL` | optional | Default `https://api.binance.com`; use `https://api.binance.us` where Binance.com is restricted |
| `ENABLE_CCXT` | optional | `true` + `pip install -r requirements-extra.txt` for other exchanges |
| `LLM_PROVIDER` / `OPENAI_API_KEY` | optional | `none` (default), `openai` or `ollama`. Analysis works without it. |
| `REDIS_URL` | optional | Shared rate limiting across multiple backend instances |
| `NEXT_PUBLIC_API_URL` | ✅ frontend | Public API URL. **Never put secrets in `NEXT_PUBLIC_*`.** |

Check your configuration with `python scripts/check_env.py backend/.env`.

**External API requirements.** Crypto data needs no key. Forex, XAU/USD and indices need a Twelve Data key. The free tier has rate and history limits, so long intraday backtests may need a paid plan or a CSV import. The AI narrative needs an OpenAI key or a local Ollama. Provider availability depends on your jurisdiction and the providers' terms.

## API Docs

Full endpoint reference: [docs/api-documentation.md](docs/api-documentation.md). Interactive OpenAPI docs are served at `http://localhost:8000/docs` (disable or protect them in production deployments if you prefer).

Example:
```bash
TOKEN=$(curl -s -X POST localhost:8000/api/v1/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"you@example.com","password":"your-password"}' | jq -r .access_token)
curl -s -X POST localhost:8000/api/v1/analysis/report -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"provider":"binance","symbol":"BTC/USDT","timeframe":"1h","higher_timeframe":"4h"}'
```

## How to Run Locally

```bash
scripts/dev.sh                # backend + frontend with reload
scripts/test.sh               # backend tests + frontend lint/typecheck/tests
```
Manually:
```bash
cd backend && source .venv/bin/activate && alembic upgrade head && uvicorn app.main:app --reload
cd frontend && npm run dev
```

### Verification status (honest)

| Check | Status |
|---|---|
| Analysis, strategies, backtest engine, metrics, validation, entry analyzer, journal analytics: 33 unit tests incl. no-look-ahead tests for all features and all 11 strategies | ✅ passing in the authoring environment |
| API integration tests (`tests/test_api.py`) | Written. Run in CI with the full dependency set; not executed in the offline authoring environment. |
| Frontend lint / typecheck / tests / production build | Configured in CI; TS syntax and import checks passed locally, full `next build` not executed offline |
| Live Binance, Twelve Data, OpenAI calls | Implemented against public docs; **not exercised against live services yet** |

Run `scripts/test.sh` after setup and check the CI badge before relying on anything.

## Screenshots

No screenshots are included yet. They will be added from a real running instance only. See [screenshots/README.md](screenshots/README.md).

## Roadmap

See [docs/roadmap.md](docs/roadmap.md). Highlights: historical funding rates, streaming exchange feeds, Monte-Carlo drawdown analysis, portfolio-level backtests, alerts.

## Contribution Guidelines

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md). Key rules: every new feature or strategy needs a no-look-ahead test, no fabricated numbers or screenshots, never commit secrets. Report security issues privately per [SECURITY.md](SECURITY.md).

## Disclaimer

QUANTIX AI is provided for **research and educational purposes only**.

- It is **not financial, investment or trading advice**, and it is not a registered investment adviser or broker.
- **No system can predict markets with certainty.** Analysis, scenarios and setup quality scores describe current conditions against fixed rules. The quality score is a checklist, not a probability of success.
- **Backtest results are hypothetical.** They depend on data quality and on assumptions about fees, slippage, funding and fills that may differ from reality. Past performance does not guarantee future results.
- Results with small samples are flagged as unreliable and should not be acted on.
- Trading, especially leveraged derivatives, carries a high risk of loss, including more than your initial capital.
- Market data comes from third parties and may be delayed, incomplete or wrong. Check it before relying on it.
- You are solely responsible for your trading decisions. The authors accept no liability for losses.

## License

[MIT](LICENSE)
