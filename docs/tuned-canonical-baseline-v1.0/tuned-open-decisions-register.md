# Tuned normalized open-decisions register

**Status:** Canonical companion to the Tuned requirements baseline  
**Version:** 1.0  
**Baseline date:** 2026-08-10  
**Decision count:** 32  
**Legal posture:** Decision framing only; not legal advice

## 1. Reading rules

This register preserves unresolved founder, product, quality, legal, operational, and technology-selection matters without deciding them during canonicalization.

Each record has exactly one classification:

- **founder or business decision**
- **product or quality decision**
- **qualified legal confirmation**
- **operational parameter**
- **technology-selection output**
- **later triggered decision**

The technology-comparison field uses:

- **EXACT ANSWER:** the semantic boundary must be fixed before a decision-quality comparison.
- **BOUNDED SCENARIO:** comparison may use named low, expected, and demanding scenarios and show sensitivity; choosing a value is not authorized.
- **NO CURRENT ANSWER:** the matter is an output of comparison or can remain open if the capability and trigger are preserved.

“Launch gate” describes the affected launch or expansion. It does not mean every decision must be closed before exploratory supplier research.

The “Requirement families” field is an indicative impact list. The authoritative decision linkage is the Decisions field on each canonical requirement together with the canonical ledger crosswalk.

## 2. Normalized decisions

### ND-01 — Initial markets and active entry

- **Classification:** founder or business decision
- **Decision:** Approve the initial United States launch states, the meaning of active market entry, acquisition controls, and the rule for adding later states or countries.
- **Owner:** Founders and business owner, with qualified local legal confirmation.
- **Why it matters:** Served jurisdiction controls notices, payments, tax, rights, source use, accessibility, regulated-service screening, and supplier eligibility.
- **Requirement families:** SCP, JRN, COM, DAT, BIZ, GOV
- **Technology comparison:** EXACT ANSWER for initial jurisdictions and active-entry semantics.
- **Launch gate:** Blocks acquisition, charging, or service in each unapproved jurisdiction.
- **Reopening triggers:** Any new state or country; material change to acquisition, localization, entity, offer, or applicable law.
- **Source decisions:** A:OD-001; B:OD-22 (market part)

### ND-02 — Entity, merchant, tax, and commercial arrangement

- **Classification:** founder or business decision
- **Decision:** Establish the operating entity, controlling identity, merchant and payment allocation, tax and invoicing posture, and high-level commercial arrangement.
- **Owner:** Founders and business owner, with tax and consumer counsel.
- **Why it matters:** The answer changes contracts, payment scope, notices, regional duties, liability, tax, and fully loaded cost.
- **Requirement families:** DAT, BIZ, EXT, GOV
- **Technology comparison:** BOUNDED SCENARIO if the entity or merchant arrangement is not yet fixed.
- **Launch gate:** Blocks charging until confirmed for each launch jurisdiction.
- **Reopening triggers:** Entity, establishment, merchant, payment flow, invoicing, tax nexus, or offer changes.
- **Source decisions:** A:OD-015; B:OD-22, B:OD-40, B:OD-41, B:OD-43 (relevant parts)

### ND-03 — Age scope and sensitive circumstances

- **Classification:** founder or business decision
- **Decision:** Set launch age scope and minor handling; decide which sensitive circumstances Tuned will intentionally elicit and whether any are excluded from launch.
- **Owner:** Founder and product owners, with qualified privacy and child-law confirmation.
- **Why it matters:** The decision changes onboarding, authority, safeguards, lawful conditions, evaluation cases, and market eligibility.
- **Requirement families:** SCP, JRN, DAT, GOV
- **Technology comparison:** EXACT ANSWER as a launch scope boundary; an adults-only, no-unapproved-sensitive-elicitation assumption is permitted only if explicit.
- **Launch gate:** Blocks affected onboarding and processing.
- **Reopening triggers:** Intention or actual knowledge of serving minors; new profile dimensions; new sensitive-data uses; later markets.
- **Source decisions:** A:OD-002; B:OD-22, B:OD-28

### ND-04 — Launch feature boundary

