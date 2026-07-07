# SMC Structure Pro

Version: 0.1 Alpha

Author:
- Dhyota Nayaka
- OpenAI ChatGPT

---

# PROJECT PURPOSE

SMC Structure Pro is a custom Smart Money Concept market structure indicator based on a proprietary BOS-IDM validation model.

This indicator does NOT use TradingView pivot functions.

All structures are calculated using a custom Structure Engine.

---

# MARKET STRUCTURE

Two market structures exist:

- Bullish
- Bearish

Only one structure can be active at a time.

---

# BULLISH STRUCTURE

## IDM (Inducement)

Definition

The latest Higher Low (HL) before price creates a new Higher High (HH).

Rules

- Only one IDM is active.
- IDM always moves to the newest HL.
- IDM uses Body Close validation.
- Wick is ignored.
- IDM is displayed using a dashed line.

---

## Internal BOS

Definition

Price breaks the nearest High while the previous IDM has NOT yet been taken using a candle body.

Rules

- Trend remains Bullish.
- External structure does not change.
- IDM moves to the newest HL.
- Internal BOS is displayed using a dashed line.

---

## External BOS

Definition

External BOS is valid only if:

1. Price closes beyond the active IDM using candle BODY.
2. Price later closes beyond the Valid Swing High using candle BODY.

Rules

- Trend remains Bullish.
- Internal BOS history is cleared.
- New Valid Swing Low is created.
- New structure starts.
- External BOS uses a solid line.

---

## Valid Swing High

Definition

A Swing High becomes VALID only after its IDM has been taken using candle BODY.

Rules

- Wick break is ignored.
- Body Close is mandatory.

---

## Valid Swing Low

Definition

Lowest point formed after a valid External BOS.

Rules

- Remains valid until CHOCH.

---

# BEARISH CHOCH

Definition

A Bullish Trend changes into Bearish when a Valid Swing Low is broken using candle BODY.

Rules

- CHOCH uses a solid line.
- Clear every Bullish Structure.
- Initialize Bearish Structure Engine.

---

# DRAWING RULES

External BOS
- Solid Line

Internal BOS
- Dashed Line

IDM
- Dashed Line

CHOCH
- Solid Line

Swing High
- Solid Line

Swing Low
- Solid Line

All lines automatically stop once invalidated.

---

# RESET RULES

Whenever a new External BOS appears:

- Delete previous Internal BOS.
- Delete previous IDM.
- Start a new Bullish Structure.

Whenever CHOCH appears:

- Delete every Bullish object.
- Initialize Bearish Structure.

---

# FUTURE MODULES

- Liquidity Sweep
- Auto Fibonacci
- Entry Engine
- Risk Management
- Session Filter
- Alert System
- MT5 EA Compatibility