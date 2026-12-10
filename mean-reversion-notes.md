# Mean Reversion Trading Systems (Howard Bandy)

## Day 1

### Goal

- We want to build systems a trader can trust and that will perform well.
- Trust comes from four things: validation, understanding, distribution of profit, distribution of drawdown.
  - **Distribution of profit:** a backtest gives one result, but the future can play out in many
    ways. Bandy builds many possible futures from trades picked at random (the same trade can come
    up twice), and asks: "in 95 out of 100 possible futures, how much did I make?" You get a range, not one number.
  - **Distribution of drawdown:** the same idea for the worst drop: "in 95 out of 100 futures, my
    worst drop stayed under X%."
- Success is decided by statistical evidence, not by a good feeling.

### Trading system types

**1) First classification: what the rule is based on**

- **Trend-following:** buy when prices have already started going up.
- **Mean-reverting:** buy when prices are unusually low, expecting them to go back to normal.
- **Time and patterns** (a separate group, not part of mean reversion):
  - Seasonality (calendar effects, e.g. end of month).
  - Patterns.
  - Cycles.

**2) Second classification: the position**

- **LONG:** you own it; you make money when the price goes up.
- **SHORT:** you borrow and sell it; you make money when the price goes down.
- **FLAT:** you hold nothing (cash).
- Note: on Alpaca, crypto can't be shorted (see [stocks-vs-crypto-notes.md](stocks-vs-crypto-notes.md)).

**Swing trades:** last from one day to a few days. Short holding periods.

### Two claims from the book, tested