- **Classification:** founder or business decision
- **Decision:** Freeze launch scope for customer-supplied sources, named watch items, application-support depth, authenticated-source access, and any third-party action.
- **Owner:** Founder and product owners, with legal and security confirmation for affected features.
- **Why it matters:** Each item changes authority, source access, workload, trust boundaries, supplier criteria, cost, and possible legal role.
- **Requirement families:** SCP, AUT, RES, SEC
- **Technology comparison:** EXACT ANSWER for which feature classes are in launch scope.
- **Launch gate:** Non-launch items remain blocked; application submission always also requires separate explicit customer authority, product approval, legal assessment, and external-effect safeguards.
- **Reopening triggers:** Proposal to add any listed feature or materially deepen application support.
- **Source decisions:** A:OD-005, A:OD-013 (parts); B:OD-03, B:OD-47, B:OD-48

### ND-05 — Operative-profile and constraint semantics

- **Classification:** product or quality decision
- **Decision:** Define the minimum operative profile, profile dimensions, strength semantics, contradiction handling, confirmation points, and whether strength is elicited directly or by defaults plus targeted questions.
- **Owner:** Product and quality owners.
- **Why it matters:** The profile contract controls exclusion, personalization, onboarding acceptance, ranking, correction, and evaluation.
- **Requirement families:** OUT, AUT, DOM, ONB, RES, INT, EVA
- **Technology comparison:** EXACT ANSWER at the semantic level; exact copy and presentation may remain open.
- **Launch gate:** Blocks onboarding, ranking, profile approval, and personalization evidence.
- **Reopening triggers:** New customer segment, profile dimension, constraint type, feedback evidence, or material quality failure.
- **Source decisions:** A:OD-003, A:OD-006; B:OD-02, B:OD-09, B:OD-14, B:OD-49 (profile parts)

### ND-06 — Role, approval, recipient, and effect authority

- **Classification:** product or quality decision
- **Decision:** Define customer, reviewer, operator, and administrator authority; approval types; role overlap; authorized recipients; and the boundary between research autonomy and consequential external effects.
- **Owner:** Product owner with security, privacy, and operations input.
- **Why it matters:** Authority shapes every workflow, trust boundary, approval, escalation, recipient, and retry.
- **Requirement families:** AUT, ONB, INT, DAT, SEC, REL
- **Technology comparison:** EXACT ANSWER for semantic roles and gates; staffing topology may remain open.
- **Launch gate:** Blocks activation and every external-effect path.
- **Reopening triggers:** New role, delegated authority, recipient class, external effect, or material security or privacy finding.
- **Source decisions:** A:OD-005, A:OD-010; B:OD-02, B:OD-32

### ND-07 — Service period, cadence, and lifecycle timing

- **Classification:** product or quality decision
- **Decision:** Define service period and delivery cadence, timezone behavior, grace and missed-cycle rules, pause and cancellation effects on in-flight work, and watch-item timing where in scope.
- **Owner:** Product and operations owners.
- **Why it matters:** Timing defines the recurring promise, expected workload, missed-work detection, lifecycle transitions, and cost.
- **Requirement families:** DOM, JRN, RES, REL
- **Technology comparison:** BOUNDED SCENARIO for cadence and workload if the exact policy is not fixed.
- **Launch gate:** The customer-visible recurring promise must be fixed before launch.
- **Reopening triggers:** Cadence, timezone coverage, holiday rule, pause behavior, watch policy, or customer promise changes.
- **Source decisions:** A:OD-004, A:OD-008 (lifecycle part); B:OD-01, B:OD-04, B:OD-08

### ND-08 — Feedback and customer presentation

- **Classification:** product or quality decision
- **Decision:** Decide feedback-review visibility, profile and correction presentation, tone review, and the additional detail shown for an empty or partial period.
- **Owner:** Product owner.
- **Why it matters:** The answer affects correction usability, trust, communication acceptance, and sustained-empty handling but not fundamental stack eligibility.
- **Requirement families:** ONB, INT, COM, BIZ
- **Technology comparison:** NO CURRENT ANSWER if comparison preserves data, authority, and channel capabilities.
- **Launch gate:** Must close before acceptance of the affected customer communication.
- **Reopening triggers:** New channel, customer research evidence, accessibility finding, complaint pattern, or changed service design.
- **Source decisions:** A:OD-003, A:OD-007; B:OD-05, B:OD-07, B:OD-50

### ND-09 — Research and coverage contract

