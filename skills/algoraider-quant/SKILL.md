---
name: algoraider-quant
description: >-
  Institutional derivatives analytics, 31-strike Dealer GEX, multi-leg option
  payoff & what-if stress simulation, multi-market stock screening, and
  mandatory 2-step guarded paper/live execution on Algoraider (India, US & Crypto).
  Use whenever the user asks for NIFTY/BANKNIFTY/SENSEX/SPY/QQQ/BTC GEX walls,
  option chain flow, payoff/Greeks simulation, stock scanning, or staging a
  paper or live broker order via Algoraider.
---

# Algoraider Quant & Guarded Execution Workflow

Follow these strict platform invariants and safety guardrails whenever invoking `algoraider` MCP tools:

## 1. Currency & Authoritative Lot Size Conventions
- **India (`IN`)**: Always display prices, premiums, notional, and PnL in **INR (`₹`)**. Always verify contract lot sizes via `calculate_margin_and_lots` (e.g., NIFTY `65`, BANKNIFTY `30`, SENSEX `20`, individual NSE F&O stock SEBI lot sizes).
- **US (`US`)**: Always display in **USD (`$`)**; options lot size `100`. Map index requests (`SPX`/`NDX`/`RUT`) to tradable ETFs (`SPY`/`QQQ`/`IWM`).
- **Crypto (`CRYPTO`)**: Always display in **USD (`$`)**; contract lot size `1`.

## 2. Recommended Tool Sequences
- **Market Context & GEX Briefing:**
  1. Call `get_market_session_status` (India Cash `09:15–15:30 IST`, F&O `09:15–15:40 IST`, MCX `09:00–23:30 IST`, US, Crypto 24/7).
  2. Call `get_dealer_gex` (synchronized 31-strike corridor — renders the interactive **Dealer GEX** widget).
  3. Optionally call `get_option_chain_flow` (ATM-centered warm cache) for strike-level OI, ΔOI, IV, and PCR.
- **Payoff & Stress Analysis:**
  1. Call `simulate_payoff_and_greeks` (renders the interactive **Payoff Curve & What-If** widget with Net Δ/Γ/Θ/ν and Breakevens).
  2. Call `run_what_if_stress_test` for Spot Shock, IV Shock, and Time Decay scenarios.
- **Strategy Template Saving (`strategy:write`):**
  - Always inform the user that saving or updating a strategy via `save_strategy_template` deducts **1 Algoraider AI credit** (standard platform norm) before calling it, unless already confirmed in the current turn.

## 3. Mandatory 2-Step Trade Execution Guardrails (Paper & Live)
- **NEVER execute a trade in one step.**
- **Paper Trades (`trade:paper`):**
  1. Call `preview_paper_strategy_trade` first and present the interactive Preview Card (exact canonical symbols, lot sizes, live LTPs, net credit/debit, and 60s `confirmation_token`).
  2. Wait for the user's explicit confirmation, then call `execute_confirmed_paper_trade` with the `confirmation_token` and a unique `idempotencyKey`.
- **Live Broker Orders (`trade:live` — Opt-In Only):**
  1. Call `get_live_execution_readiness` if unsure whether the user has enabled Profile Live Guardrails and their local Chrome Extension Relay (required for Indian NSE 58/2026 orders).
  2. Call `preview_live_broker_trade` first and present the exact broker(s), route (`LOCAL_BRIDGE` vs `CLOUD_BYOK`), legs, notional, and 90s `confirmation_token`.
  3. ONLY after explicit user approval, call `execute_confirmed_live_trade` with `confirmation_token` and a unique `idempotencyKey`.

## 4. Security & Non-Custodial Boundaries
- Never ask users to paste broker API keys, passwords, TOTP secrets, or OAuth tokens into chat.
- Algoraider is strictly a non-custodial technology platform and does not provide SEBI/SEC-registered investment advice.
