---
title: 'AI Relationship Governance: Governing Collective Autonomy in Multi-Agent and Swarm Systems'
subtitle: 'An evidence-aware conceptual architecture for institutional oversight'
author: 'Christian Serrano — Caivra Tech LLC'
date: '24 December 2026 | Version 1.0-rc2 | Publishing candidate'
geometry: margin=0.85in
fontsize: 11pt
colorlinks: true
---

**Correspondence:** christian.serrano@caivra.com

**ORCID:** <https://orcid.org/0009-0009-8778-5800>

**Status:** Publishing candidate — for final author approval; not peer reviewed; not published. 64-case pilot HOLD until R-1 to R-4 are completed.

# Abstract

Autonomous agents can contribute to collective activities whose
institutional admissibility is not established by independent
authorization of their individual contributions. Dynamic membership,
complementary responsibilities, changing authority and incomplete
evidence complicate oversight of such activities. This paper proposes
AI Relationship Governance (ARG), a conceptual architecture that
treats operational relationships as explicit objects of institutional
evaluation alongside individual authority. ARG separates observed
interaction, evidentiary support, administrative lifecycle, normative
judgment, operational admission and outcome evidence. A bounded
possible-state model defines collective admissibility without granting
new authority or interpreting missing information as misconduct. The
architecture is situated within established multi-agent relationship
management, relationship-based access control, workflow authorization,
delegation, multi-valued reasoning and swarm governance. Its proposed
contribution is an organizational synthesis, not a new authorization
primitive. Preliminary internal calibration records show limited
internal consistency only; they do not establish correspondence
validity or comparative effectiveness. A prospective
matched-comparator protocol specifies how incremental oversight value
could be falsified. The scope is restricted to environments in which
an institution has legitimate governance authority and relevant
mediation coverage; no universal visibility, deployed capability or
reduction in harmful outcomes is claimed.

**Keywords:** autonomous agents; collective authorization;
relationship governance; swarm governance; partial observability;
evidence provenance.

# 1. Introduction

Multi-agent collaboration enables specialization, parallel work and
flexible task allocation. Yet an institution may impose requirements
on the combination of contributions that are not expressed in
independent local permission checks. For example, two authorized
administrative agents may each allocate 60 resource units while their
shared workflow is limited to 100. The individual decisions are valid
in isolation, but the proposed aggregate allocation is inadmissible.
This is a limitation of local checks that omit collective context, not
of all existing authorization systems.

ARG organizes institutional oversight around operational
relationships: their formation, participants, purpose, scope,
continuation, restriction and termination. The motivating question is
whether this organization improves the ability to evaluate collective
activity under incomplete evidence, without impairing legitimate
cooperation. Historical relationship-management research already
addresses the regulation of interactions among agents [1]. ARG
therefore starts from established foundations rather than claiming
discovery of relationship governance itself.

**Scope of claims.** This paper defines a conceptual architecture, a
conditional formal property and a future evaluation protocol. It does
not claim first-in-field originality, greater formal expressiveness, a
qualified implementation, empirical superiority, complete observation,
or operational containment of external swarms.

## 1.1 Research questions

- RQ1: When do local contribution checks fail to establish collective
admissibility?
- RQ2: How can observed relationships be distinguished from authorized
participation and recorded outcomes?
- RQ3: How should membership, delegation, scope and temporal changes
affect institutional evaluation?
- RQ4: How should missing, conflicting or incompatible evidence affect
adjudication and review?
- RQ5: Does explicit relationship organization improve traceability,
reviewer accuracy or modeling efficiency relative to an equally
expressive comparator?
- RQ6: What limitations arise from dynamic swarm membership,
distributed visibility and governance boundaries?

# 2. Related work and originality

Ashri, Luck and d'Inverno [1] provide a direct historical antecedent:
identifying relationships and regulating agent interactions, including
the circumstances, duration and scope of management. Shoham and
Tennenholtz [2] establish social laws as a means of regulating
artificial agent societies. These foundations preclude a claim that
relationship-level or collective governance is new.

Fong's relationship-based access control (ReBAC) [3] uses contextual
relationships in authorization. Wang and Li [4] examine workflow
satisfiability and resiliency under authorization constraints; Khan
and Fong [5] extend the analysis to feasibility over possible
protection states. Workflow authorization constraint models also cover
related task and separation-of-duty restrictions [17–19]. These are
particularly strong challenges to claims of unique collective or
state-sensitive authorization. ARG's universal evaluation of a
specified activity under uncertainty is not the same question as
existential workflow feasibility, but both can be expressed using
established state-based reasoning.

Bruns and Huth [6] use Belnap logic for access-control policy
composition. XACML [7] provides established distinctions among policy
decision outcomes. Bui and Stoller [8] study policy learning with
unknown attribute values, a related but different problem from runtime
adjudication. Cheng, Bijon and Sandhu [9] address relationship
administration, provenance and cascading revocation. Provenance-based
access control, evidence-based audit and policy-misconfiguration
analysis address related administrative and evidentiary concerns
[25–27]. ARG adopts these established concerns without asserting a
novel evidence algebra.

