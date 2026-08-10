# Tuned canonical requirements ledger

**Status:** Machine-checkable source-to-canonical crosswalk  
**Version:** 1.0  
**Baseline date:** 2026-08-10  
**Candidate A requirement population:** 82  
**Candidate B requirement population:** 105

## 1. Reading rules

Every canonical requirement has one row below. Candidate identifiers use the disambiguating prefixes **A:** and **B:**. A dash means the canonical requirement is a controlled maturity addition or split whose direct numbered source exists only on the other side; it does not mean the concept lacks corroborating prose. All listed source identifiers are requirement identifiers from the two candidate specifications.

Disposition values:

- **RETAIN:** preserve the source obligation in canonical form.
- **MERGE:** combine substantively duplicate source obligations.
- **SPLIT:** separate source responsibilities or failure modes.
- **MERGE-SPLIT:** merge overlap and then separate independent obligations.
- **MERGE-ABSTRACT:** merge overlapping obligations and remove mechanism, supplier, parameter, or topology assumptions.
- **STRENGTHEN:** retain the compact framing and restore stronger observable behavior.
- **ABSTRACT:** preserve the outcome while removing mechanism, parameter, supplier, or topology.
- **MATURITY-ADD:** add a production safeguard identified by the source or adjudication.
- **DEFER-TRIGGER:** preserve a later boundary without expanding current scope.

Provenance is the canonical requirement’s controlling provenance. Source wording or priority is not inherited automatically.

## 2. Canonical requirement crosswalk

