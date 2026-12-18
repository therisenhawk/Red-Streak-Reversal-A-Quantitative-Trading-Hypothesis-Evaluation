# Red-Streak Reversal: A Quantitative Trading Hypothesis Evaluation

## Overview

This project investigates whether consecutive bearish candlesticks create a short-term reversal opportunity in financial markets.

The central idea was straightforward: after a market experiences several consecutive red candles, the probability of a bullish move might increase as selling pressure becomes exhausted. If this tendency is sufficiently strong, it could potentially be used to develop a profitable trading strategy.

I tested this hypothesis using historical market data, statistical analysis, and automated backtesting in MetaTrader 5.

The results revealed an important distinction: **some bearish streaks were followed by a higher-than-baseline probability of a bullish candle, but this tendency did not translate into a profitable trading strategy.** None of the 110 tested configurations achieved positive expectancy.

---

## 1. Research Questions and Hypotheses

The project was built around three related hypotheses.

### Hypothesis 1: Consecutive bearish candles increase the probability of a bullish candle.

After observing at least N consecutive red candles, the probability that the next candle closes green should be higher than the unconditional probability of a green candle.

For example, if approximately 50% of all candles close green, a sequence of six consecutive red candles might increase the probability of the following candle closing green.

### Hypothesis 2: A reversal tendency may become stronger as the bearish streak increases.

Longer sequences of consecutive red candles might indicate greater short-term selling exhaustion, potentially increasing the likelihood of a subsequent recovery.

I therefore investigated multiple streak thresholds rather than assuming that one particular sequence length was optimal.

### Hypothesis 3: The observed reversal tendency can be converted into a profitable trading strategy.

Even if the probability of a bullish candle increases, that alone does not establish profitability.

The size of winning and losing movements, transaction costs, and exit timing all matter. The final hypothesis was therefore that these patterns could produce positive trading expectancy under clearly defined entry and exit rules.

---

## 2. Data and Scope

The analysis covered three financial instruments:

- EUR/USD
- Gold (XAU/USD)
- S&P 500 (SPX500)

Multiple intraday timeframes were examined, including M1, M5, M10, M12, M15, M20, and M30.

The analysis investigated consecutive bearish streaks ranging from 2 to 10 candles.

A red candle was defined as a candle whose closing price was below its opening price. A green candle was defined as a candle whose closing price was above its opening price.

The research consisted of three main stages.

---

## 3. Analysis Methodology

### Phase 1: Establishing the Baseline

First, I calculated the unconditional probability of a candle closing green for each instrument and timeframe.

These baseline probabilities provided a reference point against which the conditional probabilities following bearish streaks could be compared.

Without this baseline, a seemingly high probability of a bullish candle after a bearish streak would have little meaning.

### Phase 2: Conditional Probability Analysis

Next, I investigated whether the probability of a green candle changed after consecutive red candles.

For each instrument, timeframe, and streak threshold, I calculated:

- Number of qualifying bearish streaks.
- Probability of the following candle closing green.
- Baseline probability of a green candle.
- Difference between conditional and baseline probabilities.

The difference was expressed in percentage points.

Some configurations showed noticeable increases.

Examples from the analysis:

| Instrument | Timeframe | Bearish streak | Increase over baseline |
|---|---:|---:|---:|
| EUR/USD | M30 | 6 candles | +4.86 pp |
| Gold | M20 | 6 candles | +6.15 pp |
| Gold | M15 | 6 candles | +4.37 pp |
| SPX500 | M15 | 5 candles | +3.61 pp |

The Gold M20 six-candle configuration had approximately 1,124 qualifying observations.

These findings provided some support for the first hypothesis. However, they did not establish statistical significance or demonstrate that the patterns could be traded profitably.

### Phase 3: Recovery Analysis

The next step was to investigate whether the market actually recovered toward the entry price after a bearish streak.

This was important because a candle can close green without recovering the losses accumulated during the preceding bearish sequence.

I examined:

- The probability of a subsequent candle closing at or above the original entry price.
- The probability of recovery within the first two candles.
- Whether the highest price reached the original entry price.
- Average price movement after the bearish streak and during subsequent candles.

For example, after six consecutive red candles on Gold M5:

- Approximately 29.75% of observations recovered to the entry price by the first subsequent candle's close.
- Approximately 42.59% recovered within two candles.

These results showed that an immediate recovery was far from guaranteed. Even when recovery probabilities improved, average price movements often remained negative.

This suggested that a higher probability of a bullish candle did not necessarily mean that the market would recover enough to make a trade profitable.

### Phase 4: Automated Trading Strategy Backtesting

Finally, I implemented an Expert Advisor in MQL5 and used the MetaTrader 5 Strategy Tester to evaluate actual trading performance.

The entry condition was based on detecting a specified number of consecutive completed red candles. The trade was opened at the beginning of the following candle.

I tested streak thresholds from 2 to 10 and compared two exit approaches.

