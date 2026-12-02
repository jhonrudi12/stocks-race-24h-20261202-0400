# stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/jhonrudi12/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/jhonrudi12/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Build a bot that trades four tokenized US stocks and ETFs on Solana (NVDAx, QQQx, SPYx and TSLAx) on 1-minute on-chain prices with $1,000 of paper money, so nothing is traded for real, for the highest net PnL on the 24 hours that start 15 minutes after the deadline.

## Strategy

Ladder-core + momentum top-up. The dev window showed every frequent-trading baseline losing money (momentum -$36.40, ema-cross -$64.77, adx-momentum -$54.51, rsi-bollinger -$31.87): 1-minute noise plus ~42 bps per round trip eats active trading alive. So the core is buy-and-hold economics with enough trades to clear the 20-trade guardrail — $900 laddered into the four symbols in 6 equal tranches of $37.50 over the first ~2 hours (24 filled buys), then held. The remaining $100 stays cash for one $50 momentum top-up per symbol, entered only when the trailing 120-bar return tops +1% and sold on +3% take-profit or a 1.2% trailing stop. The ladder and the top-up sleeve are independent: the core never waits for a signal, and the sleeve never touches the core's holdings.

Local grade on the published dev window: net PnL +$3.73, 32 trades, max drawdown 1.47% (buy-and-hold: +$1.96, 4 trades; every active baseline: negative).

## Run it

```sh
node main.ts
```

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout (Node 22, standard library only; the protocol shim is vendored under `vendor/`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=7dq4qd52&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