| Canonical ID | Canonical requirement name | Candidate A source identifiers | Candidate B source identifiers | Disposition | Provenance | Rationale for canonical formulation | Applicable ND decisions |
|---|---|---|---|---|---|---|---|
| TUN-OUT-001 | Recurring personalized opportunity view | A:OUT-001 | — | RETAIN | RECOVERED | Preserves the recurring customer-specific outcome without selecting discovery or inference mechanisms. | ND-05, ND-07, ND-09, ND-10 |
| TUN-OUT-002 | Honest customer decision support | A:OUT-002 | — | RETAIN | RECOVERED | Keeps customer control and honest emptiness separate from detailed cycle behavior. | ND-09, ND-10 |
| TUN-SCP-001 | Candidate-controlled intended purpose | A:SCP-001 | B:TUN-LEG-01 | MERGE | RECOVERED | Freezes ranking opportunities for a person and records the intended purpose without treating a document as the behavior itself. | ND-01, ND-06 |
| TUN-SCP-002 | Current scope exclusions | A:SCP-001 | — | SPLIT | RECOVERED | Makes the negative current boundary independently testable from the positive intended purpose. | ND-04, ND-18, ND-21 |
| TUN-SCP-003 | Reclassification before future consequential scope | A:SCP-002, A:SCP-003 | B:TUN-LEG-03 | DEFER-TRIGGER | DEFERRED_BY_TRIGGER | Preserves future-feature gates without adding application action, employer evaluation, minors, or later markets to launch. | ND-03, ND-04, ND-06, ND-18, ND-21, ND-29 |
| TUN-AUT-001 | Explicit authority and global non-confirmation | A:AUT-001 | B:TUN-INT-01 | STRENGTHEN | RECOVERED | Promotes silence and omission semantics to a global authority invariant. | ND-05, ND-06 |
| TUN-AUT-002 | Boundary between research autonomy and external effects | A:AUT-002 | B:TUN-INT-06 | MERGE | RECOVERED | Keeps adaptive internal research separate from changes to authority, policy, terms, or third-party effects. | ND-04, ND-06 |
| TUN-AUT-003 | Recipient and purpose integrity | A:AUT-002 | B:TUN-SEC-07 | SPLIT | MATURITY_ADDITION | Gives wrong-recipient and content-controlled-purpose failures their own acceptance unit. | ND-06, ND-11 |
| TUN-DOM-001 | Stable customer identity | A:INV-001 | — | ABSTRACT | RECOVERED | Preserves stable uniqueness while leaving identifier representation open. | None |
| TUN-DOM-002 | Operative profile semantics | A:INV-002, A:FUN-001 | B:TUN-FUN-04, B:TUN-RES-06 | MERGE-SPLIT | RECOVERED | Preserves strength, provenance, uncertainty, time, customer words, compound conditions, and exceptions. | ND-05 |
| TUN-DOM-003 | Constraint-strength invariant | A:INV-002 | B:TUN-RES-06 | STRENGTHEN | RECOVERED | Separates confirmed hard exclusion from material and soft ranking effects and prohibits assumed exclusions. | ND-05, ND-10 |
| TUN-DOM-004 | Opportunity identity and lifecycle | A:INV-003 | B:TUN-RES-07 | MERGE | RECOVERED | Uses supplier-neutral identity and distinguishes repeat, mirror, update, closure, and recurrence. | ND-09 |
| TUN-DOM-005 | Independent state dimensions | A:INV-004 | B:TUN-BIZ-01 | SPLIT | RECOVERED | Prevents commercial, lifecycle, work, delivery, effect, and deletion states from being inferred from one another. | ND-07, ND-12 |
| TUN-JRN-001 | Market and age eligibility determination | A:JRN-001 | B:TUN-FUN-01 | SPLIT | RECOVERED | Separates legal and operational eligibility from inquiry design. | ND-01, ND-03 |
| TUN-JRN-005 | Minimum-necessary first contact | A:JRN-001 | B:TUN-FUN-02 | SPLIT | RECOVERED | Preserves minimum-necessary, channel-capable first contact without making a full profile or optional document a prerequisite. | ND-05, ND-11 |
| TUN-JRN-002 | One accountable outcome for every owed cycle | A:JRN-003, A:RSH-005 | B:TUN-FUN-06, B:TUN-RES-12 | MERGE | RECOVERED | Establishes one authoritative cycle taxonomy without repeating it across research and communication. | ND-07, ND-24 |
| TUN-JRN-003 | Authorized lifecycle transitions | A:JRN-002, A:FUN-007 | B:TUN-FUN-12 | MERGE-SPLIT | RECOVERED | Keeps dormancy, activation, pause, cancellation, reactivation, and erasure distinct across affected state. | ND-07, ND-12, ND-14 |
| TUN-JRN-004 | Urgent customer instructions | A:JRN-004 | B:TUN-FUN-11 | STRENGTHEN | MATURITY_ADDITION | Gives immediate stop and changed-circumstance messages terminal behavior outside routine feedback. | ND-24 |
| TUN-ONB-001 | Field-informed and complete inquiry | A:FUN-001 | B:TUN-FUN-03 | STRENGTHEN | RECOVERED | Restores field research, complete profile-dimension coverage, open responses, and channel usability. | ND-05, ND-08, ND-11 |
| TUN-ONB-002 | Durable raw and derived profile provenance | A:FUN-001, A:DAT-002 | B:TUN-FUN-04 | STRENGTHEN | RECOVERED | Preserves raw answers, justifying words, findings, derivations, and unresolved points before use. | ND-05 |
| TUN-ONB-003 | Self-sufficient approval and conditional-approval semantics | A:JRN-002 | B:TUN-FUN-05 | STRENGTHEN | RECOVERED | Makes conditional approval a revision request and ensures the reviewer can judge every material profile effect. | ND-05, ND-06 |
| TUN-ONB-004 | Customer-visible operative profile and correction | A:DAT-002 | B:TUN-FUN-10 | MERGE | MATURITY_ADDITION | Joins the evaluated profile to a customer-visible correction path while retaining statutory rights separately. | ND-08, ND-24 |
| TUN-RES-001 | Customer-specific research plan | A:FUN-002 | B:TUN-RES-01 | STRENGTHEN | RECOVERED | Replaces generic approved-source search with a recorded profile-specific plan. | ND-05, ND-09, ND-10 |
| TUN-RES-002 | Named watch items and customer-supplied sources | A:FUN-005 | B:TUN-FUN-07 | DEFER-TRIGGER | DEFERRED_BY_TRIGGER | Preserves first-class named inputs and bounded watch behavior while leaving launch feature scope unresolved. | ND-04, ND-07, ND-09, ND-13, ND-20 |
| TUN-RES-003 | Wide and profile-specific discovery | A:FUN-002 | B:TUN-RES-10 | STRENGTHEN | RECOVERED | Retains bounded deepening into less common and direct sources only on measured shortfall. | ND-09, ND-13, ND-20 |
| TUN-RES-004 | Materially adaptive research and lead pursuit | A:RSH-004 | B:TUN-RES-02 | STRENGTHEN | RECOVERED | Measures new evidence paths rather than query count or lexical variation. | ND-09, ND-10, ND-13 |
| TUN-RES-005 | Coverage accounting | A:FUN-002 | B:TUN-RES-03 | SPLIT | MATURITY_ADDITION | Makes each required area independently terminal and prevents silent omission. | ND-09, ND-10 |
| TUN-RES-006 | Retrieval failure is not evidence of absence | A:REL-004 | B:TUN-RES-04 | STRENGTHEN | RECOVERED | Separates unavailable evidence from negative evidence and source-wide failure from per-customer absence. | ND-09, ND-20, ND-24 |
| TUN-RES-007 | Grounding, freshness, conflict, and non-fabrication | A:RSH-001 | B:TUN-RES-05, B:TUN-RES-09 | MERGE | RECOVERED | Merges duplicate grounding rules and treats zero fabrication as policy tolerance with measured evidence. | ND-09, ND-10 |
| TUN-RES-008 | Eligibility, feasibility, and recorded-strength application | A:FUN-003 | B:TUN-RES-06 | MERGE | RECOVERED | Applies substantive opportunity feasibility while preserving compound profile semantics. | ND-05, ND-09, ND-10 |
| TUN-RES-009 | Duplicate, update, and recurrence handling | A:INV-003, A:FUN-004 | B:TUN-RES-07 | MERGE | RECOVERED | Links delivery memory to stable opportunity identity and retention-bounded recurrence policy. | ND-09, ND-14 |
| TUN-RES-010 | Ranking and honest recommendation selection | A:FUN-005, A:RSH-005 | B:TUN-RES-12 | MERGE-SPLIT | RECOVERED | Separates honest selection from the cycle taxonomy and customer wording. | ND-09, ND-10 |
| TUN-RES-011 | Verified actionability | A:FUN-003, A:COM-002 | B:TUN-RES-08 | STRENGTHEN | RECOVERED | Requires an attainable route and explicit unconfirmed fields, not a merely attractive listing. | ND-09, ND-10 |
| TUN-RES-012 | Opportunity-risk handling | A:RSH-002, A:RSH-006 | B:TUN-RES-11 | MERGE | MATURITY_ADDITION | Combines stale and harmful indicators under a severity policy while keeping retrieval failure distinct. | ND-22 |
| TUN-RES-013 | Approved source-use boundaries | A:GOV-006 | B:TUN-RES-13 | MERGE | MATURITY_ADDITION | Preserves legal and policy source limits and removes any assumption that public visibility grants reuse rights. | ND-20 |
| TUN-INT-001 | Traceable feedback and approved adaptation | A:FUN-006 | B:TUN-FUN-08 | STRENGTHEN | RECOVERED | Restores verbatim feedback, individually decidable proposals, unchanged items, and undecided state. | ND-06, ND-08 |
| TUN-INT-002 | Named-miss diagnosis | A:RSH-003 | B:TUN-FUN-09 | STRENGTHEN | RECOVERED | Keeps profile, scope, source, timing, watch, evaluation, and presentation causes separate before generalization. | ND-08, ND-09 |
| TUN-INT-003 | Anti-narrowing and profile-error evidence | A:RSH-004 | B:TUN-INT-08 | MERGE | MATURITY_ADDITION | Adds longitudinal exploration and review evidence for over-strict assumed constraints without auto-changing them. | ND-05, ND-10, ND-27 |
| TUN-INT-004 | Minimal clarification under ambiguity | A:INT-002 | B:TUN-INT-02 | MERGE | RECOVERED | Distinguishes safe evidence use, smallest useful question, unresolved state, escalation, and refusal. | ND-05, ND-06, ND-24 |
| TUN-INT-005 | External content is evidence, not instruction | A:INT-001 | B:TUN-SEC-04 | MERGE | RECOVERED | States the global intelligent-behavior boundary while leaving safe parsing to security. | None |
| TUN-INT-006 | Pre-delivery self-check | A:EVA-001 | B:TUN-INT-03 | STRENGTHEN | RECOVERED | Restores explicit plan, evidence, constraint, duplicate, link, actionability, completeness, and recipient checks with adequate independence. | ND-10, ND-27 |
| TUN-INT-007 | Safe and bounded repair | A:INT-004 | B:TUN-INT-04 | STRENGTHEN | RECOVERED | Permits repair only when semantic equivalence and completeness can be validated. | ND-10, ND-24 |
| TUN-INT-008 | Decision-ready human escalation | A:INT-003 | B:TUN-INT-05 | STRENGTHEN | RECOVERED | Preserves high-value trigger classes and a self-sufficient decision payload without escalating mere novelty. | ND-06, ND-24, ND-32 |
| TUN-COM-001 | Recommendation explanation | A:PRM-002, A:COM-002 | B:TUN-COM-01 | MERGE-SPLIT | RECOVERED | Keeps fit, conflict, provenance, uncertainty, and next step independently testable from tone. | ND-08, ND-10 |
| TUN-COM-002 | Honest cycle-outcome communication | A:COM-001 | B:TUN-COM-04, B:TUN-RES-12 | MERGE | RECOVERED | Communicates the authoritative cycle taxonomy and coverage limitations without padding. | ND-08, ND-11 |
| TUN-COM-003 | Warm, clean, customer-specific communication | A:COM-002 | B:TUN-COM-01 | SPLIT | RECOVERED | Keeps smart-colleague tone and customer specificity as a distinct human-review failure mode. | ND-08, ND-10 |
| TUN-COM-004 | Recognizable service identity | A:COM-003 | B:TUN-COM-05 | MERGE | RECOVERED | Requires in-message service identity without fixing layout, signature, or channel. | ND-11, ND-19 |
| TUN-COM-005 | Accessible core journeys and communications | A:COM-004 | B:TUN-COM-02 | MERGE | MATURITY_ADDITION | Preserves a product accessibility floor while leaving the exact conformance target to decision. | ND-23 |
| TUN-COM-006 | Delivery assurance | A:COM-003 | B:TUN-OPS-04 | STRENGTHEN | MATURITY_ADDITION | Separates authenticated sending, failure signals, suppression, and accepted-but-unreceived detection from message identity. | ND-11, ND-24 |
| TUN-COM-007 | Discoverable support path | A:OPS-002 | B:TUN-OPS-05 | SPLIT | MATURITY_ADDITION | Gives customer support initiation and truthful response expectations a customer-facing acceptance unit. | ND-11, ND-24 |
| TUN-DAT-001 | Data inventory and lineage | A:DAT-001 | B:TUN-DAT-01 | MERGE | MATURITY_ADDITION | Makes purposes, bases, sources, recipients, locations, retention, deletion, and evidence executable across all data classes. | ND-14, ND-16, ND-17 |
| TUN-DAT-002 | Purpose limitation, lawful basis, and minimization | A:DAT-003 | B:TUN-DAT-02 | MERGE | MATURITY_ADDITION | Preserves justified personalization while blocking unapproved collection, reuse, and secondary purpose. | ND-03, ND-16 |
| TUN-DAT-003 | Sensitive-data condition | A:DAT-003 | B:TUN-DAT-03 | SPLIT | MATURITY_ADDITION | Keeps sensitive processing as a separately confirmed launch-scope and lawful-condition decision. | ND-03, ND-16 |
| TUN-DAT-004 | Operable data-rights workflows | A:FUN-007, A:DAT-004 | B:TUN-DAT-05 | MERGE-SPLIT | MATURITY_ADDITION | Separates statutory rights from profile correction while retaining owned terminal behavior. | ND-15, ND-16, ND-24 |
| TUN-DAT-005 | Verification of rights and destructive requests | A:DAT-004 | B:TUN-DAT-07 | SPLIT | MATURITY_ADDITION | Treats data disclosure and destruction workflows as proportionate authority checks. | ND-06, ND-16 |
| TUN-DAT-006 | Honest erasure and non-resurrection | A:DAT-004 | B:TUN-DAT-06 | STRENGTHEN | MATURITY_ADDITION | Rewrites an impossible opaque-copy absolute into enumerated action, evidence, exceptions, honest incompleteness, and restore suppression. | ND-14, ND-15, ND-17 |
| TUN-DAT-007 | Purpose-linked retention | A:DAT-005 | B:TUN-DAT-04 | MERGE | RECOVERED | Adds the missing prospect-expiry trigger and applies retention to supplier and backup copies without fixing days. | ND-14, ND-15 |
| TUN-DAT-008 | Versioned notices and authority evidence | A:DAT-006 | B:TUN-DAT-09 | MERGE | MATURITY_ADDITION | Records what was presented and supports withdrawal or re-acceptance without assuming consent is every legal basis. | ND-16, ND-19, ND-29 |
| TUN-DAT-009 | Processor, sub-processor, location, and transfer control | A:DAT-007 | B:TUN-DAT-08 | MERGE-ABSTRACT | MATURITY_ADDITION | Keeps production terms, locations, training-use, deletion, rights, and incident controls while removing a normative supplier count. | ND-17, ND-30 |
| TUN-DAT-010 | Controlled secondary artifacts | A:SEC-004 | B:TUN-DAT-10 | ABSTRACT | MATURITY_ADDITION | Replaces an absolute personal-data ban with necessity, protection, references where feasible, sanitation, retention, and deletion reachability. | ND-14, ND-16, ND-27 |
| TUN-SEC-001 | Authentication, authorization, least privilege, and tenant isolation | A:SEC-001 | B:TUN-SEC-01, B:TUN-SEC-02 | MERGE-SPLIT | RECOVERED | Combines the enforceable access boundary while leaving staffing and role overlap to explicit authority decisions. | ND-06, ND-32 |
| TUN-SEC-002 | Risk-based protection and secret lifecycle | A:SEC-002 | B:TUN-SEC-03 | MERGE | RECOVERED | Preserves Candidate A’s broad confidentiality objective and Candidate B’s credential lifecycle without naming security products. | ND-30, ND-32 |
| TUN-SEC-003 | Trust-boundary and safe-content handling | A:SEC-003 | B:TUN-SEC-04 | MERGE-ABSTRACT | RECOVERED | Keeps validation, safe parsing, permitted retrieval, isolation, and active-content failure outcomes without fixing a parser topology. | ND-04, ND-22 |
| TUN-SEC-004 | Customer-output egress validation | A:SEC-003 | B:TUN-SEC-06 | SPLIT | MATURITY_ADDITION | Gives cross-customer, internal, secret, and operator-content leakage a separate dispatch failure. | ND-10 |
| TUN-SEC-005 | Triggered hostile-document screening | — | B:TUN-SEC-05 | DEFER-TRIGGER | DEFERRED_BY_TRIGGER | Preserves systematic scanning only when volume, diversity, exposure, or threat evidence makes it necessary. | ND-22, ND-26 |
| TUN-SEC-006 | Vulnerability and change management | A:SEC-005 | B:TUN-SEC-09 | MERGE | MATURITY_ADDITION | Requires the risk-based process at launch while leaving tooling and mature cadence proportional to risk. | ND-24, ND-32 |
| TUN-SEC-007 | Incident detection, assessment, and response | A:SEC-006 | B:TUN-SEC-10 | STRENGTHEN | MATURITY_ADDITION | Preserves independent verification of supplier assertions and honest unresolved incidents while deferring legal notification conclusions. | ND-24, ND-28, ND-32 |
| TUN-REL-001 | Durable accepted input | A:REL-001 | B:TUN-REL-01 | STRENGTHEN | RECOVERED | Makes acceptance durable before downstream processing and duplicate input one logical work unit. | ND-25 |
| TUN-REL-002 | Cold resumption without supplier conversational state | A:REL-001 | B:TUN-REL-02 | STRENGTHEN | RECOVERED | Explicitly proves resumption with no supplier session, conversation, cache, or history. | ND-25, ND-30 |
| TUN-REL-003 | External-effect outcome and ambiguity | A:INV-004, A:REL-002 | B:TUN-REL-03 | STRENGTHEN | RECOVERED | Separates effect states, duplicate safety, reconciliation, and ambiguity from general service state. | ND-06, ND-25 |
| TUN-REL-004 | Concurrency and handoff integrity | A:REL-002, A:REL-003 | B:TUN-REL-04 | ABSTRACT | RECOVERED | Requires detectable conflict and no stranded handoff without selecting a transaction or claim mechanism. | ND-25, ND-26 |
| TUN-REL-005 | Classified bounded retry and backlog recovery | A:REL-002 | B:TUN-REL-05 | STRENGTHEN | RECOVERED | Preserves typed bounded retry, escalation, budgeted oldest-first draining, and no drop without fixing counts or formulas. | ND-24, ND-25, ND-26 |
| TUN-REL-006 | Due-work expectation, missed-work detection, and monitor liveness | A:REL-001 | B:TUN-REL-07, B:TUN-OPS-03 | MERGE-ABSTRACT | MATURITY_ADDITION | Requires externally effective never-started and monitor-failure detection without selecting a separate component topology. | ND-07, ND-24, ND-25 |
| TUN-REL-007 | Business completion predicate | A:REL-001 | B:TUN-REL-08 | STRENGTHEN | RECOVERED | Distinguishes landed business completion and valid no-op from process or scheduler success. | ND-07, ND-24 |
| TUN-REL-008 | State-preserving backup, restore, migration, and rollback | A:REL-003 | B:TUN-REL-09 | MERGE | MATURITY_ADDITION | Preserves invariants, pending decisions, rights, and deletion through actual restore and migration without prescribing storage. | ND-14, ND-15, ND-25 |
| TUN-REL-009 | Safe critical-dependency degradation | A:REL-004 | B:TUN-INT-07 | MERGE-ABSTRACT | RECOVERED | Combines service-wide safe degradation with bounded effort and coverage disclosure. | ND-24, ND-25, ND-30 |
| TUN-REL-010 | Continuity and recovery objectives | A:REL-005 | B:TUN-REL-06 | MERGE | MATURITY_ADDITION | Applies proportionate controls by loss classification and defers mature exercises until early scale. | ND-24, ND-25, ND-32 |
| TUN-OPS-001 | Measurement lineage and honest value status | A:OPS-001 | B:TUN-OPS-01, B:TUN-OPS-02 | MERGE | MATURITY_ADDITION | Uses one supplier-independent measurement lineage and preserves zero, unknown, untracked, estimated, and stale distinctions. | ND-10, ND-13, ND-24 |
| TUN-OPS-002 | Unified case ownership and systemic learning | A:JRN-004, A:OPS-002, A:OPS-005 | B:TUN-OPS-05 | MERGE-SPLIT | MATURITY_ADDITION | Consolidates case structure without conflating urgent behavior, rights, incidents, support, and corrective learning. | ND-24, ND-28, ND-32 |
| TUN-OPS-003 | Controlled release and rollback | A:OPS-003 | — | RETAIN | MATURITY_ADDITION | Preserves technology-neutral validation, test/production separation, emergency control, and rollback. | ND-10, ND-24, ND-27 |
| TUN-OPS-004 | Material external-change monitoring | A:OPS-004, A:GOV-004 | B:TUN-LEG-07 | MERGE | MATURITY_ADDITION | Unifies supplier, source, delivery, legal, regulatory, threat, and quality change into an owned impact gate. | ND-17, ND-20, ND-24, ND-29, ND-30 |
| TUN-OPS-005 | Accountable primary ownership | A:REL-005 | B:TUN-OPS-06 | SPLIT | MATURITY_ADDITION | Makes named authority a launch property rather than deferring all ownership to scale. | ND-32 |
| TUN-OPS-006 | Backup ownership coverage | A:REL-005 | B:TUN-OPS-06 | SPLIT | MATURITY_ADDITION | Stages validated absence coverage by exposure while retaining the continuity outcome. | ND-24, ND-32 |
| TUN-CAP-001 | Workload envelope, admission, and abuse bounds | A:SCL-001 | B:TUN-SEC-08, B:TUN-CAP-01, B:TUN-CAP-02 | MERGE-ABSTRACT | RECOVERED | Models long-running scheduled bursts and bounds admission and unverified input without fixing caps, cooldowns, or queue design. | ND-24, ND-26 |
| TUN-CAP-002 | Customer isolation, fairness, and timeliness | A:SCL-001 | B:TUN-CAP-03, B:TUN-CAP-04 | MERGE-ABSTRACT | RECOVERED | Requires observable non-starvation and separate timeliness measures without selecting an isolation topology. | ND-24, ND-26 |
| TUN-CAP-003 | Evidence-gated scale | A:SCL-003 | B:TUN-CAP-05 | MERGE | RECOVERED | Converts scale triggers into owned evidence gates rather than a runtime mechanism or intuition. | ND-24, ND-26, ND-27 |
| TUN-CAP-004 | Segment-aware quality and reliability | A:SCL-002, A:EVA-003 | B:TUN-EVA-02 | MERGE | MATURITY_ADDITION | Preserves segment rigor, sample size, and uncertainty without prematurely fixing a fairness method or taxonomy. | ND-10, ND-26, ND-27 |
| TUN-BIZ-001 | Reconciled commercial lifecycle | A:FUN-007 | B:TUN-BIZ-02 | MERGE | RECOVERED | Separates idempotent commercial events from service, delivery, and deletion and leaves first-outcome policy unresolved. | ND-02, ND-12 |
| TUN-BIZ-002 | Fully attributable service cost | A:CST-001 | B:TUN-BIZ-03 | STRENGTHEN | RECOVERED | Adds human time, shared cost, and multiple attribution axes while minimizing personal data. | ND-13, ND-30 |
| TUN-BIZ-003 | Bounded budgets and honest degradation | A:CST-002 | B:TUN-BIZ-04 | STRENGTHEN | RECOVERED | Preserves safe caps and makes budget-bound coverage effects explicit without fixing amounts. | ND-09, ND-13, ND-26 |
| TUN-BIZ-004 | Explicit demanding-customer treatment | A:CST-002 | B:TUN-BIZ-05 | SPLIT | MATURITY_ADDITION | Gives the cost tail a required action and prohibits silent quality reduction. | ND-13 |
| TUN-BIZ-005 | Measured unit economics | A:CST-003 | B:TUN-BIZ-06 | STRENGTHEN | MATURITY_ADDITION | Uses measured cohort, complexity, market, quality, retention, and fully loaded cost rather than inherited planning numbers. | ND-02, ND-12, ND-13 |
| TUN-BIZ-006 | Sustained non-delivery decision | A:CST-003 | B:TUN-BIZ-07 | SPLIT | MATURITY_ADDITION | Prevents repeated honest empty periods from becoming indefinite default billing. | ND-08, ND-12, ND-13 |
| TUN-EXT-001 | Common external-capability contract | A:EXT-001 | B:TUN-EXT-01 | MERGE-ABSTRACT | MATURITY_ADDITION | Consolidates outcome, failure, version, usage, data, region, retention, deletion, and change fields across capability classes. | ND-17, ND-24, ND-25, ND-30 |
| TUN-EXT-002 | Discovery and inference quality attribution | A:EXT-001, A:EXT-002 | B:TUN-EXT-02, B:TUN-EXT-03 | ABSTRACT | RECOVERED | Keeps separate measurement and replaceability while rejecting mandatory separate procurement. | ND-09, ND-10, ND-30 |
| TUN-EXT-003 | Messaging and payment effect contracts | A:EXT-003 | B:TUN-EXT-01 | SPLIT | RECOVERED | Adds effect-specific receipts, ambiguity, reversal, failure, suppression, and reconciliation to the common contract. | ND-11, ND-12, ND-25, ND-30 |
| TUN-EXT-004 | Supplier-neutral authoritative state | A:EXT-004 | B:TUN-EXT-02 | ABSTRACT | RECOVERED | Makes supplier-independent domain meaning and cold resumption a launch property. | ND-17, ND-25, ND-30 |
| TUN-EXT-005 | Semantic portability and supplier exit | A:EXT-004 | B:TUN-EXT-04, B:TUN-EXT-05 | MERGE-ABSTRACT | RECOVERED | Preserves export, supplier information, exit, deletion, and comparability while deferring the full exercise to early scale. | ND-15, ND-17, ND-25, ND-30 |
| TUN-EVA-001 | Governed representative evaluation corpus | A:EVA-001 | B:TUN-EVA-01 | STRENGTHEN | MATURITY_ADDITION | Adds lawful construction, sanitation, label authority, disagreement adjudication, leakage control, segments, and refresh. | ND-27 |
| TUN-EVA-002 | Representative quality measurement | A:EVA-001, A:EVA-003 | B:TUN-EVA-02 | STRENGTHEN | MATURITY_ADDITION | Requires common dimensions, sample size, uncertainty, policy tolerance, observed rates, and segment evidence. | ND-09, ND-10, ND-23, ND-27 |
| TUN-EVA-003 | Profile-substitution personalization test | A:EVA-001 | B:TUN-EVA-03 | SPLIT | MATURITY_ADDITION | Directly tests the core personalization claim rather than inferring it from generic quality. | ND-05, ND-10, ND-27 |
| TUN-EVA-004 | End-to-end adversarial and failure evaluation | A:EVA-002, A:EVA-004 | B:TUN-EVA-04 | MERGE | MATURITY_ADDITION | Unifies failure injection across effects, concurrency, suppliers, hostile content, leakage, retention, erasure, restore, commercial, rights, and delivery boundaries. | ND-10, ND-15, ND-24, ND-25, ND-27 |
| TUN-EVA-005 | Identical-case comparison, regression, and release gates | A:EVA-005 | B:TUN-EVA-05 | STRENGTHEN | MATURITY_ADDITION | Makes quality precede cost, blocks seeded regression, and stages exposure only where useful. | ND-10, ND-13, ND-27, ND-30 |
| TUN-EVA-006 | Production drift and regression intake | A:OPS-004 | B:TUN-EVA-06 | MERGE | MATURITY_ADDITION | Converts production misses and configuration or cohort drift into sanitized governed regression evidence. | ND-10, ND-24, ND-27 |
| TUN-GOV-001 | Controlled market entry | A:GOV-001 | B:TUN-LEG-04, B:TUN-LEG-05 | MERGE | MATURITY_ADDITION | Retains Candidate A’s jurisdiction breadth and Candidate B’s explicit regulated-service screen. | ND-01, ND-02, ND-03, ND-17, ND-20, ND-21, ND-23 |
| TUN-GOV-002 | AI intended-purpose, role, and classification record | A:GOV-002 | B:TUN-LEG-02 | MERGE-ABSTRACT | MATURITY_ADDITION | Preserves inventory and role analysis while softening provider, downstream-provider, deployer, and non-high-risk positions to hypotheses. | ND-18 |
| TUN-GOV-003 | Applicable AI duties and non-deception | A:GOV-003 | B:TUN-COM-03, B:TUN-LEG-06 | MERGE-SPLIT | MATURITY_ADDITION | Keeps non-deception and applicable transparency, marking, literacy, prohibited-practice, supplier-information, and record duties without fixing wording. | ND-18, ND-19 |
| TUN-GOV-004 | Claims and commercial-law control | A:PRM-001, A:GOV-005 | B:TUN-COM-06 | MERGE | MATURITY_ADDITION | Consolidates substantiation and consumer, subscription, payment, tax, and marketing controls without outcome guarantees. | ND-02, ND-11, ND-12, ND-21, ND-29 |
| TUN-GOV-005 | Triggered formal AI governance or conformity | A:GOV-003 | B:TUN-LEG-08 | DEFER-TRIGGER | DEFERRED_BY_TRIGGER | Keeps ISO/IEC 42001 optional and distinguishes it from triggered statutory conformity, registration, or marking. | ND-18, ND-31 |