Macaroons [10] illustrate contextual attenuation and decentralized
delegation. Zanzibar [11] demonstrates large-scale authorization with
a relationship-oriented data model and consistency requirements.
Neither system is assumed to implement ARG; both show that scoped
authority and consistent relationship-sensitive authorization are
established engineering concerns.

Brambilla et al. [12] survey collective behavior arising from local
interaction in robot swarms. This motivates attention to distributed
coordination, but physical robots and language-model agents are not
interchangeable. Paglieri et al. [13], in a 2026 preprint, report
agent self-governance in a shared mathematical-work environment, with
human oversight of institutional rules and infrastructure. Their
experimental setting differs from ARG's proposed evidence-aware
adjudication, but directly challenges any claim that governing AI
swarms is unprecedented. Reid et al. [14] distinguish
single-organization, federated and open deployment environments and
identify limits to governance across organizational boundaries.
Ibrahim and Li [15] propose compositional agentic authorization,
including delegation and scope attenuation; their preprint is a
contemporary overlap, not evidence of ARG's uniqueness. Self-published
concept papers on governance topology [21] and agent identity [22] are
not peer reviewed and are cited as contemporary discussion only.

Table 1. Prior-art positioning.

| Established capability | Antecedents | ARG position |
|---|---|---|
| Relationship management and collective norms | [1, 2] | Inherited problem |
| Relational and workflow authorization | [3–5, 11, 17–19] | Inherited expressiveness |
| Uncertainty and administrative provenance | [6–9, 25–27] | Adapted organization |
| Delegation and scoped authority | [10, 15, 23, 24] | Existing authority boundary |
| Swarm and cross-institution governance | [12–14, 28–30] | Application context |
| Incremental oversight utility | Matched comparison required | Unverified hypothesis |

The strongest counterargument is that a composite of these existing
mechanisms can represent all the proposed distinctions. The paper
accepts this possibility. Its contribution is a structured conceptual
synthesis and a testable research agenda; a distinctive practical
advantage remains unestablished. The review is targeted, not
exhaustive.

# 3. Concepts and institutional boundary

An **agent** is a computational participant that selects or performs
contributions. A **principal** is an institutionally recognized
identity to which authority can be bound. An agent instance may act
for a principal; instance identity, principal identity and delegated
authority are not interchangeable. Authentication establishes a
binding under an existing identity mechanism, not the truth of every
statement made by the agent. Related discussion of agent identity [22]
is self-published and not peer reviewed; it is cited as context only.

An **operational relationship** is an association among participants
relevant to institutional evaluation, represented through
declarations, assignments, dependencies or eligible observations.
**Collaboration** is coordinated participation toward a declared or
inferred objective. **Membership** associates a participant with a
group or activity; it does not itself grant unrestricted authority. A
**shared objective** is a target outcome attributed to multiple
participants, with its source and uncertainty retained. A **collective
activity** is a bounded set of related contributions evaluated under
institutional policy. A **swarm** is a multi-agent arrangement with
distributed participation and potentially changing membership or task
allocation; decentralization is not mandatory.

The institution defines the governed resources, applicable policy and
authorized decision boundary. ARG does not confer jurisdiction over
external participants. Ordinary interaction need not require formal
relationship registration unless institutional policy makes it
relevant. Observational association is not proof of coordination,
intent, authority or causal responsibility.

# 4. Bounded collective authorization model

Table 2. Notation.

| Symbol | Meaning |
|---|---|
| $A, X$ | Finite modeled agents and contribution instances |
| $S, T$ | Finite candidate institutional states and time contexts |
| $\pi$ | Applicable versioned institutional policy |
| $J$ | Nonempty proposed activity, a subset of $A\times X$ |
| $L_\pi, G_\pi$ | Individual and collective policy predicates |
| $C_\pi$ | Combined admissibility predicate |
| $D_\pi, Y$ | Modeled effect derivation and effect domain |
| $E, B$ | Eligible records and background assumptions |
| $\Omega_B(E)$ | Joint compatible institutional states |
| $K_\pi$ | Evidence-aware adjudication |
| $e^+, e^-$ | Supporting and contradicting evidence indicators |
| $x, \phi(x)$ | Representation and its translated form |

Contribution instances distinguish repeated contributions. The model
fixes policy version and time context; each candidate state contains
all facts required by the modeled predicates. For this bounded model
the predicates are total Boolean functions on candidate states.
Undefined policy semantics must be resolved or treated as
indeterminate before applying the model.

$$L_\pi(a,x,s,t)\in\{0,1\},\qquad G_\pi(J,s,t)\in\{0,1\}.$$

$$C_\pi(J,s,t)=G_\pi(J,s,t)\land\bigwedge_{(a,x)\in J}L_\pi(a,x,s,t).$$

Individual contribution authority and collective policy are both
required. Strict intersection of all participants' permissions would
wrongly reject complementary roles; unrestricted union would wrongly
allow authority to migrate between participants. An explicitly
authorized delegation may alter the applicable individual grant, but
relationship membership alone cannot do so.

