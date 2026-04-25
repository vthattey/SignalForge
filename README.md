# SignalForge v5.0 — ML Adaptive Signal Engine + Volume Intelligence

## What Is It?

SignalForge v5.0 is a TradingView Pine Script (v6) indicator that generates **BUY** and **SELL** signals by combining seven independent trading strategies, weighting them with a machine-learning engine that adapts in real time, and filtering the output through a multi-layered signal gate. It also detects 12 candlestick and chart patterns and overlays them on the chart.

The headline feature of v5 is the **Volume Intelligence Engine** — an ML-powered buy/sell pressure classifier that tracks cumulative delta, detects regime shifts (accumulation vs. distribution), and fires alerts when volume behavior changes.

---

## How It Works — High-Level Flow

The script follows a five-stage pipeline on every bar:

1. **Score** — Each of the 7 strategies independently produces a score from -1.0 (strong bearish) to +1.0 (strong bullish).
2. **Weigh** — The ML engine tracks how accurate each strategy has been over a rolling lookback window, then adjusts its weight up or down using a configurable learning rate.
3. **Combine** — All 7 weighted scores are summed into a single composite score, normalized to -1.0 to +1.0.
4. **Gate** — A signal only fires if three conditions are met simultaneously: the composite exceeds an adaptive threshold, enough strategies agree on direction (e.g., 4 of 7), and enough bars have passed since the last signal.
5. **Display** — BUY/SELL arrows, candlestick pattern labels, regime shift labels, and an optional dashboard table are drawn on the chart.

---

## The 7 Strategies

### 1. RSI (Relative Strength Index)

Calculates a 9-period RSI and converts it to a directional score. Oversold readings (below 30) produce bullish scores; overbought readings (above 70) produce bearish scores. The score is boosted when RSI crosses back out of extreme zones and when RSI acceleration (rate of change) is high.

### 2. Volume (OBV-Based)

Uses On-Balance Volume (OBV) and its moving average to detect whether volume momentum is bullish or bearish. Volume spikes (when current volume exceeds the moving average by a configurable multiplier) amplify the score. High-ratio spikes on up-close bars push the score strongly bullish, and vice versa.

### 3. VWAP (Volume Weighted Average Price)

Measures how far the current price is from VWAP, normalized by a standard deviation band. When price is below VWAP it generates a bullish mean-reversion score; when above, a bearish one. A **momentum override** can flip the logic: if price crosses VWAP with strong volume, the score switches from mean-reversion to trend-following mode.

### 4. EMA Trend (Exponential Moving Average Crossover)

Uses a fast EMA (default 9) and slow EMA (default 21). The spread between them, normalized by ATR, forms the base score. Crossover events add a bonus. When price is above both EMAs the score gets an additional bullish nudge; when below both, a bearish nudge.

### 5. MACD (Moving Average Convergence Divergence)

Computes the standard MACD histogram (12/26/9 defaults), normalizes it by ATR, and converts to a score. Signal line crossovers, zero-line crossovers, and growing histogram bars each contribute additional score adjustments.

### 6. Bollinger Bands

Measures where price sits within the bands and converts band position to a score. A **squeeze detection** layer amplifies signals when bandwidth contracts below 75% of its 50-bar average. Band walks (consecutive closes outside the bands) flip the score from mean-reversion to trend-following. Lower band bounces and upper band rejections add extra score.

### 7. Volume Intelligence (New in v5)

This is the most complex strategy, built from five sub-components combined into a single score with internal weights:

- **Regime Direction (35%)** — Classifies the market as Accumulation (+1), Distribution (-1), or Neutral (0) using five confirming signals: cumulative delta trend, delta momentum, volume confirmation on up/down bars, consecutive delta bar streaks, and OBV direction. At least 3 of 5 must agree for a regime to be declared.

- **Delta Momentum (25%)** — The current bar's raw delta (estimated buy volume minus sell volume), normalized by its standard deviation, provides a real-time momentum reading.

- **Cumulative Delta Slope (20%)** — The rate of change of the cumulative delta's EMA gives a trend persistence measure. Rising slope means sustained buying; falling slope means sustained selling.

- **Z-Score Anomaly Boost (10%)** — When the current bar's delta is more than 1.5 standard deviations from its mean, an anomaly flag fires, adding a fixed boost to the score in the direction of the spike.

- **Regime Shift Event (10%)** — On the specific bar where a confirmed regime change occurs (e.g., accumulation switches to distribution), a one-time directional bonus is applied.

**Data Source Hierarchy:** The engine is designed to use TradingView's `request.footprint()` for real bid/ask volume data (requires Premium/Ultimate plan). When footprint data is unavailable, it falls back to an intrabar estimation method that uses close position within the bar range to approximate buy vs. sell volume, combined with OBV as a directional tiebreaker.

---

## The ML Adaptive Weight Engine

The machine-learning layer operates as a rolling accuracy tracker and weight adjuster:

1. **History Storage** — On every bar, each strategy's score and the closing price are pushed into arrays, maintaining a rolling window (default 20 bars + outcome offset).

