<img width="256" height="256" alt="anathema core" src="https://github.com/user-attachments/assets/d6601856-1c14-4003-8c61-a2e78a501299" />

# Anathema-Core

**Conceptual architectural specification for the Anathema bounded-substrate model.**
A bounded architecture where reasoning operates without overriding structural invariants.

Anathema-Core is a **non-executable**, **non-agentic**, documentation-only
specification repository. It outlines the architectural thesis behind
**Anathema**: treating safety boundaries as structural properties of the
substrate rather than relying solely on behavioral alignment or intent.

---

## What This Repository Is

Anathema-Core is the **conceptual architecture reference** of the Anathema
project. It documents:

- foundational assumptions
- structural design invariants
- architectural constraints
- state models and failure boundaries
- embodiment and operational envelope assumptions
- present-only perception constraints

This repository serves as a readable reference layer for anyone reviewing,
critiquing, or building systems inspired by the Anathema architecture.

---

## Core Thesis

Anathema starts from a simple engineering claim:

> High-risk transitions should not merely be discouraged at the prompt or policy layer.
> Within an enforced boundary, they should be structurally unrepresentable.

Instead of trusting goals, prompts, supervision, or post-hoc filtering alone,
Anathema treats critical boundaries as **properties of architecture**:

- probabilistic cognition is never trusted by default,
- substrate and systemic invariants are enforced outside the reasoning layer,
- capability is explicitly bounded,
- inadmissible transitions are excluded from the reachable state space.

---

## Design Orientation

- **Present-only boundary checks** — boundary enforcement does not depend on speculative future simulation or reward-maximizing cognition.
- **Structural security** — safety boundaries come from explicit architectural constraints rather than behavioral compliance.
- **Fail-closed contraction** — when limits are reached or inputs are ambiguous, capability contracts rather than escalates.
- **Invariant-first architecture** — invariants define explicit operating conditions rather than soft suggestions.
- **Cognition subordinate to substrate** — intelligence may propose actions, never override the enforced envelope.

---

## Repository Contents

Key specification documents in this repository:

- `FOUNDATIONAL_SPEC.md`
- `ANATHEMA_CORE.md`
- `ARCHITECTURE.md`
- `INVARIANTS.md`
- `STATE_MODEL.md`
- `SENSORIUM_LITE.md`
- `OPERATIONAL_ENVELOPE.md`
- `FAILURE_MODES_AND_LIMITS.md`
- `FORMAL_PROOFS.md`
- `FORMAL_LIMITS_OF_EMERGENCE.md`
- `CANONICAL_STATE_MACHINE.md`
- `CANONICAL_LOOP_TO_STATE_MAPPING.md`
- `INDEX_CANON.md`
- `MANIFEST.md`
- `NOTICE.md`

---

## What This Repository Is Not

This repository is **not**:

- a chatbot or agent runtime
- a robotics control stack
- a production deployment promise
- a prompt framework or model training pipeline
- a claim of universal physical impossibility outside the enforced boundary

---

## Intended Audience

- AI safety and systems researchers
- systems and security architects
- formal methods and state-machine engineers
- skeptics interested in explicit, falsifiable architectural claims

---

## Specification Status

- **Status**: Conceptual architectural specification (documentation-only)
- **Execution status**: Non-executable
- **Scope**: Structural / falsifiable software-and-substrate design model

Concrete executable implementations and live cryptographic verification live in
downstream repositories and at [corexalt.com/wmw](https://www.corexalt.com/wmw).

---

## Licensing

See [LICENSING.md](./LICENSING.md), [LICENSE](./LICENSE),
[LICENSE_MIT.md](./LICENSE_MIT.md), [LICENSE_CSL-1.0.md](./LICENSE_CSL-1.0.md),
and [NOTICE.md](./NOTICE.md).