**Rule A: Recovery-based exit**

- Exit if the first candle after entry closes green.
- If the first candle closes red or doji, allow additional time for recovery.
- Exit if a subsequent candle closes at or above the entry price.
- Otherwise, close after the configured recovery period.

**Rule B: Fixed holding-period exit**

- Hold the position for a predefined maximum number of candles.
- Close earlier if a take-profit or stop-loss level is reached.

The backtesting process evaluated 110 configurations across the three instruments, multiple timeframes, streak thresholds, and both exit rules.

Performance was evaluated using:

- Number of trades.
- Win rate.
- Average winning trade.
- Average losing trade.
- Profit factor.
- Net profit.
- Expectancy.
- Maximum drawdown.

Profit factor was calculated as total gross profits divided by the absolute value of total gross losses.

Expectancy measured the average monetary result per trade.

---

## 4. Results

### Statistical Findings

The conditional probability analysis identified several configurations where the probability of a green candle was meaningfully higher than the baseline.

Gold showed particularly interesting results. For example, six consecutive red candles on M20 increased the probability of the next candle closing green by approximately 6.15 percentage points.

However, these observations did not establish a sufficiently reliable trading edge.

### Backtesting Findings

The automated backtests produced a clear result:

| Result | Configurations |
|---|---:|
| Total tested | 110 |
| Profitable | 0 |
| Unprofitable | 110 |

Every tested configuration produced negative expectancy and a profit factor below 1.

The best-performing configuration was:

| Metric | Result |
|---|---:|
| Instrument | SPX500 |
| Timeframe | M15 |
| Streak threshold | 3 red candles |
| Exit rule | Rule B |
| Number of trades | 6,367 |
| Win rate | 47.95% |
| Average winning trade | +0.5253 |
| Average losing trade | -0.5517 |
| Profit factor | 0.8865 |
| Expectancy per trade | -0.0323 |
| Net profit | -205.39 |

Even the strongest configuration lost money.

Its profit factor of 0.8865 means that it generated approximately 0.89 units of gross profit for every 1 unit of gross losses.

Its negative expectancy indicated an average loss of approximately 0.0323 account-currency units per trade.

The results demonstrated that the observed statistical tendencies were insufficient to produce a profitable strategy under the tested entry and exit conditions.

---

## 5. Conclusion

The original hypothesis was that consecutive bearish candles might create a short-term reversal opportunity.

The analysis produced mixed findings.

On one hand, several instrument and timeframe combinations showed an increased probability of a bullish candle following a bearish streak. Some configurations had increases of more than four percentage points compared with their respective baselines.

On the other hand, the recovery analysis showed that an immediate recovery to the original entry price was considerably less common. More importantly, the actual trading simulations failed to produce positive expectancy.

**None of the 110 tested configurations was profitable.**

The main conclusion is that identifying a statistical tendency does not automatically translate into a tradable market edge. The direction of the next candle, the magnitude of price movements, the exit strategy, and trading costs all influence the final outcome.

Based on these findings, I decided not to continue optimizing this particular strategy. Further parameter tuning would risk overfitting the historical data without a convincing reason to expect improved out-of-sample performance.

This project does not prove that every possible reversal strategy based on consecutive bearish candles is unprofitable. It demonstrates that the specific hypothesis, entry conditions, and exit approaches examined here did not produce a profitable strategy in the tested configurations.

---

## 6. Tools and Technologies

- **Python:** Data processing, statistical analysis, backtest result aggregation, and performance evaluation.
- **Pandas and NumPy:** Data manipulation and numerical calculations.
- **MetaTrader 5:** Historical market data and automated strategy testing.
- **MQL5:** Development of the Expert Advisor used for automated backtesting.
- **Jupyter Notebook:** Exploratory analysis and research documentation.

---

## 7. AI Assistance and Project Ownership

The original research idea, hypothesis, and direction of this project were my own.

I used AI assistance during development, primarily to help write and debug portions of the Python and MQL5 code, explain technical concepts, and organize parts of the analysis.

The research questions, decisions about what to investigate, evaluation of the findings, and final conclusions were developed as part of my own research process.

AI was used as a development aid, not as a substitute for the research itself.

---

## 8. Limitations

Several limitations should be considered when interpreting these findings:

- The results are specific to the instruments, historical periods, timeframes, entry conditions, and exit rules tested.
- The conditional probability analysis is descriptive and does not, by itself, establish statistical significance.
- Consecutive bearish patterns can overlap, meaning observations are not necessarily statistically independent.
- Testing many combinations introduces a multiple-comparisons problem, increasing the possibility of finding apparently interesting patterns by chance.
- Historical backtest results do not guarantee future performance.
- The results should not be interpreted as proof that all reversal-based strategies are ineffective.

The purpose of the project was to evaluate a specific trading hypothesis objectively, including the possibility that the hypothesis would be rejected.

**Final takeaway:** A pattern can have predictive information without providing a profitable trading opportunity.
