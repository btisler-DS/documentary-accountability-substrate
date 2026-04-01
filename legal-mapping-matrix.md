# Legal Mapping Matrix: DAS and the EU AI Act

**Documentary Accountability Substrate — EU AI Act Article-to-Function Mapping**

---

## Purpose

This matrix maps DDRP and CAAP to the specific documentary, traceability, and accountability functions required by the EU AI Act (Regulation (EU) 2024/1689). The purpose is to show where each component fits structurally — not to claim that DAS satisfies the Act in full.

**Important boundary:** DAS maps to specific documentary, traceability, and accountability layers of the Act. The Act also imposes requirements around risk management, data governance, transparency, human oversight, robustness, and conformity assessment that go beyond what DDRP and CAAP address. DAS fits the documentary and accountability subset, not the whole regulation.

---

## Summary

| Act Function | DAS Component | Articles |
|-------------|--------------|---------|
| Technical documentation | DDRP | Art. 11 |
| Quality management system | DDRP | Art. 17 |
| Documentation retention | DDRP | Art. 18 |
| Fundamental rights impact assessment | DDRP | Art. 27 |
| Record-keeping / event logs | CAAP | Art. 12 |
| Automatically generated logs | CAAP | Art. 19 |
| Corrective action and duty of information | CAAP | Art. 20 |
| Cooperation with competent authorities | CAAP | Art. 21 |
| Responsibilities along the AI value chain | CAAP | Art. 25 |
| Obligations of deployers | CAAP | Art. 26 |
| Post-market monitoring | CAAP | Art. 72 |
| Reporting of serious incidents | CAAP | Art. 73 |

---

## DDRP Mappings

### Article 11 — Technical Documentation

**Act requirement:** Technical documentation for high-risk AI systems must be prepared before market placement or putting into service, and kept up to date, so authorities can assess compliance.

**DDRP fit:** DDRP transforms obligation-bearing text into repeatable, hashed evidence artifacts rather than loose narrative summaries. Technical documentation produced with DDRP satisfies the reproducibility and traceability expectations of Article 11 because the extraction process is deterministic and auditable.

---

### Article 17 — Quality Management System

**Act requirement:** A documented, systematic quality management system with written policies, procedures, instructions, regulatory compliance strategy, and modification handling.

**DDRP fit:** DDRP provides a deterministic document-review substrate for QMS policies and procedures. Where an organization must demonstrate that obligations and controls were extracted consistently from source material, DDRP produces an artifact trail that shows exactly what was extracted and under what rule set.

---

### Article 18 — Documentation Keeping

**Act requirement:** Providers must retain technical documentation, quality-management documentation, and related records for years after market placement or putting into service.

**DDRP fit:** DDRP's artifact chain produces stable, hashed outputs that can be preserved and re-run for comparison. The retention logic of Article 18 is directly served by artifacts that are reproducible and tamper-evident.

---

### Article 27 — Fundamental Rights Impact Assessment

**Act requirement:** Certain deployers of high-risk AI systems must perform a fundamental rights impact assessment before deployment.

**DDRP fit:** DDRP functions as the pre-judgment extraction layer that pulls explicit obligations, conditions, exclusions, and role assignments from governing documents before the FRIA is written. DDRP does not perform the rights balancing itself; it produces the deterministic evidence basis from which that balancing can proceed.

---

## CAAP Mappings

### Article 12 — Record-Keeping

**Act requirement:** High-risk AI systems must allow automatic recording of events over the system's lifetime, with logs sufficient for traceability, risk identification, and post-market monitoring.

**CAAP fit:** CAAP is an attribution and accountability layer around evidence objects and downstream actions. It preserves who did what with a DDRP artifact and why, in a tamper-evident, append-only chain.

---

### Article 19 — Automatically Generated Logs

**Act requirement:** Providers must keep automatically generated logs under their control for at least six months, or longer where required.

**CAAP fit:** CAAP's append-only, cryptographically chained event ledger is directly aligned with this logging-and-retention logic. Every review, approval, exception, handoff, and claim made against a DDRP artifact is preserved in the ledger.

---

### Article 20 — Corrective Actions and Duty of Information

**Act requirement:** When a system is found non-compliant or risky, the provider must take corrective action and inform relevant actors.

**CAAP fit:** Corrective action requires an auditable chain showing who identified the issue, who approved remediation, what authority they had, and what was communicated. CAAP provides this accountability backbone.

---

### Article 21 — Cooperation with Competent Authorities

**Act requirement:** Providers must cooperate with national competent authorities upon request.

**CAAP fit:** Cooperation with regulators is substantially stronger when the organization can produce an immutable trail of artifacts, decisions, role assignments, and authority assertions rather than ad hoc internal records. CAAP provides that trail.

---

### Article 25 — Responsibilities Along the AI Value Chain

**Act requirement:** Addresses when importers, distributors, deployers, or modifiers become providers, and when the original provider must cooperate and supply information.

**CAAP fit:** CAAP records attribution, authority, and handoff across actors so responsibility does not become ambiguous when a system changes hands or is substantially modified. This is one of the strongest CAAP placements in the Act.

---

### Article 26 — Obligations of Deployers of High-Risk AI Systems

**Act requirement:** Deployers must keep automatically generated logs under their control for an appropriate period, at minimum six months.

**CAAP fit:** Deployer-side accountability — who relied on what, who verified what, who escalated what — is exactly the function CAAP is designed to preserve.

---

### Article 72 — Post-Market Monitoring

**Act requirement:** Providers must establish and document a post-market monitoring system that actively collects, documents, and analyzes relevant performance data over the system's lifetime.

**CAAP fit:** CAAP is well suited to the governance side of post-market monitoring: it preserves the accountability chain around observations, escalations, classifications, and resulting actions.

---

### Article 73 — Reporting of Serious Incidents

**Act requirement:** Providers must report serious incidents to national authorities.

**CAAP fit:** Incident reporting requires traceable evidence of what happened, when it was recognized, who was notified, and what basis supported the report. CAAP provides the attribution and accountability backbone for that reporting chain. This is among the clearest operational CAAP fits in the Act.

---

## Precision Statement

> DDRP fits the EU AI Act where the law requires deterministic documentation, documentary traceability, and evidence preparation. CAAP fits where the law requires logging, role-bound accountability, value-chain responsibility, post-market monitoring, incident handling, and authority-aware audit trails.

---

## What This Matrix Does Not Claim

This matrix does not assert that DDRP and CAAP together satisfy the EU AI Act. The Act's requirements for risk management (Art. 9), data governance (Art. 10), transparency to deployers (Art. 13), human oversight (Art. 14), robustness and accuracy (Art. 15), and conformity assessment procedures (Arts. 43–51) are not addressed by DAS. DAS addresses the documentary and accountability substrate that those other obligations assume but do not specify.
