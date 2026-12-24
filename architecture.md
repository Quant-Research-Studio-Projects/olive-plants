# Architecture

## The split

- **Python (`data-analysis`) decides the trades:** indicators, rules, backtests, stats, charts.
  The same rules are used to do backtesting and to create signals.
- **Kotlin + Spring Boot (`trade-plumber`) does the plumbing:** fetch and store prices and
  company reports, ask for entries, check the risk limits, place orders on Alpaca, scheduling,
  alerts. It never decides a trade.

## How they talk

- The data files are shared storage: trade-plumber writes them, Python reads them.
- trade-plumber runs Python scripts from `data-analysis` when it needs them, and reads what they
  print through a pipe. No API between them.

## Data layout

```
~/.local/share/trade-plumber/      # $TRADE_PLUMBER_DATA_DIR
  stocks/
    AAPL_DAY.csv
  crypto/
    BTC-USD_DAY.csv
  fundamentals/
    AAPL/
      AAPL_YEAR_raw.json
      AAPL_YEAR.csv
      AAPL_YEAR_details.json
```

- One CSV per ticker and timeframe: `<SYMBOL>_<TIMEFRAME>.csv` (`BTC/USD` → `BTC-USD_DAY.csv`).
  Timeframes: `HOURS1`, `HOURS4`, `DAY`, `WEEK`, `MONTH`.
- Columns: `time,open,high,low,close,volume`. Time in UTC, oldest first. Stock prices adjusted
  for splits and dividends.
- Company reports: one JSON per company with its last 10 yearly reports, exactly as the script
  prints them.
- Clean numbers: trade-plumber turns those reports into one CSV per company, one row per year, with the
  same columns, units and signs for every company. Python reads only this file.
  - An empty cell means the number is missing. Debt 0 means the company has none.
  - `reviewed` is the date the company was approved. Only approved companies are published.
  - The details file says where each number comes from. It's for people, not for Python.
  - Only yearly reports. Quarterly ones can be fetched, but not cleaned.
- One source per file: never mix Alpaca and Kraken bars.
- Both sides find the folder through `TRADE_PLUMBER_DATA_DIR`, with no default.

## Later

- **Kraken history:** only if Alpaca's (from 2021) isn't enough. Kraken's CSVs, converted to
  this format, replace the whole file. See [alpaca-kraken-api-notes.md](alpaca-kraken-api-notes.md).
- **Bigger data:** SQLite or Postgres if the CSVs get slow.
