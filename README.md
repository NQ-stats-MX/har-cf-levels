# HAR-CF Levels v2.6 (Session-Native)

**A self-contained, zero-lookahead, self-auditing volatility and order-flow geometry engine for TradingView (Pine Script v6).**

`HAR-CF Levels v2.6` maps where price is statistically likely to travel—and exhaust—during a trading session. Unlike conventional indicators that try to predict *direction* or wrap moving averages in symmetric bell-curve bands, HAR-CF models **multi-horizon volatility clustering**, **asymmetric downside leverage**, **skew and fat tails**, and **live session order flow**—then grades its own out-of-sample accuracy live on your chart.

It requires **zero external options-IV feeds** (such as VIX or VXN) and works natively across CME futures (`NQ`, `ES`, `GC`, `CL`), equities, crypto, and FX.

> **Mathematical & Statistical Specification:** All equations, estimators, numerical approximations, and proofs are documented separately in **`har_cf_v2_6_math_spec.pdf`** in this repository.

## Table of Contents

1. [The Philosophy: Why This Exists](#1-the-philosophy-why-this-exists)

2. [How the Engine Works (Plain English)](#2-how-the-engine-works-plain-english)

3. [Complete Settings & Knobs Reference](#3-complete-settings--knobs-reference)

4. [Reading the Canonical Lab Telemetry HUD](#4-reading-the-canonical-lab-telemetry-hud)

5. [Practical Application & Execution Playbook](#5-practical-application--execution-playbook)

6. [Limitations & Guardrails](#6-limitations--guardrails)

7. [Installation](#7-installation)

## 1. The Philosophy: Why This Exists

Most retail statistical indicators fail on live tape for four structural reasons:

1. **They predict direction:** Intraday directional returns are largely noise. **Volatility clustering**, however, is one of the strongest, most persistent statistical regularities in financial markets.

2. **They price closes, not path touches:** Standard deviation bands estimate where a bar might *close*. Traders care about whether the session high or low will *tag* a price before the bell.

3. **They smear regimes together:** A generic rolling intraday lookback mixes quiet overnight sessions (e.g., Asia) with chaotic cash opens (e.g., NY AM), distorting both.

4. **They never audit themselves:** Without an out-of-sample hit-rate tracker, you never know if a "95% band" is actually holding 95% of the time or silently failing.

`HAR-CF Levels v2.6` solves all four by combining **two independent coordinate systems** on one clean chart:

* **Pre-Session Physics (Static):** Multi-horizon HAR volatility + Cornish-Fisher touch-probability rails locked at the session open.

* **Live Order Flow (Dynamic):** Session-Anchored VWAP + Stdev Bands, Prior Same-Session KDE-POC, and live High/Low Range Budget Exhaustion Caps.

When a static pre-session probability rail intersects a live volume-weighted dispersion band, two completely independent processes are agreeing on the exact same price.

## 2. How the Engine Works (Plain English)

* **Timeframe-Invariant & Zero-Lookahead:** Levels remain identical across `1m`, `3m`, `5m`, and `15m` charts. The model reconstructs strictly completed historical sessions on canonical higher-timeframe feeds (`Daily` for Full Day; `30m` for all 8 intraday presets)—so levels never repaint or drift mid-session.

* **Dual Volatility Engines:** `Full Day` uses Yang-Zhang (capturing overnight gaps + intraday range). All 8 intraday presets use session-native Rogers-Satchell + Open-to-Close variance anchored strictly to each session's open.

* **Multi-Horizon Cascade & Log-HAR:** Blends short (`5`), medium (`21`), and long (`63`) session horizons. With **Log-HAR** enabled (default), blending happens in log-space so a single CPI/FOMC shock doesn't bloat your levels for days.

* **Asymmetric Downside Leverage (HAR-RSV):** Automatically tilts the fast volatility component higher after selloffs, reflecting the fact that downside shocks cluster harder than upside grinds.

* **Self-Healing Calibration:** Continuously compares historical excursions against the uncalibrated forecast and gently shrinks the scale factor toward reality—so the model automatically adapts to NQ, Gold, Crypto, or FX.

* **Fat-Tail & Skew Warping:** Converts custom touch probabilities into asymmetric price rails using rolling skewness and excess kurtosis, protected by strict monotonicity guards.

* **Order-Flow Attractors & Confluence Circles:** Plots the prior same-session Gaussian-smoothed liquidity mode (**Prior KDE-POC**), numerically stable **Session VWAP** with customizable Stdev Bands, dynamic **Range Budget Exhaustion Caps** anchored to live session extremes, and confirmed-bar **Confluence Circles** where outer HAR-CF rails intersect VWAP Bands.

## 3. Complete Settings & Knobs Reference

### 1. Session Preset

| Setting | Default | What It Does | 
| ----- | ----- | ----- | 
| **Session Preset** | `Full Day (Daily)` | Selects the volatility & drawing engine. `Full Day` runs Daily Yang-Zhang; the 8 intraday presets (`NY AM`, `NY Lunch`, `NY PM`, `NY RTH`, `Globex`, `Asia`, `Midnight to Close`, `Custom`) run 30m session-native Rogers-Satchell + OC. | 
| **Custom Session** | `0930-1200` | Defines the `HHMM-HHMM` window when `Session Preset` is set to `Custom`. | 
| **Session Timezone** | `America/New_York` | Timezone used to align intraday session clocks (`New_York`, `Chicago`, `London`, `Tokyo`, `UTC`). | 

### 2. HAR-YZ & Cornish-Fisher Model

| Setting | Default | What It Does | 
| ----- | ----- | ----- | 
| **HAR Fast / Med / Slow Windows** | `5` / `21` / `63` | Lookback horizons (in sessions) for the 3-tier volatility cascade (roughly 1 week, 1 month, 1 quarter). | 
| **Weights: Fast / Med / Slow** | `0.35` / `0.40` / `0.25` | Relative weights for blending the three horizons (auto-normalized). | 
| **Skew / Kurtosis / Calibration Lookback** | `126` | Rolling window (in sessions) for higher moments, Range Budget, Self-Healing Calibration, and `EMP CAL` grading. | 
| **Daily Anchor (Full Day only)** | `Prior Close` | Anchors `Full Day` levels to either `Prior Close` (includes overnight gap) or `Session Open`. Intraday presets always anchor to `Session Open`. | 
| **Use Log-HAR Variance Cascade** | `true` | Blends variance in log-space for outlier immunity against single-session macro shocks. | 
| **Apply Cornish-Fisher Warp** | `true` | Warps touch levels asymmetrically using rolling skew and excess kurtosis. Turn off for pure Gaussian levels. | 
| **Apply Asymmetric HAR-RSV** | `true` | Enables downside semi-variance leverage on the Fast HAR component. | 
| **Self-Healing Calibration** | `true` | Enables causal shrinkage so `EMP CAL` tracks your target touch percentages across any asset. | 

### 3. Custom Touch Probability Levels (%)

| Setting | Default | What It Does | 
| ----- | ----- | ----- | 
| **Level 1–4 Touch %** | `50%` / `20%` / `5%` / `1%` | Toggle and customize any 4 touch probabilities (`0.1%` to `95%`). *Pro Tip:* Many traders also run Fibonacci touch ladders (`78.6%` / `61.8%` / `38.2%` / `23.6%`) for denser intraday rotation mapping. | 

### 4. Structural Attractors & Display

| Setting | Default | What It Does | 
| ----- | ----- | ----- | 
| **Keep drawings for last N sessions** | `3` | Caps historical line objects to keep charts fast and clean (respects TradingView's 500-line limit). | 
| **Show Range Budget Exhaustion Caps** | `true` (`Median`) | Plots the dynamic amber Upper/Lower exhaustion caps anchored to live Session Low/High. Choose `Median` (outlier-resistant) or `Mean`. | 
| **Show Prior Session KDE-POC** | `true` | Plots the prior same-session Gaussian-smoothed liquidity mode as a dashed steel-blue rail. | 
| **Show Live Session VWAP** | `true` | Plots the session-anchored VWAP line. | 
| **Show HAR-CF × VWAP Confluence Circles** | `true` | Plots confirmed-bar circle markers where outer HAR-CF levels (`L2`–`L4`) intersect active VWAP Stdev Bands. | 
| **Show Level Labels** | `true` | Displays right-edge price and probability labels for the active session. | 
| **Extend active session lines (bars)** | `16` | Projects active session rails forward to the right of the current candle. | 

### 5. VWAP Stdev Bands & 6. Canonical Lab Theme / HUD

| Setting | Default | What It Does | 
| ----- | ----- | ----- | 
| **Band 1 / 2 / 3 StdDev Mult** | `1.236` / `1.618` / `2.618` | Toggles, standard-deviation multipliers, and colors for the 3 session VWAP bands. | 
| **Theme** | `Canonical Light` | Switches the entire palette (lines, circles, HUD) between `Canonical Light` and `Canonical Dark`. | 
| **Show Quant Telemetry HUD** | `true` | Toggles the compact monospace telemetry table (`Top Right`, `Top Left`, `Bottom Right`, `Bottom Left`; `Tiny`/`Small`/`Normal`). | 

## 4. Reading the Canonical Lab Telemetry HUD

```
┌────────────────────────────────────────────────────────────────┐
│ HAR-CF [NY AM] · MNQ1! · EQUILIBRIUM (RVR 1.04)                │ ← Row 0: Regime Header
│ 1σ HAR: 142.50 (0.68%) · Rem 1σ: ±98.25 (48%)                  │ ← Row 1: Full vs. Remaining 1σ
│ Skew -0.21 · Kurt +0.84 [CF·RSV·LOG·×0.96]                     │ ← Row 2: Moments & Active Flags
├──────────────┬──────────────┬──────────────┬───────────────────┤
│ TOUCH PROB   │ UP           │ DOWN         │ EMP CAL           │ ← Row 3: Grid Header
│ 50% L1       │ 21145.50 ✓   │ 20952.25     │ 49.2%             │ ← Row 4: L1 (✓ = hit live)
│ 20% L2       │ 21238.00     │ 20856.75     │ 20.8%             │ ← Row 5: L2
│ 5% L3        │ 21348.25     │ 20739.50     │ 4.8%              │ ← Row 6: L3
│ 1% L4        │ 21462.00     │ 20618.00     │ 1.2%              │ ← Row 7: L4
│ BUDGET (MED) │ 21290.50     │ 20885.00     │ 51.4% in          │ ← Row 8: Dynamic Exhaustion Caps
├──────────────┴──────────────┴──────────────┴───────────────────┤
│ Range Used: 165.25 (62%) · Gas Left: 101.25 (38%)              │ ← Row 9: Gas Tank Telemetry
│ Live Z: +0.74σ · Touch p: 45.9%                                │ ← Row 10: Live Price Z-Score
│ Prior KDE-POC: 21012.50 · VWAP: 21088.75 (+0.92σ)              │ ← Row 11: Order-Flow Anchors
└────────────────────────────────────────────────────────────────┘

```

* **Row 0 — RVR Regime:**

  * `COMPRESSED` (`RVR < 0.80`): Coiled spring; recent volatility is well below the 63-session baseline.

  * `EQUILIBRIUM` (`0.80–1.25`): Balanced, normal volatility clustering.

  * `EXPANSION` (`RVR > 1.25`): Elevated volatility & shock clustering.

* **Row 1 — `1σ HAR` & `Rem 1σ`:** Your full-session 1-sigma expected move and how much statistical reach remains before the session bell.

* **Row 2 — Active Flags:** Confirms active modules (`CF`, `RSV`, `LOG`) and the live Self-Healing Calibration multiplier (e.g., `×0.96`).

* **Rows 4–7 — `EMP CAL` (The Polygraph):** Out-of-sample rolling hit rate over the last `momLen` sessions. If `20% L2` shows `20.8%`, the model is calibrated. A `✓` highlights levels already tagged in the current session.

* **Rows 8–9 — Range Budget & Gas Tank:** Shows the live Upper/Lower exhaustion cap prices, the historical `% in` containment rate, and exact points/percentage of session range used vs. **Gas Left** (turns amber at 80%+ used and crimson `EXHAUSTED` at 100%+).

## 5. Practical Application & Execution Playbook

**Core Rule:** Never trade a static HAR-CF line in isolation. Trade the **intersections** between static probability rails (`L1`–`L4`), dynamic order flow (`VWAP` + Stdev Bands), and prior liquidity (`Prior KDE-POC`), filtered by **RVR Regime** and **Remaining Budget**.

### Pre-Session 15-Second Checklist

1. **Lock the Session Preset:** Match the preset to the exact window you are trading (`NY AM`, `NY RTH`, `Asia`, etc.). Never switch mid-session.

2. **Audit `EMP CAL`:** Verify that `EMP CAL` tracks within \~3–4% of your target touch rates.

3. **Read the RVR Header:** Establish your directional/fade posture before the bell.

4. **Check the Macro Calendar:** Stand down through scheduled binary releases (CPI, FOMC, NFP, earnings) until post-release VWAP structure forms.

### Regime Permission Matrix

| HUD Header (RVR) | Market Physics | Primary Posture | Fade Permission | 
| ----- | ----- | ----- | ----- | 
| **COMPRESSED** (`< 0.80`) | Coiled spring | **Breakout / Expansion** | Avoid fading `L1` or first `L2` tag; wait for `L3` or a failed breakout back inside `L1`. | 
| **EQUILIBRIUM** (`0.80–1.25`) | Balanced rotation | **Two-Way Rotation** | Full green light on **Setup A** at `L2` / `L3` confluence circles. | 
| **EXPANSION** (`> 1.25`) | Shock clustering | **Trend / Continuation** | **No fades at `L1`/`L2`.** Only fade `L3`/`L4` confluence circles after a confirmed reclaim. | 

### Two Core Setups

* **Setup A — Confluence Mean-Reversion (Primary Edge):**

  * *Context:* `EQUILIBRIUM` (or `EXPANSION` at `L3`/`L4` only), ideally with `Range Used ≥ 80%` or price tagging a **Budget Exhaustion Cap**.

  * *Trigger:* A confirmed **HAR-CF × VWAP Confluence Circle** prints at `L2`, `L3`, or `L4`, followed by a confirmed candle closing back *inside* the HAR-CF rail or VWAP Band (`1.618` / `2.618`).

  * *Invalidation:* Clean bar close beyond the sweep extreme (or beyond VWAP Band 3 `2.618`).

  * *Targets:* Scale 1 at `L1` or **Session VWAP**; runner toward **Prior KDE-POC** (only if within `Rem 1σ`).

* **Setup B — Regime Breakout & Acceptance (Trend / Coil):**

  * *Context:* `COMPRESSED` breaking out of balance, or `EXPANSION` trending away from the session anchor with plenty of **Gas Left**.

  * *Trigger:* Price accepts beyond `L1` and holds a pullback against **Session VWAP** or **VWAP Band 1 (`1.236`)**.

  * *Invalidation:* Confirmed close back across Session VWAP.

  * *Targets:* Next static HAR-CF rail (`L2` → `L3`), strictly gated by `Rem 1σ` and the **Budget Cap**.

### Non-Negotiable Risk Rules

* **The `Rem 1σ` Gate:** Before entering, check `Rem 1σ` in Row 1. If your profit target requires more than `1.0× Rem 1σ` late in the session, pass or tighten the target—statistical time has run out.

* **One Shot Per Level:** If a confluence circle stops you out and price grinds along VWAP Band 2/3, accept that the tape is trending. Do not re-fade the same tier; step up to the next outer rail.

## 6. Limitations & Guardrails

* **Realized Volatility Is Backward-Looking:** Because HAR-CF is 100% self-contained without options-IV feeds, it cannot know that CPI, FOMC, or earnings is scheduled for 8:30 AM. Treat `L1`/`L2` as speed bumps during scheduled macro prints.

* **TradingView 30m History Cap:** Intraday presets reconstruct sessions on `30m` bars. Depending on your TradingView plan's historical bar limit, very long `momLen` values (e.g., `252+`) may have fewer completed sub-sessions available than Daily mode. The default `126` is calibrated to work cleanly across standard plans.

## 7. Installation

1. Copy the full Pine Script v6 source code from `HAR-CF_Levels_v2.6.pine`.

2. Open **TradingView** → **Pine Editor** → paste the code.

3. Click **Save** and **Add to chart**.

4. Open indicator settings, select your **Session Preset** and **Timezone**, and leave the model defaults untouched while observing `EMP CAL` over live sessions.