2. **Accuracy Calculation** — For each strategy, the engine looks back through history and checks: when this strategy was bullish (score > 0.1), did price actually go up N bars later? When bearish (score < -0.1), did price go down? The hit rate becomes that strategy's accuracy percentage.

3. **Weight Adjustment** — Each strategy's weight is nudged by `(accuracy - 0.5) × learning_rate`. Strategies performing above 50% get heavier; those below 50% get lighter. Weights are clamped between 0.05 and 0.60 to prevent any single strategy from dominating or being zeroed out.

4. **Normalization** — All 7 weights are divided by their sum so they always total 100%, ensuring the composite score stays bounded.

This means the indicator **self-tunes over time**: if RSI is performing well in the current market regime but MACD is lagging, RSI's influence automatically grows while MACD's shrinks — without user intervention.

---

## The Signal Gate

A signal must pass three independent filters to fire:

1. **Threshold Gate** — The composite score must exceed an adaptive threshold. The threshold adjusts based on volatility: in high-volatility regimes (ATR above its 50-bar average) the threshold tightens slightly; in low-volatility regimes it loosens. This reduces false signals during choppy markets.

2. **Agreement Gate** — A minimum number of strategies (default 4 out of 7) must independently agree on the direction. This prevents signals driven by a single dominant strategy.

3. **Cooldown Gate** — A configurable minimum number of bars (default 7) must pass between signals. This prevents signal clustering during rapidly oscillating composite scores.

---

## Pattern Detection (12 Patterns)

The script identifies 12 candlestick and chart patterns, labeling them directly on the chart:

**Bullish Patterns:** Hammer, Bullish Engulfing, Morning Star, Three White Soldiers, Double Bottom, Bull Flag

**Bearish Patterns:** Shooting Star, Bearish Engulfing, Evening Star, Three Black Crows, Double Top, Bear Flag

Each pattern uses multi-bar lookback logic with conditions for body size, shadow ratios, prior trend context, and confirmation bars. Pattern labels are independent of the composite signal system — they serve as supplementary visual context.

---

## Chart Visuals

The indicator renders the following overlays on the chart:

- **VWAP line** with upper and lower deviation bands
- **Fast and Slow EMA** lines
- **Bollinger Bands** (upper, lower, and midline)
- **BUY/SELL signal arrows** with composite score and agreement count
- **Candlestick pattern labels** (color-coded bullish/bearish)
- **Regime shift labels** ("SELL→BUY" / "BUY→SELL" transitions)
- **Anomaly spike labels** showing Z-score values
- **Bar coloring** tinted based on composite score strength

---

## Dashboard

An optional on-chart table (top-right corner) displays real-time metrics across 12 rows:

- Per-strategy row showing current score, rolling accuracy %, and normalized weight %
- Volume Intelligence detail section showing regime state, delta Z-score, buy pressure %, consecutive bar streaks, and volatility regime
- Composite score with adaptive threshold
- Strategy agreement count (e.g., "5/7")
- Current signal state (BUY / SELL / HOLD) with bars since last signal
- ML engine status and learning rate

---

## Alerts

The script registers six alert conditions:

| Alert | Trigger |
|---|---|
| SignalForge BUY | Gated buy signal fires |
| SignalForge SELL | Gated sell signal fires |
| Vol: Buy→Sell Shift | Volume regime changes from accumulation to distribution |
| Vol: Sell→Buy Shift | Volume regime changes from distribution to accumulation |
| Vol: Anomaly Buy Spike | Delta Z-score exceeds threshold (bullish) |
| Vol: Anomaly Sell Spike | Delta Z-score exceeds threshold (bearish) |

The anomaly alerts also fire dynamic `alert()` calls that include the specific Z-score value in the message.

---

## Configurable Parameters Summary

| Group | Key Parameters |
|---|---|
| RSI | Length, overbought/oversold levels, mid-range multiplier, base weight |
| Volume | MA length, spike multiplier, base weight |
| VWAP | Deviation band multiplier, momentum override toggle, base weight |
| EMA Trend | Fast/slow lengths, base weight |
| MACD | Fast/slow/signal lengths, base weight |
| Bollinger Bands | Length, std dev multiplier, base weight |
| Volume Intelligence | Footprint toggle, tick size, value area %, delta smoothing, cumulative delta lookback, regime detection length, Z-score threshold, base weight |
| ML Engine | Accuracy lookback, learning rate, outcome check bars, enable/disable |
| Signal Gate | Composite threshold, min bars between signals, min strategy agreement, adaptive threshold toggle |
| Pattern Detection | Show/hide, lookback bars, label size |
| Display | Dashboard toggle, signal labels toggle, regime shift labels toggle |

---

## Technical Requirements

- **TradingView Pine Script v6**
- **Overlay mode** — renders directly on the price chart
- **Max bars back:** 500
- **Max labels:** 500
- **Footprint data:** Optional (requires Premium/Ultimate plan); falls back to estimation on all plans
