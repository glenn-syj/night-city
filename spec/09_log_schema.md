# Log Schema v0

Logs are the only durable truth in night-city.

There are:
- no scores
- no evaluations
- no judgments

Only **events that changed or attempted to change the world** are recorded.

---

## Core Principle

> **If it is not logged, it did not happen.**

Logs exist for:
- replay
- structural analysis
- pressure tracing

They do not exist for:
- ranking
- learning rewards
- attributing success or failure

---

## Log Structure

Logs are an **append-only event stream**.

```json
LOG = {
  "run_id": "R-2026-01-31-001",
  "episode_id": "E-0007",
  "events": [ EVENT, EVENT, ... ]
}
````

* `run_id`: experimental run identifier
* `episode_id`: pressure-reallocation boundary
* events are strictly ordered

---

## Event Envelope (Required)

Every event must conform to the following envelope.

```json
EVENT = {
  "t": 12,
  "event_id": "EV-0012",
  "type": "MOVE_RESOLVED",

  "actor": {
    "kind": "solo | fixer | techie | world",
    "id": "Solo-01"
  },

  "authority": "A0",

  "refs": {},
  "delta": {},
  "payload": {},

  "state_hash": "S1a9f3c...",
  "note": null
}
```

---

### Envelope Field Semantics

* `t`
  Logical time index. Monotonic within an episode.

* `type`
  Event category. Must be one of the fixed v0 types.

* `actor`
  The entity responsible for the event.
  `world` is used for structural translations.

* `authority`
  Authority context under which the event occurred.

* `refs`
  Identifiers linking this event to Offers, Contracts, Facts, etc.

* `delta`
  Quantified resource changes.

* `payload`
  Structured, non-evaluative event details.

* `state_hash`
  Canonical hash of the post-event State.

* `note`
  Optional debug text.
  **Must not contain evaluation or interpretation.**

---

## Fixed Event Types (v0)

v0 defines exactly **nine** event types.

No additional types are allowed.

---

## E1 — OFFER_ISSUED

Fixer introduces an Offer into the market.

```json
{
  "type": "OFFER_ISSUED",
  "actor": { "kind": "fixer", "id": "FX-01" },
  "refs": { "offer_id": "O-2391" },
  "delta": { "fixer_budget": -1 },
  "payload": {
    "authority": "A0",
    "pressure": { "credit": 3, "tick": 1 },
    "commit_terms": { "commit_required": true, "max_commits": 1 },
    "deliverable_spec": { "type": "state_transition" },
    "ttl": 2
  }
}
```

---

## E2 — OFFER_EXPIRED

Offer TTL reaches zero without acceptance.

* No actor is blamed
* No pressure is redistributed
* Opportunity simply disappears

---

## E3 — NEGOTIATION_RESOLVED

A negotiation move is executed.

```json
{
  "type": "NEGOTIATION_RESOLVED",
  "actor": { "kind": "solo", "id": "Solo-02" },
  "refs": { "offer_id": "O-2391" },
  "payload": {
    "move": "REQUEST_CLARIFICATION",
    "outcome": "DETAIL_REVEALED"
  },
  "delta": {
    "credit": -1,
    "tick": -1,
    "ttl": -1
  }
}
```

---

## E4 — CONTRACT_ACTIVATED

Offer acceptance converts pressure into a Contract.

```json
{
  "type": "CONTRACT_ACTIVATED",
  "refs": {
    "offer_id": "O-2391",
    "contract_id": "C-2391"
  },
  "payload": {
    "locked_pressure": { "credit": 3, "tick": 1 }
  }
}
```

---

## E5 — MOVE_RESOLVED

An Action Move is executed under an active Contract.

```json
{
  "type": "MOVE_RESOLVED",
  "actor": { "kind": "solo", "id": "Solo-01" },
  "refs": { "contract_id": "C-2391" },
  "payload": { "move": "INVESTIGATE" },
  "delta": {
    "credit": -1,
    "tick": -1,
    "scar": 0
  },
  "effects": {
    "revealed": ["partial_context_A"]
  }
}
```

---

## E6 — TECHIE_DEAL_RESOLVED

A Techie service is purchased and applied.

```json
{
  "type": "TECHIE_DEAL_RESOLVED",
  "actor": { "kind": "solo", "id": "Solo-01" },
  "refs": {
    "techie_id": "TC-02",
    "contract_id": "C-2391"
  },
  "payload": {
    "service": "TIME_SHIFT",
    "scope": "next_action_only"
  },
  "delta": {
    "credit": -1,
    "scar": +1
  }
}
```

---

## E7 — COMMIT_APPLIED

A Commit is attempted and applied.

```json
{
  "type": "COMMIT_APPLIED",
  "actor": { "kind": "solo", "id": "Solo-01" },
  "refs": {
    "contract_id": "C-2391",
    "fact_id": "F-7781"
  },
  "payload": {
    "commit_move": "COMMIT_FAST",
    "deliverable_spec": { "type": "state_transition" }
  },
  "delta": {
    "credit": -1,
    "tick": -1,
    "scar": +1
  },
  "effects": {
    "trace_written": true
  }
}
```

---

## E8 — CONTRACT_CLOSED

Contract terminates.

```json
{
  "type": "CONTRACT_CLOSED",
  "refs": { "contract_id": "C-2391" },
  "payload": {
    "result": "BREACHED",
    "breach_type": "TICK_EXHAUSTION"
  }
}
```

---

## E9 — FIXER_REALLOCATION

Pressure translation for the next Episode.

```json
{
  "type": "FIXER_REALLOCATION",
  "actor": { "kind": "world", "id": "FixerSystem" },
  "payload": {
    "based_on": {
      "breach_type": "TICK_EXHAUSTION"
    },
    "next_episode_delta": {
      "initial_tick": -1,
      "initial_credit": +1
    }
  }
}
```

---

## Delta Standardization

Only the following delta keys are allowed:

* `credit`
* `tick`
* `scar`
* `ttl`
* `fixer_budget`

Positive values add.
Negative values consume.

---

## Refs Standardization

Allowed reference keys:

* `offer_id`
* `contract_id`
* `fact_id`
* `fixer_id`
* `techie_id`

Events must always declare what they are connected to.

---

## Why Logs Are Minimal

Logs intentionally exclude:

* intentions
* reasoning
* confidence
* correctness

These may exist internally,
but they do not shape the city.

Only **pressure and state transitions** do.

---

## v0 Summary

> The log does not explain the city.
> The log *is* the city.

---

## Stability Notice

The log schema is **fixed in v0**.

Any change to:

* event types
* delta semantics
* reference structure

invalidates all prior runs.