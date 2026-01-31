# Contracts & Offers v0

In night-city, work does not begin with tasks.
It begins with **offers**.

An Offer creates a choice.
A Contract locks that choice into the world.

This document defines how pressure becomes binding.

---

## Core Principle

> **Nothing is assigned. Everything is offered.**

Fixers do not delegate.
Solos do not receive orders.

All work emerges from **pressure being accepted**.

---

## 1. Offer

### Definition

> An Offer is a **proposal of pressure**, not a promise of outcome.

An Offer:
- does not change the world
- does not create facts
- does not bind anyone

It only **creates a choice under time pressure**.

---

### Offer Schema (v0)

```json
OFFER = {
  "offer_id": "O-2391",
  "issuer_fixer_id": "FX-street-01",
  "authority": "A0",

  "pressure": {
    "credit": 3,
    "tick": 1
  },

  "commit_terms": {
    "commit_required": true,
    "max_commits": 1
  },

  "deliverable_spec": {
    "type": "state_transition",
    "description": "produce a single irreversible fact"
  },

  "ttl": 2,

  "negotiation": {
    "counter_used": 0
  },

  "status": "OFFERED"
}
````

---

### Required Properties

Every Offer must specify:

1. **Authority**
2. **Initial pressure** (Credit / Tick)
3. **Commit requirements**
4. **What counts as a valid world change**
5. **Time-to-live (TTL)**

Anything not specified is **not guaranteed**.

---

### Offer TTL (Time-to-Live)

TTL defines how long an Offer exists.

* TTL decreases with every negotiation move
* TTL reaching zero immediately expires the Offer
* Expired Offers cannot be revived or renegotiated

> An Offer that waits too long becomes meaningless.

TTL exists to ensure:

* time pressure remains real
* negotiation cannot stall the system
* Fixer mistakes turn into opportunity loss

---

### Offer Status

An Offer can be in one of four states:

* `OFFERED` — available in the market
* `ACCEPTED` — converted into a Contract
* `REJECTED` — explicitly declined
* `EXPIRED` — TTL exhausted

Only `ACCEPTED` Offers create Contracts.

---

## 2. Contract

### Definition

> A Contract is an **irreversible lock-in of pressure**.

Once a Contract is activated:

* pressure is fixed
* authority is fixed
* negotiation ends

A Contract is not a goal.
It is a **constraint**.

---

### Contract Schema (v0)

```json
CONTRACT = {
  "contract_id": "C-2391",
  "origin_offer_id": "O-2391",

  "issuer_fixer_id": "FX-street-01",
  "executor_solo_id": "Solo-01",

  "authority": "A0",

  "locked_pressure": {
    "credit": 3,
    "tick": 1
  },

  "commit_terms": {
    "commit_required": true,
    "max_commits": 1,
    "commits_used": 0
  },

  "deliverable_spec": {
    "type": "state_transition"
  },

  "state": "ACTIVE",

  "trace": []
}
```

---

### What Becomes Locked

When an Offer is accepted:

* Credit and Tick become **locked pressure**
* Authority becomes immutable
* Commit terms cannot be renegotiated
* Deliverable definition cannot change

Only **consumption** is allowed afterward.

---

### Contract States

A Contract transitions through:

* `ACTIVE` — work is ongoing
* `FULFILLED` — valid Commit applied
* `BREACHED` — terminated without world change

Contracts never return to `ACTIVE`.

---

## 3. Negotiation Boundary

Negotiation exists **only before acceptance**.

Once a Contract is active:

* no counters
* no clarifications
* no renegotiation
* no pressure refunds

The negotiation boundary is absolute.

---

## 4. What Contracts Do NOT Contain

Contracts explicitly do **not** include:

* success criteria
* correctness conditions
* rewards
* penalties
* scores

Contracts define **what must change**, not **how well it was done**.

---

## 5. Commit as the Only Closure

A Contract can only be fulfilled by:

* a valid Commit
* that produces a Fact
* matching the deliverable specification

All other terminations are Breaches.

---

## 6. Breach Is Not Punishment

If a Contract breaches:

* no resources are clawed back
* no automatic Scar is added
* no blame is assigned

Breach exists to inform **future pressure design**, not to judge behavior.

---

## 7. Authority Constraint

Authority is embedded in both Offer and Contract.

* Authority cannot be negotiated
* Authority cannot be countered
* Authority cannot be bypassed via Techie services

Authority defines **what kind of contract this is allowed to be**.

---

## 8. v0 Summary

> Offers create choices.
> Contracts lock pressure.
> Commits change the world.

Everything else is noise.

---

## Stability Notice

The Offer/Contract boundary is **fixed in v0**.

Any design that allows:

* post-acceptance renegotiation
* authority mutation
* pressure rollback

violates the core structure of night-city.
