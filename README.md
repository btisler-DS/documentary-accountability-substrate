# Documentary Accountability Substrate (DAS)

**Version:** 1.0.1
**DOI:** [10.5281/zenodo.19369623](https://doi.org/10.5281/zenodo.19369623)
**License:** [CC BY 4.0](./LICENSE)
**Author:** Bruce Tisler, Quantum Inquiry — ORCID [0009-0009-6344-5334](https://orcid.org/0009-0009-6344-5334)

---

## What Is DAS

**Documentary Accountability Substrate (DAS)** is a deterministic governance layer that transforms governing text into auditable obligation artifacts and preserves accountable chains of action around those artifacts across the lifecycle of AI system use. It exists to make documentary obligations, traceability requirements, and role-bound accountability operational in a form that can be inspected, reproduced, and challenged under review. Within DAS, governing text is not treated as narrative guidance but as a source of explicit obligation-bearing structure; those obligations are extracted into stable artifacts, and subsequent actions taken on them are recorded in an append-only accountability chain. The result is a substrate for AI governance in which documentary meaning is fixed before execution, accountability is preserved after action, and both remain legible under drift, opacity, and adversarial conditions.

---

## The Architecture: D → A → L

**D → A → L** means: governing text becomes auditable obligation artifacts, and those artifacts become the basis for an accountable action ledger. First the rules are fixed from text; then every action taken on those rules is preserved in sequence.

| Node | Stands For | Function |
|------|-----------|----------|
| **D** | Governing text | Policies, statutes, procedures, standards, contracts, or any text that defines what is allowed, required, limited, or prohibited |
| **A** | Auditable obligation artifacts | Structured output extracted from governing text — explicit obligation-bearing structure turned into stable artifacts that can be reviewed, rerun, compared, and challenged |
| **L** | Accountability ledger | Append-only record of what people or systems did with those artifacts: who acted, under what authority, on which artifact, with what justification, and in what sequence |

**Transformation D → A:** Governing text is transformed into auditable obligation artifacts through deterministic extraction. Documentary meaning is fixed before anyone acts on it.

**Transformation A → L:** Obligation artifacts are transformed into an accountability record by capturing every governed action taken on them in an append-only chain. Responsibility, traceability, and reviewability are preserved after action occurs.

---

## This Repository

This repository is the canonical white paper and synthesis layer for DAS. It does not replace or absorb the component repositories. It exists to present the governance architecture in a stable, legible, citable form suitable for academic citation, legal reference, and regulatory review.

**Central claim:** Current AI governance frameworks impose documentary, traceability, and accountability obligations, but they do not specify a deterministic documentary accountability substrate capable of transforming governing text into auditable obligation artifacts and preserving accountable chains of action under drift, opacity, and adversarial conditions.

---

## Repository Contents

| File | Purpose |
|------|---------|
| [das-whitepaper.md](./das-whitepaper.md) | Primary standalone white paper presenting the full DAS argument |
| [architecture.md](./architecture.md) | D → A → L architecture with subsystem boundaries and formal notation |
| [courtroom-spec.md](./courtroom-spec.md) | Six accountability questions and whiteboard logic for CAAP |
| [empirical-bridge.md](./empirical-bridge.md) | Bridge from MARL empirical findings to documentary necessity |
| [legal-mapping-matrix.md](./legal-mapping-matrix.md) | EU AI Act article-to-DAS component mapping |
| [CITATION.cff](./CITATION.cff) | Citation metadata for Zenodo deposit |
| [LICENSE](./LICENSE) | CC BY-NC 4.0 |

---

## Component Repositories

DAS is instantiated by two working protocol implementations:

| Repository | Function | DOI |
|-----------|---------|-----|
| [ddrp](https://github.com/btisler-DS/ddrp) | Deterministic Document Review Protocol — D → A | [10.5281/zenodo.18427220](https://doi.org/10.5281/zenodo.18427220) |
| [caap-attribution-protocol](https://github.com/btisler-DS/caap-attribution-protocol) | Controlled Attribution and Accountability Protocol — A → L | — |
| [ddrp-ui](https://github.com/btisler-DS/ddrp-ui) | DDRP Legal Review — operational review surface | — |
| [emergent-constraint-marl](https://github.com/btisler-DS/emergent-constraint-marl) | Empirical basis — constraint emergence in MARL systems | [10.5281/zenodo.19297509](https://doi.org/10.5281/zenodo.19297509) |

---

## Licensing & Attribution

- **Original research prose, specifications and diagrams:** [CC BY 4.0](LICENSE) ([LICENSE-DOCS](LICENSE-DOCS)).
- **Attribution, scope and names:** [NOTICE](NOTICE). Changes must be indicated when CC BY 4.0 requires.
- **External contributions:** [CLA.md](CLA.md) and [CONTRIBUTING.md](CONTRIBUTING.md); CLA acceptance requires manual verification.
- **Separate proprietary commercial licensing:** https://tracestack.systems.

This revision does not revoke permissions already granted for copies obtained under CC BY-NC 4.0.

Repo structure and formatting prepared with programmer assistance. Conceptual definitions, legal framing, and white paper claims are author-controlled content by Bruce Tisler.
