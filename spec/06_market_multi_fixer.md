# Techie Interaction Rules v0

Techies do not solve problems.
They **reshape the cost structure of choice**.

A Techie never removes pressure.
A Techie never commits on behalf of others.
A Techie always leaves trace.

---

## Core Principle

> **A Techie sells capability, not outcomes.**

Any interaction that:
- guarantees success
- erases cost
- removes irreversibility

is not a Techie service.
It is Fraud.

---

## Techie Identity

A Techie is a **Capability Broker**.

- Not an agent optimizing outcomes
- Not a fixer issuing offers
- Not an authority holder

Techies exist between:
- what is technically possible
- and what is economically tolerable

---

## Scope of Techie Interaction

All Techie interactions are:
- explicit
- transactional
- logged
- limited in scope

Every interaction applies to **at most one upcoming action**.

Persistent buffs, permanent upgrades, or free reuse
are explicitly disallowed in v0.

---

## Techie Services (v0 Fixed Set)

v0 defines exactly **three** Techie services.

No additional services are allowed.

---

## 1. TOOL_ACCESS

### Meaning

> Temporarily unlock the ability to perform a specific Action Move.

TOOL_ACCESS does not execute the move.
It only makes the move **possible**.

---

### Cost

```text
ΔCredit = -1
ΔTick   = 0
ΔScar   = 0
````

---

### Effects

* Enables a specific Action Move for the next action
* After use, access expires automatically
* No stacking or persistence

---

### Notes

* TOOL_ACCESS may be required for `INVESTIGATE` or `COMMIT_SAFE`
* Access is not ownership
* Capability is consumable

---

## 2. TIME_SHIFT

### Meaning

> Shift time pressure into irreversibility.

TIME_SHIFT does not create time.
It **moves the cost of time into Scar**.

---

### Cost

```text
ΔCredit = -1
ΔScar   = +1
```

---

### Effects

* The next Action Move does not consume Tick
* All other costs apply normally
* Effect expires immediately after use

---

### Risk

TIME_SHIFT accelerates work,
but permanently increases irreversibility.

Short-term relief.
Long-term consequence.

---

## 3. UNCERTAINTY_RESHAPE

### Meaning

> Change the **shape**, not the amount, of uncertainty.

UNCERTAINTY_RESHAPE never reveals truth.
It rearranges ambiguity.

---

### Cost

```text
ΔCredit = -1
ΔTick   = 0
ΔScar   = 0
```

---

### Effects

UNCERTAINTY_RESHAPE affects the **next information-gathering action**
(`INVESTIGATE` or `ASK`) by applying one of the following transformations:

* **NARROW_BUT_DEEP**
  Fewer possibilities, stronger confidence in one direction

* **BROAD_BUT_SHALLOW**
  More possibilities, lower confidence overall

* **BIASED_SIGNAL**
  Information aligned with a specific interest or authority

The exact transformation is determined by:

* Techie profile
* Authority coupling
* Market conditions

---

### Constraints

UNCERTAINTY_RESHAPE:

* does not reduce uncertainty
* does not increase success probability
* does not validate conclusions

It only changes what feels convincing.

---

## Authority Coupling

Techie services are constrained by Authority.

| Authority | Allowed Services                             |
| --------- | -------------------------------------------- |
| A0        | TOOL_ACCESS, UNCERTAINTY_RESHAPE             |
| A1        | TOOL_ACCESS, UNCERTAINTY_RESHAPE, TIME_SHIFT |
| A2        | Restricted / v0 inaccessible                 |

Higher authority increases power **and trace weight**.

---

## Limits and Quotas

### Techie Quota

Each Techie has a limited number of deals per episode.

* Prevents infinite capability injection
* Forces competition among Solos

Quota exhaustion disables Techie interaction.

---

### Trace Accumulation

All Techie interactions:

* write Trace
* contribute to Scar-heavy profiles
* may restrict future access under higher Authority

Convenience narrows the city.

---

## Techie vs. Fraud

The following actions are **always Fraud**:

* Reducing Scar
* Increasing Tick
* Refunding Credit
* Altering Commit results
* Deleting or hiding Trace

Fraud is defined by **effect**, not intent.

---

## Why Techies Exist

Without Techies:

* exploration dominates
* slow caution becomes optimal
* Commit is deferred indefinitely

With Techies:

* urgency becomes tempting
* shortcuts have visible cost
* pressure shifts become explicit

Techies introduce **temptation**, not salvation.

---

## v0 Summary

> Techies sell shortcuts.
> Shortcuts sell scars.

Capability is never free.
Convenience is never neutral.

---

## Stability Notice

The Techie service set is **closed in v0**.

Any additional service:

* introduces new optimization paths
* invalidates prior experiments
* requires a version increment