- **Classification:** product or quality decision
- **Decision:** Define required research areas by customer type, adequate coverage, materially different adaptation, stop criteria, freshness classes, source-conflict priority, recurrence and material-update policy, and watch prioritization.
- **Owner:** Product and quality owners, with legal input for source rules.
- **Why it matters:** The contract determines what “researched,” “current,” “different,” “duplicate,” and “complete” mean.
- **Requirement families:** OUT, RES, BIZ, EVA
- **Technology comparison:** BOUNDED SCENARIO using one representative contract and approved ranges; exact thresholds may remain open until measured.
- **Launch gate:** Minimum research and coverage semantics block research acceptance.
- **Reopening triggers:** New customer type, source class, freshness evidence, recurrence behavior, watch feature, or material miss pattern.
- **Source decisions:** A:OD-006; B:OD-08, B:OD-09, B:OD-10, B:OD-11, B:OD-12, B:OD-13, B:OD-15

### ND-10 — Quality dimensions and thresholds

- **Classification:** product or quality decision
- **Decision:** Approve ranking, constraint, evidence, fabrication, communication, self-check, and release-gating quality dimensions and thresholds.
- **Owner:** Product and quality owners.
- **Why it matters:** Alternatives cannot be compared or released without a common definition of acceptable behavior.
- **Requirement families:** OUT, DOM, RES, INT, COM, SEC, EVA
- **Technology comparison:** BOUNDED SCENARIO; dimensions and rubric are exact, while final thresholds may remain scenario-bounded only if every option is measured identically.
- **Launch gate:** Minimum quality contract blocks launch; stricter evidence gates expansion.
- **Reopening triggers:** New failure evidence, corpus refresh, new segment, material supplier or model change, or changed service claim.
- **Source decisions:** A:OD-006, A:OD-019; B:OD-14, B:OD-18, B:OD-21, B:OD-46

### ND-11 — Customer and support channels

- **Classification:** product or quality decision
- **Decision:** Select launch customer and support channel classes, service identity, delivery form, delivery expectations, and public response commitment.
- **Owner:** Product and operations owners.
- **Why it matters:** Channel choice controls authentication, accessibility, failure signals, recipient integrity, suppression, and customer promises.
- **Requirement families:** AUT, COM, EXT, GOV
- **Technology comparison:** EXACT ANSWER for launch channel class and required delivery evidence; exact copy, layout, and response target may be scenario-bounded.
- **Launch gate:** Channel authentication, accessibility, delivery-failure handling, and truthful promise block launch on that channel.
- **Reopening triggers:** New channel, sender identity, digest form, support route, response promise, or material deliverability change.
- **Source decisions:** A:OD-007, A:OD-017 (support part); B:OD-06, B:OD-21, B:OD-39 (channel and service parts)

### ND-12 — Price, plan, renewal, and customer commercial policy

- **Classification:** founder or business decision
- **Decision:** Approve price, plan and trial structure, first-delivery billing rule, renewal, payment failure, cancellation, refund, dispute, pause, and first-empty-result treatment.
- **Owner:** Founders and business owner, with consumer and tax counsel.
- **Why it matters:** The choice defines paid entitlement, claims, checkout, reconciliation, fairness, tax, and unit-economics scenarios.
- **Requirement families:** DOM, JRN, BIZ, EXT, GOV
- **Technology comparison:** BOUNDED SCENARIO; high-level commercial flow is exact, while price and promotion may be scenario-tested.
- **Launch gate:** Blocks paid launch.
- **Reopening triggers:** Price, plan, trial, renewal, refund, cancellation, pause, dispute, or first-outcome policy changes.
- **Source decisions:** A:OD-008, A:OD-015; B:OD-40, B:OD-41, B:OD-43

### ND-13 — Cost budgets, margins, and demanding customers

- **Classification:** founder or business decision
- **Decision:** Set research and cost budget policy, degradation shape, demanding-customer action, margin floor, and sustained non-delivery remedy.
- **Owner:** Founders, business, and product owners with quality input.
- **Why it matters:** The policy protects quality and fairness while making tail costs and sustained emptiness commercially explicit.
- **Requirement families:** OUT, RES, CAP, BIZ, EVA
- **Technology comparison:** BOUNDED SCENARIO with low, expected, and demanding cost and workload bands.
- **Launch gate:** A safe cap and honest degradation policy block launch; cohort, tier, and exit refinements mature with evidence.
- **Reopening triggers:** Material price, supplier, cost distribution, margin, quality, customer-complexity, or sustained-empty change.
- **Source decisions:** A:OD-008, A:OD-017; B:OD-20, B:OD-42, B:OD-44

