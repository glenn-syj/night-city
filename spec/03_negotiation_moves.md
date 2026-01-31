# Negotiation Moves v0

Negotiation in night-city is not communication.
It is **pressure reallocation with cost**.

Every negotiation action is a Move.
Every Move consumes resources.
Every Move advances time.

---

## Core Principle

> **Negotiation is not free.  
> It is an explicit decision to spend pressure before work begins.**

Negotiation exists only to reshape constraints,
never to remove them.

---

## Negotiation Boundary

Negotiation is allowed **only while an Offer is active**.

Once an Offer becomes a Contract:
- negotiation immediately ends
- no counters, clarifications, or revisions are allowed

This boundary is absolute.

---

## Offer Time-to-Live (TTL)

All Offers have a finite TTL.

- TTL decreases by 1 for every negotiation move
- When TTL reaches 0, the Offer expires automatically
- Expired Offers cannot be revived

TTL exists to:
- prevent infinite bargaining
- preserve time pressure
- turn indecision into opportunity loss

---

## Negotiation Moves (v0 Fixed Set)

v0 defines exactly **four** negotiation moves.

No additional negotiation moves are allowed.

---

## 1. ACCEPT_OFFER

### Meaning

> Accept the proposed pressure and lock it into a Contract.

Acceptance converts an Offer into a Contract.
This is the only path into work.

---

### Cost

```text
ΔCredit = 0
ΔTick   = -1
ΔScar   = 0
````

Time advances because commitment is a decision.

---

### Effects

* Offer status → ACCEPTED
* Contract is activated
* Pressure and authority become immutable

Acceptance cannot fail.

---

## 2. REJECT_OFFER

### Meaning

> Decline the Offer and remove it from consideration.

Rejection is not negotiation.
It is refusal.

---

### Cost

```text
ΔCredit = 0
ΔTick   = 0
ΔScar   = 0
```

Rejection must be free.
Otherwise, markets collapse into coercion.

---

### Effects

* Offer status → REJECTED
* Offer is removed from the market
* No further interaction is possible

---

## 3. REQUEST_CLARIFICATION

### Meaning

> Demand additional specificity or explanation about an Offer.

Clarification does not make an Offer safer.
It only makes it **more explicit**.

---

### Cost

```text
ΔCredit = -1
ΔTick   = -1
ΔScar   = 0
```

Asking questions burdens the world and consumes time.

---

### Effects

* TTL decreases by 1
* Hidden constraints may be revealed
* Offer pressure does not change
* New risks may surface

Clarification may improve or worsen perceived viability.

---

### Important Constraint

Clarification:

* does not reduce pressure
* does not guarantee better outcomes
* does not remove uncertainty

It reshapes uncertainty.
It does not eliminate it.

---

## 4. COUNTER_OFFER

### Meaning

> Propose a modified pressure configuration.

Countering is not polite disagreement.
It is a **strong claim about acceptable pressure**.

---

### Cost

```text
ΔCredit = -1
ΔTick   = -1
ΔScar   = +1
```

Scar is generated because countering asserts entitlement.

---

### Effects

* TTL decreases by 1
* Offer revision is created
* Contract is not activated

---

### Counter Limits (v0 Fixed)

Each Offer allows **at most one Counter**.

Allowed modifications:

* `credit` ±1
* `tick` ±1

Forbidden modifications:

* authority
* commit requirements
* deliverable specification
* recovery or rollback properties

Money and time may be negotiated.
Irreversibility may not.

---

## Negotiation Failure Modes

Negotiation may terminate without a Contract if:

* TTL reaches zero
* the Offer is rejected
* the Solo disengages from the market

This is not failure.
It is **unrealized work**.

---

## Negotiation vs. Fraud

Negotiation is legitimate pressure reshaping.

Fraud occurs when an attempt is made to:

* erase cost
* bypass authority
* falsify trace
* forge commitments

Fraud is not negotiation.
It is a system attack.

---

## v0 Summary

> Accept locks pressure.
> Reject costs nothing.
> Clarify reshapes risk.
> Counter scars certainty.

Negotiation is a choice.
Choices have prices.

---

## Stability Notice

The negotiation move set is **closed in v0**.

Adding new negotiation moves
will invalidate prior experimental results
and must be treated as a version change.