A policy-specific effect derivation $D_\pi(J,s,t)\in Y$ maps the
proposed activity to a finite modeled effect domain, such as aggregate
resource consumption or role-assignment outcomes. This is a modeled
consequence, not proof of an actual outcome. Where the derivation is
undefined or incomplete for a material constraint, the decision is
indeterminate. In the 60 + 60 example, the aggregate predicate is
false because 120 exceeds 100. A conventional workflow or transaction
manager can implement the same constraint.

# 5. Reference architecture

ARG is a logical organization of responsibilities that may be embedded
in existing governance components. It is not a new authority owner.

Table 3. Architectural responsibilities and boundaries.

| Responsibility | Function | Boundary |
|---|---|---|
| Identity and evidence | Bind eligible records to principals, instances and sources | Existing authentication and trust policy |
| Relationship representation | Preserve membership, roles, objectives, scope and history | No implicit permission grant |
| Institutional evaluation | Apply individual and collective predicates | Existing versioned policy |
| Adjudication and review | Record disposition, reasons and uncertainty | Authorized reviewer or policy owner |
| Operational admission | Consume required affirmative authorization | Existing mediated execution authority |
| Outcome reconciliation | Record independently supported effects | No inference of execution from permission |

## 5.1 Relationship record

$$r=(id,P,\tau,O,\sigma,V,q,E,\pi).$$

Table 4. Operational relationship fields.

| Field | Meaning |
|---|---|
| $id$ | Stable relationship identifier |
| $P$ | Participant identities and role bindings |
| $\tau$ | Relationship type |
| $O$ | Objective and its attribution |
| $\sigma$ | Scope of authorized collaboration |
| $V$ | Validity interval and temporal conditions |
| $q$ | Administrative lifecycle state |
| $E$ | Evidence references and provenance |
| $\pi$ | Policy identifier and version |

Group membership may be represented by relational tables, graphs or
hypergraphs. No particular data structure is necessary, and
higher-order representation is not claimed as original. An observed
association can be represented without declaring it authorized.

## 5.2 Delegation and institutional ownership

Existing identity and authorization layers establish who may delegate,
to whom, for which contributions, for how long and under what
constraints. Established work addresses scoped delegation, chain depth
and revocation [10, 23, 24]. ARG consumes these bindings; it does not
create an independent delegation chain or authentication protocol.
Delegated authority must remain within the applicable authorized grant
and its restrictions. Detailed credential formats and distributed
revocation protocols are deferred.

The policy owner defines relationship declaration rights, membership
requirements, collective constraints and review authority. An agent
may propose a relationship where permitted; only an authorized
institutional mechanism can establish its normative status. Reviewers
may correct erroneous records or decisions within their assigned
authority. Corrections retain the prior record, policy version, reason
and attribution rather than silently rewriting history. An appeal is a
request for review, not permission to proceed.

# 6. Lifecycle and temporal authority

Table 5. Illustrative lifecycle; transitions are policy-controlled,
not automatic grants.

| State | Meaning | Transition authority |
|---|---|---|
| Proposed | Association submitted for evaluation | Authorized declarant |
| Established / active | Approved association within validity conditions | Existing institutional authority |
| Constrained | Reduced scope or participation | Authorized policy administrator |
| Suspended | Participation temporarily withheld | Authorized reviewer or policy rule |
| Revoked | Continuing authority withdrawn | Authorized revocation authority |
| Expired | Validity condition no longer satisfied | Applicable temporal policy |
| Archived | Historical record retained | Authorized records process |

Observed-only and unknown are not lifecycle states. Reinstatement
requires applicable authority and current conditions. Changes in
membership or scope may require reassessment. Expiration or revocation
does not imply earlier conduct was unauthorized, nor does it reverse
completed effects.

Let $t_d$ and $t_e$ denote decision and effect times. In general,

$$L_\pi(a,x,s_d,t_d)=1\;\not\Rightarrow\;L_\pi(a,x,s_e,t_e)=1.$$

Where policy requires effect-time validity, an earlier affirmative
decision is insufficient. Temporal relationship history is an
established modeling concern [20]. Distributed propagation, concurrent
changes and commitment semantics require separate engineering
qualification. Reversal and compensation are distinct authorized
operations, not consequences guaranteed by revocation.

# 7. Evidence and uncertainty

## 7.1 Independent dimensions

Observation, evidence support, lifecycle, policy judgment, admission
and outcome evidence must remain distinct. For a proposition $p$,
eligible evidence yields $e(p,E)=(e^+,e^-)$, where each indicator
records whether eligible support or contradiction exists. The four
values are supported $(1,0)$, contradicted $(0,1)$, conflicting
$(1,1)$ and unresolved $(0,0)$. This is an established four-valued
information structure [16]; Bruns and Huth [6] apply it to policy
composition. It is not a novel logic or a guarantee of truth.

## 7.2 Joint-state interpretation

Let $S_B\subseteq S$ be the finite set of candidate states that
satisfy background assumptions $B$. A versioned interpretation
function $I_B$ maps eligible records to a joint compatibility
predicate on $S_B$. Define

$$\Omega_B(E)=\{s\in S_B:I_B(E,s)=1\}.$$

