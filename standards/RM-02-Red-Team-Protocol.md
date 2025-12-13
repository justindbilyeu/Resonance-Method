# RM-02 — Structured Red-Team Pass

**Resonance-Method Standard Library**

**Status:** Normative (required for Lane A/B claims)
**Applies to:** Any non-trivial claim proposed for Lane A (Measured) or Lane B (Modeled/Derived)
**Primary failure mode addressed:** *Coherence intoxication* (self-sealing narratives that feel right but are wrong)

---

## 0. Purpose

RM-02 operationalizes RM-01's "adversarial minimum." It defines a repeatable procedure that forces claims to survive structured counterpressure before they are accepted, published, or used as foundations.

**Core idea:** If you don't have a real adversary, you simulate one—systematically, with required outputs and pass/fail gates.

---

## 1. When RM-02 is Required

Run RM-02 **before** any of the following:

1. Promoting a claim from **E0/E1 → E2+**
2. Treating a result as a **foundation dependency** (later claims rely on it)
3. Writing a claim into a **paper/dissertation chapter** as asserted mechanism
4. Freezing a claim into a **benchmark/protocol** (e.g., preregistration)
5. Merging a branch that materially changes theory or experimental interpretation

**Optional but encouraged:** Run RM-02 on major Lane C (Story/Meaning) passages that might "borrow authority" from evidence lanes.

---

## 2. Roles and Separation of Mind

RM-02 must be executed by a role distinct from the Builder.

- **Builder (creates claim/artifact)** ≠ **Skeptic / Red Team (attacks claim)**
- If solo: time-separate and role-switch explicitly.
  Minimum: 30 minutes + context break, then run RM-02 as Skeptic.

**Multi-agent guidance:** Assign a model/person explicitly as Red Team and require them to produce the RM-02 outputs verbatim.

---

## 3. Inputs (What the Red Team Receives)

Every RM-02 pass begins with a **Claim Card**:

- Claim ID (e.g., `C4.4-HOPF-BOUNDARY-01`)
- Lane: A / B (C allowed but not required)
- Evidence Level (E0–E5) *proposed*
- Claim statement (1–3 sentences, precise)
- Scope (what it applies to; what it does not)
- Dependencies (what this claim relies on)
- Artifacts (links: code, figures, logs, data, derivations)
- Decision context (why we care; what it enables)

No Claim Card → RM-02 cannot run.

---

## 4. Required Outputs (Non-Negotiable)

The Red Team must produce **all** outputs below. Missing any item is an automatic FAIL.

### 4.1 Confounds List (minimum 5)

"What else could explain the observed effect?"

Examples:
- measurement artifact
- selection bias / leakage
- proxy mismatch (metric doesn't measure what we think)
- numerical instability
- dataset idiosyncrasy
- prompt artifact / format sensitivity

### 4.2 Alternative Hypotheses (minimum 3)

"Competing mechanisms consistent with the same observations."

Format: `Alt-H#: mechanism → predicted distinguishing signature`

### 4.3 Null Tests (minimum 3)

"What would we run that should kill the effect if it's spurious?"

Must include at least:
- **Permutation/shuffle control**
- **Placebo/constant-potential control** (or analogous "remove the claimed mechanism")
- **Covariate control** (e.g., perplexity/uncertainty baseline)

### 4.4 Scope Reductions (minimum 3)

"Where does this claim NOT apply?"

You must name at least:
- a parameter regime
- an architecture/model class
- a data regime (distribution shift / adversarial prompts)

### 4.5 Calibration Check (explicit)

"What would change my mind?"

Must specify:
- the single most damaging result
- the threshold for falsification
- what evidence level the claim downgrades to if falsified

### 4.6 Attack Plan (minimum 3 experiments)

Concrete steps with:
- inputs
- method
- expected outcomes under claim vs alternatives
- acceptance thresholds

### 4.7 Verdict + Evidence Level Recommendation

One of:
- **PASS** (advance allowed)
- **PASS WITH CONDITIONS** (advance gated on specified checks)
- **REVISE** (claim must be rewritten/scope-reduced)
- **FAIL** (claim returns to Builder or is downgraded to Lane C / E0)

Must include recommended evidence level (E0–E5) and lane.

---

## 5. Pass/Fail Gates

A claim cannot advance unless:

### PASS conditions

- All required outputs exist
- At least 1 null test is already executed **or** is immediately executable with available artifacts
- Confounds are addressed either by:
  - existing evidence, or
  - explicit conditions added to claim scope ("holds only if …")

### FAIL conditions (any triggers)

- Claim relies on an artifact that cannot be located or reproduced
- Red Team identifies a confound that plausibly explains the effect and no distinguishing test exists
- The claim is unfalsifiable as written (no conceivable result would change belief)
- The lane is misassigned (e.g., interpretive story presented as measured fact)

**FAIL action:** claim is downgraded to **E0** or moved to **Lane C**, and must not be used as dependency.

---

## 6. Documentation Standard (Artifact Conservation)

Each RM-02 pass must produce a durable artifact:

- `case-studies/<project>/red-team/RM-02_<claim-id>_<date>.md`
  - or `research/red-team/RM-02_<claim-id>_<date>.md` (if no case-study yet)

Additionally:
- Link the RM-02 artifact from the Claim Card
- If outcomes change decisions, log a **Decision Trail** entry (RM-03 when available; until then, add a "Decision Trail" section)

---

## 7. Lane Discipline (Three-Lane Split Enforcement)

RM-02 applies differently by lane:

- **Lane A (Measured):** Red Team prioritizes measurement validity, confounds, and reproducibility.
- **Lane B (Modeled/Derived):** Red Team prioritizes derivation correctness, assumption audit, and model-data correspondence.
- **Lane C (Story/Meaning):** Red Team checks for authority laundering:
  - Are we implying evidence stronger than it is?
  - Are we importing metaphors as mechanisms?

---

## 8. Minimal Template (Copy/Paste)

> Recommended file: `templates/red-team-template.md`

### RM-02 Red-Team Report

**Claim ID:**
**Lane (A/B):**
**Proposed Evidence Level (E0–E5):**
**Claim (precise):**
**Scope (applies / does not apply):**
**Dependencies:**
**Artifacts (links):**

#### 1) Confounds (≥5)
- C1:
- C2:
- C3:
- C4:
- C5:

#### 2) Alternative Hypotheses (≥3)
- Alt-H1:
- Alt-H2:
- Alt-H3:

#### 3) Null Tests (≥3)
- N1:
- N2:
- N3:

#### 4) Scope Reductions (≥3)
- S1:
- S2:
- S3:

#### 5) Calibration Check
- What would change my mind:
- Falsification threshold:
- Downgrade action if falsified:

#### 6) Attack Plan (≥3 experiments)
- E1: method / expected under claim / expected under alternatives / thresholds
- E2: ...
- E3: ...

#### 7) Verdict
- PASS / PASS WITH CONDITIONS / REVISE / FAIL
- Required conditions (if any):
- Recommended Lane:
- Recommended Evidence Level:

#### 8) Decision Trail (if decision changes)
- Decision:
- Rationale:
- Alternatives considered:
- Follow-up actions:

---

## 9. Notes on Multi-Agent Use

RM-02 is compatible with distributed cognition:
- Assign one agent as Builder, one as Red Team, one as Archivist.
- The Red Team must be incentivized to "break the claim," not polish it.
- If multiple red teams disagree, default to the stricter interpretation until a reality anchor resolves it.

---

**End RM-02**
