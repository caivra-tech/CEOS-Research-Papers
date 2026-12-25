# CEOS Research Papers

**Public research portfolio of Caivra Tech LLC covering CEOS, authority-bound execution, and AI relationship governance.**

CEOS is a research and engineering program investigating how autonomous software-engineering systems can operate inside deterministic authority, exact-state, capability, validation, evidence, recovery, and canonicalization boundaries.

This repository is the **public research-publication corpus** for these three research programs. It is intentionally separate from the CEOS implementation repositories: publication artifacts live here; implementation authority and runtime state do not.

> **Research-status rule:** publication in this repository does not imply peer review, production deployment, runtime authorization, formal proof, or empirical confirmation unless the individual paper explicitly provides evidence for that claim.

## Research program

The portfolio originated in CEOS research and studies a central systems question:

> **How can probabilistic machine intelligence participate in consequential software engineering without becoming sovereign over the state it is permitted to change?**

The working architectural answer separates probabilistic cognition from deterministic execution authority. Models may investigate, hypothesize, plan, critique, predict, and propose. Governed mechanisms determine whether a proposed transition is admissible, what capability may be exercised, whether the underlying state remains fresh, what validation is required, what evidence exists, and whether the result may become canonical.

Primary research areas include deterministic authority; bounded capability; exact-state admission; dispatch-time freshness; transactional engineering; ambiguous external outcomes; evidence and causal reconstruction; multi-agent orchestration; authority attenuation; Digital Twins; prompt-injection containment; assurance semantics; distributed fencing and recovery; governed model routing; context continuity; compute economics; formal methods; and adversarial benchmarking.

## Publications

All three papers are distinct works by Christian Serrano, Caivra Tech LLC. None is represented as peer reviewed.

| Paper | Research ID and title | Version | Date | Archival status |
|---|---|---|---|---|
| 001 | [CEOS-RP-001 — CEOS Infrastructure as a Governed Transactional Assurance Substrate for Autonomous Software Engineering](papers/CEOS-RP-001/README.md) | v1.0 | 2026-09-26 | [PDF](papers/CEOS-RP-001/CEOS_Infrastructure_Scientific_Research_Paper_2026.pdf) and [DOCX](papers/CEOS-RP-001/CEOS_Infrastructure_Scientific_Research_Paper_2026.docx); [Zenodo DOI](https://doi.org/10.5281/zenodo.22991325) |
| 002 | [CC-RP-001 — Authority-Bound Execution for Agentic Systems: A Formal Architecture for Provenance-Validated Admission, Revocation Fencing, and Recoverable Effects](papers/CC-RP-001/README.md) | v0.5 | 2026-10-30 | [PDF](papers/CC-RP-001/CC-RP-001_ABE_v0.5_EXACT_FROZEN_SHA256_28d0.pdf); [Zenodo DOI](https://doi.org/10.5281/zenodo.23823408) |
| 003 | [ARG-RP-001 — AI Relationship Governance: Governing Collective Autonomy in Multi-Agent and Swarm Systems](papers/ARG-RP-001/README.md) | v1.0-rc2 | 2026-12-24 | [PDF](papers/ARG-RP-001/ARG-Preprint-003-v1.0-rc2.pdf) and [Markdown](papers/ARG-RP-001/ARG-Preprint-003-v1.0-rc2.md); [Zenodo DOI](https://doi.org/10.5281/zenodo.25611983) |

### Paper 001 — CEOS Infrastructure

Formal systems architecture, security model and falsifiable research program covering governed transactional software engineering, authority, evidence and recovery.

### Paper 002 — Authority-Bound Execution

Theoretical research on provenance-validated admission, revocation fencing and recoverable effects. No completed model checking, controlled benchmarks or production validation is claimed.

### Paper 003 — AI Relationship Governance

Conceptual architecture for evidence-aware oversight of operational relationships and collective authorization in multi-agent and swarm systems. Incremental governance value remains a research question, not an established empirical result.

## Epistemic classification

| Class | Meaning |
|---|---|
| **Canonical CEOS fact** | Defined by the applicable CEOS architecture, authority, lexicon, or policy. |
| **Live repository observation** | Directly observed in a specified repository revision, source tree, validation result, or development record. |
| **External technical fact** | Supported by cited standards, research, or technical literature outside CEOS. |
| **Analytical formalization / hypothesis** | A mathematical model, proposed interpretation, or testable hypothesis requiring separate validation. |

This distinction is mandatory because **implemented capability is not deployment authority; validation is not canonical admission; evidence is not authority; simulation is not observation; and model confidence is not proof**.

## Repository structure

The corpus contains repository-level citation, governance, research-integrity, security, contribution, and rights documents plus a dedicated directory for each numbered paper, with a PDF for every paper and editable sources where available. Future experiments, benchmark corpora, formal specifications, and supplementary artifacts may be added as the research program matures.

## Citation

Repository-level citation metadata is provided in **CITATION.cff**. Each paper carries publication-specific metadata. Use the exact-version DOI for each of the three papers. For repository-specific artifacts, also cite the immutable Git commit.

## Research integrity

The repository follows a falsification-first policy: distinguish observation from inference; distinguish implemented from planned behavior; state assumptions and limitations; preserve negative and contradictory evidence; avoid treating architecture as empirical proof; prefer tests capable of falsifying claims; bind reproducibility statements to exact versions; and correct published errors transparently.

See [Research integrity](RESEARCH_INTEGRITY.md), [Governance](GOVERNANCE.md), [Contributing](CONTRIBUTING.md), [Security](SECURITY.md) and [Publication history](RELEASES.md).

## Relationship to CEOS implementation

This repository **does not control CEOS runtime or implementation authority**. It is a publication surface. References to CEOS source revisions are evidence anchors only. Research papers must not be interpreted as authority-state changes, deployment approvals, release approvals, or capability grants.

## Publication lifecycle

**Working Draft → Technical Research Preprint → Versioned GitHub Release → Archival Deposit / DOI → External Technical Review → Revised Preprint → Conference / Journal Submission where appropriate.**

Versions should remain historically recoverable. Material corrections should be documented.

## License and rights

No open-source software license is currently granted for the research corpus. See [Rights and license status](LICENSE-STATUS.md). The published PDFs for papers 002 and 003 are licensed CC BY 4.0; this does not grant a blanket license to other repository artifacts. Any future software, datasets, or benchmark assets may receive separate licenses explicitly appropriate to those artifacts.

## Maintainer

**Christian Serrano**  
Caivra Tech LLC  
CEOS Research
ResearchGate: [Christian Serrano](https://www.researchgate.net/profile/Christian-Serrano-8)

ORCID: [0009-0009-8778-5800](https://orcid.org/0009-0009-8778-5800)

---

*CEOS Research Papers is a technical research repository. Preprints are research communications and should not be represented as peer-reviewed publications unless and until they have completed an applicable peer-review process.*
