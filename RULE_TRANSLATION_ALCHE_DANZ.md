# alche-danz.pdf → Rule Translation Sheet (Initial)

## Scope
Primary source: `alche-danz.pdf` (image-heavy, 33 pages).

This sheet converts repeated visual motifs and labels into codable, Pine-friendly rules for XAUUSD.

## Terms observed in PDF labels
- BOS, CHOCH, IDM
- KEY LEVEL, HTF KEY LEVEL, HIGH TF KEY LEVEL H4
- LIQUIDITY, HIDDEN LIQ, LIQ SWEEP, LSV
- ORDER BLOCK, VALID ORDER BLOCK, FAILED (no previous sweep)
- RBS, SBR, SUPPORT, RESISTANCE, SNR
- CRT, CE, DAY CE, OPEN.CLOSE, 50%
- QML, QMT/Qmt
- TRENDLINE, TAP 1, TAP 2
- ASIA RANGE, Q1/Q2/Q3/Q4, QUARTERLY THEORY, SMT
- Process labels: TRADE AFTER IDM, KEY LEVEL USE ONLY HTF, USE 2 TIME KEY LEVEL

## Core codable rules

1. **Swing engine**
   - Use `ta.pivothigh/ta.pivotlow` with configurable left/right bars.
   - Track internal and external swings.

2. **BOS**
   - Bullish BOS: close above protected external swing high.
   - Bearish BOS: close below protected external swing low.

3. **CHOCH**
   - First break against active structure bias.
   - Requires confirmed close beyond protected opposite swing.

4. **IDM (inducement)**
   - Mark internal swing prior to directional expansion.
   - IDM event occurs when that internal liquidity is swept before continuation/reversal trigger.

5. **Liquidity pools & sweeps**
   - Pool: 2+ near-equal highs/lows within tolerance.
   - Sweep: wick/price breaches pool then closes back inside (same/next bars).

6. **HTF key levels**
   - Pull H4/D1 levels via `request.security`.
   - Persist until decisive invalidation.

7. **Trendline logic**
   - Build from pivots.
   - Minimum two touches (Tap1/Tap2) before valid interaction.
   - Break/retest states become confirmation layer.

8. **RBS/SBR**
   - Role-flip logic after break + retest + rejection behavior.

9. **Order block (OB)**
   - Last opposite candle before displacement that causes BOS.
   - Zone style configurable (body/wick).

10. **OB validity filter (explicit PDF behavior)**
    - OB is valid only if prior liquidity sweep exists before mitigation.
    - If no prior sweep, flag OB as weak/failed.

11. **CRT/CE/Open.Close**
    - CRT range: high, low, midpoint CE.
    - Open.Close lines used as auxiliary POI lines.
    - Midpoint/50% acts as reaction/checkpoint.

12. **QM/QML/QMT layer**
    - Pattern-based reversal POI near structure transitions.
    - Require structure confirmation (CHOCH/BOS) to avoid over-triggering.

13. **Session/time-context**
    - Asia range box.
    - Optional Q1-Q4 segmentation.
    - Optional SMT divergence as confirmation-only filter.

14. **Sequence gate (explicit PDF text)**
    - `Trend bias -> sweep/IDM -> structure confirmation -> POI touch -> trigger`
    - Hard gate: **trade after IDM**.

## Assumptions (explicit)
- `LSV` treated as liquidity-sweep marker.
- `CRT` treated as range-based framework with CE midpoint.
- `QML/QMT` treated as Quasimodo-style levels.
- Quarterly model interpreted as intra-session/intraday quarter segmentation.

## Confidence note
- High confidence: BOS/CHOCH/IDM sequencing, liquidity sweep, OB-validity condition.
- Medium confidence: CRT exact formalism, QML/QMT exact pattern shape, LSV acronym expansion.

## Deterministic defaults for first coding pass
- BOS/CHOCH confirmation: close-based only.
- Sweep reclaim window: default `N = 2` bars (per timeframe configurable).
- IDM validity window: default `M = 20` bars after sweep (configurable).
- Event expiry defaults:
  - M5: 80 bars
  - M15: 60 bars
  - M30: 40 bars
  - H1: 30 bars
- If HTF gate conflicts with LTF trigger, do not emit entry signal (context-only label).
