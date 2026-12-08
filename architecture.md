# Architecture

## The split

- **Python (`data-analysis`) decides the trades:** indicators, rules, backtests, stats, charts.
  The same rules run the backtest and the live signals.
- **Kotlin + Spring Boot (`trade-plumber`) does the plumbing:** fetch and store prices, ask for
  entries, check the risk limits, place orders on Alpaca, scheduling, alerts. It never decides
  a trade.

## How they talk

- The CSV files are shared storage: both sides read and write them.
- The Python part is a package with scripts for now (`data-analysis`) and becomes a service
  (FastAPI) in Phase 07.
- Every day trade-plumber will ask it, through a REST API: *"any entries for this ticker on this
  system?"*

## Data layout

```
~/.local/share/trade-plumber/      # $TRADE_PLUMBER_DATA_DIR
  stocks/
    AAPL_DAY.csv
  crypto/
    BTC-USD_DAY.csv
```

- One CSV per ticker and timeframe: `<SYMBOL>_<TIMEFRAME>.csv` (`BTC/USD` → `BTC-USD_DAY.csv`).
  Timeframes: `HOURS1`, `HOURS4`, `DAY`, `WEEK`, `MONTH`.
- Columns: `time,open,high,low,close,volume`. Time in UTC, oldest first. Stock prices adjusted
  for splits and dividends.
- One source per file: never mix Alpaca and Kraken bars.
- Both sides find the folder through `TRADE_PLUMBER_DATA_DIR`, with no default.

## Later

- **Kraken history:** only if Alpaca's (from 2021) isn't enough. Kraken's CSVs, converted to
  this format, replace the whole file. See [alpaca-kraken-api-notes.md](alpaca-kraken-api-notes.md).
- **Bigger data:** SQLite or Postgres if the CSVs get slow.
