# RM-01 — Minimal Standard for Epistemic Rigor

**Version:** 0.1 (Draft)
**Status:** Foundation Document
**Owner:** Conductor (project lead)
**Scope:** Applies to all Resonance-Method work products (theory, code, experiments, writing)

## Definition

**Resonance-Method** is a constraint-driven, multi-agent epistemic workflow where novelty is accepted only when it:
1. survives adversarial pressure,
2. produces inspectable artifacts,
3. remains accountable to falsification under external constraints.

## Purpose

RM-01 is portable epistemic infrastructure: a minimal, teachable standard for producing *auditable knowledge* outside institutional gatekeeping.

RM-01 is not a style guide. It is a set of constraints designed to prevent known failure modes.

---

## 1. Core Constraints (Non-Negotiable)

### C1 — Artifact Conservation

**Rule:** Every non-trivial claim must terminate in an artifact **or** be explicitly tagged as a non-claim.

**Acceptable artifacts (at least one per claim):**
- **Commit / PR** that changes inspectable content (math, prose, code)
- **Runnable script / notebook** (or minimal reproducer)
- **Figure** generated from code with data provenance
- **Protocol / preregistration** document
- **Failure log** (repro steps + observed behavior)
- **Decision Trail** (recorded choice + rationale + considered alternatives + what would change the decision)

**Failure mode prevented:** coherence without residue ("vibes science"), plus implicit knowledge loss.

---

### C2 — Accountability Conservation

**Rule:** Every claim must declare:
1. an **Evidence Class** (E0–E5), and
2. a **Falsifier** (what would disprove it or force revision).

A claim without evidence class + falsifier is not a claim; it is a **non-claim** and must be tagged accordingly.

**Failure mode prevented:** self-sealing narratives, authority laundering.

---

### C3 — Adversarial Pressure Minimum

**Rule:** No major conclusion is accepted until it survives **≥2 independent critiques** with different failure instincts.

Minimum cognitive modes required:
- **Builder** (make it work)
- **Skeptic** (try to break it)
- **Translator** (scope + legibility + operationalization)

If a real adversary is unavailable, simulate one via a **Structured Red-Team Pass** that must output:
- confounds list,
- alternative hypotheses,
- null tests,
- scope reductions,
- failure criteria.

**Failure mode prevented:** groupthink-by-politeness; premature convergence.

---

### C4 — Reality Anchor (Cadence Required)

**Rule:** Each cycle must touch an external constraint surface that does not care about coherence.

Examples (pick at least one per cycle):
- CI build / tests / PDF build pipeline
- benchmark dataset run
- independent reproduction run
- domain expert check
- external tool / measurement / ground-truth record

**Cadence:** at least once per cycle (sprint/week/chapter).

**Failure mode prevented:** elegant drift away from reality.

---

### C5 — Scope Discipline (Three-Lane Split)

**Rule:** Maintain three lanes and do not allow lane-cross authority upgrades.

- **Lane A — Definitions / Math (What it is)**
- **Lane B — Empirics / Protocols (How we test it)**
- **Lane C — Interpretation / Story (Why it matters)**

Lane C can inspire and guide priorities. It cannot upgrade Lane A/B.

**Failure mode prevented:** poetry laundering into evidence.

---

## 2. Evidence Classes (E0–E5)

- **E0 — Metaphor / intuition.** Not a claim. No authority.
- **E1 — Derivation / argument.** Checkable logic; may still be wrong.
- **E2 — Toy evidence.** Synthetic data / toy sim demonstrating plausibility.
- **E3 — Real evidence (limited).** Real data, limited scope; replication not yet robust.
- **E4 — Preregistered / robust test.** Pre-committed criteria, null tests, strong controls.
- **E5 — External replication.** Cross-team/lab replication or strong independent validation.

**Mandatory:** Every claim must include an E-class tag, e.g. `[E3]`.

---

## 3. Roles (Assignable to humans or agents)

### Conductor
- Sets objective function and priorities.
- Makes final calls on acceptance/rejection.
- Enforces RM-01 constraints.

### Integration Anchor
- Maintains invariants across artifacts (notation, assumptions, consistency).
- Converts disagreements into testable deltas.
- Ensures claims carry evidence class + falsifier.

### Builder
- Implements, runs, produces artifacts.
- Owns reproducibility.

### Skeptic (Red Team)
- Generates confounds, null tests, alternatives.
- Challenges scope creep and unsupported inference.
- Forces failure criteria to be explicit.

### Translator
- Makes outputs legible and scoped.
- Ensures Lane separation is maintained.

### Archivist
- Maintains repo hygiene, provenance, changelogs, decision trails.
- Ensures artifacts are discoverable and indexed.

**Solo mode:** one person may rotate roles, but must explicitly label which role they are in during each step.

---

## 4. Sufficiency Criteria by Claim Type (Minimum Bars)

### Mechanism / causal claim
Minimum: `[E3]` plus:
- at least one null test,
- at least one intervention or ablation,
- clear failure criterion.

Preferred: `[E4]`.

### Correlation / prediction claim
Minimum: `[E3]` plus:
- out-of-sample holdout,
- baseline covariates / competing predictors,
- multiple comparisons plan if applicable.

### Theoretical / mathematical claim
Minimum: `[E1]` plus:
- assumptions stated,
- proof sketch or derivation steps,
- known counterexamples or limits (if any).

### Interpretive / philosophical claim
Allowed as `[E0]` or `[E1]` **only** if it stays in Lane C and does not upgrade Lane A/B.

---

## 5. Cycle Checklist Template (Use Every Cycle)

### Cycle ID
- Date range:
- Conductor:
- Roles assigned:

### Objective
- One-sentence goal:
- Success condition:
- Stop condition:

### Inputs
- Links to relevant artifacts/issues/PRs:

### Claims Made This Cycle
For each claim:
- Claim statement:
- Lane: A / B / C
- Evidence class: E0–E5
- Falsifier:
- Artifact link(s):

### Adversarial Pass
- Skeptic outputs: confounds / alternatives / nulls / scope cuts
- Resolutions: accepted / revised / rejected (with rationale)

### Reality Anchor
- What external constraint was touched?
- Result (pass/fail) + artifact link:

### Decisions (Decision Trail)
- Decision:
- Alternatives considered:
- Rationale:
- What evidence would flip this decision?

### Outputs
- Final artifacts list:
- Next cycle objective draft:

---

## 6. Tagging and Governance

### Claim tags
Use inline tags in docs and PRs:
- `[Lane A] [E2] [Falsifier: ...]`
- `[Lane C] [E0]` (explicitly non-claim)

### Non-claims
Non-claims must be labeled as such:
- "Interpretation / hypothesis / metaphor — not asserted as fact."

### Acceptance rule (default)
A claim is "accepted" only when:
- it meets RM-01 constraints, and
- the Conductor explicitly marks it accepted in a decision trail.

---

## 7. Minimal Repo Structure (Recommended)

- `/standards/RM-01_Minimal_Standard.md` (this doc)
- `/logs/decision_trails/` (dated decision notes)
- `/protocols/` (preregs, experiment plans)
- `/artifacts/` (figures, datasets pointers, build outputs pointers)
- `/cases/` (case studies demonstrating RM-01 in action)

---

## Closing Note

RM-01 is a living standard. Tighten it only when you can name:
1. the failure mode it prevents, and
2. the cost it imposes.
