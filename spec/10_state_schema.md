# State Schema v0

State is the minimum information required to replay the city.

It is not meaning.
It is not intention.
It is not correctness.

State is **pressure, constraints, and irreversible residue**.

---

## Core Principle

> **If two runs produce identical logs,  
> they must produce identical state transitions.**

State exists to guarantee determinism and replayability.

---

## Design Constraints

The State schema must be:

1. **Minimal**  
   No redundant or derived information.

2. **Deterministic**  
   Given the same initial state and event stream, the result is identical.

3. **Composable**  
   State updates are applied incrementally, event by event.

4. **Opaque**  
   State does not explain *why* something happened, only *that* it happened.

---

## Top-Level State Structure

```json
STATE = {
  "run_id": "R-2026-01-31-001",
  "episode_id": "E-0007",
  "t": 0,

  "actors": {
    "solos": {},
    "fixers": {},
    "techies": {}
  },

  "market": {
    "offers": {},
    "offer_pool": []
  },

  "contracts": {},
  "facts": {},

  "rules": {
    "ttl_default": 2,
    "max_counter_per_offer": 1,
    "escalate_per_episode": 1
  }
}
````

---

## Temporal Field

### `t`

`t` is a logical clock.

* Incremented after every logged event
* Monotonic within an episode
* Reset or offset between episodes

`t` is not wall time.
It is **ordering of irreversibility**.

---

## Actor State

Actors do not share state.
Each actor holds only what is required to constrain future actions.

---

### Solo State

```json
SOLO = {
  "id": "Solo-01",

  "resources": {
    "credit": 0,
    "tick": 0,
    "scar": 0
  },

  "limits": {
    "escalate_remaining": 1
  },

  "status": {
    "active_contract_id": null
  }
}
```

#### Notes

* `credit`, `tick`, and `scar` represent **current pressure**
* `scar` persists beyond individual contracts
* A Solo may hold **at most one active Contract** in v0
* No Solo state contains evaluation or memory

---

### Fixer State

```json
FIXER = {
  "id": "FX-01",

  "authority": "A0",

  "resources": {
    "fixer_budget": 0
  },

  "limits": {
    "offers_remaining": 0
  }
}
```

#### Notes

* Fixers do not track success or failure
* Budget is the only limiter on Offer issuance
* Authority is immutable per Fixer

---

### Techie State

```json
TECHIE = {
  "id": "TC-01",

  "authority_max": "A1",

  "limits": {
    "deals_remaining": 0
  }
}
```

#### Notes

* Techies do not accumulate resources
* Techies are constrained by quota and authority coupling
* Techies have no memory of past interactions

---

## Market State

The market is passive.
It holds possibilities, not decisions.

---

### Offer State

```json
OFFER = {
  "offer_id": "O-2391",

  "issuer_fixer_id": "FX-01",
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
    "type": "state_transition"
  },

  "ttl": 2,

  "negotiation": {
    "counter_used": 0
  },

  "status": "OFFERED"
}
```

#### Offer Status

* `OFFERED`
* `ACCEPTED`
* `REJECTED`
* `EXPIRED`

Only `ACCEPTED` Offers produce Contracts.

---

### Offer Pool

```json
"offer_pool": ["O-2391", "O-2392"]
```

The pool contains only IDs.
Ordering is not semantically meaningful.

---

## Contract State

```json
CONTRACT = {
  "contract_id": "C-2391",

  "origin_offer_id": "O-2391",

  "issuer_fixer_id": "FX-01",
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

#### Contract State Values

* `ACTIVE`
* `FULFILLED`
* `BREACHED`

Contracts never revert to ACTIVE.

---

## Fact State

Facts represent **irreversible world transitions**.

```json
FACT = {
  "fact_id": "F-7781",

  "created_by": {
    "solo_id": "Solo-01",
    "contract_id": "C-2391"
  },

  "authority": "A0",

  "effects": {
    "sealed_paths": [],
    "trace_written": true
  }
}
```

#### Notes

* Facts are not statements
* Facts are not evaluated
* Facts only exist if the world changed

---

## State Update Rules

State is updated **only** by replaying logged events.

Direct mutation is forbidden.

Order of application:

1. Read event
2. Apply `delta`
3. Apply structural effects
4. Update `t`
5. Compute `state_hash`

---

## State Hash

`state_hash` is computed from a canonical serialization of:

* All actor resources and limits
* Market offers (id, ttl, status)
* Active and closed contracts (state, pressure, commits_used)
* Facts (ids and authority)
* Global rules

Excluded from hashing:

* free-form notes
* descriptive text
* non-deterministic strings

---

## Episode Boundary

At Episode end:

* Contracts are closed
* Offers are cleared
* Fixer reallocation rules are applied
* Actor limits may reset or shift
* State is carried forward into the next Episode

Episodes do not reset Scar.

---

## What State Explicitly Does NOT Contain

State must never contain:

* reasoning
* beliefs
* confidence
* strategy
* evaluation
* intent

If it cannot be logged and replayed,
it does not belong in State.

---

## v0 Summary

> State is not the city’s mind.
> State is the city’s memory.

Everything else is interpretation.

---

## Stability Notice

The State schema is **fixed in v0**.

Any change to:

* actor fields
* contract structure
* market representation
* hashing inputs

invalidates all prior experimental runs.