## 3. Source requirement disposition completeness

No numbered Candidate A or Candidate B source requirement is rejected without a canonical successor. Mechanism-shaped wording, exact parameters, fixed operating rituals, absolute opaque-copy claims, mandatory separate procurement, and speculative enterprise controls are **absorbed or abstracted** in the rows above; their underlying product, safety, legal-gate, or evidence outcome survives. There is therefore no separate source-requirement rejection table.

The validation population is the explicit identifier set in the two candidate specifications: 82 Candidate A identifiers and 105 Candidate B identifiers. An identifier can appear in more than one row where a source requirement was split into independently testable canonical obligations.

## 4. Source decision normalization crosswalk

Every source open decision is represented below through the 32 normalized decisions. A source decision can appear in more than one row when it bundled independently owned questions.

| Normalized decision | Candidate A source decisions | Candidate B source decisions | Normalization note |
|---|---|---|---|
| ND-01 | A:OD-001 | B:OD-22 | Market and active-entry part. |
| ND-02 | A:OD-015 | B:OD-22, B:OD-40, B:OD-41, B:OD-43 | Entity, merchant, tax, and commercial arrangement parts. |
| ND-03 | A:OD-002 | B:OD-22, B:OD-28 | Age and sensitive-circumstance scope. |
| ND-04 | A:OD-005, A:OD-013 | B:OD-03, B:OD-47, B:OD-48 | Launch features changing authority, source access, or workload. |
| ND-05 | A:OD-003, A:OD-006 | B:OD-02, B:OD-09, B:OD-14, B:OD-49 | Operative-profile and strength semantics. |
| ND-06 | A:OD-005, A:OD-010 | B:OD-02, B:OD-32 | Roles, approvals, recipients, and external-effect authority. |
| ND-07 | A:OD-004, A:OD-008 | B:OD-01, B:OD-04, B:OD-08 | Cadence, service period, timezone, and lifecycle timing. |
| ND-08 | A:OD-003, A:OD-007 | B:OD-05, B:OD-07, B:OD-50 | Feedback, profile, tone, and empty-period presentation. |
| ND-09 | A:OD-006 | B:OD-08, B:OD-09, B:OD-10, B:OD-11, B:OD-12, B:OD-13, B:OD-15 | Research areas, coverage, adaptation, freshness, conflict, recurrence, and watches. |
| ND-10 | A:OD-006, A:OD-019 | B:OD-14, B:OD-18, B:OD-21, B:OD-46 | Quality dimensions, thresholds, self-checking, and release gates. |
| ND-11 | A:OD-007, A:OD-017 | B:OD-06, B:OD-21, B:OD-39 | Customer and support channel class, identity, delivery, and response promise. |
| ND-12 | A:OD-008, A:OD-015 | B:OD-40, B:OD-41, B:OD-43 | Price, plan, trial, renewal, cancellation, refund, and first outcome. |
| ND-13 | A:OD-008, A:OD-017 | B:OD-20, B:OD-42, B:OD-44 | Budgets, degradation, demanding-customer action, margin, and sustained emptiness. |
| ND-14 | A:OD-009 | B:OD-29, B:OD-35 | Retention, prospects, holds, backups, and rehearsal. |
| ND-15 | A:OD-009 | B:OD-30 | Erasure sufficiency and non-resurrection. |
| ND-16 | A:OD-002, A:OD-010 | B:OD-27, B:OD-28 | Privacy roles, bases, profiling, rights, and sensitive-data conditions. |
| ND-17 | A:OD-011 | B:OD-22 | Processor terms, locations, transfers, training use, and representatives. |
| ND-18 | A:OD-012 | B:OD-24, B:OD-25 | AI scope, intended purpose, role, classification, territory, and reclassification. |
| ND-19 | A:OD-007, A:OD-012 | B:OD-26 | AI disclosure, marking, literacy, prohibited practices, supplier information, and records. |
| ND-20 | A:OD-013 | B:OD-17, B:OD-48 | Source access, terms, technical restrictions, quotation, reuse, attribution, and authenticated access. |
| ND-21 | A:OD-014 | B:OD-22 | Employment-service, placement, referral, listing, and fee regulation. |
| ND-22 | A:OD-010 | B:OD-16 | Opportunity fraud, coercion, unsafe contact, fees, and unlawful criteria. |
| ND-23 | A:OD-016 | B:OD-23 | Accessibility target, evidence, assistance, and exemptions. |
| ND-24 | A:OD-017 | B:OD-06, B:OD-19, B:OD-34, B:OD-39 | Service, support, alert, missed-work, rights, incident, and degradation objectives. |
| ND-25 | A:OD-009, A:OD-017 | B:OD-33, B:OD-35 | Retry, ambiguity, recovery, backup, restore, and continuity policy. |
| ND-26 | A:OD-017 | B:OD-37, B:OD-38 | Workload, admission, capacity, isolation, fairness, and quota bounds. |
| ND-27 | A:OD-006, A:OD-019 | B:OD-11, B:OD-14, B:OD-18, B:OD-21, B:OD-45, B:OD-46 | Corpus construction, labels, reviewers, segments, refresh, and gating dimensions. |
| ND-28 | A:OD-010, A:OD-017 | B:OD-52 | Incident assessment and notification by data, people, supplier, and jurisdiction. |
| ND-29 | A:OD-007, A:OD-010 | B:OD-51 | Material-change notice, versioning, communication, and re-acceptance. |
| ND-30 | A:OD-018 | — | Technology and supplier selections are comparison outputs. |
| ND-31 | A:OD-020 | B:OD-31 | Optional or triggered formal AI-management framework. |
| ND-32 | A:OD-017 | B:OD-36 | Accountable owners and backup coverage. |

## 5. Ledger completion assertions

- All canonical identifiers allocated in the specification have a ledger row.
- All 82 Candidate A requirement identifiers and all 105 Candidate B requirement identifiers are explicitly represented.
- All 20 Candidate A open decisions and all 52 Candidate B open decisions are explicitly normalized to ND-01 through ND-32.
- No candidate identifier is reused as a canonical identifier.
- No technology, supplier, model, architecture, or implementation mechanism is selected by this ledger.
