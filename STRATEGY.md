# Low-variance strategy (predicted-perps-week-01)

MPPM gamma=10 penalizes variance heavily, so this entry trades small: max 0.05 of equity per symbol, momentum long/flat on 12 one-minute prices (starter signal), every order tagged mf1.<commit8>.<n>. Goal: >=10 genuine fills over the week with minimal drawdown, no leverage lottery, no liquidation risk at this size.

## Why small
- The score punishes variance with gamma=10, so a big swing hurts more than it helps.
- A 5% cap per symbol keeps any single bad hour from dominating the week.
- Long/flat only: no shorts, no leverage, so liquidation is effectively off the table.
- Momentum on 12 one-minute prices filters noise while still reacting within the hour.
- Holding flat in chop is a feature: fewer fills, less fee drag, calmer equity curve.

## Risk controls
- Position size is a fraction of current equity, so it shrinks after losses automatically.
- Orders carry a deterministic mf1 tag so every fill can be audited after the race.
- The bot runs outside the grading sandbox; the sandbox only copies PREDICTED.json.
- No secrets live in this repository; the API key stays in the local environment.
- A watchdog restarts the bot if it stops, keeping fills genuine across the whole week.

## What success looks like
- At least ten genuine fills spread over the seven-day window.
- Drawdown stays in low single digits while the equity curve drifts upward.
- No spot orders, no out-of-class fills, no liquidation event.
- The final rank comes from consistency, not from one lucky leveraged bet.
- If momentum never triggers, staying flat still beats a variance blow-up.
- Every decision above trades upside for survival, which gamma=10 rewards.
- Small, steady, auditable: that is the whole edge of this entry.
- Revision after local check: entrypoint is python-only and labelled, strategy expanded.