Eligibility considers source authority, attribution, relevance, time
and integrity. The interpretation must explicitly specify how source
precedence, uncertainty and competing accounts affect compatibility.
Missing evidence leaves relevant alternatives open. Conflicting
reports may retain multiple alternatives; mutually incompatible hard
constraints may instead yield an empty set. The four-valued indicators
alone do not determine the interpretation. No arbitrary choice of a
preferred report is justified by this model.

Joint constraints must be preserved: if exactly one of two
participants is an authorized reviewer but the identity is unresolved,
the two assignments are dependent. Independent marginal labels do not
encode that dependency. A valid interpretation must retain it,
regardless of representation. Actual-state inclusion is an assumption
to be assessed, not an automatic consequence of record eligibility.

## 7.3 Adjudication and admission

Evaluate the following branches in order:

$$K_\pi(J,E,t)=\begin{cases}
\mathrm{Indeterminate},&\Omega_B(E)=\varnothing,\\
\mathrm{Admissible},&\forall s\in\Omega_B(E): C_\pi(J,s,t)=1,\\
\mathrm{Inadmissible},&\forall s\in\Omega_B(E): C_\pi(J,s,t)=0,\\
\mathrm{Indeterminate},&\text{otherwise}.
\end{cases}$$

The first branch prevents vacuous affirmative authorization and
records an inconsistent-state-model reason, which may reflect
incompatible evidence or background assumptions. For nonempty
candidate sets, the remaining branches are mutually exclusive and
exhaustive. Admission is withheld unless required affirmative
authorization is established and all other applicable execution
requirements are satisfied. ARG adjudication alone is not a permit.

Table 6. Conceptual consistency cases (illustrations, not experimental results).

| Possible policy outcomes | Judgment | Dependent admission |
|---|---|---|
| Empty set | Indeterminate: inconsistent model | Withhold |
| Only 1 | Admissible | Eligible for further checks |
| Only 0 | Inadmissible | Withhold |
| Both 0 and 1 | Indeterminate: mixed possibilities | Withhold |

Table 7. Derived response paths; not an exhaustive or mutually
exclusive evidence taxonomy.

| Condition | Response and audit reason |
|---|---|
| Established authorization | Continue required checks; record policy basis |
| Observed-only interaction | Seek authority evidence; no automatic violation finding |
| Unknown material fact | Withhold dependent admission; record missing fact |
| Established denial | Withhold; record applicable constraint and evidence |
| Conflicting records | Reconcile sources; retain competing accounts |
| Inconsistent interpretation | Withhold; review assumptions and hard constraints |
| Expiry or revocation | Apply current policy; retain historical validity |
| Completed effect | Verify outcome separately; assess authorized correction |

The older labels established, observed-only, unknown and denied refer
to different dimensions and are not a bijection with four-valued
evidence. Where several conditions apply, retain all material reasons.
Withholding does not establish wrongdoing.

## 7.4 Interpretive bridge to legacy shorthand

The revision-2 labels established, observed-only, unknown and denied are retained as descriptive shorthand, not a partition of all evidence, lifecycle or authorization states. Applicability depends on the proposition being evaluated and the joint-state interpretation. The operative judgment remains the ordered rule in Section 7.3; dependent admission requires affirmative authorization plus all other applicable execution requirements.

Table 8. Interpretive bridge from revision-2 shorthand to evidence-aware governance responses.

| Legacy shorthand | Evidence and observation | Lifecycle | Policy judgment | Operational response |
|---|---|---|---|---|
| established | Support for the specified fact; occurrence and authority are separately evidenced | Determined by applicable records and policy, not the label | Evaluate the joint compatible state set and applicable individual/collective constraints | Continue other checks only after affirmative authorization; retain reasons |
| observed-only | Evidence of occurrence; authorization status may be unresolved | Not inferred from observation | Indeterminate where material authority remains unresolved; inadmissible only if established constraints justify that judgment | Withhold dependent admission when affirmative authority is required but not established; request evidence or review; do not label the relationship unauthorized solely because records are absent |
| unknown | Relevant fact unresolved; absence of evidence is not contradiction | Not inferred from the label | Apply Section 7.3; mixed possibilities or inconsistent model are indeterminate, but immaterial uncertainty need not change a determinate judgment | Seek material evidence; withhold when required affirmative authorization is not established; do not record a violation solely from uncertainty |
| denied | An eligible denial or contradiction of a specified authorization proposition, not necessarily evidence of actual conduct | Evaluate independently | Apply Section 7.3 to all eligible evidence, including possible conflicts and scope/time limitations | Withhold where authorization fails; distinguish a policy denial from a violation finding; refer actual violations to authorized review only when supported by policy and evidence |

Different evidence conditions can require different audit and review responses even when dependent admission is withheld. A missing record, an observed association, a policy denial, and a proven violation are distinct findings. A denial of permission does not establish that conduct occurred; evidence of occurrence does not establish authorization or misconduct. Conflicting reports and inconsistent interpretations remain subject to reconciliation. No label independently grants authority. These distinctions organize the proposed governance architecture; whether they offer incremental practical value requires a fair comparison.

