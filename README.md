# Algoraider — Google Antigravity Plugin

Connect Google Antigravity directly to **Algoraider** (`https://algoraider.online/mcp`) for institutional options analytics, multi-market stock screening, interactive SEP-1865 MCP App widgets, and 2-step guarded paper/live execution across **India (NSE/BSE/MCX)**, **US**, and **Crypto**.

---

## Included Capabilities

- **Remote MCP Server (`https://algoraider.online/mcp`):**
  - Stateless Streamable HTTP (`POST /mcp`) authenticated per user via **OAuth 2.1 + PKCE (`S256`) + Dynamic Client Registration**.
  - **3 Interactive MCP App UI Widgets (SEP-1865):**
    - `ui://algoraider/dealer-gex.html` — Live 31-Strike Institutional Dealer GEX & Put/Call Walls (+ side-pane `Dealer GEX` entrypoint).
    - `ui://algoraider/payoff-chart.html` — Interactive Multi-Leg Expiry Payoff Curve & What-If Spot/IV/Time Shock Simulator.
    - `ui://algoraider/trade-confirm.html` — Visual 2-Step Paper & Live Trade Preview Card with live countdown timer.
- **Domain Skill (`skills/algoraider-quant/SKILL.md`):**
  - Guides Antigravity agents through authoritative SEBI/US/Crypto lot sizes, currency formatting, GEX → Chain → Payoff workflows, and mandatory 2-step trade confirmation rules.

---

## Security, Multi-Tenant Isolation & Platform Safety

- **Zero Secrets in Plugin:** No API keys, OAuth client secrets, or user credentials are bundled. Every user authenticates individually via OAuth 2.1 + PKCE against their own Algoraider account.
- **Zero Local Code Execution:** This plugin contains no local binaries, shell hooks, or filesystem scripts — only a remote HTTPS MCP endpoint, an SVG logo, and a markdown workflow skill.
- **Strict Tenant Isolation:** Every Algoraider MCP tool derives identity exclusively from the verified OAuth JWT `sub` claim (never from LLM arguments). Broker API secrets remain encrypted server-side and are never returned to the AI model.
- **Least-Privilege Defaults:** OAuth consent defaults to `quant:read`, `strategy:write`, and `trade:paper`. Real-money `trade:live` execution is blocked by default and requires explicit opt-in inside **Algoraider Profile → Live MCP Guardrails** plus an online Local Execution Relay for Indian NSE 58/2026 orders.
- **Server-Side Rate Limits & Kill Switches:** Protected by per-plan hourly Redis quotas, 3.2s singleflight option-chain caching, immutable `McpAuditLog`, and instant platform kill switches.

---

## Local Testing in Antigravity

1. Copy this directory to `%USERPROFILE%\.gemini\config\plugins\algoraider\` (Windows) or `~/.gemini/config/plugins/algoraider/` (macOS/Linux).
2. Open **Customizations → Plugins** in Antigravity, enable **Algoraider**, and complete OAuth 2.1 sign-in.
3. Try any of the 3 suggested prompts or open **Dealer GEX** from the side-pane `+` menu.

---

*Disclaimer: Algoraider is strictly a non-custodial technology platform and does not provide SEBI/SEC-registered investment advice.*
