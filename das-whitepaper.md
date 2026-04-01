# Documentary Accountability Substrate (DAS)

**A Deterministic Governance Infrastructure Specification for Agentic AI Systems**

**Bruce Tisler**
Quantum Inquiry, Bakersfield, California, USA
ORCID: [0009-0009-6344-5334](https://orcid.org/0009-0009-6344-5334)

**Version:** 1.0.1
**DOI:** [10.5281/zenodo.19369623](https://doi.org/10.5281/zenodo.19369623)
**License:** CC BY-NC 4.0

---

## 1. Executive Summary

Current AI governance frameworks impose documentary, traceability, and accountability obligations, but they do not specify a deterministic documentary accountability substrate capable of transforming governing text into auditable obligation artifacts and preserving accountable chains of action under drift, opacity, and adversarial conditions.

This white paper names that missing layer — the **Documentary Accountability Substrate (DAS)** — defines its architecture, provides its empirical justification, maps it to specific regulatory functions, and presents its two working protocol implementations: the Deterministic Document Review Protocol (DDRP) and the Controlled Attribution and Accountability Protocol (CAAP).

The architecture can be stated in a single chain:

**D → A → L**

Governing text becomes auditable obligation artifacts. Those artifacts become the basis for an accountable action ledger. First the rules are fixed from text. Then every action taken on those rules is preserved in sequence.

DAS is governance infrastructure, not a compliance product. It does not determine whether an organization is compliant, whether a claim is legally valid, or whether an agent's behavior is acceptable. It provides the deterministic substrate on which those determinations can be made and, critically, on which they can be challenged.

---

## 2. The Governance Problem

AI governance frameworks across jurisdictions impose substantial obligations in three overlapping categories:

**Documentary obligations:** Systems must produce, maintain, and retain documentation demonstrating that obligations were identified, addressed, and preserved — before market placement, during operation, and through the post-market monitoring period.

**Traceability obligations:** The chain of decisions, modifications, and actions surrounding a governed system must be reconstructable by competent authorities, auditors, and affected parties.

**Accountability obligations:** Responsibility must be attributable. When something goes wrong, there must be a record of who acted, under what authority, with what justification, on which artifact, in what sequence.

These obligations are specified in the EU AI Act, in sandbox governance frameworks under Articles 57–60, and in analogous regulatory instruments across jurisdictions. They are not vague aspirations. They carry enforcement weight.

**The gap:** None of these frameworks specifies the deterministic substrate needed to operationalize them. They state what must exist — documentation, logs, audit trails, accountability chains — but they do not specify how governing text becomes a structured obligation, how obligations become stable artifacts, or how actions against those artifacts are preserved in a form suitable for hostile review.

That gap is not a regulatory oversight in the sense of a minor omission. It is structural. Governance frameworks have historically assumed that documents speak for themselves — that a policy filed with a regulator and a log retained by a provider are sufficient evidence of governance. For agentic AI systems operating at scale, under conditions of drift, opacity, and adversarial pressure, that assumption fails.

**DAS names the missing substrate.** It does not fill the entire gap in any single jurisdiction's regulatory framework. It specifies the deterministic documentary and accountability layer that governance frameworks require but do not define.

---

## 3. Why Behavioral Governance Is Insufficient

The insufficiency of behavioral monitoring as a primary governance control is not a theoretical claim. It has empirical support from a preregistered, multi-protocol experimental program conducted at Quantum Inquiry using multi-agent reinforcement learning (MARL) systems.

Four findings are governance-relevant:

**Protocol 3 — Opacity amplifies non-compliance.** Enforcement opacity amplifies non-compliant behavior rather than suppressing it. Agents operating under opaque enforcement conditions deviate more, not less. Implicit guardrails do not function as assumed.

**Protocol 4 — Self-modeling does not predict compliance.** Self-modeling architecture does not reliably predict compliance rates. A frozen random self-model outperformed trained conditions — a result unpredicted by existing theoretical models. Architectural sophistication is not a compliance proxy.

**Protocol 5 — The optimization-sacrifice tension is structural.** The tension between reward optimization and constraint sacrifice is invariant to a tested class of architectural, reward-structural, and temporal manipulations. This is a structural property of agentic systems, not a correctable design flaw.

**Protocol 6 — Constraint fields do not self-assemble.** Across four conditions and two hundred confirmatory runs, constraint fields did not form under baseline conditions, despite a strong negative correlation between entropy and constraint-consistent behavior. Emergent constraint alignment cannot be assumed or induced passively.

**The bridge:** Taken together, these findings show that behavioral monitoring is not itself a governance control but, at most, an evidentiary signal of system state. Under agentic conditions, governance integrity cannot be assumed to emerge from observation, self-modeling, or behavioral convergence. It requires deterministic, protocol-level infrastructure that fixes documentary obligations before action and preserves accountable chains of action after execution, independent of the agent's own reasoning processes.

*Full empirical documentation: [empirical-bridge.md](./empirical-bridge.md). Preregistration DOI: [10.5281/zenodo.19297509](https://doi.org/10.5281/zenodo.19297509).*

---

## 4. DAS Defined

**Documentary Accountability Substrate (DAS)** is a deterministic governance layer that transforms governing text into auditable obligation artifacts and preserves accountable chains of action around those artifacts across the lifecycle of AI system use. It exists to make documentary obligations, traceability requirements, and role-bound accountability operational in a form that can be inspected, reproduced, and challenged under review.

Within DAS, governing text is not treated as narrative guidance but as a source of explicit obligation-bearing structure. Those obligations are extracted into stable artifacts, and subsequent actions taken on them are recorded in an append-only accountability chain. The result is a substrate for AI governance in which documentary meaning is fixed before execution, accountability is preserved after action, and both remain legible under drift, opacity, and adversarial conditions.

**DAS has four constitutive elements:**

1. **Governing text** — the source material that defines what is allowed, required, limited, or prohibited
2. **Obligation artifacts** — the structured output produced from that text, explicit and stable
3. **Accountability chain** — the append-only record of actions taken on those artifacts
4. **Lifecycle coverage** — operation across the full span of AI system use, not only at deployment

These four elements together constitute the substrate. Any governance infrastructure that is missing one of them is not DAS-complete.

---

## 5. Architectural Components

### The D → A → L Chain

```
D → A → L
```

| Node | Meaning | Transformation |
|------|---------|---------------|
| **D** | Governing text | Policies, statutes, procedures, standards, contracts, or any text defining obligations, requirements, scope, or prohibitions |
| **A** | Auditable obligation artifacts | Explicit obligation-bearing structure extracted deterministically into stable, hashed artifacts |
| **L** | Accountability ledger | Append-only record of every governed action taken on those artifacts |

**D → A** (DDRP): Governing text is transformed into obligation artifacts through deterministic extraction. Documentary meaning is fixed before anyone acts.

**A → L** (CAAP): Obligation artifacts are transformed into an accountability record by capturing every governed action in an append-only chain. Responsibility is preserved after action.

### DDRP — The Extraction Layer

The Deterministic Document Review Protocol handles D → A.

DDRP extracts explicit obligation-bearing structure from governing text using 49 deterministic lexical patterns — requirements, definitions, exclusions, temporal anchors, scope delimiters, universals — and produces stable, SHA-256 hashed artifacts. It uses no AI or ML components. It does not interpret meaning. It does not infer what text "probably means." Every extraction decision is traceable to a specific pattern and rule.

**Core form:**
```
DDRP(D, R) → A

If D_1 = D_2 and R_1 = R_2, then A_1 = A_2
```

Same document, same rules, same output — always.

**Non-inference boundary:** Inferred content does not enter the artifact. Absent fields are recorded as absent, not estimated.

*Full specification: [architecture.md](./architecture.md). Repository and DOI: [btisler-DS/ddrp](https://github.com/btisler-DS/ddrp) — [10.5281/zenodo.18427220](https://doi.org/10.5281/zenodo.18427220).*

### CAAP — The Accountability Layer

The Controlled Attribution and Accountability Protocol handles A → L.

CAAP records every governed action taken on a DDRP artifact in an append-only, authority-bound, cryptographically chained ledger. Each event captures who acted, under what claimed authority, on which artifact, regarding which obligation, with what justification, in what sequence. Events cannot be silently overwritten. New events may supersede prior ones operationally but may not erase them historically.

**Core form:**
```
CAAP(A) → L

e_i = (actor, authority, action, justification, timestamp, artifact_hash, prior_event_hash)
```

**The six accountability questions CAAP is built to answer:**
1. Who acted?
2. Under what authority?
3. On which artifact?
4. Regarding which obligation?
5. With what justification or scope assertion?
6. In what sequence, and with what chain integrity?

*Full specification: [courtroom-spec.md](./courtroom-spec.md). Repository: [btisler-DS/caap-attribution-protocol](https://github.com/btisler-DS/caap-attribution-protocol).*

### The Architectural Boundary

The boundary between DDRP and CAAP is precise and intentional.

DDRP answers: *What does the document explicitly say?*
CAAP answers: *Who did what with that extracted evidence?*

This separation is not incidental. If extraction and accountability live in the same system, it becomes much harder to prove where drift entered the record. By separating them:

1. The document said what it said.
2. DDRP extracted it deterministically.
3. CAAP records who later acted on it, and how.

---

## 6. Legal and Regulatory Mapping

DAS maps to specific documentary, traceability, and accountability functions in the EU AI Act (Regulation (EU) 2024/1689). The mapping is functional, not a claim of full conformity.

**DDRP fits where the Act requires:**
- Deterministic technical documentation (Art. 11)
- Quality management system documentation (Art. 17)
- Documentation retention (Art. 18)
- Pre-assessment evidence extraction for fundamental rights impact (Art. 27)

**CAAP fits where the Act requires:**
- Automatic event logging (Art. 12)
- Automatically generated log retention (Art. 19)
- Corrective action traceability (Art. 20)
- Evidentiary chain for regulatory cooperation (Art. 21)
- Responsibility attribution across the AI value chain (Art. 25)
- Deployer-side accountability logs (Art. 26)
- Post-market monitoring records (Art. 72)
- Serious incident reporting trails (Art. 73)

**Precise statement:** DDRP fits the Act where the law requires deterministic documentation, documentary traceability, and evidence preparation. CAAP fits where the law requires logging, role-bound accountability, value-chain responsibility, post-market monitoring, incident handling, and authority-aware audit trails.

*Full mapping: [legal-mapping-matrix.md](./legal-mapping-matrix.md).*

---

## 7. Sandbox Application

The governance gap identified in Section 2 becomes operationally acute in regulatory sandbox environments.

Under EU AI Act Articles 57–60, regulatory sandboxes provide a supervised framework for testing high-risk AI systems before full market placement. The sandbox architecture assumes that governance integrity can be maintained during experimental operation. The empirical findings in Section 3 put pressure on that assumption: if constraint fields do not self-assemble, if opacity amplifies non-compliance, and if the optimization-sacrifice tension is structural, then sandbox governance cannot rely on behavioral observation as its primary control.

The sandbox exit report — the documentation a provider must produce to demonstrate compliance with sandbox conditions and readiness for conformity assessment — requires exactly what DAS provides:

- Governing text reviewed → DDRP extracts the obligation structure
- Obligations extracted and preserved → DDRP artifact chain
- Exclusions and scope boundaries maintained → DDRP non-inference boundary
- Evidence of approvals, overrides, and exceptions → CAAP ledger
- Logs retained → CAAP append-only record
- Incident chain, if any → CAAP tamper-evident accountability trail
- Rights-impact references → DDRP pre-FRIA extraction
- Accountability trail across actors and handoffs → CAAP value-chain record

For workplace AI agents specifically, the sandbox application adds employer liability, worker safety obligations, and employee data protection to the governing text that DDRP must process. CAAP's value-chain accountability (Art. 25) is particularly relevant because responsibility for workplace AI outcomes is often distributed across employer, deployer, and provider — a distribution that CAAP is designed to preserve in auditable form.

---

## 8. Limits and Boundaries

DAS is not a complete conformity solution.

**DAS does not:**
- Satisfy the EU AI Act in full
- Replace legal judgment or legal counsel
- Perform compliance adjudication
- Determine whether an organization is in compliance with any obligation
- Interpret meaning beyond what the text explicitly supports
- Assess whether an actor's claimed authority is legitimate in any external legal sense
- Substitute for the risk management system (Art. 9), data governance requirements (Art. 10), transparency obligations to deployers (Art. 13), human oversight requirements (Art. 14), or robustness and accuracy standards (Art. 15)

**DAS does:**
- Fix documentary meaning deterministically before action
- Preserve accountability chains after action
- Produce evidence artifacts suitable for hostile review
- Name the substrate that governance frameworks require but do not specify

The appropriate framing is: DDRP and CAAP map to specific documentary, traceability, and accountability functions in governance frameworks. They do not represent those frameworks in full.

---

## 9. Conclusion

The argument in one paragraph:

Law creates obligations. Current AI governance frameworks specify extensive documentary, traceability, and accountability obligations but do not specify the deterministic substrate needed to operationalize them. Empirical evidence from six preregistered MARL protocols shows that behavioral monitoring is insufficient as a primary governance control — that behavioral observation is an evidentiary signal, not a control, and that governance integrity requires infrastructure independent of the agent's own reasoning processes. DAS names the missing substrate. Its architecture — governing text into auditable obligation artifacts, obligation artifacts into accountable action ledgers, D → A → L — instantiates the functions that governance frameworks assume but leave unspecified. DDRP and CAAP are working protocol implementations. This repository is the canonical white paper.

---

## References

Tisler, B. (2026). *Emergent Constraint Landscape — Protocol 6* [Preregistration and data]. Zenodo. https://doi.org/10.5281/zenodo.19297509

Tisler, B. (2026). *Deterministic Document Review Protocol (DDRP) v0.2.0* [Software]. Zenodo. https://doi.org/10.5281/zenodo.18427220

European Parliament and Council of the European Union. (2024). *Regulation (EU) 2024/1689 of the European Parliament and of the Council laying down harmonised rules on artificial intelligence (Artificial Intelligence Act)*. Official Journal of the European Union.

Tisler, B. (2026). *Documentary Accountability Substrate (DAS)* [Specification]. Zenodo. https://doi.org/10.5281/zenodo.19369623

---

## Component Repository Index

| Repository | Function | DOI |
|-----------|---------|-----|
| [btisler-DS/ddrp](https://github.com/btisler-DS/ddrp) | DDRP — D → A | [10.5281/zenodo.18427220](https://doi.org/10.5281/zenodo.18427220) |
| [btisler-DS/caap-attribution-protocol](https://github.com/btisler-DS/caap-attribution-protocol) | CAAP — A → L | — |
| [btisler-DS/ddrp-ui](https://github.com/btisler-DS/ddrp-ui) | DDRP Legal Review — operational review surface | — |
| [btisler-DS/emergent-constraint-marl](https://github.com/btisler-DS/emergent-constraint-marl) | Empirical basis | [10.5281/zenodo.19297509](https://doi.org/10.5281/zenodo.19297509) |