1. Prices act differently when rising than when falling: in rising markets, drops are steeper
   and shorter. **True** for SPY and QQQ. [Drops vs rises in SPY](https://quantresearch.studio/notes/spy-drops-vs-rises/)
2. A high P/E one year tends to be lower the next. **Loosely true** for Apple, but its "normal"
   P/E moved. [Apple P/E](https://quantresearch.studio/notes/apple-pe/)

### ETFs

- Most are built to follow an index.
- Very liquid: SPY (S&P 500), QQQ (Nasdaq 100), IWM (Russell 2000, small companies), EEM
  (emerging markets), GLD (gold).
- Sector funds:
  - XLB materials
  - XLE energy
  - XLF financials
  - XLI industrials
  - XLK technology
  - XLP consumer staples (food, household goods)
  - XLU utilities
  - XLV health care
  - XLY consumer discretionary (things people buy when they have spare money)

### KISS

Keep it simple and straightforward.

## Day 2 (2026-11-23): chapter 2

### Technical vs quantitative

- Both believe some patterns come before good trades.
- Technical: reads charts by eye.
- Quantitative: exact rules, testable, results checked with statistics.

### Model + data

- Model: the rules and parameters. It finds the pattern.
- Data: the prices. Signal + noise.
- The model is fixed, the market changes. While they stay in sync, the system works.

### Objective function

- One number to rank systems from best to worst.

### The steps

1. In-sample: data to build and tune the model. A short period.
2. Optimise: try options, keep the best. Best in-sample can be luck.
3. Out-of-sample: new data the model never saw. The honest test.
4. Walk-forward: repeat 1–3, moving forward in time.
5. Best estimate trades: all out-of-sample trades together. Used to judge the system.
6. Position size: a separate step, from the best estimate trades.
7. Trade the signals.
8. Monitor: results drop → trade smaller or stop.
9. Resync: run the walk-forward again.

### Distributions

- Use distributions, not single numbers.
- Population: all future trades. Can't be known in advance.
- Sample: the trades we have (backtest). Used to estimate the population.
- Goal: learn as much as possible about the future trades and estimate performance.
- List of trades: gain/loss per trade, holding days, intra-trade drawdown, how often it trades.
- Distribution from any trade metric:
  - put each trade in a bin (e.g. 0% to +1%)
  - count trades per bin
  - chart: bins vs count (histogram)

### Four moments (the shape)

- Mean: the average trade.
- Variance: spread around the mean. Std dev = √variance, same units as the trades.
- Skewness: how asymmetric (lopsided) the distribution is around the mean. Long left tail = rare big losses.
- Kurtosis: "tailedness", how prone to extreme values (outliers) vs a normal distribution. High = rare big surprises. Bandy says "peakedness": old view, it's about the tails.
- Mean and std dev: the usual way to describe trade results.

### Monte Carlo

- Build thousands of random trade sequences from the best estimate trades (the same trade can come up twice).
- Get distributions of: account growth, max drawdown, win-to-loss ratio.

### Validation

- Walk-forward gives the best estimate trades: the best guess of future performance.

### Risk

- Risk = % drawdown from the account's highest balance.
- Intra-trade drawdown counts too, not only closed trades.
- Every trade has an exit rule that closes it.
- Risk tolerance is personal. Bandy's form: "5% chance of a 20% drawdown over 2 years".

### Position size and profit

- Position size: separate from the system, from the best estimate trades + risk tolerance.
- safe-f: biggest fraction of the account per trade that stays inside the risk tolerance.
- CAR25: yearly growth (CAR) at the 25th percentile with safe-f. Bandy's objective function.
  - 25% of the possible futures do worse, 75% do better. CAR50 is the middle one.

### System health

- Health changes as the data changes and the model drifts in or out of sync.
- Dynamic: add each new trade to the set, reassess risk, adjust position size.

### Iterative design

- Change logic and parameters → test → repeat.

## Day 3 (2026-11-25): chapter 3

### Naive system: buy after an n-day sequence

- Traded: SPY.
- Data: 1 Jan 1999 to 1 Jan 2012.
- Indicator: a run of rising or falling days.
- Action: at the close of the signal bar.
- Long only.
- Objective function: CAR/MDD.
  - CAR: compound annual return, the yearly growth rate.
  - MDD: maximum drawdown, the biggest drop from a high.
  - CAR/MDD: growth per unit of worst drop. Higher is better.
- Initial equity: 100,000.
- Open positions: 1 at most (10,000 each).

### Parameters

- `n_days_consecutive`: how many days in a row.
- `direction`: rising or falling.
- `holding_days`: most days to hold.
- `profit_target`: % gain that closes the trade.

### Rules

- Buy: N days in a row in the same direction.
- Sell: after the max holding days, or at the profit target.

### Discussion

- Long after rising days: trend following.
- Long after falling days: mean reversion.

### Summary

- **Account:** initial and ending capital, net profit (and %), exposure (% of time in the
  market), net risk-adjusted return (net profit % ÷ exposure), annual return.
- **All trades:** average profit/loss (and %).
- **Winners:** total profit, average profit (and %), largest win.
- **Losers:** total loss, average loss (and %), largest loss.

## Day 4 (2026-11-30): chapter 5, Transformations

Checked against: <https://smarttradingstrategies.com/mean-reversion-trading-systems-by-howard-bandy/>
(someone's notes on the book), <https://en.wikipedia.org/wiki/Fisher_transformation>,
<https://en.wikipedia.org/wiki/Hyperbolic_functions>, <https://en.wikipedia.org/wiki/Stationary_process>,
<https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/detrended-price-oscillator-dpo>,
<https://backtrader.readthedocs.io/en/latest/_modules/backtrader/indicators/dv2.html> (DV2),
<https://www.aaii.com/journal/article/classic-technical-indicators-the-basics-of-the-relative-strength-index> (RSI),
<https://chartschool.stockcharts.com/table-of-contents/market-indicators/advance-decline-line> (breadth),
<https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/stochastic-oscillator> (stochastic).

### Indicators

- Indicator: a calculation based on price and volume.
- The chain: raw data → transformation → rules → signals → trades → account balance.

### Is the indicator any good?

- Ideal indicator example: low value when the price change ahead is negative, high value when it's positive.
- Define a goal, then plot the data and look at it:
  - horizontal axis: indicator value
  - vertical axis: price change ahead (a winning long trade = positive number)
- Used for: checking an indicator before building rules on it.

### Distribution of indicators

- Bounded: has a lowest and a highest value. Stochastic oscillator.
- Unbounded: no limits. Z-score, Bollinger %B.
- Used for: classifying indicators.

### PDF and CDF

- PDF = Probability Density Function: how dense the values are around each point (higher = more common). The bell curve is the PDF of a
  normal distribution: values near the mean are common, far from it are rare.
  - f(x) = 1 / (σ·√(2π)) · e^(−½·((x − μ) / σ)²). μ = mean, σ = std dev.
- CDF = Cumulative Distribution Function: the chance of a value at or below x. Goes from 0 to 1.
- The PDF is the derivative of the CDF (how fast the CDF changes).
- Used for: describing how an indicator's values are spread.

### Transformation

- Takes each value in a set of data and works out a matching output value.
- Transfer function: the transformation drawn as a graph.
  - input: horizontal axis
  - output: vertical axis
  - output range, e.g. 0 to 100
- A true function (in maths): only one output for each input.
- Used for: step 2 of the chain, turning raw data into an indicator the rules can use.

### Re-scaling

- The simplest transformation.
- A linear (straight-line) change: the distance between any two values stays in proportion.
- Used for: moving a set of values into a new set with a new range, e.g. 0 to 100.

### Z transformation

- Re-scales the data to a new mean and std dev.
- Y = (X − input mean) / input std dev × new std dev + new mean
- Z-score: normalizes the indicator to a mean 0 and std dev 1, whatever the original distribution.
  - Z = (X − mean) / std dev: how many std devs a value is from the mean.
- Used for: mean reversion entries, e.g. price 2 std devs below the 20-day mean (Bollinger Bands, Day 1).

### Out-of-range values

- In some cases we know the min and max.
- The transformation must give an accurate, deterministic output (same input → same output) for
  every input, even those out of range.
- Clip: replace a value that is out of range with the limit.
- Squash: push extreme values inside the range instead of cutting them, e.g. with the logistic function.
  - Keeps as much of the linear relationship as possible and handles unknown out-of-range values.
- Done with sigmoid functions, which can change the output range.
- Used for: unbounded indicators, when new data goes past the min and max we know.

### Logistic function

- One of the sigmoid functions (sigmoid = S-shaped curve).
- Y = 1 / (1 + e^(−x))
- Output always between 0 and 1. Middle almost a straight line, ends flat.
- Used for: squashing out-of-range values.
- The book's chart: input from −10 to 10.

### Softmax

- A sigmoid that lets you choose how much of the transformation stays linear.
- λ (lambda): how many std devs around the mean stay linear. Lower λ = more room for out-of-range values.
- a = (x − mean) × 2π / (λ × std dev)
- Y = 1 / (1 + e^(−a)). Same as the logistic function, with `a` in place of x.
- e = 2.71828, π = 3.14159.
- Accepts data of any range. Output between 0 and 1.
- Not the same as the "softmax" in machine learning (that one turns a list of scores into probabilities).

### Hyperbolic tangent (tanh)

- Another sigmoid. No parameters.
- tanh(x) = (e^x − e^(−x)) / (e^x + e^(−x)) = (e^(2x) − 1) / (e^(2x) + 1)
- Accepts any input. Output between −1 and 1.
- Often the second step: first a Z transformation (mean 0, std dev 1), then tanh.

### Fisher transformation

- z = ½ × ln((1 + r) / (1 − r)) = artanh(r). The opposite of tanh.
- Input between −1 and 1 (not −1 or 1 exactly). Output: any value. For sample correlations, close to a normal distribution.

### Stationary

- A series is stationary when its mean, std dev and the way it relates to its own past stay stable over time.
- When a metric (mean, std dev) changes from one period to another, the data is non-stationary for that metric.
- Removing non-stationarity makes analysis easier and the indicator more useful.
- Two transformations help: differencing and detrending.

### Differencing

- Output: the difference between data points (today − yesterday).
- When prices move a lot over the years, divide by the price: a % change.
- Removes the trend, so the mean stays steadier.

### Detrending

- A series can be split into two or more related series.
- Work out a moving average of the raw data, then subtract it from the raw data.
  - The moving average: the slow part (the trend).
  - What's left: the fast part (the residual).

### Technical indicators are transformations

- Worked out over a sliding window with a lookback length. The window slides along the data.
- An indicator can be applied to the output of another indicator.
- Proof that it works: the validation phase.

### Moving average

- Mean reversion systems start by finding the mean.
- Moving average: the mean of the data in the sliding window.
- Lag: the time between the last point and the mean. A 200-day MA that turns from up to down is
  reacting to changes in the last 100 days.
- Good for: showing the mean (the price to revert to), maybe telling long periods from short ones.
- Bad for: buy and sell signals.

### Moving average crossover

- Old technical analysis says the crossing of two averages matters. Simple, exponential or weighted.
- Results differ by how closely each average follows the data, how much lag, how smooth.
- Bandy's test: not much profit, low risk.

### Detrended price oscillator (DPO)

- DPO = close − moving average. The high-frequency residual.
- Above 0: price above the MA. Below 0: price below the MA. Crossing 0: price crossing the MA.
- Mean reversion: enter when the DPO is below 0 (oversold).
- StockCharts' DPO shifts the MA back by (length / 2 + 1) days, to find cycles. Its last value is
  days old, so it can't give today's signal. Bandy's detrending has no shift.

### Position in range (PIR)

- Where a value sits inside its own range over a lookback: 0 = lowest, 100 = highest.
- PIR = (x − lowest x) / (highest x − lowest x) × 100, over the last n bars.
- Same idea as the stochastic oscillator, which does it on price.
- Bandy feeds the DPO into PIR: "Position In Range of Detrended Oscillator" (listing 5.6), then a
  system on it, PIRDPO (listing 5.7).

### DV (David Varadi), with a rank transformation

- Compares the close with the middle of the day's range (the average of high and low).
- y = C / (0.5 × (H + L)) − 1
- DV(2) = MA(y, 2). 2 = lookback length, MA = simple moving average.
- The close is always between the high and the low, so y is near 0. Its min and max are usually
  between −1 and 1, but can go past them.
- Rank transformation: the percent rank of DV over a lookback gives a value from 0 to 100.
- Used for: a bounded alternative to RSI(2).

### Diffusion index

- A composite made from many individual results.
- Example: the advance-decline index. Each stock adds one thing: did its last close go up or down
  from the one before?
- DiffIndex = AdvIss / (AdvIss + DecIss). AdvIss = stocks that went up, DecIss = stocks that went down.
- Output between 0 and 1: the percentage of stocks that went up.
- Daily history for NYSE and NASDAQ is easy to find.
- Used for: market breadth, how many stocks join a move. When trading an index ETF (e.g. SPY), its
  price alone doesn't show if the move is broad or just a few big stocks.
  - Index up + most stocks up: the move is confirmed.
  - Index up + fewer stocks up (divergence): the move is weak, maybe a turning point.

### Stochastic

- Where one data point sits inside the range of the data over a lookback.
- St = 100 × (P(i) − Min(P)) / (Max(P) − Min(P))
- Same formula as PIR (above), done on price.
- Used for: oversold / overbought. Below 20 = price near the bottom of its recent range (mean
  reversion long). Above 80 = near the top.
- Careful: in a strong downtrend it can stay below 20 for a long time. A low reading alone isn't a trade.

### RSI

- RSI = 100 − 100 / (1 + RS). RS = G / L = average gain ÷ average loss (losses as positive numbers).
- The same thing, simpler: RSI = 100 × G / (G + L).
  - 100 − 100 / (1 + RS) = 100 × RS / (1 + RS)
  - Put RS = G / L in, multiply top and bottom by L: 100 × G / (G + L).
- So RSI = the percentage of the movement that went up, from 0 to 100.
- Used for: oversold / overbought, from how the recent moves split between up and down.
- RSI(2) below 10: very oversold (Day 1). Buy it only in a rising market (price above the 200-day
  average): short sharp dips there tend to come back (Day 1, claim 1).

## Day 5 (2026-12-03): chapter 6, Exits

Checked against: <https://smarttradingstrategies.com/mean-reversion-trading-systems-by-howard-bandy/>
(someone's notes on the book),
<https://therighttrader.com/learn/comparisons/trailing-stop-vs-fixed-stop-loss> (trailing vs fixed stop).

### Logic exit

- The main exit in most systems: a rule sells when the price has risen enough.
- Moving average: the close crosses above the 5 to 8-day simple MA.
- RSI(2): crosses up through 65 to 75.
- Z-score (8 or 9 days): crosses up through 0 (the price is back at its mean). Waiting for 1 works as well or better.

### Holding period

- Sell after n days.
- Used for: closing trades that are unlikely to gain more.

### Profit target

- Sell when the trade is up by a set %.
- Closer target: more winning trades, less profit on each.
- Used for: small targets, under about 2%.

### Trailing exit (trailing stop)

- A stop that moves up when the price rises, and never moves down.
- Start it far enough below the entry, so it isn't hit in the first day or two.
- Example: buy at 100 with a 5% stop at 95. Price rises to 110, the stop moves up to 104.50.

### Max-loss exit

- A stop at a fixed price below the entry. It never moves.
- Not the same as a trailing exit: in the example above, it stays at 95.
- Hurts swing trading systems. The PIRDPO test agrees ([PIRDPO](https://quantresearch.studio/notes/pir-dpo/)): the 5% stop hurt QQQ and BTC.
- Without it, single losses can be deep: up to 17% (QQQ) and 24% (BTC) in that test.

## Day 6 (2026-12-04): chapters 7 and 8, Entries and Risk (to page 160)

Checked against: <https://smarttradingstrategies.com/mean-reversion-trading-systems-by-howard-bandy/>
(someone's notes on the book),
<https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/average-true-range-atr-and-average-true-range-percent-atrp> (ATR),
<https://aussiestockforums.com/threads/trading-model-metrics.33027> (safe-f).

### Entries

- Act on a good system's signals as soon as possible: about a third of the price change happens overnight.
- Market on close: buy at today's close. Needs real-time data just before the close, or a trade in the after-hours market.
- Next day open: update the data and run the system in the evening, buy at the next open.
- Limit order (long): buy below the current price.
- Stop order (long): buy above the current price.

### Controlling risk

- Account growth depends on the system and on the risk tolerance.
- Every system can lose.
- Decide the drawdown you accept, and think through the possible scenarios.
- Understand the backtest results, then set the position size.
- When the system's performance changes, the position size changes too.
- Max fraction: the biggest part of the account per trade that keeps the drawdown under X% with Z%
  certainty. Same idea as safe-f (Day 2).

### ATR (average true range)

- Measures volatility: how much the price moves in a day. It doesn't show direction.
- True range (one day) = the biggest of:
  - high − low
  - high − yesterday's close (without the sign)
  - low − yesterday's close (without the sign)
- Yesterday's close is there to count overnight gaps.
- ATR(n) = the average true range of the last n days.
- Wilder's original ATR uses a smoothed average, usually 14 days.
- ATR is in dollars. Divide by the price to compare tickers or years.

### ATR filter

- Mean reversion works best when volatility is high.
- ATRPR = percent rank of the ATR: where today's ATR sits among its past values, from 0 to 100.
- Rule: only buy when ATRPR is 50 or higher. Trades between 5 and 45 earn much less.
- Book results, filtered vs unfiltered:
  - 40% fewer trades
  - more winning trades (%)
  - lower drawdowns
  - CAR 11% vs 7%

### Moving average filter

- Compares the last close with a moving average.
- Traditional wisdom: never buy when the close is below the 200-day average.
- The longer the average, the longer the system stays flat, and the more good trades it misses.
- Bandy: there are better filters than moving averages.

### Position size

- The right size controls the risk and lets the account grow as much as possible.
- The number and size of the losing trades matter most for account growth.
- How to find the max fraction (safe-f):
  1. Set the risk tolerance: a drawdown of more than X%, and the chance of it you accept.
  2. Take the best estimate trades, all the same size.
  3. Build about a thousand random trade sequences (the same trade can come up twice), each as long as the period ahead (e.g. 2 years).
  4. Work out the max drawdown of each one.
  5. Change the fraction and repeat, until the chance of a drawdown over X% matches the one you accept.

## Day 7 (2026-12-08): chapter 9, Systems

- Before trading any of these systems, test them in all market conditions (rising, falling,
  sideways years).

### 3-day high/low system

- From *High Probability ETF Trading* (Larry Connors and Cesar Alvarez).
- Bandy's basic version:
  - Long after three lower days in a row.
  - Short after three higher days in a row.
- The full Connors rules ([source](https://quantifiedstrategies.substack.com/p/larry-connors-3-day-highlow-method)):
  - Close above the 200-day average and below the 5-day average.
  - Three lower highs and three lower lows in a row.
  - Buy at the close. Sell at the close of the first day above the 5-day average.
- Aggressive variation: already long and the price closes below the entry, buy a second position.

### States vs impulses

- **State:** a value (long or flat) that stays the same until its condition changes. Same idea as
  the State design pattern.
- **Impulse:** a single-bar spike on the day the condition is met. Nothing on the other days.
- The 3-day system uses states.
- For later: the State design pattern could decide the exit. With a trade open, the state says
  stay in or sell each day, rebuilt from the bars, no storage.

### Regime change

- Two sets of rules and parameters. Each one is a model: trend following, pattern or mean
  reversion.

### S2 system (RSI)

- Long when RSI drops below a level (31 in the book). Exit when it rises above 75.

## Day 8 (2026-12-10): end of chapter 9, multiple systems, last chapter

Checked against: <https://smarttradingstrategies.com/mean-reversion-trading-systems-by-howard-bandy/>
(someone's notes on the book),
<https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/connorsrsi> (ConnorsRSI),
<https://c.mql5.com/forextsd/forum/119/connorsrsi-pullbacks-guidebook.pdf> (ConnorsRSI Pullbacks Guidebook, Connors Research, 2012),
<https://www.cboe.com/tradable_products/vix/faqs> (VIX).

### ConnorsRSI pullback (Larry Connors, Cesar Alvarez and Matt Radtke)

1. Streak duration: how many closes in a row in the same direction. Up streaks count up (+1, +2,
   +3), down streaks count down (−1, −2, −3). An unchanged close sets it to 0.
   - Example: closes up, up, down, down, down, same, up → +1, +2, −1, −2, −3, 0, +1.
2. Transform it: the 2-day RSI of the streak duration.
3. Combine: the average of three indicators, each from 0 to 100:
   - RSI of the close
   - RSI of the streak duration
   - percent rank of the one-day return (%): the share of the last 100 daily returns lower than today's
- ConnorsRSI(3,2,100) = [RSI(close, 3) + RSI(streak, 2) + PercentRank(100)] / 3
- Connors: a very robust indicator, better than any of its three parts alone.
- Less than one trade per ticker per year.
- Accuracy and average gain per trade are very high.

Rules (each letter is a setting to choose):

1. Price above $5.
2. Average volume over the last 21 days of at least 250,000 shares a day.
3. ADX(10) above 30: the recent trend is strong.
4. Today's low is at least W% below yesterday's close (W = 2, 4, 6 or 8).
5. Today's close is in the bottom X% of the day's range (X = 10 or 25).
   - Closing range = (close − low) / (high − low).
6. ConnorsRSI below Y (Y = 5 to 15).
7. Buy tomorrow with a limit order Z% below today's close (Z = 4, 6, 8 or 10).
8. Sell at the close when ConnorsRSI closes above N (N = 50, 60, 70 or 80).

- The guidebook's example: W = 4, X = 25, Y = 10, Z = 8, N = 70.

### Dual time frame

- Enter long when the price is oversold short term, but not long term.
- Two indicators: RSI on daily bars, RSI on weekly bars.
  - Weekly RSI above one level, daily RSI below another.

### VIX

- How much the market expects the S&P 500 to move in the next 30 days.
- Made by Cboe from S&P 500 option prices, not from past prices.
- It's very mean reverting: high values tend to come back down.
- It moves against SPY: VIX up, SPY down, and the other way round.

### Multiple systems

- Validation: the least biased estimate of future performance comes from the out-of-sample trades
  of the walk-forward.

### Correlation between systems

- Negative: the two systems never trade on the same day.
- Perfect: both trade on the same days, so they lose together. The drawdown is twice as big as one system alone.
- Uncorrelated: they trade on unrelated days. Losses can still land close together, but not often.

### Daily equity instead of trades

- Matching trades by day to see how much they overlap is hard.
- Easier: run the simulations on the account's daily changes, not on closed trades.
- The account is valued at each day's close, so the drops during a trade show up too.
- Needed when trades are highly correlated (ConnorsRSI): the trades alone can't set risk or position size.

### It doesn't work anymore (last chapter)

- A system stops working when the model no longer fits the data: the signals no longer come before
  profitable trades.
- Every profitable system recognizes and exploits some inefficiency in the price.
- As more traders see the inefficiency, each trade earns less, until the profit is gone.
- Once the inefficiency is gone, what's left is noise.
- Every system ends up with a profit that only covers the execution costs (commission and slippage).