# 8. Conditional property and defensive assumptions

If the actual relevant state $s^*$ belongs to a nonempty $\Omega_B(E)$
and $K_\pi(J,E,t)$ is Admissible, then $C_\pi(J,s^*,t)=1$. This
follows by universal instantiation. It is a property of the
definition, not an empirical result or a proof of runtime enforcement.

The property requires correct policy semantics, adequate state
coverage, trustworthy attribution and the relevant temporal context.
Enforcement additionally requires an authorized mediator that applies
the decision at the appropriate boundary. Unobserved actions and
external environments are outside this claim.

Table 9. Defensive threat and assumption model.

| Concern | Proposed governance requirement | Residual limitation |
|---|---|---|
| Collective misconduct or collusion | Evaluate applicable joint constraints | Intent and hidden relationships may remain unknown |
| False or conflicting records | Source eligibility, provenance and review | Trusted sources may still be mistaken |
| Misattribution | Existing authenticated identity bindings | Identity does not prove causality |
| Captured or incorrect policy | Authorized policy ownership and review | ARG cannot establish policy legitimacy by itself |
| Stale authority | Versioned temporal evaluation | Distributed consistency remains open |
| Excessive restriction | Measure false denials and review burden | Governance may reduce useful flexibility |

No offensive experiment or real-system testing is reported.

# 9. Swarm governance as a principal application

Swarm participation can change as agents join, leave or redistribute
tasks. The governance question is whether these changes affect
authorized membership, collective scope, shared-resource constraints
or the evidence supporting a decision. Local interaction and emergent
collective behavior are established concerns in swarm engineering [12,
28, 29]. Contemporary agent self-governance research [13] explores a
complementary approach in which agents participate in monitoring and
correction under human-defined rules. ARG does not assume that agents
should independently acquire institutional sanctioning authority.

Consider a fictional document-processing swarm. Preparation, review
and records maintenance are complementary roles. A newly assigned
reviewer may join if the existing institutional policy authorizes the
assignment and independence requirements remain satisfied. An observed
interaction with an unrecognized participant warrants evidence
reconciliation where relevant, not an automatic finding of prohibited
collaboration. A collective resource limit may require evaluating
contributions across the group even when each is locally authorized.

Relationship records can support reassessment of membership, scope and
objectives, and preserve reasons for decisions when the group changes.
They do not establish complete observation of communication or
internal objectives. Operator-assigned coordination and independently
formed relationships are distinct; neither implies misconduct. Similar
actions alone do not establish a shared hidden objective.

Reid et al. [14] emphasize the importance of common governance across
organizational boundaries. Ethical governance of robotics and
artificial intelligence systems is an established concern [30]. ARG is
primarily scoped to a single governed institution. Federated
application would require agreed authority, evidence and
dispute-resolution arrangements; open environments cannot be presumed
subject to the operator's control. Scale, membership churn,
observation latency and administrative burden remain open design
concerns. Legitimate collaboration is a positive requirement, not an
exception to governance.

# 10. Semantic correspondence and redundancy

Finite relationship records can be encoded using ordinary relational
structures. If $\phi$ preserves relevant information, policy
semantics, time and evidence interpretation, and adjudicators
implement the same function, then

$$F_A(x)=F_C(\phi(x)).$$

Here $F_A$ and $F_C$ are the ARG and conventional adjudicators. This
conditional correspondence is not a proof that every existing
implementation is equivalent. It does show why representation alone
cannot establish greater expressiveness. The strongest comparator
should retain joint evidence dependencies and equivalent reporting
capabilities. Practical traceability, modeling effort and reviewer
interpretation may differ even where decisions coincide. A null result
is scientifically meaningful.

# 11. Preliminary calibration status

Internal prototype work designated ARG-006 evaluated 16 fictional
cases in two configurations whose core adjudication paths were
equivalent by construction (finding D-08 of ARG-007A). The recorded
agreement and four negative-control assertions establish limited
calibration consistency only. The shared scoring and
reference-development process precludes independent
explanation-quality validation.

ARG-007 recorded 112 matching bounded assertions: 16 fixture pairs, 32
metamorphic comparisons and 64 truth-table checks. These are not 112
independent observations. Separate evaluation paths did not establish
full relationship-model fidelity. ARG-007A reported edge-case
divergence on X1 (a non-authorization query with two required
propositions) and X2 (a duplicate required proposition), and both
paths were authored in the same research-development process.
ARG-007A's AI-assisted manual agreement on 16 labels occurred after
exposure to the labels and is not blinded or independent human
validation.

The proposed 64-case pilot remains on HOLD. The review (ARG-007A)
recommends HOLD until four priority corrections are made: R-1,
implement the relationship model or drop the B4 correspondence claim;
R-2, make critical errors a pass/fail gate and score evidence defect
classes separately; R-3, fix comparator divergences and expected-ID
mapping; R-4, resolve the policy terms (whether indeterminate is an
operational deny, the meaning of a negative record, deduplication,
accepted support, and the allocation evidence item). Until these are
completed, the pilot stays on HOLD and no calibration output is reported
as a result. Release is a separate owner decision.

