# Alchemist ICT MTF POI + Liquidity + IDM (XAUUSD)
## Initial Pine Script Specification Skeleton

## 1) Indicator Metadata
- Name: `Alchemist ICT MTF POI + Liquidity + Inducement Indicator`
- Platform: TradingView Pine Script v5
- Symbol focus: XAUUSD (configurable for others)
- Chart TF support: M5, M15, M30, H1 (with HTF pulls H4/D1)

## 2) Design Goals
- Convert discretionary Alchemist/ICT visual logic into deterministic rules.
- Detect and merge: POI + liquidity + IDM + structure + target bias.
- Keep chart readable with strict clutter controls and configurable modules.

## 3) Module Architecture

### 3.1 Structure Module
- Inputs: pivot lengths, confirmation mode (close/wick), displacement ATR threshold.
- Outputs:
  - swing arrays (internal/external)
  - BOS events (bull/bear)
  - CHOCH events (bull/bear)
  - active market bias state

### 3.2 Liquidity Module
- Detect:
  - equal highs/lows pools (BSL/SSL style)
  - hidden/internal liquidity clusters
  - taken vs untaken liquidity
  - sweep/reclaim events (LSV)
- Output: liquidity objects with score + timestamp + status.

### 3.3 IDM Module
- Track inducement levels from internal swing logic.
- Trigger IDM consumed/swept state.
- Hard sequencing flag: `tradeAllowedAfterIDM`.

### 3.4 POI Module
- Components:
  - HTF key levels (H4/D1)
  - SR / RBS / SBR
  - Order blocks + validity (must have prior sweep)
  - QM/QML/QMT
  - CRT range + CE + Open.Close + 50%
  - Optional fib-zone confluence
- Output: POI zones with type, strength, and invalidation state.

### 3.5 Trendline Module
- Auto trendline from pivots
- Tap count (Tap1/Tap2+)
- Break/retest classification
- Confluence handoff to POI/structure

### 3.6 MTF Merge & Confluence Engine
- Aggregate signals from H1/M30/M15/M5
- Zone overlap/stack detection
- Weighted scoring (example factors):
  - HTF alignment
  - liquidity sweep quality
  - IDM sequence state
  - structure confirmation
  - POI quality
- Output: merged context label object.

### 3.7 Target Engine
- Estimate likely next draw-on-liquidity:
  - nearest untouched opposite-side liquidity
  - higher score for HTF pools
  - downgrade if conflicting HTF bias
- Output: `targetType`, `targetPrice`, `targetTF`, `confidence`.

### 3.8 Visualization Layer
- Minimal overlays by default.
- Toggles per module.
- Label priority stack (highest confidence wins).
- Example merged label format:
  - `H1 Resistance | M30 QM | M15 OC | M5 Support | Target: H1 BSL`

## 4) Data Structures (Skeleton)
- `structState`: swings, BOS/CHOCH states, trend bias.
- `liqState`: pools, sweeps, hidden liq, taken/untaken.
- `idmState`: active levels, consumed flags, recency.
- `poiState`: OB/QM/CRT/SR/key-level objects.
- `confluenceState`: score breakdown + merged summary.
- `targetState`: next likely liquidity target.

## 5) Inputs (Initial)
- Structure: pivot L/R, close-vs-wick confirm, displacement ATR mult.
- Liquidity: equal-level tolerance, sweep lookback, hidden-liq sensitivity.
- IDM: recency window, strict/relaxed mode.
- POI: OB style, QM enable, CRT enable, fib enable.
- MTF: enable TFs, weight per TF.
- Visual: max labels, zone opacity, show/hide modules.

## 6) Signal State Machine (Initial)
1. Determine active bias from structure + HTF key level.
2. Confirm liquidity context (untaken pool + sweep behavior).
3. Require IDM condition (strict gate).
4. Require POI interaction.
5. Require confirmation candle/structure follow-through.
6. Emit context label + target projection.

## 7) Alerts (Initial)
- BOS / CHOCH
- Liquidity sweep detected
- IDM confirmed
- Valid OB touched
- Confluence threshold met
- Target liquidity changed

## 8) Validation Plan (Initial)
- Replay XAUUSD on M5/M15/M30/H1.
- Compare signals vs known visual motifs from `alche-danz.pdf`.
- Track false positives:
  - OB without prior sweep
  - pre-IDM entries
  - over-cluttered labels
- Tune tolerances by timeframe.

## 9) Non-Goals (for this initial skeleton)
- Full automation strategy/position management.
- Broker execution integrations.
- Non-XAU optimization in first pass.

## 10) Next Build Step
- Implement base scaffold file:
  - inputs
  - swing/structure engine
  - liquidity + IDM primitive states
  - initial merged context label prototype

## 11) Event Schema Contract (Implementation Guardrail)
All modules must emit normalized event objects:

`{`
- `id` (string)
- `type` (BOS/CHOCH/IDM/LIQ_SWEEP/OB/QM/CRT/etc)
- `tf` (source timeframe)
- `dir` (bull/bear/neutral)
- `priceA`, `priceB` (level/zone bounds)
- `createdBarIndex`
- `sourceSwingId` (optional)
- `state` (new/active/triggered/invalid/expired)
- `invalidationRule`
- `expiresAfterBars`
`}`

## 12) Confirmation Timing Policy (Anti-Repaint Baseline)
- BOS/CHOCH: **close-confirmed only**.
- Liquidity sweep: wick breach allowed, but reclaim close must occur within `N` bars.
- IDM unlock: valid only if followed by required structure/POI condition within `M` bars.
- All alerts/signals use confirmed bar state; optional preview mode must be explicitly off by default.

## 13) Finite-State Execution Model
`BiasSet -> LiquidityQualified -> IDMUnlocked -> POIArmed -> Triggered`

Reset to earlier state when:
- opposite CHOCH appears,
- HTF bias flips,
- timeout expires,
- core POI invalidates.

## 14) MTF Merge Precedence Rules
- HTF (D1/H4) = directional gate.
- H1 = structural alignment.
- M15/M5 = execution trigger.
- If HTF and LTF conflict: suppress entry signal, keep context label only.
- Tie-break order for conflicting POIs: HTF key level > H1 structure POI > M15 POI > M5 POI.

## 15) Confluence Score Model (Bounded)
- Total score range: 0-100
- Suggested caps:
  - Structure: 30
  - Liquidity context: 25
  - IDM sequencing: 20
  - POI quality: 15
  - HTF alignment: 10
- Confidence bands:
  - High: >= 70
  - Medium: 50-69
  - Low: < 50
