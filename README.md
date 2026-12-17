# Trading Goat V1.0 — Prototype

A responsive, installable-PWA-style front-end prototype for an Indian index options trading workspace.

## Run
Open `index.html` in a modern browser. For PWA manifest behavior, serve this folder from a local/static web server (for example `python -m http.server 8000`) and open `http://localhost:8000`.

## Included
- White/light theme with optional dark toggle
- Dashboard navigation for all 15 agreed modules
- Watchlist structure for NIFTY 50, BANK NIFTY, FINNIFTY, MIDCPNIFTY, NIFTYNXT50, SENSEX and BANKEX
- Evidence-first intelligence, technical indicator, OI/PCR, price-action, volume and volatility workspaces
- Conditional CE/PE scanner checklist
- Trade planner risk calculator
- Configurable risk guardrail presentation
- Backtesting, journal, news and report placeholders
- Responsive layout for desktop and tablet

## Important limitations
- All market values are intentionally blank; there is no live or simulated market feed.
- FYERS OAuth, WebSocket streaming, historical candles, option-chain ingestion, persistence, server-side AI analysis, backtesting and report export are not implemented yet.
- Never use this prototype to make a live trading decision. Verify exchange lot sizes, expiry, instrument tokens, prices and broker rules from current sources before trading.
- No order placement is implemented. Execution remains manual.

## Next build phase
V1.0.1: project structure, data contracts and secure backend configuration.
V1.1: FYERS authentication and live market-data WebSocket integration (server-side secrets; never paste API secrets into chat or commit them to source control).