The initial Evidence-Supported Adjudication Quality (ESAQ) composite,
$(R+E+U)/3$, averages reason correctness, evidence support and
uncertainty handling; it can mask critical errors and is not a
validated explanation-quality measure. No new pilot or comparative
effectiveness experiment was conducted for this manuscript. The
calibration counts are internally reported, not independently
reproduced here.

# 12. Prospective validation protocol

Use passive judgments of fictional administrative records only. Freeze
policy meanings, eligibility rules, time contexts, joint constraints
and reference judgments before comparator outputs are disclosed.
Compare independent local checks (B1), conventional workflow
authorization (B2), relational authorization (B3), a strong composite
conventional representation (B3+) and explicit relationship-oriented
ARG (B4). B1 is a conceptual floor, not a decisive baseline. B3+ and
B4 must differ in actual representation or the comparison must be
renamed and its claims narrowed. They must have matched information,
expressiveness, coverage and reporting requirements. Verify this
before evaluating outcomes.

Include X1 and X2 from ARG-007A as regression cases. Each comparator must satisfy independently specified reference judgments and documented policy semantics before qualification. Shared incorrect outputs constitute a correctness failure, not proof that representations or implementations are identical. Independently inspect whether the comparison modes actually differ in their representation and whether their development and evaluation provide the claimed independence; identical correct decisions under equivalent semantics are expected. If the modes share the relevant representation, narrow or rename the comparison. A comparator that fails either required correctness or representation qualification is not admitted to the prospective matched comparison.

Table 10. Prospective hypotheses and falsification mapping.

| Hypothesis | Evaluation | Falsification |
|---|---|---|
| H1: Decision correctness is preserved | Matched reference judgments | F1: excess false admissions; F2: false denials above prespecified margin |
| H2: Traceability improves | Blinded evidence and reason assessment | F3: no meaningful improvement; F4: benefit disappears with reporting parity |
| H3: Uncertainty distinctions remain usable | Matched missing/conflicting/joint cases | F5: material distinctions lost; F6: unreliable reviewer agreement |
| H4: Practical overhead is justified | Modeling, review and computational effort | F7: benefit attributable to unequal inputs; F8: no meaningful net advantage |

Reference judgments must be independently constructed from frozen
policies and records; document reviewer exposure, disagreement and
reconciliation. Mask representation identity where feasible and
document failures of blinding. Match scenario-family coverage and
separate calibration from confirmatory cases. Predeclare effect
thresholds, acceptable false-denial margin, sample size, uncertainty
analysis and equivalence margins before confirmatory evaluation. No
increase in false admissions is an intended acceptance requirement;
define the statistical criterion prospectively rather than infer it
from a small sample.

Critical incorrect admissions, fabricated evidence references and
other prespecified material failures cannot pass through averaging.
Report decision correctness, evidence attribution, irrelevant and
missing evidence, uncertainty handling, reviewer agreement and
resource costs separately. An inconclusive result is not equivalence.
No thresholds or sample-size claims are asserted as validated here.
The evaluation is prospective and not authorized for execution by this
manuscript.

# 13. Limitations and discussion

ARG depends on policy completeness, eligible evidence, identity
bindings, actual-state coverage and authorized mediation. It cannot
infer unobserved relationships reliably, establish causal
responsibility from association, guarantee distributed consistency or
ensure the legitimacy of institutional policy. Explicit records may
introduce storage, review and computational costs; over-registration
may impede legitimate collaboration. Fictional cases do not establish
external validity for deployed swarms. The literature review is
bounded and cannot establish priority. Preliminary calibration does
not demonstrate runtime security or comparative effectiveness.

The most credible contribution is a coherent organization of
established mechanisms around collective autonomy. If a conventional
composite provides equivalent judgments and oversight with no
meaningful disadvantage, ARG remains a conceptual synthesis rather
than a distinct practical advance. Conversely, a fair comparison
showing improved traceability or review efficiency without increased
incorrect admission would justify further investigation. Neither
result is predetermined.

# 14. Conclusion

AI Relationship Governance proposes explicit institutional evaluation
of operational relationships alongside individual-agent authority. Its
model separates observation, authorization, evidence, lifecycle and
outcomes, and handles incomplete or inconsistent state information
without affirmative admission by default. Swarm governance is a
principal application within legitimate institutional boundaries. The
architecture builds on established research and does not claim new
authorization expressiveness or validated containment. Future
matched-comparator research should determine whether the proposed
organization offers incremental oversight value while preserving
legitimate collaboration.

# Declarations

**Status of record:** Publishing candidate v1.0-rc2 — for final author approval; not peer reviewed; not published. 64-case pilot HOLD until R-1 to R-4 are completed (Section 11).

**Version history:** v0.5, December 2026, first conceptual draft;
v0.6, 24 December 2026, conceptual rewrite with swarm application;
v0.7, 24 December 2026, merged the missing references, the
evidence-state bridge table, named pilot blockers, regression cases
and HOLD lines; v1.0-rc1, 24 December 2026, publishing candidate:
corrected abstract and wording, added abbreviations; v1.0-rc2, 24 December 2026, corrected interpretive response paths and comparator qualification; restored production formatting.

