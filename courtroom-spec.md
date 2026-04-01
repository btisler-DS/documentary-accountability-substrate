# Courtroom Specification: The Six Accountability Questions

**CAAP Accountability Protocol — Legal Legibility Standard**

---

## Purpose

A governance system that cannot answer basic questions about who did what and why is not suitable for legal, regulatory, or audit review. This specification defines the six accountability questions that the Controlled Attribution and Accountability Protocol (CAAP) is built to answer, and shows how the protocol structure maps to each question.

The standard is not elegance. The standard is inspectability under hostile review.

---

## The Six Questions

Every governed action in CAAP must be answerable against all six of the following:

| # | Question | CAAP Field |
|---|---------|-----------|
| 1 | **Who acted?** | `u_i` — actor identity |
| 2 | **Under what authority?** | `rho_i` — role or claimed authority basis |
| 3 | **On which artifact?** | `h(A)` — hash of the referenced DDRP artifact |
| 4 | **Regarding which obligation?** | obligation reference within artifact `A` |
| 5 | **With what justification or scope assertion?** | `j_i` — explicit justification supplied |
| 6 | **In what sequence, and with what chain integrity?** | `h(e_(i-1))` — hash of prior event; append-only ledger |

An event that cannot be answered against all six questions is not a valid accountable event under the CAAP protocol.

---

## Why Six

These questions map to the legal accountability structure required in any governance context where responsibility must be traceable:

- **Questions 1 and 2** establish *who* and *by what right* — the actor and the authority claim.
- **Questions 3 and 4** establish *what* — the specific artifact and the specific obligation at issue.
- **Question 5** establishes *why* — the stated basis for the action.
- **Question 6** establishes *when and in what sequence* — and whether the record has been altered.

Together they answer the question a court, regulator, or auditor would ask: *"Can we reconstruct exactly what happened, who was responsible, and whether the record is intact?"*

---

## Protocol Mapping

### Event Structure

```
e_i = (u_i, rho_i, act_i, j_i, tau_i, h(A), h(e_(i-1)))
```

| Field | Question Answered |
|-------|------------------|
| `u_i` | Q1: Who acted |
| `rho_i` | Q2: Under what authority |
| `h(A)` | Q3: On which artifact |
| obligation ref | Q4: Regarding which obligation |
| `j_i` | Q5: With what justification |
| `h(e_(i-1))` | Q6: In what sequence / chain integrity |

### Validity Rule

An event `e_i` is valid only when all of the following hold:

```
Valid(e_i) = true iff:
  - artifact A exists
  - h(A) matches the referenced artifact
  - u_i is identified
  - rho_i is present
  - act_i is a recognized action type
  - j_i is non-empty and within scope
  - h(e_(i-1)) matches the current ledger state
```

If any condition fails: `Valid(e_i) = false`

### No-Silent-Overwrite Rule

```
e_(i+1) ≠ delete(e_i)
e_(i+1) = supersede(e_i)
```

History is preserved, not erased. A court reviewing the ledger can see both the original action and any subsequent modification.

### Scope Assertion Rule

```
Claim(e_i, O) ⇒ Supported(A, O)
```

If an actor claims that an obligation `O` applies, that claim must be grounded in the DDRP artifact. Claims not supported by the artifact are flagged as unsupported attribution.

---

## Whiteboard Version

The minimal legal representation of CAAP:

```
1. A = immutable extracted artifact (from DDRP)
2. e_i = actor + authority + action + justification + time
3. Each e_i references A by hash
4. Each e_i references the prior event by hash
5. An event without actor, authority, or justification is invalid
6. New actions append; they do not erase history
```

That is sufficient to explain the logic to a court.

---

## Relation to DDRP

DDRP answers: *What does the document explicitly say?*

CAAP answers: *Who later did what with that extracted evidence, under what authority, with what justification, and in what sequence?*

The six questions are only answerable because DDRP has already fixed the artifact. Without a deterministic, immutable artifact as the reference object, questions 3 and 4 have no stable answer. The chain depends on the substrate.

---

## What CAAP Does Not Do

CAAP does not interpret obligations, assess compliance, or determine whether an actor's authority claim is legitimate in any external legal sense. It records what was claimed, who claimed it, and when. The legitimacy of those claims is a matter for downstream legal review — CAAP provides the evidence layer that makes that review possible.
