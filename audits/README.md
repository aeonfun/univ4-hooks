# Fleet audits

Autonomous `sc-audit` reports for the aeon.fun Uniswap v4 hook fleet. Each hook's
verified on-chain Base source was audited threat-model-first (Slither + an agentic
invariant / access-control / oracle pass + a fuzz arm gated on findings) against the
full 11-class v4-hook checklist, with every vendored `@uniswap/v4-core` file
SHA-256-diffed against the genuine npm release. **The original 12 hooks: CLEAN (0 confirmed).** The ETH game hooks (2026-10-06) list their accepted risks in their reports. Community hooks audited on request are listed below the fleet rows.

| Hook | Category | Full audit | Registry entry | Verdict | Date |
|------|----------|-----------|-------------|---------|------|
| BlockEcho | Games | [blockecho.md](./blockecho.md) | [blockecho.json](../hooks/blockecho.json) | CLEAN (0) | 2026-09-07 |
| CapGate | Access | [capgate.md](./capgate.md) | [capgate.json](../hooks/capgate.json) | CLEAN (0) | 2026-09-06 |
| CrownClash | Rewards | [crownclash.md](./crownclash.md) | [crownclash.json](../hooks/crownclash.json) | CLEAN (0) | 2026-09-07 |
| DailyWindowGate | Access | [dailywindowgate.md](./dailywindowgate.md) | [dailywindowgate.json](../hooks/dailywindowgate.json) | CLEAN (0) | 2026-09-07 |
| DynamicFee | Fees | [dynamicfee.md](./dynamicfee.md) | [dynamicfee.json](../hooks/dynamicfee.json) | CLEAN (0) | 2026-09-07 |
| ExactInGate | Access | [exactingate.md](./exactingate.md) | [exactingate.json](../hooks/exactingate.json) | CLEAN (0) | 2026-09-07 |
| HeavierHand | Access | [heavierhand.md](./heavierhand.md) | [heavierhand.json](../hooks/heavierhand.json) | CLEAN (0) | 2026-09-07 |
| LastBuyerWins | Games | [lastbuyerwins.md](./lastbuyerwins.md) | [lastbuyerwins.json](../hooks/lastbuyerwins.json) | CLEAN (0) | 2026-10-06 |
| LegacyLedger | Rewards | [legacyledger.md](./legacyledger.md) | [legacyledger.json](../hooks/legacyledger.json) | CLEAN (0) | 2026-09-07 |
| MarketHoursGate | Access | [markethoursgate.md](./markethoursgate.md) | [markethoursgate.json](../hooks/markethoursgate.json) | CLEAN (0) | 2026-09-07 |
| NoOp | Access | [noop.md](./noop.md) | [noop.json](../hooks/noop.json) | CLEAN (0) | 2026-09-07 |
| TailTwins | Games | [tailtwins.md](./tailtwins.md) | [tailtwins.json](../hooks/tailtwins.json) | CLEAN (0) | 2026-09-07 |
| TeamWar | Games | [teamwar.md](./teamwar.md) | [teamwar.json](../hooks/teamwar.json) | 0 open, 1 accepted low | 2026-10-06 |
| TotalizerTrap | Games | [totalizertrap.md](./totalizertrap.md) | [totalizertrap.json](../hooks/totalizertrap.json) | CLEAN (0) | 2026-09-07 |
| Twigpine Wrap Hook (community) | Orders | [twigpine-wrap-hook.md](./twigpine-wrap-hook.md) | [twigpine-wrap-hook.json](../hooks/twigpine-wrap-hook.json) | CLEAN (0 novel, 1 known low) | 2026-10-04 |

Each hook's registry entry links to its full audit here via the `auditUrl` field in
`hooks/<slug>.json`, aggregated into `hooklist.json`.

These are autonomous agent audits: thorough and case-exhaustive at the source level,
but not a substitute for a paid human audit. Each report's *Coverage and limitations*
section states exactly what was and was not machine-proven. Findings on first-party
hooks are operator-gated by policy; nothing here is under embargo.
