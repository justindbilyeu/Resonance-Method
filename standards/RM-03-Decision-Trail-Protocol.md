# RM-03 — Decision Trail Protocol

**Resonance-Method Standard Library**

**Status:** Normative (required for consequential decisions)
**Applies to:** Any decision that changes scope, methods, claims, or resource commitments
**Primary failure mode addressed:** *Implicit knowledge loss* (work becomes unmaintainable / un-auditable)

---

## 0. Purpose

RM-03 makes decisions first-class artifacts.

It preserves *why* we chose X over Y, what we tried that failed, what we're assuming, and what would cause us to reverse course. This turns tacit judgment into portable, auditable infrastructure.

---

## 1. When RM-03 is Required (Triggers)

Create a Decision Trail entry whenever any of the following occurs:

1. **Method choice**: selecting an estimator, metric, dataset, model, or pipeline design
2. **Scope change**: widening/narrowing claims; changing lanes (A/B/C) or evidence level targets
3. **Parameter lock**: freezing hyperparameters, thresholds, or preregistration commitments
4. **Resource commitment**: compute budget, annotation spend, timeline, staffing/role assignment
5. **Interpretation pivot**: changing the "story of the results" or mechanism narrative
6. **Failure handling**: deciding how to respond to a negative result or contradiction
7. **Merge-worthy change**: any decision that would matter to a replicator or future maintainer

If a reasonable future reader could ask "why did you do it this way?" → RM-03 required.

---

## 2. Artifact Form

A Decision Trail is an append-only artifact with stable identifiers.

### 2.1 File locations

Choose one:

- Project-specific: `case-studies/<project>/decision-trails/DT_<topic>_<YYYY-MM-DD>.md`
- General research: `research/decision-trails/DT_<topic>_<YYYY-MM-DD>.md`

### 2.2 Entry IDs

Each decision gets an ID:

- `DT-YYYYMMDD-###` (e.g., `DT-20251213-002`)

IDs never change. If superseded, you create a new entry that references the old.

---

## 3. Required Fields (Non-Negotiable)

A Decision Trail entry must include all fields below. Missing fields = non-compliant.

1. **Decision statement** (one sentence, specific)
2. **Context** (why this decision exists; what problem it solves)
3. **Options considered** (minimum 2 alternatives)
4. **Chosen option** (and what we explicitly did *not* choose)
5. **Rationale** (constraints, tradeoffs, values; cite artifacts where possible)
6. **Assumptions** (explicit; minimum 1)
7. **Risks / failure modes** (what can go wrong; minimum 1)
8. **Flip conditions** ("what would change my mind?")
9. **Consequences** (what this enables; what it blocks)
10. **Links to artifacts** (PRs, commits, scripts, figures, prereg docs)
11. **Owner / roles** (who decided; who reviewed; who implements)

---

## 4. Flip Conditions (The Core Discipline)

Flip conditions must be operational, not emotional.

Include at least one of:
- a measurable threshold (e.g., "if CV > 5% across seeds")
- a falsification trigger (e.g., "if null test reproduces effect")
- a feasibility trigger (e.g., "if batch runtime > 6 hours")
- a governance trigger (e.g., "committee requires X")

If there is no conceivable flip condition, state that explicitly and justify why it's irreversible.

---

## 5. Lifecycle Rules

Decision Trails are **append-only**:

- **Never rewrite history.** If you change your mind, write a new decision and reference the old.
- Mark superseded decisions with: `Status: SUPERSEDED by DT-...`
- Mark active decisions with: `Status: ACTIVE`
- Mark frozen decisions (post-publication/prereg lock) with: `Status: FROZEN`

---

## 6. Relationship to RM-01 / RM-02

- RM-03 supports **Artifact Conservation** (RM-01).
- RM-02 red-team reports that change outcomes **must** generate a Decision Trail entry.
- Any claim promoted to Lane A/B with E2+ should have a linked Decision Trail entry showing:
  - why the evidence bar is considered met
  - what remains uncertain
  - what tests would demote it

---

## 7. Minimal Template (Copy/Paste)

> Recommended file: `templates/decision-trail-template.md`

### Decision Trail Entry

**ID:** DT-YYYYMMDD-###
**Status:** ACTIVE / SUPERSEDED / FROZEN
**Owner:**
**Reviewed by:**
**Date:** YYYY-MM-DD
**Topic:**

#### 1) Decision (one sentence)
-

#### 2) Context
-

#### 3) Options considered
- Option A:
- Option B:
- Option C: (optional)

#### 4) Chosen option
- Chosen:
- Not chosen (and why):

#### 5) Rationale (tradeoffs + constraints)
-

#### 6) Assumptions
- A1:
- A2: (optional)

#### 7) Risks / failure modes
- R1:
- R2: (optional)

#### 8) Flip conditions (what would change my mind?)
- F1:
- F2: (optional)

#### 9) Consequences (enables / blocks)
- Enables:
- Blocks:

#### 10) Artifact links
- PR:
- Commit:
- Script:
- Figure:
- Notes:

#### 11) Actions
- [ ] Action 1:
- [ ] Action 2:

---

**End RM-03**