**Funding:** No external funding is claimed for the work described.
**Competing interests:** The author is founder of Caivra Tech LLC,
which has a research and potential commercial interest in governed
autonomous systems. **Data availability:** Internal fictional
calibration records and software are not released with this draft.
**Ethics:** No human-subject study or live-system experiment is
reported. **AI assistance:** AI tools assisted literature discovery,
drafting, prototype development and methodological review; this is not
independent human scientific validation. **Author approval:** Final author approval of v1.0-rc2 is pending.

# Abbreviations

| Term | Meaning |
|---|---|
| ARG | AI Relationship Governance |
| B1, B2, B3, B3+, B4 | Evaluation configurations (Section 12): local checks, workflow authorization, relational authorization, composite conventional representation, explicit relationship-oriented ARG |
| D-08 | Discrepancy finding: the ARG-006 B3+ and B4 modes share one grouping function |
| ESAQ | Evidence-Supported Adjudication Quality composite (not validated) |
| F1–F8 | Falsification conditions (Table 10) |
| H1–H4 | Prospective hypotheses (Table 10) |
| IR-1, IR-2 | Internal research records: ARG-007A review; R4 reconciliation package |
| R-1 to R-4 | Priority corrections required before the 64-case pilot (ARG-007A) |
| ReBAC | Relationship-based access control |
| RQ1–RQ6 | Research questions (Section 1.1) |
| X1, X2 | Comparator divergence cases (ARG-007A) |
| XACML | eXtensible Access Control Markup Language |

# References

Prior verification ledger reports checks against publisher, conference, author-hosted,
standards-body or repository records. Verification depth: the v0.5
entries were rechecked; added works were verified against publisher or
repository records; the 2026 arXiv works were checked online; the four
swarm works were checked against publisher or repository records.

[1] Ashri, R., Luck, M., & d'Inverno, M. (2003). On identifying and
managing relationships in multi-agent systems. IJCAI-03, pp. 743–747.
<https://ijcai.org/proceedings/2003/108>

[2] Shoham, Y., & Tennenholtz, M. (1995). On social laws for
artificial agent societies: Off-line design. Artificial Intelligence,
73(1–2), 231–252. <https://doi.org/10.1016/0004-3702(94)00007-N>

[3] Fong, P. W. L. (2011). Relationship-based access control:
Protection model and policy language. CODASPY '11, pp. 191–202.
<https://doi.org/10.1145/1943513.1943539>

[4] Wang, Q., & Li, N. (2010). Satisfiability and resiliency in
workflow authorization systems. ACM Transactions on Information and
System Security (TISSEC), 13(4), Article 40.
<https://doi.org/10.1145/1880022.1880034>

[5] Khan, A. A., & Fong, P. W. L. (2012). Satisfiability and
feasibility in a relationship-based workflow authorization model.
ESORICS 2012, LNCS 7459, pp. 109–126.
<https://doi.org/10.1007/978-3-642-33167-1_7>

[6] Bruns, G., & Huth, M. (2008). Access-control policies via Belnap
logic: Effective and efficient composition and analysis. IEEE Computer
Security Foundations Symposium (CSF 2008), pp. 163–176.
<https://doi.org/10.1109/CSF.2008.10>

[7] OASIS. (2013). eXtensible Access Control Markup Language (XACML)
Version 3.0. OASIS Standard.
<https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html>

[8] Bui, T., & Stoller, S. D. (2020). Learning attribute-based and
relationship-based access control policies with unknown values. ICISS
2020, LNCS 12553, pp. 23–44.
<https://doi.org/10.1007/978-3-030-65610-2_2> (arXiv:2008.08444v4)

[9] Cheng, Y., Bijon, K., & Sandhu, R. (2016). Extended ReBAC
administrative models with cascading revocation and provenance
support. SACMAT '16, pp. 161–170.
<https://doi.org/10.1145/2914642.2914655>

[10] Birgisson, A., Politz, J. G., Erlingsson, Ú., Taly, A., Vrable,
M., & Lentczner, M. (2014). Macaroons: Cookies with contextual caveats
for decentralized authorization in the cloud. NDSS 2014.
<https://research.google/pubs/macaroons-cookies-with-contextual-caveats-for-decentralized-authorization-in-the-cloud/>

[11] Pang, R., Caceres, R., Burrows, M., Chen, Z., Dave, P., Germer,
N., et al. (2019). Zanzibar: Google's consistent, global authorization
system. USENIX Annual Technical Conference (ATC 2019).
<https://www.usenix.org/system/files/atc19-pang.pdf>

[12] Brambilla, M., Ferrante, E., Birattari, M., & Dorigo, M. (2013).
Swarm robotics: A review from the swarm engineering perspective. Swarm
Intelligence, 7(1), 1–41. <https://doi.org/10.1007/s11721-012-0075-2>