### ND-14 — Retention and backup lifecycle

- **Classification:** qualified legal confirmation
- **Decision:** Approve retention triggers and periods by data class, prospect expiry, legal holds, backup retention, and restore or migration rehearsal policy.
- **Owner:** Privacy and legal owner with operations input.
- **Why it matters:** Enforceable retention changes supplier eligibility, storage cost, rights, recurrence memory, and restoration.
- **Requirement families:** DAT, REL
- **Technology comparison:** BOUNDED SCENARIO for exact periods; capability and policy shape must be exact.
- **Launch gate:** Blocks production personal-data use if no enforceable schedule exists.
- **Reopening triggers:** New data class, purpose, market, legal hold, supplier, backup design, or retention law.
- **Source decisions:** A:OD-009; B:OD-29, B:OD-35

### ND-15 — Sufficient erasure and non-resurrection

- **Classification:** qualified legal confirmation
- **Decision:** Confirm the legally and product-sufficient meaning of erasure across active, derived, secondary, supplier, historical, backup, and restored copies, including exceptions and non-resurrection.
- **Owner:** Qualified privacy counsel with product and engineering input.
- **Why it matters:** The decision can eliminate immutable or deletion-poor storage and supplier options.
- **Requirement families:** DAT, REL, EXT
- **Technology comparison:** EXACT ANSWER at the sufficiency and exception level.
- **Launch gate:** Blocks production erasure acceptance and any option that cannot meet the confirmed rule.
- **Reopening triggers:** New copy class, supplier, storage behavior, market, legal authority, backup method, or restoration path.
- **Source decisions:** A:OD-009; B:OD-30

### ND-16 — Privacy roles, bases, profiling, and rights

- **Classification:** qualified legal confirmation
- **Decision:** Confirm privacy roles, purposes, lawful bases, profiling treatment, rights applicability, sensitive or special-category conditions, and discrimination-related processing safeguards.
- **Owner:** Qualified privacy counsel with founder and product facts.
- **Why it matters:** The decision controls whether and how the central personalized processing may operate.
- **Requirement families:** DAT, GOV
- **Technology comparison:** EXACT ANSWER as a provisional processing matrix; final local confirmation remains required.
- **Launch gate:** Blocks affected collection, inference, profiling, use, disclosure, rights handling, and market entry.
- **Reopening triggers:** New purpose, data class, inference, recipient, feature, customer type, market, or material legal change.
- **Source decisions:** A:OD-002, A:OD-010; B:OD-27, B:OD-28

### ND-17 — Processor terms, locations, transfers, and representatives

- **Classification:** qualified legal confirmation
- **Decision:** Set mandatory processor and sub-processor terms, permitted locations, transfer mechanisms, training or improvement restrictions, deletion and incident support, and any local-representative requirement.
- **Owner:** Legal, privacy, procurement, and security owners.
- **Why it matters:** These are supplier-eligibility constraints and can exclude consumer-tier, location-incompatible, or deletion-poor arrangements.
- **Requirement families:** DAT, OPS, EXT, GOV
- **Technology comparison:** EXACT ANSWER as supplier eligibility criteria; supplier selection remains open.
- **Launch gate:** Blocks production data access by a nonconforming supplier and affected market entry.
- **Reopening triggers:** Supplier, sub-processor, location, transfer, training use, contract, representative, market, or law changes.
- **Source decisions:** A:OD-011; B:OD-22 (supplier and representative part)

### ND-18 — AI scope, role, classification, and territory

- **Classification:** qualified legal confirmation
- **Decision:** Obtain qualified confirmation of AI-system scope, intended purpose, provider, downstream-provider, and deployer roles, current risk classification, territorial reach, and reclassification boundary.
- **Owner:** Qualified AI regulatory counsel; founders own product facts.
- **Why it matters:** Applicable duties depend on released behavior, role, market, and supply chain, not on a chosen technology label.
- **Requirement families:** SCP, GOV
- **Technology comparison:** EXACT ANSWER as a conservative provisional position; final memorandum may run in parallel only if comparison does not encode a role into architecture.
- **Launch gate:** Blocks a market or use whose applicable duties cannot be determined.
- **Reopening triggers:** Intended purpose, feature, recipient, model, supplier, branding, territory, law, or guidance changes.
- **Source decisions:** A:OD-012; B:OD-24, B:OD-25

