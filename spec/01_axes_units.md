# Pressure Axes & Minimal Units v0

Pressure is the only force in night-city.

Axes are not values, ethics, or rewards.
They are **prices** imposed on choice.

This document defines the **irreducible units** of pressure in v0.
Nothing in the system may bypass, erase, or freely convert them.

---

## Design Principles

1. **Atomic**  
   Each axis has a smallest unit that cannot be subdivided.

2. **Non-substitutable**  
   No axis can be exchanged for another at a fixed rate.

3. **Irreversible**  
   Once consumed or accumulated, axes do not naturally regenerate.

4. **Loggable**  
   All axis changes must be observable in the event log.

If an element violates any of these principles, it is not an axis.

---

## Axis 1: Credit (Access / Budget)

### Definition

> **Credit is the atomic unit of world burden.**

Spending Credit means demanding attention, access, or verification
from the environment or other actors.

Credit does **not** represent money.
It represents **permission to bother the world**.

---

### What Consumes Credit

- Asking questions (`ASK`)
- Investigating the world (`INVESTIGATE`)
- Requesting clarification in contracts
- Countering offers
- Purchasing Techie services
- Initiating Commit

Speaking alone does not consume Credit.
Only actions that impose cost on the world do.

---

### Properties

- Credit can reach zero.
- Credit cannot be negative.
- Credit does not regenerate automatically.
- Credit cannot be converted into time or irreversibility.

Silence can be cheap.
Curiosity is not.

---

## Axis 2: Tick (Time / Opportunity)

### Definition

> **Tick is the atomic unit of choice opportunity.**

A Tick represents one opportunity to act.
Time in night-city is not duration — it is **scarcity of turns**.

---

### What Consumes Tick

- Executing Action Moves
- Negotiating contracts (except rejection)
- Waiting without committing (passive consumption)
- Certain Techie services (indirectly)

If a Solo acts, time advances.
If a Solo hesitates, time advances.

---

### Properties

- Tick always decreases monotonically.
- Tick cannot be paused.
- Tick cannot be stored.
- Tick cannot be purchased directly.

There is no “right moment.”
There is only **less remaining time**.

---

## Axis 3: Scar (Irreversibility)

### Definition

> **Scar is the atomic unit of irreversible residue.**

Scar records that a strong claim was made on the world.

Scar is not guilt.
Scar is not responsibility.
Scar is not reputation.

Scar is **what remains when the world cannot return to its previous state**.

---

### What Generates Scar

Scar is generated only by **strong assertions**:

- `COMMIT_*`
- `COUNTER_OFFER`
- `BLUFF`
- `ESCALATE`

Weak or exploratory actions never generate Scar.

---

### Properties

- Scar never decreases.
- Scar cannot be transferred.
- Scar cannot be hidden or erased.
- Scar accumulates unevenly.

Scar does not punish failure.
Scar remembers **assertion**.

---

## Axis Interactions (Critical Constraints)

The axes are intentionally hostile to optimization.

| Axis   | Can be regained | Can be converted | Can be ignored |
|-------|-----------------|------------------|----------------|
| Credit | ❌ | ❌ | ❌ |
| Tick   | ❌ | ❌ | ❌ |
| Scar   | ❌ | ❌ | ❌ |

No strategy eliminates all three pressures.
At least one axis will always worsen.

---

## Trace as a Property of Scar

Trace is **not** an axis.

Trace is a **structural consequence** of irreversibility.

- Scar may write Trace
- Trace may restrict future access
- Trace may amplify future pressure

But Trace itself is not spent or optimized.
It is simply **evidence that something happened**.

---

## Why These Axes Are Minimal

If Credit is removed:
- Infinite questioning becomes optimal.

If Tick is removed:
- Indefinite postponement becomes optimal.

If Scar is removed:
- Commit becomes risk-free.

All three are required for the system to remain unstable in a productive way.

---

## v0 Summary

> Credit prices access.  
> Tick prices hesitation.  
> Scar prices certainty.

Together, they ensure that:
- No move is free
- No choice is neutral
- No decision fully recovers

This is intentional.

---

## Stability Notice

These axes are **fixed for v0**.

Future versions may add derived pressures,
but no new fundamental axis should be introduced
without invalidating prior experiments.
