# Alpaca + Kraken — API notes

**Current setup: Alpaca only, for US stocks and crypto.** Kraken waits until we have more Alpaca experience.

## Alpaca crypto (what we use now)

- Same account, keys and paper account as stocks. Symbols like `BTC/USD`.
- 20+ coins, 56 pairs (USD, USDT, USDC, BTC quotes). 24/7. All coins fractional.
- Orders: market and limit (`gtc`, `ioc`), stop_limit (`gtc` only). Max $200k per order. No shorting, no leverage.
- Fees: 0.15% maker / 0.25% taker at low volume, charged in the asset received, calculated end of day.
- Data: `GET /v1beta3/crypto/us/bars?symbols=BTC/USD&timeframe=1Day`, up to 10,000 bars/page, paginate with `next_page_token`. Bars come from **quote midpoints**, so a bar can show a price with zero volume.
- **History:** the docs give no start date, but bars cover our 2021-01-01 start (checked 2026-10-14, about 5.8 years). Enough for Phase 04.

## Accounts & keys

- UK residents accepted (UTR or NI number). Funding **USD only** (via Rapyd), no ISA. Paper and live have **different keys and base URLs**.
  - Live `https://api.alpaca.markets` · Paper `https://paper-api.alpaca.markets` · Market data (both) `https://data.alpaca.markets`
  - Auth headers: `APCA-API-KEY-ID` + `APCA-API-SECRET-KEY`
- **Rate limit (trading):** 200 req/min per account → HTTP 429. Raising it means a non-retail account with per-share fees. Don't.

## Stock market data (Phase 02)

- Daily bars: `GET /v2/stocks/bars?timeframe=1Day`, since 2016.
- Pages of 10,000 bars, paginate with `next_page_token`.
- Fields: t, o, h, l, c, v, n (trades), vw (VWAP).
- Adjustments: `adjustment=raw|split|dividend|all`.
- Rate limit: 200 req/min (free).

Watch out:
- **Free plan = IEX real-time**, but historical **SIP** (all exchanges) is allowed except the latest 15 min. Pass `feed=sip` for daily history; IEX-only bars are a small share of volume.
- **Use `adjustment=all`** for backtests so splits/dividends don't create fake jumps.
- Never mix Kraken and Alpaca crypto bars in one series (midpoints vs. trades).
- Real-time (later): websocket for stocks (free: 30 symbols, IEX); `trade_updates` stream for your fills.

## Stock orders

- Types: market, limit, stop, stop_limit, trailing_stop.
- Combos: bracket, OCO, OTO.
- Time in force: day, gtc (auto-cancel 90 days), opg, cls, ioc, fok. ioc/fok/opg/cls: market and limit orders only; contact Alpaca sales to use them.
- Dry run: the paper account. Own order ID: `client_order_id`.

Watch out:
- **Fractional/notional:** DAY only; notional orders can't be replaced (cancel + resubmit).
- **Extended hours:** limit only, `day`/`gtc`, no brackets.
- **Price increments:** 2 decimals ≥ $1, 4 decimals < $1, else rejected.
- Always check order **status** (`new`, `partially_filled`, `filled`, `canceled`, `expired`, `rejected`, …). Submitted ≠ filled.

## Fees (what backtests forget)

- **Stocks:** $0 commission (retail). Still charged end of day: FINRA **TAF on sells**, **CAT on buys and sells**. Rates: [alpaca.markets/disclosures](https://alpaca.markets/disclosures). Plus USD↔GBP conversion when funding.

## Paper trading (Phase 07)

- $100k default, real-time prices. Does **not** simulate slippage, market impact, queue position, price improvement, regulatory fees, dividends. Partial fills random (~10%); fills orders bigger than real liquidity. → Paper is an optimistic upper bound.

## Market structure

- **Hours:** US stocks 9:30–16:00 ET (+ pre/after/overnight, limit-only); use `/v2/clock` and `/v2/calendar` for holidays/half-days. Crypto 24/7, with lower volume at weekends and overnight.
- **PDT rule:** retired by FINRA from 4 Jun 2026, no $25k minimum on Alpaca. Never applied to crypto.
- **Shorting:** stocks can be shorted on an Alpaca margin account.
- **SDKs:** official Python (`alpaca-py`), Go, NodeJS, C#. No Java SDK, so we call REST from Kotlin ([architecture.md](architecture.md)).

## Kraken (later)

- FCA-registered, GBP deposits. Pick one reporting currency for P&L.
- Keys: one per purpose, **never enable "Withdraw Funds"**, IP-whitelist it. The **nonce** must always increase per key, so don't share a key across two processes.
- Daily OHLC gives the **latest 720 candles only** (2 years = 730). For long history use the **downloadable OHLCVT CSVs** (updated each quarter; intervals with no trades are left out), then top up from OHLC.
- Pair names use X/Z prefixes and XBT (`XXBTZUSD`); `assetVersion=1` gives `BTC/USD`. Normalise symbols in one place.
- Round every order with the sizes from `GET /0/public/AssetPairs`. Take fees from the fee schedule (the AssetPairs fee fields are empty since 8 Sep 2026).
- **Fees (Kraken Pro, since 9 Jul 2026), entry tier:** 0.40% maker / 0.80% taker. A market-order round trip ≈ 1.6% before slippage, too costly for most short-term crypto strategies at small size. Prefer limit / post-only and low turnover.
- **Trading limits:** per-pair counter; a cancel within 5 s costs +8, so place/cancel loops get throttled.
- **No spot sandbox.** Kraken CLI paper (`kraken paper buy BTCUSD 0.01`) defaults to a 0.26% fee and zero slippage: override both, or results are too good.
- Crypto derivatives are banned for UK retail (FCA), so Kraken crypto is long-only.
- Simple enough to call directly; `ccxt` (Python) wraps it.

## Sources

- [Alpaca orders](https://docs.alpaca.markets/docs/orders-at-alpaca) · [paper trading](https://docs.alpaca.markets/docs/paper-trading) · [market data plans](https://docs.alpaca.markets/docs/about-market-data-api) · [stock bars](https://docs.alpaca.markets/us/reference/stockbars) · [crypto data](https://docs.alpaca.markets/us/docs/historical-crypto-data-1) · [regulatory fees](https://docs.alpaca.markets/us/docs/regulatory-fees) · [rate limit](https://alpaca.markets/support/usage-limit-api-calls) · [PDT retired](https://alpaca.markets/blog/finra-retires-the-pdt-rule-introducing-alpacas-new-intraday-margin-framework/) · [non-US accounts](https://alpaca.markets/learn/live-trading-account-non-us)
- [Kraken REST auth](https://docs.kraken.com/exchange/guides/rest/authentication) · [REST rate limits](https://docs.kraken.com/exchange/guides/rest/ratelimits) · [trading limits](https://docs.kraken.com/exchange/guides/general/ratelimits) · [AddOrder](https://docs.kraken.com/api/docs/rest-api/add-order) · [OHLC](https://docs.kraken.com/api/docs/rest-api/get-ohlc-data) · [AssetPairs](https://docs.kraken.com/api/docs/rest-api/get-tradable-asset-pairs) · [WebSocket v2](https://docs.kraken.com/api/docs/guides/spot-ws-intro) · [historical CSVs](https://support.kraken.com/articles/360047124832-downloadable-historical-ohlcvt-open-high-low-close-volume-trades-data) · [fee schedule](https://www.kraken.com/features/fee-schedule) · [Kraken CLI](https://github.com/krakenfx/kraken-cli)