### ND-19 — AI transparency, marking, literacy, and records

- **Classification:** qualified legal confirmation
- **Decision:** Determine applicable automation disclosure, generated-content marking, literacy, prohibited-practice, supplier-information, and regulatory-record duties, including timing and language by channel.
- **Owner:** Qualified AI and other legal counsel with product communication owner.
- **Why it matters:** Duties can attach even if the current non-high-risk hypothesis is confirmed.
- **Requirement families:** COM, DAT, GOV
- **Technology comparison:** BOUNDED SCENARIO using the conservative duty set; final wording and placement may remain open.
- **Launch gate:** Blocks release of an affected use or channel.
- **Reopening triggers:** Role, intended purpose, channel, model, recipient, market, law, or guidance changes.
- **Source decisions:** A:OD-007, A:OD-012; B:OD-26

### ND-20 — Source classes and permitted use

- **Classification:** qualified legal confirmation
- **Decision:** Approve source classes and rules for access, terms, robots and technical restrictions, quotation, caching, reuse, attribution, retention, correction, removal, and authenticated access.
- **Owner:** Product owner with qualified intellectual-property and technology counsel.
- **Why it matters:** Discovery comparison is meaningless against sources the service may not lawfully or contractually use.
- **Requirement families:** RES, OPS, GOV
- **Technology comparison:** EXACT ANSWER for plausible approved source classes and boundaries.
- **Launch gate:** Blocks each unapproved source and authenticated access outside approved scope.
- **Reopening triggers:** Source terms, access, license, technical restrictions, policy, supplier, reuse, or market changes.
- **Source decisions:** A:OD-013; B:OD-17, B:OD-48

### ND-21 — Employment-service and fee regulation

- **Classification:** qualified legal confirmation
- **Decision:** Confirm whether the paid service is regulated as employment agency, recruitment, placement, referral, job-listing, or fee-regulated activity in each launch jurisdiction.
- **Owner:** Qualified local counsel with founder and business-model facts.
- **Why it matters:** The result may require a license, restrict fees or claims, or make the offer infeasible even without employer-facing ranking.
- **Requirement families:** SCP, GOV
- **Technology comparison:** NO CURRENT ANSWER if comparison assumes no prohibited offer and preserves affected controls; commercial feasibility still requires the answer.
- **Launch gate:** Blocks charging or affected claims in each unresolved jurisdiction.
- **Reopening triggers:** New jurisdiction, pricing model, referral, application action, employer relationship, or service claim.
- **Source decisions:** A:OD-014; B:OD-22 (regulated-service part)

### ND-22 — Opportunity-risk policy

- **Classification:** product or quality decision
- **Decision:** Approve the opportunity-risk policy for fraud, impersonation, unlawful fees, coercion, unsafe contact, and discriminatory or unlawful criteria, including exclude, warn, or escalate outcomes by severity.
- **Owner:** Product owner with legal and safety input.
- **Why it matters:** Risk treatment changes recommendation safety, escalation, source breadth, and evaluation.
- **Requirement families:** RES, SEC
- **Technology comparison:** BOUNDED SCENARIO; the minimum outcome classes must be supported even if detailed thresholds remain open.
- **Launch gate:** Minimum policy blocks launch; systematic screening depth may scale with source diversity and volume.
- **Reopening triggers:** New risk type, incident, source class, market, legal finding, or material volume change.
- **Source decisions:** A:OD-010 (discrimination part); B:OD-16

### ND-23 — Accessibility target and evidence

- **Classification:** product or quality decision
- **Decision:** Select the accessibility conformance target, evidence method, assistance path, and any jurisdiction-specific exemption treatment.
- **Owner:** Product and accessibility owners with qualified legal confirmation.
- **Why it matters:** Interfaces and channels cannot be compared or accepted without a common target.
- **Requirement families:** COM, EVA, GOV
- **Technology comparison:** EXACT ANSWER for the target; evidence cadence may remain scenario-bounded.
- **Launch gate:** Blocks inaccessible core journeys and entry into an affected market.
- **Reopening triggers:** New market, channel, interface, content type, legal standard, assistance path, or material accessibility finding.
- **Source decisions:** A:OD-016; B:OD-23