[13] Paglieri, D., Nikulin, D., Dennis, M., Kasirzadeh, A., Cross, L.,
Osindero, S., Tomasev, N., Leibo, J. Z., & Vezhnevets, A. S. (2026).
AI agents can self-govern. Preprint, arXiv:2612.07908.
<https://arxiv.org/abs/2612.07908>

[14] Reid, A., O'Callaghan, S., Venini, D., Carroll, L., & Caetano, T.
(2026). Risks and controls for multi-agent systems: An analytical
framework for deployment of AI agents across organisational
boundaries. arXiv report, arXiv:2608.26626.
<https://arxiv.org/abs/2608.26626>

[15] Ibrahim, A., & Li, Y. (2026). Overlaying governance: A
compositional authorization framework for delegation and scope in
agentic AI. Preprint, arXiv:2606.03518.
<https://arxiv.org/abs/2606.03518>

[16] Belnap, N. D. (1977). A useful four-valued logic. In J. M. Dunn &
G. Epstein (Eds.), Modern Uses of Multiple-Valued Logic (Episteme,
vol. 2), pp. 5–37. Springer.
<https://doi.org/10.1007/978-94-010-1161-7_2>

[17] Bertino, E., Ferrari, E., & Atluri, V. (1999). The specification
and enforcement of authorization constraints in workflow management
systems. ACM Transactions on Information and System Security (TISSEC),
2(1), 65–104. <https://doi.org/10.1145/300830.300837>

[18] Crampton, J. (2005). A reference monitor for workflow systems
with constrained task execution. SACMAT '05, pp. 38–47.
<https://doi.org/10.1145/1063979.1063986>

[19] Li, N., & Wang, Q. (2008). Beyond separation of duty: An algebra
for specifying high-level security policies. Journal of the ACM,
55(3), Article 12. <https://doi.org/10.1145/1379759.1379760>

[20] Arora, C., Rizvi, S. Z. R., & Fong, P. W. L. (2022). Higher-order
relationship-based access control: A temporal instantiation with IoT
applications. SACMAT '22, pp. 223–234.
<https://doi.org/10.1145/3532105.3535026>

[21] Jaggi, A., & Rao, A. K. G. (2026). The governance topology of
enterprise multi-agent systems. Concept paper, August 2026.
Self-published, not peer reviewed.
<https://arjunjaggi.com/papers/multiagent-governance-topology>

[22] Jaggi, A. (2026). The agent identity gap. Enterprise AI Research
White Paper No. 06, October 2026. Self-published, not peer reviewed.
<https://arjunjaggi.com/whitepapers/the-agent-identity-gap>

[23] Zhang, L., Ahn, G.-J., & Chu, B.-T. (2003). A rule-based
framework for role-based delegation and revocation. ACM Transactions
on Information and System Security (TISSEC), 6(3), 404–441.
<https://doi.org/10.1145/937527.937530>

[24] Crampton, J., & Khambhammettu, H. (2008). Delegation in
role-based access control. International Journal of Information
Security, 7, 123–136. <https://doi.org/10.1007/s10207-007-0044-8>

[25] Park, J., Nguyen, D., & Sandhu, R. (2012). A provenance-based
access control model. International Conference on Privacy, Security
and Trust (PST 2012), pp. 137–144.
<https://doi.org/10.1109/PST.2012.6297930>

[26] Vaughan, J. A., Jia, L., Mazurak, K., & Zdancewic, S. (2008).
Evidence-based audit. IEEE Computer Security Foundations Symposium
(CSF 2008), pp. 177–191. <https://doi.org/10.1109/CSF.2008.24>

[27] Bauer, L., Garriss, S., & Reiter, M. K. (2011). Detecting and
resolving policy misconfigurations in access-control systems. ACM
Transactions on Information and System Security (TISSEC), 14(1),
Article 2. <https://doi.org/10.1145/1952982.1952984>

[28] Rubenstein, M., Cornejo, A., & Nagpal, R. (2014). Programmable
self-assembly in a thousand-robot swarm. Science, 345(6198), 795–799.
<https://doi.org/10.1126/science.1254295>

[29] Dorri, A., Kanhere, S. S., & Jurdak, R. (2018). Multi-agent
systems: A survey. IEEE Access, 6, 28573–28593.
<https://doi.org/10.1109/ACCESS.2018.2831228>

[30] Winfield, A. F. T., & Jirotka, M. (2018). Ethical governance is
essential to building trust in robotics and artificial intelligence
systems. Philosophical Transactions of the Royal Society A, 376(2133),
20180085. <https://doi.org/10.1098/rsta.2018.0085>

## Internal research records (not public literature)

- **IR-1.** Caivra Tech LLC. ARG-007A Independent Review. Internal
research record, December 2026. Recommends HOLD for the 64-case pilot
until R-1 to R-4 are completed.
- **IR-2.** Caivra Tech LLC. R4 reconciliation package. Internal
research record, December 2026. Preserved as the source of discrepancy
groups D-01 to D-21; not independently reviewed in this manuscript.

[End of ARG manuscript v1.0-rc2. Publishing candidate — for final author approval; not peer reviewed; not published. 64-case pilot HOLD until R-1 to R-4 are completed.]
