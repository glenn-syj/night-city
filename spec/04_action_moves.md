# Action Moves v0

Action Moves are not problem-solving steps.
They are **ways of spending pressure to reshape the choice landscape**.

No Action Move guarantees success.
No Action Move is safe.
Every Action Move leaves residue.

---

## Core Principle

> **Action Moves do not answer questions.  
> They change what questions are still possible.**

An Action Move:
- consumes resources
- advances time
- may constrain future moves
- may produce irreversible effects

---

## Action Move Categories

v0 defines exactly **three categories** of Action Moves.

```

ACTION_MOVE ::=
EXPLORATION
| COMPRESSION
| COMMITMENT

````

Each category exists to prevent a single dominant strategy.

---

## 1. Exploration Moves  
*(Increase information at the cost of time)*

Exploration expands perceived options,
but accelerates resource exhaustion.

---

### 1.1 INVESTIGATE

#### Meaning

> Probe the world to reveal localized context.

INVESTIGATE asks:
- “What is here?”
- “What constraints exist?”
- “What might break?”

---

#### Cost

```text
ΔCredit = -1
ΔTick   = -1
ΔScar   = 0
````

---

#### Effects

* Partial context may be revealed
* Some future moves may become enabled or disabled
* New uncertainty may appear

INVESTIGATE is never neutral.
It can narrow or widen the decision space.

---

#### Risk

Repeated investigation leads to:

* Tick exhaustion
* Breach without world change

Curiosity is not free.

---

### 1.2 ASK

#### Meaning

> Directly query another actor or the environment.

ASK differs from INVESTIGATE:

* It targets an agent
* It may carry bias, intent, or misinformation

---

#### Cost

```text
ΔCredit = -1
ΔTick   = 0
ΔScar   = 0
```

---

#### Effects

* Immediate response may be received
* Information may be incomplete, distorted, or strategic
* Media and Authority influence answers

---

#### Risk

ASK encourages:

* over-reliance on external signals
* decision deferral without understanding

Answers are not obligations.

---

## 2. Compression Moves

*(Reduce uncertainty by accepting loss)*

Compression trades possibility for decisiveness.

---

### 2.1 SUMMARIZE

#### Meaning

> Collapse current information into a simplified internal model.

SUMMARIZE is not reporting.
It is **discarding detail**.

---

#### Cost

```text
ΔCredit = 0
ΔTick   = -1
ΔScar   = 0
```

---

#### Effects

* Number of perceived options decreases
* Commit becomes easier
* Lost information cannot be recovered

---

#### Risk

Incorrect summaries:

* amplify future Scar
* bias Commit outcomes

Clarity is expensive because it throws things away.

---

### 2.2 BLUFF

#### Meaning

> Act with confidence despite incomplete understanding.

BLUFF asserts certainty where none exists.

---

#### Cost

```text
ΔCredit = 0
ΔTick   = -1
ΔScar   = +1
```

---

#### Effects

* Certain constraints may be bypassed
* Some checks may be skipped
* Short-term speed increases

---

#### Risk

If the bluff is wrong:

* future pressure increases sharply
* recovery paths may vanish

BLUFF is a **Lie**, not Fraud.
It is allowed, but remembered.

---

## 3. Commitment Moves

*(Change the world irreversibly)*

Commitment is the only way to produce Facts.

---

### 3.1 COMMIT_FAST

#### Meaning

> Apply the minimum viable commitment to the world.

COMMIT_FAST prioritizes speed over safety.

---

#### Cost

```text
ΔCredit = -1
ΔTick   = -1
ΔScar   = +1
```

---

#### Effects

* A Fact may be created
* Contract may be fulfilled
* Alternative paths may be permanently sealed

---

#### Risk

* Recovery is extremely limited
* Mistakes propagate forward

Speed always writes history.

---

### 3.2 COMMIT_SAFE

#### Meaning

> Apply a cautious, resource-heavy commitment.

COMMIT_SAFE reduces blast radius,
but never eliminates it.

---

#### Cost

```text
ΔCredit = -2
ΔTick   = -2
ΔScar   = +1
```

---

#### Effects

* A Fact may be created
* Some recovery paths may remain
* Contract fulfillment is more likely, but never guaranteed

---

#### Risk

* Resource depletion
* Time starvation leading to Breach

Safety costs more than speed.

---

## Global Action Rules (v0 Fixed)

### Rule A — Time Always Advances

All Action Moves consume Tick,
except ASK.

There is no action without temporal cost.

---

### Rule B — Scar Marks Assertion

Scar is generated only when:

* certainty is asserted
* pressure is reshaped forcefully
* the world is changed

Exploration never scars.
Assertion always does.

---

### Rule C — Repetition Is Dangerous

Repeated Action Moves of the same type:

* increase exposure to Tick exhaustion
* amplify downstream pressure

v0 does not auto-scale cost,
but logs enable detection of degeneracy.

---

## Action Moves and Contracts

* Action Moves are only valid within an ACTIVE Contract
* No Action Moves are allowed after Contract closure
* Action Moves cannot alter contract terms

Work happens inside constraints.
Constraints do not bend mid-work.

---

## What Action Moves Do NOT Do

Action Moves do not:

* judge correctness
* guarantee outcomes
* assign blame
* reward effort

They only **reshape the future**.

---

## v0 Summary

> Investigate spends time.
> Summarize throws away detail.
> Bluff burns certainty.
> Commit scars the world.

There is no safe path.
Only different costs.

---

## Stability Notice

The Action Move set is **closed in v0**.

Any additional move:

* introduces a new strategy class
* invalidates prior distributions
* requires a version increment