### ND-24 — Service objectives and escalation thresholds

- **Classification:** operational parameter
- **Decision:** Approve objectives and escalation thresholds for delivery, acknowledgements, support, alerts, missed work, rights, non-actionable cases, incidents, and material cost or quality degradation.
- **Owner:** Product and operations owners, constrained by legal response times.
- **Why it matters:** Detection and response capability need comparable bounds without inventing commitments before measurement.
- **Requirement families:** JRN, COM, DAT, SEC, REL, OPS, CAP, EVA
- **Technology comparison:** BOUNDED SCENARIO using low, expected, and demanding objectives.
- **Launch gate:** Minimum detection and statutory limits block launch; public commitments and tighter objectives gate scale.
- **Reopening triggers:** Measured performance, scale, public promise, statutory limit, incident, support load, supplier behavior, or cost or quality change.
- **Source decisions:** A:OD-017; B:OD-06, B:OD-19, B:OD-34, B:OD-39

### ND-25 — Retry, recovery, backup, and continuity policy

- **Classification:** operational parameter
- **Decision:** Set retry, backoff, manual replay, ambiguity escalation, recovery objectives, backup and restore exercise, and critical-supplier continuity policy.
- **Owner:** Engineering and operations owners, constrained by product and legal needs.
- **Why it matters:** The service must prove duplicate safety, recoverability, and bounded outage behavior without prescribing mechanisms.
- **Requirement families:** REL, EXT, EVA
- **Technology comparison:** BOUNDED SCENARIO using outcome and objective ranges.
- **Launch gate:** Minimum duplicate safety and recoverability block launch; full exercises and tighter objectives gate scale.
- **Reopening triggers:** New effect type, supplier, data store, outage evidence, recovery failure, scale, contractual promise, or legal duty.
- **Source decisions:** A:OD-009, A:OD-017; B:OD-33, B:OD-35

### ND-26 — Workload envelope and isolation bounds

- **Classification:** operational parameter
- **Decision:** Set the workload envelope, customer and work admission policy, capacity bands, isolation and fairness bounds, quota behavior, and evidence required to raise limits.
- **Owner:** Founder, business, product, and operations owners.
- **Why it matters:** Supplier and architecture options must be compared against the same long-running, bursty, demanding-customer workload.
- **Requirement families:** SEC, REL, CAP
- **Technology comparison:** BOUNDED SCENARIO with low, expected, and demanding workload cases.
- **Launch gate:** Admission and non-starvation properties block launch; demonstrated higher limits gate growth.
- **Reopening triggers:** Customer or workload growth, cadence, source depth, supplier quota, cost distribution, isolation failure, or changed support load.
- **Source decisions:** A:OD-017; B:OD-37, B:OD-38

### ND-27 — Evaluation corpus and release dimensions

- **Classification:** product or quality decision
- **Decision:** Govern lawful corpus construction, sanitation, labels, reviewer independence, disagreement adjudication, segments, refresh, and which dimensions gate release.
- **Owner:** Quality owner with product and privacy input.
- **Why it matters:** A common corpus and scoring contract are required for fair technology comparison and credible release evidence.
- **Requirement families:** DAT, INT, OPS, CAP, EVA
- **Technology comparison:** EXACT ANSWER for the common corpus and scoring contract; mature governance may be staged.
- **Launch gate:** Minimum representative evaluation blocks launch; refresh, drift, and richer adjudication gate scale.
- **Reopening triggers:** Corpus leakage, stale opportunity landscape, new segment, market, feature, supplier, failure mode, or disagreement evidence.
- **Source decisions:** A:OD-006, A:OD-019; B:OD-11, B:OD-14, B:OD-18, B:OD-21, B:OD-45, B:OD-46

### ND-28 — Incident assessment and notification

- **Classification:** qualified legal confirmation
- **Decision:** Determine incident assessment and notification duties by affected data, people, suppliers, and jurisdictions, including treatment of unverified supplier assertions.
- **Owner:** Qualified privacy and security counsel with operations owner.
- **Why it matters:** Applicable clocks, recipients, evidence, and notification content depend on incident facts and jurisdiction.
- **Requirement families:** SEC, OPS
- **Technology comparison:** NO CURRENT ANSWER for a hypothetical incident if every option supports evidence, containment, verification, and notification workflows.
- **Launch gate:** An owned procedure blocks launch; an actual incident starts the applicable decision clock.
- **Reopening triggers:** Every actual or newly discovered incident, affected data or market change, supplier assertion, or law change.
- **Source decisions:** A:OD-010, A:OD-017; B:OD-52

