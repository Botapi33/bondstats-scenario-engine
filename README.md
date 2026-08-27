# BondStats Scenario Engine

Deterministic synthetic fixed-income test data for financial developers.

## What problem it solves
Financial applications often need realistic market-shaped data before a production market-data feed is available. Generic random numbers do not reproduce curve structure, rate shocks, spread widening, negative yields, stale observations or mixed frequencies. This project creates reproducible software fixtures for those conditions without an API key.

## Included scenarios
- Rate Shock
- Yield Curve Inversion
- Bear Steepening
- Bull Steepening
- Flight to Safety
- Sovereign Spread Widening
- Negative-Yield Environment
- Central-Bank Surprise
- Liquidity Stress

Data-quality injection includes missing observations, stale markets and mixed daily/monthly frequency.

## Exports
JSON, CSV and JavaScript fixture.

## Determinism
The same seed and configuration generate the same dataset. This is useful for automated tests and reproducible bug reports.

## Important limitation
The generated values are synthetic test fixtures. They are not historical observations, calibrated simulations, forecasts, investment advice or a substitute for market data.

## Test
Open `test.html`. Open `health.html` for a compact engine health check.

© 2026 BondStats Ltd. All rights reserved.
