# Breach Translation v0

In night-city, Breach is not failure.
Breach is **termination without world change**.

This document defines how Breach is translated
into future pressure — without blame, penalty, or score.

---

## Core Principle

> **Breach is not judged.  
> Breach is translated.**

Nothing is learned.
Nothing is forgiven.
Nothing is punished.

Only pressure is reshaped.

---

## What Breach Is

A Breach occurs when a Contract ends
without producing a valid Fact.

Breach means:
- time ran out
- commitment was withdrawn
- or an attempted world change was invalid

Breach does not mean:
- incompetence
- poor intent
- wrong choice

It means **the world did not change**.

---

## Breach Conditions (v0 Fixed)

A Contract enters the `BREACHED` state
under exactly one of the following conditions.

---

### B1 — Tick Exhaustion

- Contract is ACTIVE
- Tick reaches zero
- No valid Commit has occurred

**Interpretation**  
Pressure favored delay or over-exploration.

---

### B2 — Explicit Abandonment

- Solo executes an ABANDON action
- Contract ends immediately

**Interpretation**  
Pressure configuration was rejected mid-execution.

---

### B3 — Invalid Commit

- Commit is attempted
- Deliverable specification is not satisfied
- No Fact is produced

**Interpretation**  
Assertion exceeded available understanding.

---

## Immediate Effects of Breach

When Breach occurs:

- Contract state → `BREACHED`
- Breach type is logged
- Episode ends

Nothing else happens immediately.

Specifically:
- No Credit is refunded
- No Tick is restored
- No Scar is added
- No blame is assigned

Breach is quiet.

---

## Where Breach Matters

Breach has **exactly one place** where it matters:

> **Breach is input to the next pressure configuration.**

Breach does not affect the past.
It only biases the future.

---

## Breach Translation Rules (v0)

Fixers (or the World system) translate Breach
into adjustments for the next Episode.

These rules are deterministic and non-cognitive.

---

### Rule T1 — Tick Exhaustion

**Observed Pattern**
- No Commit
- Time fully consumed

**Next Episode Adjustment**
```text
initial_tick   -= 1
initial_credit += 1
````

**Rationale**
Less time, more access.
Delay becomes more expensive.

---

### Rule T2 — Explicit Abandonment

**Observed Pattern**

* Contract voluntarily terminated

**Next Episode Adjustment**

```text
initial_tick   += 1
initial_credit -= 1
```

**Rationale**
More time, less help.
Endurance replaces assistance.

---

### Rule T3 — Invalid Commit

**Observed Pattern**

* Commit attempted but failed

**Next Episode Adjustment**

```text
initial_scar_budget -= 1
```

**Rationale**
Future certainty becomes more costly.
Strong claims narrow.

---

## Why Breach Does Not Generate Scar

Scar marks **assertion**, not outcome.

* Exploration produces no Scar
* Failure produces no Scar
* Breach produces no Scar

Only **claims about the world** generate irreversibility.

This preserves:

* willingness to attempt
* diversity of strategies
* non-punitive failure

---

## Breach vs. Fraud

Breach is legitimate termination.

Fraud occurs when an attempt is made to:

* erase cost
* bypass authority
* falsify trace
* fake a Fact

Fraud is handled outside Breach translation
and results in immediate constraint or isolation.

---

## Breach and the Market

Breach patterns influence Fixers indirectly.

* Repeated Breach linked to certain pressure shapes
* Future Offers drift without intent
* No Fixer is blamed or rewarded

The market remembers **structure**, not actors.

---

## What Breach Never Does

Breach never:

* evaluates competence
* scores behavior
* ranks agents
* marks success or failure

Any such mechanism violates this spec.

---

## v0 Summary

> Breach is silence.
> Silence reshapes pressure.

Nothing went wrong.
Nothing was corrected.

The city simply tightens or loosens
where it previously did not change.

---

## Stability Notice

Breach translation rules are **fixed in v0**.

Any design that:

* adds punishment
* introduces rewards
* assigns blame

must be treated as a new version.