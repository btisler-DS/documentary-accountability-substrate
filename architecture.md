# DAS Architecture: D → A → L

**Documentary Accountability Substrate — Subsystem Specification**

---

## Overview

The Documentary Accountability Substrate (DAS) is a two-protocol governance layer. Its architecture can be expressed as a deterministic chain:

```
D → A → L
```

Where:

- **D** = governing text
- **A** = auditable obligation artifacts
- **L** = accountability ledger

Each transformation in the chain has a distinct protocol, fixed boundaries, and a formal determinism claim.

---

## Subsystem Boundaries

### DDRP: D → A

The **Deterministic Document Review Protocol (DDRP)** handles the first transformation.

**Function:** Convert explicit obligation-bearing structure in governing text into stable, auditable artifacts.

**What enters:** A source document — policy, statute, procedure, contract, standard, or any text that defines obligations, requirements, scope, exclusions, or role assignments.

**What exits:** A structured artifact set containing every obligation-bearing element the text explicitly supports, hashed and version-stamped for reproducibility.

**Core rule:**

```
DDRP(D, R) → A
```

Given document `D` and fixed rule set `R`, DDRP produces artifact set `A`.

**Determinism claim:**

```
If D_1 = D_2 and R_1 = R_2, then A_1 = A_2
```

Same document, same rules, same output — always.

**Non-inference boundary:**

```
I(x) ∉ A
```

Inferred content does not enter the artifact. Only explicit textual support may populate the output.

**Absence rule:**

```
Support(s_i, f) = false ⇒ A[f] = null
```

If a field is not explicitly supported in the text, it is recorded as absent — not estimated, not inferred.

**Extraction logic:** For each clause `s_i`, DDRP tests for explicit operator presence:

| Operator | Examples |
|----------|---------|
| `Req(s_i)` — requirement | "must", "shall", "required to" |
| `Def(s_i)` — definition | "defined as", "means", "refers to" |
| `Exc(s_i)` — exclusion | "does not apply", "except where", "excludes" |
| `Tmp(s_i)` — temporal anchor | "within", "no later than", "before" |
| `Scp(s_i)` — scope delimiter | "applies to", "limited to", "only where" |
| `Uni(s_i)` — universal | "all", "every", "none" |

If qualifying structure is present, DDRP extracts:

```
E(s_i) = {o, w, t, l, y, h, c}
```

Where:
- `o` = operator type
- `w` = who (actor or obligated party)
- `t` = what (obligation content)
- `l` = when / temporal condition
- `y` = why, if explicitly stated
- `h` = how, if explicitly stated
- `c` = conditions, scope, or exclusions

If no qualifying operator is present: `E(s_i) = ∅`

The artifact set is the union of all non-empty extractions:

```
A = ⋃ E(s_i) for all s_i where Extractable(s_i, R) = 1
```

**DDRP does not:**
- Interpret meaning
- Assess compliance
- Infer intent
- Make recommendations
- Use probabilistic or AI/ML components

---

### CAAP: A → L

The **Controlled Attribution and Accountability Protocol (CAAP)** handles the second transformation.

**Function:** Record every governed action taken on a DDRP artifact in an append-only, authority-bound accountability ledger.

**What enters:** An immutable DDRP artifact, referenced by hash and version only.

**What exits:** An append-only ledger of accountable events around that artifact.

**Core rule:**

```
CAAP(A) → L
```

Given immutable artifact `A`, CAAP produces accountability ledger `L`.

**Event structure:**

```
e_i = (u_i, rho_i, act_i, j_i, tau_i, h(A), h(e_(i-1)))
```

Where:
- `u_i` = actor
- `rho_i` = role or claimed authority
- `act_i` = action taken
- `j_i` = justification supplied
- `tau_i` = timestamp
- `h(A)` = hash of the referenced artifact
- `h(e_(i-1))` = hash of the prior event (chain link)

**Determinism claim:**

```
If A_1 = A_2 and E_1 = E_2, then L_1 = L_2
```

Same artifact, same event history, same ledger — always.

**Immutability rule:**

```
A' = A
```

CAAP records action *about* the artifact. It does not alter the artifact.

**Validity rule:**

An event is valid only if:
- The artifact exists and its hash matches
- The actor is identified
- The claimed authority is present
- The justification is non-empty and within scope
- The prior event hash matches the current ledger state

**No-silent-overwrite rule:**

```
e_(i+1) ≠ delete(e_i)
e_(i+1) = supersede(e_i)
```

New events may override operationally but may not erase history.

**Scope rule:**

```
Claim(e_i, O) ⇒ Supported(A, O)
```

A claim that a document imposes obligation `O` must be anchored to the DDRP artifact. Unsupported claims are flagged.

**CAAP does not:**
- Interpret obligations
- Re-evaluate extraction correctness
- Modify obligation structure
- Add inferred fields
- Perform lexical or semantic analysis

---

## The Combined Chain

```
D → A → L
```

In plain terms:

1. Governing text enters DDRP
2. DDRP extracts explicit obligation-bearing structure into a fixed, hashed artifact
3. That artifact enters CAAP
4. CAAP records every subsequent governed action in an append-only chain

The result is a substrate in which:

- **Documentary meaning is fixed before execution** (D → A)
- **Accountability is preserved after action** (A → L)
- **Both remain legible under drift, opacity, and adversarial conditions**

---

## Compact Whiteboard Version

```
DDRP: D → A     (governing text → auditable obligation artifact)
CAAP: A → L     (obligation artifact → accountable event ledger)

DDRP proves what the document said.
CAAP proves who did what with that proof.
```

---

## What DAS Does Not Do

DAS does not satisfy the EU AI Act in full. It does not replace legal judgment, perform compliance adjudication, or infer meaning beyond explicit textual support. It names and instantiates the documentary and accountability substrate that governance frameworks require but do not specify.
