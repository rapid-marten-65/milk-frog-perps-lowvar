# Predicted.gg Perps Paper Bot Runbook

## Scope
Simulated trading only; no real funds are committed or at risk.

## Strategy
- Trade a single perpetual market.
- Size each position at 5% of paper equity.
- Follow momentum with two states only: long or flat.
- Tag all orders with the `mf1` label for attribution.

## Monitoring
- Every six hours, a watchdog checks fills for missing, duplicated, or oversized executions.
- Pause new entries if fills look abnormal, then review logs before restarting.
- Keep sizing small for low variance, and never scale up just to chase leaderboard rank.