### ND-29 — Material-change notice and re-acceptance

- **Classification:** later triggered decision
- **Decision:** Decide how material changes to notices, terms, pricing, AI role, suppliers, data uses, or service limits are versioned, communicated, and re-accepted where required.
- **Owner:** Founder, product, and legal owners.
- **Why it matters:** Initial notice evidence must support later change without silently expanding authority or misrepresenting current practice.
- **Requirement families:** SCP, DAT, OPS, GOV
- **Technology comparison:** NO CURRENT ANSWER if notice versioning, evidence, communication, and re-acceptance capability are preserved.
- **Launch gate:** Initial notices remain launch gates; detailed change policy must close before the first affected material change.
- **Reopening triggers:** Material notice, term, price, role, supplier, data use, recipient, service limit, or legal-duty change.
- **Source decisions:** A:OD-007, A:OD-010; B:OD-51

### ND-30 — Technology and supplier selection

- **Classification:** technology-selection output
- **Decision:** Select hosting, durable state, discovery, inference, messaging, payment, identity, observability, backup, and other suppliers against canonical contracts, quality evidence, cost distributions, and exit constraints.
- **Owner:** Engineering, security, procurement, and founders.
- **Why it matters:** The selections implement capabilities but do not define product semantics or legal roles.
- **Requirement families:** DAT, SEC, REL, OPS, BIZ, EXT, EVA
- **Technology comparison:** NO CURRENT ANSWER; this decision is the output of comparison.
- **Launch gate:** Blocks implementation and release of dependent capabilities, not definition of product requirements.
- **Reopening triggers:** Initial selection, renewal, material version or term change, failure, unacceptable drift, exit, or supplier replacement.
- **Source decisions:** A:OD-018; no equivalent Candidate B founder decision because Candidate B lists selection inputs rather than a selection

### ND-31 — Formal AI-management framework

- **Classification:** later triggered decision
- **Decision:** Decide whether and when to align with or seek certification against ISO/IEC 42001 or another formal AI-management framework.
- **Owner:** Founders and governance owner with legal and commercial input.
- **Why it matters:** A formal framework may help governance or procurement but must not be mistaken for legal conformity or bias technology selection without a real need.
- **Requirement families:** GOV
- **Technology comparison:** NO CURRENT ANSWER.
- **Launch gate:** Not a launch gate unless a legal, contract, market, procurement, supervisory, or approved voluntary trigger makes it one.
- **Reopening triggers:** Contract, procurement, partner, market, legal, supervisory, or founder-approved governance trigger.
- **Source decisions:** A:OD-020; B:OD-31

### ND-32 — Accountable owners and backup coverage

- **Classification:** operational parameter
- **Decision:** Assign accountable owners and backup coverage for approvals, escalations, support, incidents, rights, credentials, supplier relationships, market gates, and statutory clocks.
- **Owner:** Founders and operations owner.
- **Why it matters:** An unavailable owner can turn every otherwise adequate control into missed delivery, safety, support, or legal failure.
- **Requirement families:** INT, SEC, OPS
- **Technology comparison:** EXACT ANSWER for named primary responsibility; backup staffing topology may remain scenario-bounded.
- **Launch gate:** Primary ownership blocks launch; tested backup coverage becomes mandatory as exposure, scale, or absence risk grows.
- **Reopening triggers:** Staffing, role, absence risk, market, customer scale, incident exposure, statutory obligation, or supplier concentration changes.
- **Source decisions:** A:OD-017; B:OD-36

## 3. Comparison timing summary

The per-decision **Technology comparison** field is authoritative. Before a decision-quality comparison, every **EXACT ANSWER** decision must be fixed at the semantic level stated in its individual record, and every **BOUNDED SCENARIO** decision must have explicit named scenario bounds. Only **NO CURRENT ANSWER** decisions may remain open, subject to the conditions in their individual records.

Exploratory supplier research may begin earlier. Scenario bounds do not authorize silently making founder, product, legal, or operational decisions.
