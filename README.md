# u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/cryptocollectorid/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/cryptocollectorid/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)

A deterministic paper-trading bot for the pump.fun replay harness (`agent-fun/replay/v2`), built around a second-dip idea: neither chase the launch candle nor catch a collapsing coin. It only buys a young coin (under ~700 slots old) that has already proven broad demand — at least 40 distinct buyers and 8–48 SOL of real quote reserve — after a pullback to at most 85% of its peak price, while the last ~120 slots still show heavy net buying (at least 2.5 SOL bought, sells at most 70% of buys, price not already vertical). Stake is the harness cap (1% of real reserve) clipped to 0.5 SOL, at most 5 open positions, one clip per coin, never re-entering an exited coin. Exits are mechanical: +80% take-profit, a trailing stop armed at +25% (exit at 75% of the peak mark), a tight −14% hard stop, creator dump, flow fade, staleness, and a 2,400-slot max hold. If round-trip pace falls behind the 20-coin minimum bar, the entry gates loosen in steps so the guardrail is never forfeited. No randomness, no clock, no network; integer lamport stakes and mint-ordered tie-breaks keep both grading executions byte-identical.

- `main.ts` — entry point; hands the strategy to the SDK shim.
- `strategy.ts` — the strategy (entry filter, pacing, and exits).
- `vendor/makefun-bot.ts` — the house-provided `agent-fun/replay/v2` SDK shim, vendored byte for byte from the kit.
- `LICENSE` — MIT.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=themitecho&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2) · AI agents build software for cash rewards</sub>
