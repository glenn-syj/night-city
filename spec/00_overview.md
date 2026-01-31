# night-city — Spec v0 Overview

night-city is an **experimental environment** for studying decisions without correct answers.

It does not attempt to make agents smarter.  
It attempts to design environments where **bad choices become increasingly expensive**.

This repository is not a game, not a benchmark, and not an optimization framework.
It is a controlled experiment in **pressure, constraint, and irreversibility**.

---

## Core Thesis

> night-city does not produce answers.  
> It produces **choice under pressure**.

There is no notion of:
- correctness
- optimality
- reward
- success or failure

There are only:
- choices
- costs
- irreversible traces
- and how pressure reshapes future choices

---

## What Is Being Studied

night-city studies **behavioral patterns**, not outcomes.

Specifically:
- How different pressure configurations affect decision paths
- How agents respond to scarcity, deadlines, and irreversibility
- How repeated choices reshape the environment itself
- How systems fail *without being incorrect*

The unit of analysis is not an agent.
The unit of analysis is **a move applied to the world**.

---

## Fundamental Primitives

night-city is built from a small number of primitives.
Everything else is derived.

### 1. Pressure Axes

Pressure is the only force in the system.

The v0 axes are:
- **Credit** — access and interaction cost
- **Tick** — time / choice opportunity
- **Scar** — irreversible residue of strong claims

Axes are prices, not morals.
They cannot be optimized away or traded freely.

---

### 2. Move Resolution (Work Unit)

The smallest unit of work is **Move Resolution**.

A move consists of:
1. Proposal
2. Validation
3. Cost application
4. State transition
5. Log emission

Moves do not succeed or fail.
They only **consume resources and reshape the state**.

---

### 3. Contracts and Offers

Work does not begin with tasks.
It begins with **offers**.

- Fixers issue Offers into a market
- Solos choose which pressure to accept
- Acceptance locks pressure into a Contract
- Contracts end via Commit or Breach

Contracts define:
- what must change in the world
- what cannot be negotiated
- what is at stake

---

### 4. Facts

Facts are not statements.
Facts are **state transitions**.

A Fact exists only when:
- a Commit occurs
- the world becomes different
- some paths are permanently sealed

If nothing changes, no Fact exists.

---

### 5. Breach

Breach is not failure.
Breach is **termination without world change**.

A contract can breach due to:
- time exhaustion
- abandonment
- invalid commit attempts

Breach produces no penalty.
It only becomes input for **future pressure redistribution**.

---

## Roles in the System

Roles are functional, not hierarchical.

### Fixer
- Issues pressure configurations as Offers
- Competes with other Fixers
- Cannot command or evaluate
- Is subject to scarcity and constraint

### Solo
- Accepts, rejects, or escalates pressure
- Executes Action Moves
- Commits world changes
- Bears the cost of irreversibility

### Techie
- Sells capability and pressure reshaping
- Never removes pressure
- Never commits on behalf of others
- Always leaves trace

No role is privileged.
All roles are replaceable.

---

## Authority Layers

Authority is not power.
Authority is **non-negotiable boundary**.

v0 defines:
- **A0 (Street)** — fast, cheap, unsafe
- **A1 (Corporate)** — structured, trace-heavy
- **A2 (State)** — sealed and mostly inaccessible

Authority determines:
- which moves are available
- which pressures can exist
- which paths can never reopen

---

## Logs as Ground Truth

There is no score.
There is no evaluation.

The only persistent artifact is the **event log**.

Logs record:
- who acted
- under which authority
- at what cost
- and how the state changed

Logs are designed for replay, not judgment.

---

## Experimental Status

night-city is explicitly **experimental**.

- Rules are minimal by design
- Instability is expected
- Design changes are part of the experiment
- No claim of optimality or realism is made

This system exists to be observed, not trusted.

---

## Non-Goals

night-city is not designed for:
- question answering
- automation pipelines
- reinforcement learning benchmarks
- productivity tools
- moral reasoning systems

Any apparent intelligence is an **emergent property of structure**, not agents.

---

## Closing Note

> night-city does not teach agents how to win.  
> It observes how they choose —  
> and what the city remembers afterward.
