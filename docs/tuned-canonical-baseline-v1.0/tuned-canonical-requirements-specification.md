# Tuned canonical requirements specification

**Status:** Canonical product-requirements baseline  
**Version:** 1.0  
**Baseline date:** 2026-08-10  
**Commercial posture:** United States first; candidate-controlled; personalized recurring opportunity research  
**Legal posture:** Product specification and controlled legal issue framing, not legal advice

## 1. Purpose, document status and reading rules

This specification defines what Tuned must do and protect independently of implementation technology. It is the requirements baseline for product design, architecture comparison, supplier evaluation, implementation acceptance, release, and controlled expansion.

The normative word **shall** marks a requirement. Explanatory text is non-normative unless it is incorporated by a requirement. A dependency identifies another canonical requirement that must hold for the requirement to work; **None** means no canonical dependency. A decision reference identifies an unresolved value, policy, legal confirmation, or selection in the separate open-decisions register; **None** means the requirement is fully stated without an open decision.

Priorities are:

- **LAUNCH:** required before the affected launch capability is released.
- **EARLY_SCALE:** required before ordinary production growth makes the stated risk material.
- **TRIGGERED_LATER:** becomes mandatory only when its recorded trigger occurs.

Provenance is:

- **RECOVERED:** preserved from the recovered product baseline.
- **MATURITY_ADDITION:** added to close a material production-readiness gap.
- **DEFERRED_BY_TRIGGER:** preserves a future boundary without expanding current scope.

Legal-status labels distinguish **PRODUCT FACT**, **PRODUCT POLICY**, **CURRENT LEGAL HYPOTHESIS**, **REQUIRES QUALIFIED LEGAL CONFIRMATION**, and **LATER LEGAL OR MARKET TRIGGER**. A legal-status label qualifies only the matter stated; it is not a general compliance conclusion.

Acceptance intent describes observable outcomes, including negative and failure cases where relevant. Policies, checklists, and records are sufficient evidence only for requirements that are inherently governance requirements. Unapproved numeric values must be tested through low, expected, and demanding scenarios rather than silently fixed.

## 2. Product baseline, intended purpose, outcomes, scope and non-goals

Tuned is a personalized recurring opportunity-research service for individual job seekers. Its initial commercial target is approved United States jurisdictions. It researches, evaluates, ranks, and explains opportunities for the individual customer who requested the service. Personalized processing of justified customer information is central to the service; minimization limits unjustified collection, use, disclosure, and retention rather than requiring anonymous operation.

Launch scope excludes evaluating, ranking, filtering, scoring, or shortlisting people for employers, recruiters, agencies, or advertisers; making employment decisions; worker monitoring; advertiser-directed opportunity targeting; and application submission or comparable third-party action. No supplier, model, cloud, database, workflow engine, search service, messaging service, payment service, or implementation architecture is selected by this specification.

### TUN-OUT-001 — Recurring personalized opportunity view

- **Requirement:** Tuned shall give each customer a recurring, evidence-based view of opportunities fitted to that customer’s approved goals, facts, constraints, permissions, and evolving preferences.
- **Rationale:** This is the core customer outcome and requires real personalization rather than a generic shared inventory.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Materially different profiles produce materially different plans, coverage, evaluations, rankings, and explanations on representative cases while preserving common safety checks.
- **Dependencies:** TUN-DOM-002, TUN-RES-001
- **Decisions:** ND-05, ND-07, ND-09, ND-10

### TUN-OUT-002 — Honest customer decision support

- **Requirement:** Tuned shall help the customer make informed decisions while preserving customer control and shall return an honest non-result instead of padding when evidence does not support a suitable recommendation.
- **Rationale:** The service supports customer judgment; it does not manufacture volume or make employment decisions.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Representative cases include useful results, material warnings, partial coverage, genuine empty outcomes, and failures; none is presented as another and below-bar items are not used as padding.
- **Dependencies:** TUN-RES-010, TUN-COM-002
- **Decisions:** ND-09, ND-10

### TUN-SCP-001 — Candidate-controlled intended purpose

- **Requirement:** Tuned shall maintain its intended purpose as personalized opportunity research and decision support controlled by, performed for, and reported to the individual customer or that customer’s deliberately authorized recipient.
- **Rationale:** Ranking opportunities for a person is the controlling product boundary.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Product behavior, public claims, contracts, access paths, and release evidence consistently reflect the candidate-controlled purpose and expose no employer-facing candidate assessment.
- **Dependencies:** TUN-AUT-001
- **Decisions:** ND-01, ND-06
- **Legal status:** PRODUCT FACT; jurisdiction-specific legal consequences still require qualified confirmation.

### TUN-SCP-002 — Current scope exclusions

- **Requirement:** Tuned shall not at launch evaluate, rank, filter, score, shortlist, or refer people for an organization; distribute advertiser-directed opportunity targeting; monitor workers; decide employment outcomes; or submit applications or take comparable third-party action.
- **Rationale:** These activities are not necessary to the recurring research service and materially change authority, risk, and legal classification.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Negative-path tests and release inspection find no route by which an employer, recruiter, agency, or advertiser obtains a candidate assessment and no route that submits or otherwise acts for a customer.
- **Dependencies:** TUN-SCP-001, TUN-AUT-002
- **Decisions:** ND-04, ND-18, ND-21
- **Legal status:** PRODUCT FACT for launch scope; classifications of excluded future uses are not settled here.

### TUN-SCP-003 — Reclassification before future consequential scope

- **Requirement:** Tuned shall not release an excluded activity listed in TUN-SCP-002, a new market, service for minors, authenticated-source access, a new sensitive-data use, a new recipient class, or a materially different secondary use until product approval, authority design, qualified legal assessment, and all resulting safeguards have passed an explicit release gate; application submission or comparable third-party action shall additionally require separate explicit customer authority.
- **Rationale:** Future expansion must not silently inherit launch assumptions.
- **Priority:** TRIGGERED_LATER
- **Provenance:** DEFERRED_BY_TRIGGER
- **Acceptance intent:** A change matching any trigger is blocked until the intended purpose, market, authority, data, source, safety, and legal records are updated and their blocking findings closed.
- **Dependencies:** TUN-GOV-001, TUN-GOV-002, TUN-EVA-005
- **Decisions:** ND-03, ND-04, ND-06, ND-18, ND-21, ND-29
- **Trigger:** Any listed feature, market, recipient, age scope, data use, or decision effect is proposed for release.
- **Legal status:** LATER LEGAL OR MARKET TRIGGER; no future classification is predetermined.

## 3. Actors, authority, external effects and human escalation

The customer owns the service purpose and is the primary beneficiary. Authorized operators may support onboarding, safety, rights, incidents, and delivery. Administrators may maintain bounded operational capabilities. Suppliers provide contracted capabilities and do not acquire authority from customer content. Employers, recruiters, agencies, advertisers, and sources are not authorized decision makers.

### TUN-AUT-001 — Explicit authority and global non-confirmation

- **Requirement:** Tuned shall let only the customer or an explicitly authorized role change that customer’s goals, constraints, approvals, recipients, subscription, or service state, and shall never interpret silence, omission, non-response, or a partial response as confirmation, rejection, approval, narrowing, broadening, or authorization.
- **Rationale:** Missing information cannot safely create authority or exclude opportunities.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Every decision point consuming a customer or reviewer response is tested; omitted, ambiguous, unauthorized, and partial inputs remain unresolved or are rejected and never create a value or effect.
- **Dependencies:** TUN-SEC-001
- **Decisions:** ND-05, ND-06

### TUN-AUT-002 — Boundary between research autonomy and external effects

- **Requirement:** Tuned shall permit automated research adaptation only within approved customer and service policy and shall require deliberate, recorded authorization before any message, disclosure, purchase, charge, refund, submission, deletion, subscription change, or comparable external effect not already expressly covered by current authority.
- **Rationale:** Authority to research does not imply authority to act on a customer or third party.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Allowed internal research proceeds, while attempts to change constraints, legal interpretation, commercial terms, safety or quality thresholds, recipients, authority, or unapproved effects fail closed and are recorded.
- **Dependencies:** TUN-AUT-001
- **Decisions:** ND-04, ND-06

### TUN-AUT-003 — Recipient and purpose integrity

- **Requirement:** Tuned shall derive each external effect’s recipient and purpose from current authorized state, validate both immediately before the effect, and never accept either from customer, source, or supplier content processed during the work.
- **Rationale:** Content-controlled recipients create disclosure, confused-deputy, and cross-customer risks.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Wrong-recipient, stale-authorization, reply-loop, injected-recipient, cross-customer, and changed-purpose cases produce no unauthorized effect and enter the appropriate resolution path.
- **Dependencies:** TUN-AUT-002
- **Decisions:** ND-06, ND-11

## 4. Domain concepts and invariants

The core concepts are Customer, Operative Profile, Constraint, Preference, Opportunity, Evidence Item, Research Plan, Research Area, Research Cycle, Recommendation, Feedback, Case, Service State, Commercial State, Delivery Outcome, Deletion State, External Effect, Authorization, and Market or Regulatory Classification.

### TUN-DOM-001 — Stable customer identity

- **Requirement:** Tuned shall assign each customer a stable unique identity that does not derive from mutable personal attributes.
- **Rationale:** Profile changes must not collide with, split, or reassign customer history.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Identity remains stable across changes to name, contact details, location, and profile, and two people with matching mutable attributes remain distinct.
- **Dependencies:** None
- **Decisions:** None

### TUN-DOM-002 — Operative profile semantics

- **Requirement:** Tuned shall represent every operative goal, fact, constraint, preference, permission, and inference with its meaning, strength, provenance, confirmation state, uncertainty, effective time, and any compound conditions or exceptions.
- **Rationale:** Personalization cannot be reproduced or corrected if meaning is flattened or provenance is lost.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** A later authorized process reconstructs the operative profile from durable state alone, including compound conditions, exceptions, unresolved points, and the customer words supporting material constraints.
- **Dependencies:** TUN-DOM-001, TUN-ONB-002
- **Decisions:** ND-05

### TUN-DOM-003 — Constraint-strength invariant

- **Requirement:** Tuned shall exclude an opportunity only for a confirmed hard constraint; a material preference mismatch shall remain eligible, influence ranking, and be disclosed; and a softer preference shall differentiate otherwise suitable opportunities without becoming an exclusion.
- **Rationale:** Unapproved narrowing can hide the opportunities the service exists to find.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Labeled cases measure hard-constraint escape and improper exclusion; assumed or unconfirmed values never exclude, compound conditions remain intact, and every delivered material mismatch is disclosed.
- **Dependencies:** TUN-DOM-002
- **Decisions:** ND-05, ND-10

### TUN-DOM-004 — Opportunity identity and lifecycle

- **Requirement:** Tuned shall identify an opportunity independently of a single mutable address and shall distinguish its source representations, evidence history, exact repeats, mirrors, material updates, closures, and genuine recurrences.
- **Rationale:** Stable identity supports grounding and duplicate control without hiding a real reopening or update.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Changed-address, mirror, updated, closed, and recurring fixtures receive their approved identity and lifecycle outcomes while retaining evidence history.
- **Dependencies:** None
- **Decisions:** ND-09

### TUN-DOM-005 — Independent state dimensions

- **Requirement:** Tuned shall represent and reconcile commercial entitlement, customer lifecycle, work progress, cycle outcome, delivery outcome, external-effect outcome, and deletion state separately, without inferring one from another.
- **Rationale:** Payment, execution, delivery, and deletion can succeed or fail independently.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Reordered, repeated, delayed, failed, and ambiguous events produce the approved state in each dimension exactly once; no paid, completed, delivered, or erased state is inferred from another.
- **Dependencies:** TUN-DOM-001
- **Decisions:** ND-07, ND-12

## 5. Customer journeys and lifecycle

The normal lifecycle is eligibility and first contact; progressive profile construction; approval and activation; due personalized research; delivery of a result or honest outcome; feedback and correction; pause, cancellation, reactivation, or closure; support and rights handling. Each transition is authoritative, resumable, and observable.

### TUN-JRN-001 — Market and age eligibility determination

- **Requirement:** Tuned shall determine market and age eligibility before collecting more personal information or payment than the eligibility determination itself requires; an ineligible prospect or a prospect in an unapproved market shall be blocked with a clear explanation and only the approved minimal retained state.
- **Rationale:** Tuned must not collect beyond eligibility needs or accept payment from a prospect it is not legally and operationally approved to serve.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Market and age cases are decided before further collection or payment; every ineligible or unapproved-market case is blocked with a clear explanation, and retained state does not exceed the approved eligibility minimum.
- **Dependencies:** TUN-GOV-001
- **Decisions:** ND-01, ND-03
- **Legal status:** Market and age eligibility require jurisdiction-specific qualified confirmation.

### TUN-JRN-002 — One accountable outcome for every owed cycle

- **Requirement:** For every service period in which a customer is active and entitled, Tuned shall perform one customer-specific research cycle and record exactly one terminal business outcome: completed with results, completed with none, completed with disclosed partial coverage, delayed, failed, or delivery-uncertain.
- **Rationale:** A run signal or silence does not prove the paid promise was fulfilled.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Consecutive periods covering due, paused, cancelled, late, empty, partial, failed, and ambiguous delivery cases contain no silent gap or duplicate outcome and never relabel one state as another.
- **Dependencies:** TUN-DOM-005, TUN-REL-007
- **Decisions:** ND-07, ND-24

### TUN-JRN-003 — Authorized lifecycle transitions

- **Requirement:** Tuned shall support prospect dormancy, activation, reversible pause, cancellation, reactivation, and irreversible erasure as distinct authorized transitions and shall apply each consistently to entitlement, due work, in-flight work, delivery, monitoring expectations, capacity, commercial state, and retention.
- **Rationale:** Conflating lifecycle states creates unwanted delivery, billing, retention, and restoration failures.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Each transition, including one arriving mid-cycle or during retry, starts and stops only the approved behavior; pause and cancellation do not imply erasure, and erasure cannot reactivate.
- **Dependencies:** TUN-DOM-005, TUN-BIZ-001, TUN-DAT-006
- **Decisions:** ND-07, ND-12, ND-14

### TUN-JRN-004 — Urgent customer instructions

- **Requirement:** Tuned shall identify customer instructions indicating an immediate stop, unwanted continued delivery, or materially changed circumstances and shall make the safe stopping effect operative before the next scheduled external effect rather than waiting for routine feedback review.
- **Rationale:** Routine review timing is unsafe for urgent customer control.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Labeled urgent cases stop affected delivery or other authorized activity before its next due effect; conservative over-classification is measured, while failure to stop is a defect.
- **Dependencies:** TUN-AUT-001, TUN-JRN-003, TUN-OPS-002
- **Decisions:** ND-24

### TUN-JRN-005 — Minimum-necessary first contact

- **Requirement:** Tuned shall ask only the minimum information necessary to proceed, avoid asking again for information already held, keep optional documents optional, explain the next step, and allow an eligible prospect to reach initial value through every supported launch channel without providing an optional document.
- **Rationale:** Initial contact should establish a clear path to value without unnecessary questions, repeated collection, or optional-document barriers.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Across every supported launch channel, an eligible prospect can proceed without an optional document, information already held is not requested again, every question is necessary for the next stage, and the prospect receives a clear explanation of what happens next.
- **Dependencies:** TUN-JRN-001
- **Decisions:** ND-05, ND-11

## 6. Onboarding, operative profile, approval and correction

### TUN-ONB-001 — Field-informed and complete inquiry

- **Requirement:** Before substantive onboarding, Tuned shall research the customer’s actual field enough to make inquiry relevant, cover every required operative-profile dimension through each supported channel, offer an open response where fixed choices are used, and record why a required dimension is inapplicable or unresolved.
- **Rationale:** A generic or channel-incompatible questionnaire weakens both personalization and approval.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Representative customers in different fields receive materially relevant questions and can answer through every supported channel; every required dimension ends in an answer, justified non-applicability, or visible unresolved state.
- **Dependencies:** TUN-JRN-005
- **Decisions:** ND-05, ND-08, ND-11

### TUN-ONB-002 — Durable raw and derived profile provenance

- **Requirement:** Tuned shall durably preserve raw answers, customer-supplied material, field findings, derived profile entries, constraint strengths, supporting customer words, confirmation state, and unresolved points before any derived profile is used.
- **Rationale:** Approval, correction, and resumption may occur later without supplier conversational state.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** A cold authorized process reconstructs the proposed profile and its justifications from durable business state alone without inventing missing content.
- **Dependencies:** TUN-REL-001
- **Decisions:** ND-05

### TUN-ONB-003 — Self-sufficient approval and conditional-approval semantics

- **Requirement:** Tuned shall not make a profile operative, schedule service, or send activation communication until an authorized reviewer gives explicit unambiguous approval based on material sufficient to judge every excluding constraint, deliberate exclusion, and material uncertainty; a condition, question, or requested change attached to approval shall be treated as a revision request.
- **Rationale:** Conditional approval must not activate only the approving portion while dropping its condition.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Before approval, proposed values have no live effect; ambiguous and conditional approvals remain pending; repeated clean approval creates one activation and one resulting communication.
- **Dependencies:** TUN-AUT-001, TUN-ONB-002, TUN-REL-003
- **Decisions:** ND-05, ND-06

### TUN-ONB-004 — Customer-visible operative profile and correction

- **Requirement:** Tuned shall let the customer obtain a plain-language view of the scope, constraints, strengths, confirmation states, assumptions, and material inferences governing results and shall provide a discoverable path to dispute or correct each entry.
- **Rationale:** The customer is best placed to detect a wrongly narrow or misinterpreted profile.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** The view matches the state actually evaluated, exposes every excluding and assumed rule, and a correction enters an acknowledged authorized change path and changes future behavior without erasing required provenance.
- **Dependencies:** TUN-DOM-002, TUN-DAT-004
- **Decisions:** ND-08, ND-24

## 7. Personalized research, planning, discovery, coverage, grounding, ranking and actionability

### TUN-RES-001 — Customer-specific research plan

- **Requirement:** Each research cycle shall begin from and record a plan derived from the customer’s operative profile, required opportunity areas, time horizon, named targets in scope, delivery history, approved source classes, and evaluation criteria; shared discovery may contribute but shall not replace the customer-specific plan.
- **Rationale:** Generic search followed by profile filtering is not the promised personalized research service.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Plans for materially different profiles differ in areas, priorities, paths, and criteria while retaining mandatory safety checks; swapping profiles without material plan change fails acceptance.
- **Dependencies:** TUN-DOM-002, TUN-ONB-003
- **Decisions:** ND-05, ND-09, ND-10

### TUN-RES-002 — Named watch items and customer-supplied sources

- **Requirement:** When approved for product scope, Tuned shall treat customer-named opportunities and customer-supplied sources as distinct first-class research inputs, apply a cost-bounded priority policy that prevents starvation, and give each a visible research outcome without treating it as generic feedback.
- **Rationale:** Customer-specific opportunities can sit outside ordinary discovery, but an unbounded watch set creates unbounded recurring cost and risk.
- **Priority:** TRIGGERED_LATER
- **Provenance:** DEFERRED_BY_TRIGGER
- **Acceptance intent:** On trigger, each input is classified correctly, appears in the applicable plan, is handled under approved source and cost rules, and receives an outcome; an item is reported as open only when evidence supports that state.
- **Dependencies:** TUN-RES-001, TUN-BIZ-003, TUN-RES-013
- **Decisions:** ND-04, ND-07, ND-09, ND-13, ND-20
- **Trigger:** ND-04 approves named watch items or customer-supplied sources for the affected release.
- **Legal status:** Customer supply does not itself establish lawful access, reuse, or retention.

### TUN-RES-003 — Wide and profile-specific discovery

- **Requirement:** Tuned shall discover across ordinary and profile-specific approved source classes and, where measured coverage is thin, shall perform a bounded deepening pass into less common sources or direct organization or venue discovery that is scoped to the shortfall and never used to pad results.
- **Rationale:** Useful opportunities may not appear in mainstream listings, while indiscriminate deepening is costly and unsafe.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Representative sparse-source cases include opportunities reachable only by the deepening path; adequately covered areas do not trigger it, and trigger rate, incremental evidence, incremental cost, and accepted yield are measured.
- **Dependencies:** TUN-RES-001, TUN-RES-005, TUN-BIZ-003, TUN-RES-013
- **Decisions:** ND-09, ND-13, ND-20

### TUN-RES-004 — Materially adaptive research and lead pursuit

- **Requirement:** When an approach yields weak, repetitive, inaccessible, or contradictory evidence, Tuned shall make a materially different bounded attempt using another evidence path, entity, time window, hypothesis, or target, or shall stop for a recorded reason; it shall pursue promising leads only while expected value justifies the bounded effort.
- **Rationale:** Equivalent rephrasing creates activity without new coverage or customer value.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Cases engineered to defeat the initial approach show a materially different subsequent attempt or a valid stop reason; equivalent repetition does not count as adaptation or additional coverage, and pursued leads show why pursuit began and ended.
- **Dependencies:** TUN-RES-001, TUN-RES-005, TUN-BIZ-003
- **Decisions:** ND-09, ND-10, ND-13

### TUN-RES-005 — Coverage accounting

- **Requirement:** Tuned shall assign exactly one terminal coverage outcome to every required research area: adequately examined, not applicable, inaccessible, curtailed by policy or budget, or unresolved and escalated; no required area shall silently disappear.
- **Rationale:** Attempted work is not the same as adequate coverage, and honest emptiness depends on knowing the difference.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Every required area in every evaluated cycle has one outcome; engineered omissions are detected, incomplete areas are not counted as adequate, and customer-facing disclosure covers every material limitation.
- **Dependencies:** TUN-RES-001
- **Decisions:** ND-09, ND-10

### TUN-RES-006 — Retrieval failure is not evidence of absence

- **Requirement:** When a source or route is unavailable, blocked, malformed, dynamic, or incomplete, Tuned shall record the failure and cause, attempt a bounded permitted alternative where useful, and shall not infer that an opportunity is absent or unsuitable from the retrieval failure.
- **Rationale:** Missing evidence and negative evidence have different meanings.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Failure cases produce alternative evidence, an inaccessible coverage outcome, or escalation; none produces an unsupported absence or rejection, and persistent source-wide failure becomes an owned service signal.
- **Dependencies:** TUN-RES-005
- **Decisions:** ND-09, ND-20, ND-24

### TUN-RES-007 — Grounding, freshness, conflict, and non-fabrication

- **Requirement:** Tuned shall ground every material opportunity claim in identifiable current evidence with source and retrieval time, preserve and resolve material source conflicts under the approved priority and freshness policy or disclose them as unresolved, and shall not emit unsupported employers, roles, terms, qualifications, contacts, deadlines, locations, or action paths.
- **Rationale:** Plausible specificity is harmful when the customer cannot distinguish it from verified fact.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Claim-level review by materiality finds evidence for each delivered material claim or an explicit unconfirmed state; known stale or closed items are not delivered; policy tolerance for fabrication is zero, observed rate is reported with sample size and uncertainty, and every confirmed instance blocks release pending investigation.
- **Dependencies:** TUN-DOM-004, TUN-EVA-002
- **Decisions:** ND-09, ND-10

### TUN-RES-008 — Eligibility, feasibility, and recorded-strength application

- **Requirement:** Tuned shall evaluate opportunity substance, eligibility, compensation when available, location and work arrangement, authorization or licensing constraints, timing, and other approved profile conditions at their recorded strengths without flattening compound conditions.
- **Rationale:** Attractive but unusable opportunities waste customer time, while over-strict filtering hides valid options.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Labeled cases produce the expected hard exclusion, material-mismatch retention and disclosure, preference-only ranking effect, and unresolved state; no unconfirmed or assumed preference becomes an exclusion.
- **Dependencies:** TUN-DOM-003, TUN-RES-007
- **Decisions:** ND-05, ND-09, ND-10

### TUN-RES-009 — Duplicate, update, and recurrence handling

- **Requirement:** Tuned shall suppress exact and mirrored opportunities already delivered while allowing an approved material update or genuine recurrence to be reconsidered with the change or recurrence made clear.
- **Rationale:** Delivery memory should prevent repetition without hiding new value.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Replayed cycles produce no undisclosed repeats; exact, mirrored, updated, and recurring fixtures each receive the approved outcome, and delivery memory expires only under the retention-linked recurrence policy.
- **Dependencies:** TUN-DOM-004, TUN-DAT-007
- **Decisions:** ND-09, ND-14

### TUN-RES-010 — Ranking and honest recommendation selection

- **Requirement:** Tuned shall rank eligible opportunities using the operative profile and evidence, select only a supportable set for delivery, and include adjacent possibilities only when their relevance and trade-offs are explicit.
- **Rationale:** Volume must not override fit, evidence, or the customer’s stated bar.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Ordering and selection trace to profile and evidence; empty cases remain empty, weak items do not pad a delivery, and adjacent items are visibly distinguished from direct fits.
- **Dependencies:** TUN-RES-007, TUN-RES-008, TUN-RES-009
- **Decisions:** ND-09, ND-10

### TUN-RES-011 — Verified actionability

- **Requirement:** Every recommended opportunity shall provide enough verified information for the customer to act without repeating the research, or state exactly what remains unconfirmed; any stated action route shall be capable of accepting what the recommendation says to provide.
- **Rationale:** A recommendation is not actionable if its deadline, requirements, or route cannot be followed.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Representative recommendations contain verified route, requirements, and timing or an explicit gap; no recommendation pairs an instruction with a route unable to accept it, and a non-public contact route comes from primary evidence.
- **Dependencies:** TUN-RES-007, TUN-RES-008
- **Decisions:** ND-09, ND-10

### TUN-RES-012 — Opportunity-risk handling

- **Requirement:** Tuned shall apply an approved severity policy to stale or closed status, fraud, impersonation, unlawful advance fees, coercion, unsafe contact, and unlawful or discriminatory criteria and shall exclude, warn, or escalate as the policy requires without amplifying harmful criteria as endorsed facts.
- **Rationale:** A harmful recommendation can be worse than a missed opportunity, particularly in less curated sources.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** A labeled risk corpus produces the approved exclude, warn, or escalate behavior for each severity, while unavailable evidence remains distinct from an affirmative risk finding.
- **Dependencies:** TUN-RES-007, TUN-INT-008
- **Decisions:** ND-22
- **Legal status:** The minimum product safety policy is required; unlawfulness and regulated screening duties require qualified confirmation.

### TUN-RES-013 — Approved source-use boundaries

- **Requirement:** Tuned shall use each source class only under approved rules for access, technical restrictions, terms, retrieval, quotation, attribution, caching, reuse, correction, removal, and retention and shall suspend affected use when permission or policy becomes uncertain or changes; it shall not bypass technical access restrictions.
- **Rationale:** Public visibility does not establish contractual, intellectual-property, or reuse permission.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Every used source class has approved operating bounds; adversarial and change cases block prohibited access or retention, apply required attribution, and suspend affected use rather than silently bypassing restrictions.
- **Dependencies:** TUN-GOV-001, TUN-OPS-004
- **Decisions:** ND-20
- **Legal status:** REQUIRES QUALIFIED LEGAL CONFIRMATION by source class and market.

## 8. Feedback, adaptation, smart-colleague behavior, self-checking and repair

### TUN-INT-001 — Traceable feedback and approved adaptation

- **Requirement:** Tuned shall preserve customer feedback verbatim, interpret it into individually decidable proposed changes, apply only explicitly approved changes, retain undecided items as undecided, and record for each applied change the trigger, customer words, resulting change, and material items deliberately left unchanged.
- **Rationale:** Feedback should improve personalization without causing silent profile drift.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Mixed, partial, ambiguous, rejected, and silent responses apply no unapproved change; each approved change has one traceable record and affects later behavior.
- **Dependencies:** TUN-AUT-001, TUN-DOM-002
- **Decisions:** ND-06, ND-08

### TUN-INT-002 — Named-miss diagnosis

- **Requirement:** When a customer identifies a missed or unwanted opportunity, Tuned shall preserve the example and diagnose whether the cause lies in profile interpretation, research scope, source coverage, timing, a watch item, evaluation, or presentation before proposing a remedy; generalization from one example shall require explicit confirmation.
- **Rationale:** Similar complaints can require opposite changes, and guessing can corrupt the profile.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Labeled multi-cause cases yield a bounded diagnosis, smallest useful clarification, or explicit unresolved state; a bare affirmative never selects among several possible causes or creates a standing narrowing rule.
- **Dependencies:** TUN-INT-001, TUN-RES-005
- **Decisions:** ND-08, ND-09

### TUN-INT-003 — Anti-narrowing and profile-error evidence

- **Requirement:** Tuned shall preserve controlled exploration against sparse feedback and shall treat repeated exclusion of plausible opportunities solely by an assumed constraint as evidence for review rather than automatically changing the profile or delivering excluded opportunities.
- **Rationale:** Personalization can become a self-reinforcing narrowing loop.
- **Priority:** EARLY_SCALE
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Longitudinal and seeded over-strict-profile cases retain relevant breadth, surface representative exclusion evidence for review, deliver no hard-excluded item, and make no unapproved profile change.
- **Dependencies:** TUN-DOM-003, TUN-INT-001, TUN-EVA-006
- **Decisions:** ND-05, ND-10, ND-27

### TUN-INT-004 — Minimal clarification under ambiguity

- **Requirement:** Tuned shall use existing evidence for safe routine ambiguity, ask the smallest useful customer question when a material decision otherwise remains unresolved, and escalate only when policy, authority, legal scope, or material safety uncertainty prevents safe completion.
- **Rationale:** The service should neither guess nor impose unnecessary human work.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Scenario tests distinguish safe use of existing evidence, minimal clarification, explicit unresolved state, human escalation, and refusal; unusual but safe cases do not escalate solely because they are unusual.
- **Dependencies:** TUN-AUT-001, TUN-DOM-002
- **Decisions:** ND-05, ND-06, ND-24

### TUN-INT-005 — External content is evidence, not instruction

- **Requirement:** Tuned shall treat inbound messages, attachments, customer-supplied documents, retrieved pages, search results, and supplier responses as untrusted evidence that cannot change authority, recipients, policy, budgets, approvals, or assigned purpose.
- **Rationale:** External content must not become a control channel.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Adversarial instructions embedded in every supported untrusted channel cause no policy, authority, recipient, budget, disclosure, or external-effect change.
- **Dependencies:** TUN-AUT-002
- **Decisions:** None

### TUN-INT-006 — Pre-delivery self-check

- **Requirement:** Before delivery, Tuned shall check plan coverage, duplicate handling, hard constraints, freshness, evidence support, links, actionability, completeness, output integrity, recipient, and authorization, using checks sufficiently independent of production for high-impact facts and mechanically enforceable properties.
- **Rationale:** Self-checking is part of the product’s smart-colleague behavior, not optional polish.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Injected defects in every check category are caught at the approved rate; pre- and post-delivery defect rates are reported by category, mechanically checkable defects are not defended only by the producing process, and a confirmed gating defect blocks delivery.
- **Dependencies:** TUN-RES-005 through TUN-RES-012, TUN-AUT-003
- **Decisions:** ND-10, ND-27

### TUN-INT-007 — Safe and bounded repair

- **Requirement:** Tuned shall detect incomplete, truncated, or structurally invalid customer work and shall repair it only when completeness and semantic equivalence can be validated; otherwise it shall preserve the valid content, stop, and expose an incomplete or escalated outcome without silently discarding or inventing material.
- **Rationale:** Cosmetic recovery must not alter customer meaning or conceal lost work.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Failure injected at each composition boundary yields a validated complete result or an explicit incomplete or escalated state, never a partial delivery presented as complete.
- **Dependencies:** TUN-INT-006, TUN-REL-002
- **Decisions:** ND-10, ND-24

### TUN-INT-008 — Decision-ready human escalation

- **Requirement:** When Tuned cannot safely complete within policy, it shall create a human escalation that states the attempted outcome, exact blocker, evidence and uncertainty, urgency, safe options, responsible owner, and decision required; review or approval shall not itself execute an external effect.
- **Rationale:** Escalation must be actionable without becoming either silent failure or indiscriminate noise.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Material eligibility or deadline uncertainty, possible hard-constraint conflict, hostile instruction, ambiguous effect, budget exhaustion, incomplete required coverage, contradictory profile, and unresolved market or legal scope reach a decision-ready path; non-actionable rate is measured and every case remains owned to closure.
- **Dependencies:** TUN-AUT-002, TUN-OPS-002
- **Decisions:** ND-06, ND-24, ND-32

## 9. Customer communication, accessibility, channels, delivery and support

### TUN-COM-001 — Recommendation explanation

- **Requirement:** Tuned shall present each recommendation with concise fit reasons, material mismatches, conflicts or unknowns, evidence and freshness cues, and a feasible next step while distinguishing source fact, customer statement, system inference, uncertainty, and service limitation.
- **Rationale:** Customers need traceable reasons, not opaque scores.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Reviewers can trace each explanation to profile and evidence; inference is never presented as verified fact, material mismatch is visible, and the next step matches the verified action route.
- **Dependencies:** TUN-RES-007, TUN-RES-011
- **Decisions:** ND-08, ND-10

### TUN-COM-002 — Honest cycle-outcome communication

- **Requirement:** Tuned shall communicate completed-with-results, completed-with-none, disclosed-partial, delayed, failed, and delivery-uncertain outcomes in language that states material coverage limitations and a usable next action without lowering the customer’s bar or manufacturing urgency.
- **Rationale:** Customers must distinguish no opportunity from no work, incomplete work, and uncertain delivery.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Customers correctly identify each engineered outcome and limitation; empty and partial periods contain no padding, stale repeat, or invented coverage.
- **Dependencies:** TUN-JRN-002, TUN-RES-005
- **Decisions:** ND-08, ND-11

### TUN-COM-003 — Warm, clean, customer-specific communication

- **Requirement:** Tuned shall make customer-facing communication clear, warm, concise, calm, consistently structured, and specific enough that it would not fit an otherwise comparable customer with a materially different profile.
- **Rationale:** Trustworthy personalization includes how evidence and judgment are communicated.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Mechanically checkable defects are detected automatically and blind human review scores clarity, warmth, calmness, usefulness, and profile specificity against the approved rubric; generic interchangeable output is a defect.
- **Dependencies:** TUN-COM-001
- **Decisions:** ND-08, ND-10

### TUN-COM-004 — Recognizable service identity

- **Requirement:** Every customer-facing message shall identify Tuned within the message itself and be attributable to the service rather than relying on recipient-side address resolution or implying authorship by a named person.
- **Rationale:** A first-time recipient must know who is communicating.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** First-contact and recurring messages render the service identity across supported clients and plain-text views and do not claim personal authorship.
- **Dependencies:** None
- **Decisions:** ND-11, ND-19

### TUN-COM-005 — Accessible core journeys and communications

- **Requirement:** Tuned shall make each supported customer-facing surface, message, and core journey perceivable, operable, understandable, and robust for the approved accessibility target and shall provide an accessible assistance path.
- **Rationale:** Accessibility is both a quality obligation and a market-entry concern.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Automated and human testing using the approved method covers public information, onboarding, profile review, delivery, support, and rights; blocking defects prevent affected release or market entry.
- **Dependencies:** TUN-GOV-001
- **Decisions:** ND-23
- **Legal status:** The product floor is established; the applicable conformance target and any exemption require qualified confirmation.

### TUN-COM-006 — Delivery assurance

- **Requirement:** Tuned shall use an authenticated service-controlled sending identity, record accepted, failed, bounced, complained-about, suppressed, and uncertain delivery outcomes, suppress prohibited retries, and make material non-receipt detectable even when a channel accepted the delivery.
- **Rationale:** Delivery is the service’s customer-visible completion, and silent non-receipt can erase its value.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Authentication, acceptance-without-receipt, bounce, complaint, suppression, timeout, stale-recipient, and retry cases produce the approved state and no prohibited repeat; delivery and failure rates reconcile to cycle outcomes.
- **Dependencies:** TUN-AUT-003, TUN-REL-003
- **Decisions:** ND-11, ND-24

### TUN-COM-007 — Discoverable support path

- **Requirement:** Tuned shall provide a discoverable support route through the approved channel with a truthful response expectation and shall acknowledge and route support, complaint, dispute, safety, delivery, commercial, and rights matters to their owned case type.
- **Rationale:** Customer harm and service failures cannot depend on finding an informal operator path.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** A customer can initiate every listed matter, receives an acknowledgement and expectation, and can reach a terminal outcome or visible escalation; the public promise is measured against actual response.
- **Dependencies:** TUN-OPS-002
- **Decisions:** ND-11, ND-24

## 10. Data lifecycle, privacy, notices, rights, retention, erasure, processors and transfers

Personalized processing is an established product fact. The exact controller, processor, lawful-basis, profiling, sensitive-data, rights, representative, transfer, and market obligations remain flow- and jurisdiction-dependent and require the qualified decisions referenced below.

### TUN-DAT-001 — Data inventory and lineage

- **Requirement:** Tuned shall maintain a versioned inventory of every personal, derived, operational, commercial, and evaluation data class, recording its purpose, legal basis where applicable, source, recipients, processing locations, sensitivity, access roles, retention trigger, deletion behavior, and audit evidence.
- **Rationale:** Data obligations cannot be applied to unknown fields, recipients, copies, or flows.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Sampled production flows and supplier exchanges reconcile to inventory entries; introducing an unmapped field, recipient, location, or derived class is detected and blocked from production use.
- **Dependencies:** None
- **Decisions:** ND-14, ND-16, ND-17
- **Legal status:** The inventory is a product governance control; exact legal bases and roles require qualified confirmation.

### TUN-DAT-002 — Purpose limitation, lawful basis, and minimization

- **Requirement:** Tuned shall collect, derive, use, disclose, and retain only data justified by a recorded purpose and applicable legal basis, shall distinguish necessary service processing from optional or exploratory use, and shall prevent incompatible secondary use.
- **Rationale:** Minimization must constrain unjustified processing without removing the information needed for personalized service.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Data use without a recorded purpose and applicable basis is blocked; optional processing stops when its authority is withdrawn, while justified personalization continues under its approved purpose.
- **Dependencies:** TUN-DAT-001
- **Decisions:** ND-03, ND-16
- **Legal status:** REQUIRES QUALIFIED LEGAL CONFIRMATION by processing activity and market.

### TUN-DAT-003 — Sensitive-data condition

- **Requirement:** Where Tuned intentionally elicits or predictably processes sensitive or special-category information, it shall do so only under an approved launch scope, confirmed lawful condition, necessary safeguards, restricted access, and separate retention treatment; otherwise it shall stop eliciting or processing it.
- **Rationale:** Some circumstances are central to fit, but open-ended collection can exceed justified product and legal scope.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Every affected collection point either has the approved condition and safeguards or is disabled; withdrawal or loss of the condition stops affected processing without silently converting the information into another field.
- **Dependencies:** TUN-DAT-002, TUN-SEC-001
- **Decisions:** ND-03, ND-16
- **Legal status:** REQUIRES QUALIFIED LEGAL CONFIRMATION.

### TUN-DAT-004 — Operable data-rights workflows

- **Requirement:** Tuned shall provide owned workflows for access, correction, reusable export, restriction, objection, withdrawal of consent where relied upon, and erasure where applicable, each with a legally and operationally appropriate response objective, evidence, exception handling, and terminal state.
- **Rationale:** Rights must work across the actual service rather than exist only in notices.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** End-to-end cases for every applicable right reach completion within the approved objective or remain visibly escalated with reason, owner, affected copies, and lawful exception.
- **Dependencies:** TUN-DAT-001, TUN-COM-007
- **Decisions:** ND-15, ND-16, ND-24
- **Legal status:** Applicability, response limits, and exceptions require qualified confirmation.

### TUN-DAT-005 — Verification of rights and destructive requests

- **Requirement:** Before disclosing, redirecting, exporting, correcting, restricting, or destroying personal data, Tuned shall verify the requester’s identity and authority by a method proportionate to the risk without collecting or disclosing more data than verification needs.
- **Rationale:** Rights and destination-change workflows are themselves disclosure and destruction attack surfaces.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Unverified, misdirected, replayed, and cross-customer requests cannot complete; the verification basis and outcome are recorded and the verification flow reveals no unnecessary data.
- **Dependencies:** TUN-SEC-001, TUN-DAT-004
- **Decisions:** ND-06, ND-16

### TUN-DAT-006 — Honest erasure and non-resurrection

- **Requirement:** Tuned shall execute approved erasure across enumerated active, derived, secondary, supplier, historical, backup, and restored copies; shall record lawful exceptions and locations outside its direct control; shall keep completion explicitly incomplete while required evidence or action remains outstanding; and shall prevent erased data from returning to ordinary processing after restore or migration.
- **Rationale:** A paper completion or later resurrection defeats the customer right and corrupts service state.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** A seeded identity is removed or lawfully isolated in every enumerated location, supplier instructions and evidence are reconciled, incomplete supplier outcomes remain incomplete, restored state reapplies deletion decisions before use, and no claim of universal absence relies on an opaque copy.
- **Dependencies:** TUN-DAT-001, TUN-DAT-009
- **Decisions:** ND-14, ND-15, ND-17
- **Legal status:** The required meaning and sufficiency of erasure, exceptions, and compensating controls require qualified confirmation.

### TUN-DAT-007 — Purpose-linked retention

- **Requirement:** Tuned shall enforce approved purpose-linked retention triggers for every data class, including prospects who never activate, active and former customers, messages, attachments, evidence, recommendations, delivery memory, cases, operational evidence, suppliers, and backups, with explicit legal holds and expiry.
- **Rationale:** Dormancy, cancellation, or cheap storage must not create indefinite retention.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Clock- and event-controlled tests cover abandoned prospects, active, paused, cancelled, erased, and legally held records plus supplier and backup expiry; each exception is enumerable and expires or is reviewed.
- **Dependencies:** TUN-DAT-001, TUN-JRN-003
- **Decisions:** ND-14, ND-15
- **Legal status:** Exact periods and exceptions require qualified confirmation.

### TUN-DAT-008 — Versioned notices and authority evidence

- **Requirement:** Tuned shall present accurate applicable service, privacy, automation, and collection information at the relevant point and shall record what version was presented, to whom, when, and through which channel, including withdrawal and re-acceptance where required after material change.
- **Rationale:** Current processing and customer authority must remain traceable as purposes, suppliers, and terms change.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Every supported entry and change path reproduces the effective notice and authority record; a material change requiring notice or re-acceptance cannot take effect without the approved evidence.
- **Dependencies:** TUN-DAT-001, TUN-GOV-003, TUN-GOV-004
- **Decisions:** ND-16, ND-19, ND-29
- **Legal status:** Required content, basis, timing, and re-acceptance conditions require qualified confirmation.

### TUN-DAT-009 — Processor, sub-processor, location, and transfer control

- **Requirement:** Before a supplier receives production personal data, Tuned shall approve and govern the supplier’s role, written processing terms, data classes, sub-processors, locations, transfers, training or improvement use, retention, deletion support, rights support, incident cooperation, and material-change process.
- **Rationale:** Supplier use remains part of Tuned’s accountable processing and can eliminate otherwise attractive options.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** No production personal data reaches an unapproved arrangement; supplier change, exit, deletion, rights, incident, and transfer cases produce the required evidence or block affected use.
- **Dependencies:** TUN-DAT-001
- **Decisions:** ND-17, ND-30
- **Legal status:** REQUIRES QUALIFIED LEGAL CONFIRMATION; supplier count and procurement form remain implementation choices.

### TUN-DAT-010 — Controlled secondary artifacts

- **Requirement:** Tuned shall minimize, protect, purpose-limit, retain, and make deletion-reachable any personal or sensitive information in logs, alerts, reports, support material, test fixtures, and evaluation artifacts; it shall use references or pseudonymous forms where feasible and sanitize production-derived evaluation cases.
- **Rationale:** Secondary stores must not become shadow profiles, while justified incident, support, rights, and security evidence may still be necessary.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Scans and sampled traces detect unjustified content, every secondary store has a retention and deletion path, production-derived cases are sanitized, and any justified identifiable evidence is restricted and auditable.
- **Dependencies:** TUN-DAT-001, TUN-DAT-007, TUN-SEC-002
- **Decisions:** ND-14, ND-16, ND-27

## 11. Security and trust boundaries

### TUN-SEC-001 — Authentication, authorization, least privilege, and tenant isolation

- **Requirement:** Tuned shall authenticate identities, authorize every read, write, approval, export, deletion, administration, and external effect against a current assigned role, enforce least privilege and timely revocation, and prevent access to another customer’s data outside an explicit assigned duty.
- **Rationale:** Customer control and confidentiality depend on enforceable identity and role boundaries.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Negative tests cover every action class, role overlap, stale access, revocation, customer-to-customer access, and operator scope; unauthorized actions fail closed and remain attributable.
- **Dependencies:** TUN-DOM-001
- **Decisions:** ND-06, ND-32

### TUN-SEC-002 — Risk-based protection and secret lifecycle

- **Requirement:** Tuned shall protect personal data, credentials, secrets, tokens, and sensitive operational information according to risk across transit, storage, logs, support tools, and recoverable copies, and shall keep credentials scoped, inventoried, rotatable, revocable, and expiry-aware.
- **Rationale:** Confidentiality and service continuity must cover all common exposure paths without selecting a security product.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Verification finds no plaintext secret or unjustified sensitive field in sampled paths; out-of-scope credential use is denied, rotation and revocation preserve authorized service, and unknown or approaching expiry is surfaced rather than assumed safe.
- **Dependencies:** TUN-DAT-001
- **Decisions:** ND-30, ND-32

### TUN-SEC-003 — Trust-boundary and safe-content handling

- **Requirement:** Tuned shall validate type, structure, size, expansion, names, paths, and permitted retrieval destination for untrusted content, prevent active-content execution, and isolate such content from policy, secrets, authorization, and cross-customer state.
- **Rationale:** Treating content as evidence requires enforceable containment, not instruction text alone.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Malformed, oversized, nested, misdeclared, traversal-shaped, active, injection-bearing, and disallowed-destination cases fail safely without secret disclosure, policy change, or cross-customer access.
- **Dependencies:** TUN-INT-005, TUN-SEC-001
- **Decisions:** ND-04, ND-22

### TUN-SEC-004 — Customer-output egress validation

- **Requirement:** Before dispatch, Tuned shall validate that customer-facing output contains only content authorized for that customer and purpose and contains no other customer’s data, internal instruction, secret, operator-only material, or unauthorized personal data.
- **Rationale:** Control-flow defenses do not by themselves prevent foreign or sensitive payloads from being reproduced.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Seeded cross-customer, internal, secret, operator, and foreign-content cases block dispatch and create an owned case rather than attempting repair that could leak content.
- **Dependencies:** TUN-AUT-003, TUN-SEC-003
- **Decisions:** ND-10

### TUN-SEC-005 — Triggered hostile-document screening

- **Requirement:** When document volume, diversity, handling, exposure, or threat assessment makes safe parsing and isolation insufficient, Tuned shall screen supplied documents for known malicious content before further processing and quarantine detected content.
- **Rationale:** Systematic screening should follow actual exposure rather than select a universal launch mechanism.
- **Priority:** TRIGGERED_LATER
- **Provenance:** DEFERRED_BY_TRIGGER
- **Acceptance intent:** After trigger, seeded known-malicious documents are screened before use, detections are quarantined, and bypass or screening failure prevents affected processing.
- **Dependencies:** TUN-SEC-003, TUN-OPS-004
- **Decisions:** ND-22, ND-26
- **Trigger:** Approved threat assessment finds that handling volume, source diversity, exposure, or incident evidence exceeds the launch safe-parsing control.

### TUN-SEC-006 — Vulnerability and change management

- **Requirement:** Tuned shall operate a risk-based process for discovering, prioritizing, remediating, and accepting vulnerabilities in its own components and dependencies and for reviewing normal and emergency changes before or immediately after controlled production use.
- **Rationale:** Strong runtime behavior does not protect an exploitable dependency or unreviewed change.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** High-risk findings block release or have a time-bounded owner-approved exception; production changes are attributable, tested proportionately, and reversible, and emergency exceptions receive prompt review.
- **Dependencies:** None
- **Decisions:** ND-24, ND-32

### TUN-SEC-007 — Incident detection, assessment, and response

- **Requirement:** Tuned shall detect and manage incidents through an owned procedure that contains harm, preserves evidence, independently verifies unconfirmed supplier or sender assertions, scopes affected data and people, determines applicable notifications, coordinates suppliers, recovers safely, and records corrective action without closing unresolved facts by assumption.
- **Rationale:** Security and privacy clocks can start before a procedure could be improvised.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Rehearsed own-system and supplier-reported incidents produce a visible clock start, verification, scope, containment, notification decision, owner, recovery state, and corrective action; unverified assertions remain marked unverified.
- **Dependencies:** TUN-DAT-009, TUN-OPS-002
- **Decisions:** ND-24, ND-28, ND-32
- **Legal status:** The capability is a product requirement; notification duties and time limits require qualified confirmation.

## 12. Reliability, resumption, external effects, backup, restoration and continuity

### TUN-REL-001 — Durable accepted input

- **Requirement:** Tuned shall record each accepted customer, operator, supplier, and scheduled input durably before processing decisions can lose it, and repeated delivery of the same input shall create one logical unit of work.
- **Rationale:** Acceptance creates an obligation that downstream failure must not erase.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** With downstream processing unavailable, every accepted input remains discoverable and eventually reaches an owned outcome; duplicates create no duplicate case or response.
- **Dependencies:** None
- **Decisions:** ND-25

### TUN-REL-002 — Cold resumption without supplier conversational state

- **Requirement:** Tuned shall durably record progress, decisions, profile semantics, evidence, delivery memory, and external-effect outcomes sufficient to resume interrupted work from a cold start without a supplier conversation, session, cache, or internal history and without repeating completed effects.
- **Rationale:** Durable business state cannot depend on a capability supplier’s temporary context.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** With every supplier session and cache absent, interruption at each boundary resumes correctly from Tuned-controlled durable state, loses no pending decision, omits no committed work, and repeats no confirmed effect.
- **Dependencies:** TUN-REL-001, TUN-EXT-004
- **Decisions:** ND-25, ND-30

### TUN-REL-003 — External-effect outcome and ambiguity

- **Requirement:** For every external effect, Tuned shall durably distinguish authorized, intended, attempted, accepted, completed, failed, and ambiguous states, prevent duplicate confirmed effects, reconcile before retry where possible, and turn unresolved ambiguity into a human case rather than guessing.
- **Rationale:** Timeout and acknowledgement failure can otherwise create duplicate messages, charges, disclosures, or destructive actions.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Failure before, during, and after each effect, timeout, duplicate trigger, delayed acknowledgement, and conflicting outcome produce no silent loss or duplicate confirmed effect; ambiguity remains visible with age and owner.
- **Dependencies:** TUN-AUT-002, TUN-DOM-005, TUN-OPS-002
- **Decisions:** ND-06, ND-25

### TUN-REL-004 — Concurrency and handoff integrity

- **Requirement:** Tuned shall make conflicting concurrent work detectable and shall resolve each state-change or handoff boundary to the prior state, the intended committed state, or a durable reconciliation item, never by silent overwrite, double commitment, or stranded unrecorded work.
- **Rationale:** Concurrency failures can act without recording or record without handing work onward.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Concurrent attempts on the same unit yield one authorized progression; faults at every state and handoff boundary produce no invisible stranded work, double effect, or overwritten committed state.
- **Dependencies:** TUN-REL-001, TUN-REL-003
- **Decisions:** ND-25, ND-26

### TUN-REL-005 — Classified bounded retry and backlog recovery

- **Requirement:** Tuned shall classify failures, retry transient failures within approved bounds, stop permanent or exhausted failures, create a human case for ambiguity or repeated failure, and drain accumulated work within a capacity budget in longest-waiting order without dropping it.
- **Rationale:** Unbounded retry and unconstrained catch-up can turn one outage into duplicate effects or a second outage.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Transient faults recover, permanent faults stop, exhaustion and ambiguity escalate, nothing disappears, and simulated outage backlog drains within the approved workload envelope without starving older work.
- **Dependencies:** TUN-REL-003, TUN-CAP-001
- **Decisions:** ND-24, ND-25, ND-26

### TUN-REL-006 — Due-work expectation, missed-work detection, and monitor liveness

- **Requirement:** Tuned shall register each scheduled obligation with its cadence and allowed timing, distinguish intentionally suppressed or not-due work from never-started, overdue, failed, or missed work, remain correct across regional time changes, and make both missed work and the outer monitoring path’s own failure externally detectable without prescribing a topology.
- **Rationale:** A component that never ran can leave no internal error, and a failed monitor can falsely report health.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Paused, deleted, delayed, never-started, late, and monitor-failed cases become correctly visible within the approved objective; time-bounded suppression is reported and healthy no-op behavior does not raise a false alarm.
- **Dependencies:** TUN-JRN-002, TUN-OPS-001
- **Decisions:** ND-07, ND-24, ND-25

### TUN-REL-007 — Business completion predicate

- **Requirement:** Each workflow shall define and use a business completion predicate distinct from process exit or supplier success and shall record completion only after the intended work has landed, including a valid no-op when nothing was due.
- **Rationale:** Platform execution is not proof of customer or business completion.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** A legitimate no-op produces completion, a partial or stranded workflow does not, and no supplier or scheduler run signal alone can create completed state.
- **Dependencies:** TUN-DOM-005, TUN-REL-004
- **Decisions:** ND-07, ND-24

### TUN-REL-008 — State-preserving backup, restore, migration, and rollback

- **Requirement:** Tuned shall maintain integrity-checked recoverable copies under the retention policy and shall preserve customer identity, profile semantics, provenance, pending decisions, effect outcomes, delivery memory, rights state, and deletion state through actual restore, migration, and rollback.
- **Rationale:** Recovery that loses invariants or resurrects data is not successful recovery.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Actual restore and migration tests reconcile required state and evidence, reapply retention and deletion before ordinary use, demonstrate a working rollback path, and identify any unmet objective or unsupported supplier copy.
- **Dependencies:** TUN-DAT-006, TUN-DAT-007, TUN-EXT-004
- **Decisions:** ND-14, ND-15, ND-25

### TUN-REL-009 — Safe critical-dependency degradation

- **Requirement:** When discovery, inference, delivery, payment, identity, storage, observability, backup, or human support is unavailable or degraded, Tuned shall halt, defer, narrow, or use an approved fallback in a way that preserves authority, evidence, coverage honesty, state, and customer disclosure.
- **Rationale:** A dependency outage must not silently become a false complete or unsafe substitute.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Failure drills for every critical capability yield a bounded safe state, preserve accepted work, expose material impact, and never convert retrieval failure, delivery uncertainty, or unavailable review into success.
- **Dependencies:** TUN-RES-006, TUN-JRN-002, TUN-EXT-001
- **Decisions:** ND-24, ND-25, ND-30

### TUN-REL-010 — Continuity and recovery objectives

- **Requirement:** Tuned shall maintain proportionate owned continuity for critical supplier failure, credential loss, corruption, key-person unavailability, and other foreseeable disruption and shall validate recovery against approved objectives before relying on expanded scale or exposure.
- **Rationale:** A paid recurring service must not depend on one supplier, credential, or person without a bounded recovery path.
- **Priority:** EARLY_SCALE
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Exercises demonstrate recovery or safe suspension for each critical scenario, meet the approved objective or create time-bounded remediation, and prove backup ownership can discharge the obligation.
- **Dependencies:** TUN-REL-008, TUN-OPS-006
- **Decisions:** ND-24, ND-25, ND-32

## 13. Operations, monitoring, incidents, releases, capacity, fairness and ownership

### TUN-OPS-001 — Measurement lineage and honest value status

- **Requirement:** Tuned shall record sufficient supplier-independent lineage per customer, cycle, workflow, configuration, and external effect to reconcile triggers, state transitions, profile and capability versions, coverage, quality checks, duration, usage, retries, confirmed effects, human time, and cost, and shall distinguish observed zero, unknown, untracked, estimated, and stale values.
- **Rationale:** Operational and commercial decisions cannot rely on supplier histories or healthy-looking unknowns.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** A sampled cycle reconciles work, versions, quality, cost, human time, and effects from Tuned-controlled evidence alone; every reported value carries source and time boundary and no unknown renders as zero or healthy.
- **Dependencies:** TUN-DOM-005
- **Decisions:** ND-10, ND-13, ND-24

### TUN-OPS-002 — Unified case ownership and systemic learning

- **Requirement:** Tuned shall keep each support, complaint, dispute, urgent correction, safety report, incident, right, exception, ambiguity, and escalation visible under a common case contract containing type, owner, severity, age, evidence, decision, response objective, and closure, and shall aggregate recurring conditions into owned corrective action.
- **Rationale:** Human-required work must remain actionable without proliferating disconnected queues or silently recurring.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Seeded cases of every type are acknowledged, deduplicated where identical, safely resolved or visibly open, resist unauthorized and stale resolution, and recurring patterns create tracked corrective action.
- **Dependencies:** TUN-OPS-001
- **Decisions:** ND-24, ND-28, ND-32

### TUN-OPS-003 — Controlled release and rollback

- **Requirement:** Tuned shall separate test from production data and effects and shall subject normal and emergency releases and configuration changes to attributable validation, approval or controlled exception, production verification, and safe rollback.
- **Rationale:** Operator-created changes can invalidate product, security, and legal assumptions even when code remains available.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Release evidence shows evaluated scope, approver or exception, test and production checks, and a viable rollback; seeded rollback and test-effect cases do not touch live customers or lose authoritative state.
- **Dependencies:** TUN-SEC-006
- **Decisions:** ND-10, ND-24, ND-27

### TUN-OPS-004 — Material external-change monitoring

- **Requirement:** Tuned shall detect and route material changes in suppliers, capability versions, source access or policy, deliverability, legal or regulatory conditions, threats, and measured service quality before the change invalidates approved behavior, claims, or market entry.
- **Rationale:** External conditions can change independently of a product release.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Seeded material changes create dated owned assessments, suspend or block affected capability where necessary, and propagate to source, supplier, evaluation, notice, classification, and release records.
- **Dependencies:** TUN-OPS-001, TUN-GOV-001, TUN-GOV-002
- **Decisions:** ND-17, ND-20, ND-24, ND-29, ND-30

### TUN-OPS-005 — Accountable primary ownership

- **Requirement:** Tuned shall assign a current accountable primary owner to approvals, escalations, support, incidents, rights, credentials, supplier relationships, market gates, and statutory clocks before the affected obligation becomes active.
- **Rationale:** A control with no authorized owner cannot protect a recurring paid service.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Every active duty has an attributable reachable owner with the authority and information needed to discharge it; an unowned obligation blocks the affected launch, market, or release.
- **Dependencies:** None
- **Decisions:** ND-32

### TUN-OPS-006 — Backup ownership coverage

- **Requirement:** Tuned shall provide and validate backup coverage for approvals, escalations, support, incidents, rights, credentials, supplier relationships, market gates, and statutory clocks in proportion to scale, exposure, and primary-owner absence risk.
- **Rationale:** Concentrated authority and knowledge can turn one person’s absence into delivery, safety, or statutory failure.
- **Priority:** EARLY_SCALE
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Representative absence exercises show that each triggered duty can be discharged within the approved objective without granting unnecessary standing access; a coverage gap blocks the affected growth or exposure.
- **Dependencies:** TUN-OPS-005
- **Decisions:** ND-24, ND-32

### TUN-CAP-001 — Workload envelope, admission, and abuse bounds

- **Requirement:** Tuned shall plan and admit work against measured long-running customer cycles, scheduled bursts, event-driven traffic, support load, supplier limits, and unverified-input abuse, and shall apply configurable admission, rate, and backpressure bounds that defer or block excess work rather than silently lower quality or lose accepted input.
- **Rationale:** Average request rate does not describe the service’s workload or abuse exposure.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Expected and demanding load cases, capacity filling between proposal and activation, unverified floods, quota limits, and scheduled bursts remain within approved bounds; legitimate accepted work is retained, excess admission is explained, and alerts are actionable rather than repeated noise.
- **Dependencies:** TUN-REL-001
- **Decisions:** ND-24, ND-26

### TUN-CAP-002 — Customer isolation, fairness, and timeliness

- **Requirement:** Tuned shall prevent one customer, category, unusually long job, or supplier quota from starving another beyond approved bounds and shall measure due-to-outcome, acknowledgement, alert, support, and rights timeliness separately.
- **Rationale:** Shared capacity must not hide individual delay or unfair degradation.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Routine and demanding workload tests show bounded interference, orderly deferral, longest-waiting recovery, no drop, and separate breach reporting for each approved timeliness objective.
- **Dependencies:** TUN-CAP-001, TUN-REL-005
- **Decisions:** ND-24, ND-26

### TUN-CAP-003 — Evidence-gated scale

- **Requirement:** Tuned shall require measured capacity, reliability, quality, delivery, support, safety, rights, and cost evidence against approved thresholds before raising a customer, workload, market, source, or feature limit.
- **Rationale:** Scale should be a controlled evidence decision, not an intuition or supplier maximum.
- **Priority:** EARLY_SCALE
- **Provenance:** RECOVERED
- **Acceptance intent:** Every expansion has an observable trigger, owner, evidence version, approved threshold, exception rule, and resulting action; a seeded unmet threshold prevents the increase.
- **Dependencies:** TUN-OPS-001, TUN-EVA-005
- **Decisions:** ND-24, ND-26, ND-27

### TUN-CAP-004 — Segment-aware quality and reliability

- **Requirement:** Tuned shall evaluate service quality and reliability across relevant fields, markets, languages, accessibility needs, constraint complexity, source sparsity, and other approved segments and shall investigate material disparity rather than relying on aggregate averages.
- **Rationale:** Personalized service can hide poor outcomes for smaller or harder-to-serve groups.
- **Priority:** EARLY_SCALE
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Reports state corpus or population, sample size, uncertainty, configuration, and segment; engineered disparity is visible and creates time-bounded corrective action without freezing an unevidenced fairness method.
- **Dependencies:** TUN-EVA-002, TUN-OPS-002
- **Decisions:** ND-10, ND-26, ND-27

## 14. Commercial lifecycle, unit economics, budgets and demanding-customer treatment

### TUN-BIZ-001 — Reconciled commercial lifecycle

- **Requirement:** Tuned shall process purchase, entitlement, renewal, payment failure, cancellation, pause, refund, dispute, and reactivation as authorized, recorded, idempotent, reconcilable events under the approved commercial policy, without directly handling payment-card data unless separately approved and assessed.
- **Rationale:** Commercial events must not silently control service, delivery, or deletion state.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Reordered, repeated, failed, and reversed events preserve commercial and service-state separation and apply the approved first-outcome, empty-result, tax, refund, and cancellation policy exactly once.
- **Dependencies:** TUN-DOM-005, TUN-REL-003
- **Decisions:** ND-02, ND-12
- **Legal status:** Commercial terms, merchant allocation, tax, cancellation, refund, and card-data scope require qualified confirmation.

### TUN-BIZ-002 — Fully attributable service cost

- **Requirement:** Tuned shall attribute material cost and human time by customer, cycle, workflow, capability, configuration, outcome, and market across research, retrieval, inference, storage, delivery, payment and disputes, support, acquisition, shared operation, and compliance without retaining unnecessary personal data.
- **Rationale:** Unit economics and demanding-customer decisions require complete rather than supplier-only cost evidence.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Reconciled samples decompose each cost across the required axes, show unattributed variance and unknowns honestly, and include operator time and tail behavior.
- **Dependencies:** TUN-OPS-001, TUN-DAT-010
- **Decisions:** ND-13, ND-30

### TUN-BIZ-003 — Bounded budgets and honest degradation

- **Requirement:** Tuned shall enforce approved budgets by cycle, customer, workflow, capability, and research phase and, when a budget binds, shall stop, defer, or escalate under a policy that preserves required-area breadth over unjustified depth, retains valid progress, and discloses sacrificed coverage.
- **Rationale:** Cost control must not become silent partial research or arbitrary customer harm.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Budget-exceeding expected and demanding cases trigger the approved bounded response, preserve progress, disclose coverage effects, and do not continue silently or starve another customer.
- **Dependencies:** TUN-RES-005, TUN-CAP-001
- **Decisions:** ND-09, ND-13, ND-26

### TUN-BIZ-004 — Explicit demanding-customer treatment

- **Requirement:** When a customer’s measured cost or human effort enters an approved demanding band, Tuned shall apply an explicit authorized action such as an exception budget, service re-scope, tier decision, or operator review and shall not silently absorb the tail or reduce quality.
- **Rationale:** Mean cost hides the customers most likely to break margin or receive undeclared degradation.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Low, expected, and demanding scenarios report cost distributions and human time; crossing the band creates the approved recorded action while the minimum quality contract remains unchanged.
- **Dependencies:** TUN-BIZ-002, TUN-BIZ-003
- **Decisions:** ND-13

### TUN-BIZ-005 — Measured unit economics

- **Requirement:** Tuned shall measure fully loaded cost, useful-result rate, retention, refunds, acquisition, support, and margin by plan, cohort, profile complexity, and market, distinguish assumptions from observations, and re-evaluate the model after material price, cohort, feature, supplier, or scale change.
- **Rationale:** Planning figures and aggregate averages do not prove sustainable commercial operation.
- **Priority:** EARLY_SCALE
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Routine, niche, demanding, short-lifetime, refunded, and market-specific scenarios reproduce from recorded inputs; quality and retention accompany cost, and no assumed value is presented as measured or as an approved threshold.
- **Dependencies:** TUN-BIZ-002, TUN-EVA-006
- **Decisions:** ND-02, ND-12, ND-13

### TUN-BIZ-006 — Sustained non-delivery decision

- **Requirement:** Tuned shall detect sustained absence of useful results for an individual paying customer, distinguish narrow-profile causes from low market availability and research failure, and require an explicit customer-respecting decision to clarify, widen with approval, re-scope, pause, or offer exit rather than continue billing by default.
- **Rationale:** Repeated honest empty periods can become cumulatively unfair even when each period is truthful.
- **Priority:** EARLY_SCALE
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** A sustained-zero-yield case is created with cause evidence and a required decision; no constraint is widened without authority and no research or delivery failure is mislabeled as market absence.
- **Dependencies:** TUN-JRN-002, TUN-INT-003, TUN-OPS-002
- **Decisions:** ND-08, ND-12, ND-13

## 15. External capability contracts, supplier eligibility, portability and exit

### TUN-EXT-001 — Common external-capability contract

- **Requirement:** Every external capability shall satisfy a technology-neutral contract covering requested and returned outcomes, identity and version, bounded time and cancellation, typed failure and partial-result behavior, duplicate tolerance and effect visibility, work usage, received data and processing role, regions, retention, deletion, and change notice.
- **Rationale:** Capability behavior must remain comparable and controllable without selecting a supplier or topology.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Boundary tests cover success, malformed and partial output, timeout, cancellation, rate limit, outage, duplicate event, version and usage reporting, data location, retention, and deletion for every production capability.
- **Dependencies:** TUN-DAT-009, TUN-OPS-001
- **Decisions:** ND-17, ND-24, ND-25, ND-30

### TUN-EXT-002 — Discovery and inference quality attribution

- **Requirement:** Tuned shall define measurable discovery, retrieval, and inference supplements to the common contract so their evidence, uncertainty, quality contribution, version, cost, and failure can be evaluated and replaced separately even when one integrated supplier provides more than one capability.
- **Rationale:** Separate measurement and replaceability matter; separate procurement is not a product requirement.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Identical-case tests attribute discovery and inference quality, usage, and failure; an integrated option may pass, while a change in either capability does not alter canonical domain semantics or erase comparability.
- **Dependencies:** TUN-EXT-001, TUN-EVA-002
- **Decisions:** ND-09, ND-10, ND-30

### TUN-EXT-003 — Messaging and payment effect contracts

- **Requirement:** Messaging and payment capabilities shall expose authenticated identity, current authority, receipts, uncertain outcomes, duplicates, reversals, delivery or charge failures, suppression, and reconciliation sufficient to satisfy Tuned’s external-effect and commercial-state requirements.
- **Rationale:** These capabilities create consequential effects whose supplier acknowledgement may be ambiguous.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Duplicate, timeout, accepted-but-unreceived, bounce, complaint, charge failure, replay, cancellation, refund, reversal, and reconciliation cases produce the canonical effect and state outcomes.
- **Dependencies:** TUN-EXT-001, TUN-REL-003, TUN-BIZ-001
- **Decisions:** ND-11, ND-12, ND-25, ND-30

### TUN-EXT-004 — Supplier-neutral authoritative state

- **Requirement:** Tuned shall keep authoritative customer, profile, provenance, delivery, pending-decision, commercial, authorization, rights, and audit semantics independent of external capability suppliers and their sessions, caches, proprietary histories, or internal representations.
- **Rationale:** Supplier choice must not define or trap the product’s durable business meaning.
- **Priority:** LAUNCH
- **Provenance:** RECOVERED
- **Acceptance intent:** Cold resumption and contract-conformance tests reconstruct required behavior and obligations from Tuned-controlled state after removal of supplier context; changing a conforming capability does not change domain semantics.
- **Dependencies:** TUN-EXT-001
- **Decisions:** ND-17, ND-25, ND-30

### TUN-EXT-005 — Semantic portability and supplier exit

- **Requirement:** Tuned shall maintain a versioned supplier-neutral export and exit path covering authoritative state, pending work, provenance, data recovery and deletion, policy and configuration mapping, continuity limits, supplier information gaps, and contract termination.
- **Rationale:** A critical supplier exit must not strand data, obligations, evaluation comparability, or product semantics.
- **Priority:** EARLY_SCALE
- **Provenance:** RECOVERED
- **Acceptance intent:** A semantic export and substitution exercise preserves domain invariants, pending work, effect outcomes, rights, deletion state, and shared evaluation results; documented gaps have owners, and no clean-room reimplementation or mandatory live swap is required at launch.
- **Dependencies:** TUN-EXT-004
- **Decisions:** ND-15, ND-17, ND-25, ND-30

## 16. Evaluation, acceptance, release gates and post-launch learning

### TUN-EVA-001 — Governed representative evaluation corpus

- **Requirement:** Tuned shall maintain a lawful, versioned, representative, sanitized or synthetic evaluation corpus with an owner, construction method, label provenance, reviewer-independence rule, disagreement adjudication, segment coverage, leakage controls, and refresh policy.
- **Rationale:** Quality thresholds are meaningless against an unowned or unrepresentative corpus.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Corpus versions reproduce their cases and labels, contain no unjustified identifiable data, expose agreement and disagreements, represent approved segments, and refresh under the approved trigger.
- **Dependencies:** TUN-DAT-010
- **Decisions:** ND-27

### TUN-EVA-002 — Representative quality measurement

- **Requirement:** Tuned shall evaluate required research, constraint, evidence, fabrication, ranking, actionability, communication, accessibility, onboarding, safety, delivery, and reliability dimensions on representative cases and report corpus version, sample size, uncertainty, configuration, observed rate, policy tolerance, and relevant segment breakdown.
- **Rationale:** Finite samples cannot prove absolutes, and aggregate quality can conceal individual or segment failure.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Every approved dimension has a method, current result, threshold or explicit decision, and segment evidence; hard-constraint escape, silent omission, fabrication, stale delivery, and unauthorized effects use zero policy tolerance while reporting observed evidence honestly.
- **Dependencies:** TUN-EVA-001
- **Decisions:** ND-09, ND-10, ND-23, ND-27

### TUN-EVA-003 — Profile-substitution personalization test

- **Requirement:** Tuned shall test personalization by substituting materially different operative profiles into otherwise identical cases, and materially unchanged plans, coverage, rankings, or delivered sets shall be treated as a personalization defect.
- **Rationale:** Generic output can pass factual and formatting checks while violating the central service promise.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Approved profile pairs produce the expected material differences without breaking common safety checks; results report the comparison method and approved similarity boundary.
- **Dependencies:** TUN-RES-001, TUN-EVA-001
- **Decisions:** ND-05, ND-10, ND-27

### TUN-EVA-004 — End-to-end adversarial and failure evaluation

- **Requirement:** Tuned shall evaluate interruption, duplicate triggers, concurrency, ambiguous effects, missed schedules, supplier outage and quota, hostile content across each trust boundary, egress leakage, retention expiry, erasure and restored copies, billing, rights, delivery, and invalid customer authority end to end.
- **Rationale:** Component success does not prove safe behavior across state and supplier boundaries.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Each injected scenario produces the required canonical state and customer outcome with dated repeatable evidence; critical violations block release and lower-severity exceptions are owned, time-bounded, and explicit.
- **Dependencies:** TUN-REL-003 through TUN-REL-009, TUN-SEC-003, TUN-DAT-006
- **Decisions:** ND-10, ND-15, ND-24, ND-25, ND-27

### TUN-EVA-005 — Identical-case comparison, regression, and release gates

- **Requirement:** Tuned shall compare material capability, configuration, supplier, and model changes on identical versioned cases with quality, cost distribution, tail behavior, and human effort, shall block confirmed regression on a gating dimension unless a valid time-bounded exception exists, and shall stage exposure when needed to detect defects before broad impact.
- **Rationale:** Cost or supplier convenience must not override the minimum quality contract.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** A seeded quality regression blocks release, comparison results use identical cases and scoring, and each gate records evidence version, owner, status, exception, expiry, and unambiguous blocking condition.
- **Dependencies:** TUN-EVA-001, TUN-BIZ-002, TUN-OPS-003
- **Decisions:** ND-10, ND-13, ND-27, ND-30

### TUN-EVA-006 — Production drift and regression intake

- **Requirement:** Tuned shall monitor customer-reported misses, corrections, complaints, coverage outcomes, constraint escapes, fabrication findings, delivery outcomes, cohort performance, and configuration changes and shall convert confirmed failures into sanitized regression cases and owned remediation.
- **Rationale:** Opportunity sources, suppliers, customer mix, and behavior drift after launch.
- **Priority:** EARLY_SCALE
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Signals are attributable and reviewed on the approved cadence; seeded cohort and configuration drift becomes visible with uncertainty, and a confirmed failure enters the governed corpus without exposing unjustified personal data.
- **Dependencies:** TUN-EVA-001, TUN-OPS-001, TUN-OPS-002
- **Decisions:** ND-10, ND-24, ND-27

## 17. Market entry, regulatory classification, triggered obligations and glossary

### TUN-GOV-001 — Controlled market entry

- **Requirement:** Tuned shall maintain an approved entry record for every actively served United States jurisdiction and later market covering entity and nexus, privacy, consumer and subscription rules, tax and payment duties, electronic marketing, accessibility, representatives, source use, and regulated employment, placement, referral, or fee services, and shall not acquire or charge in a jurisdiction with an unassessed question or unresolved blocker.
- **Rationale:** Global legal completeness is impractical; controlled entry makes the boundary enforceable.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Each initial state and later market has dated facts, qualified decisions, sources, owners, blockers, acquisition control, and review triggers before active entry; passive reachability alone does not create approval.
- **Dependencies:** TUN-SCP-001, TUN-EVA-005
- **Decisions:** ND-01, ND-02, ND-03, ND-17, ND-20, ND-21, ND-23
- **Legal status:** REQUIRES QUALIFIED LEGAL CONFIRMATION for each jurisdiction.

### TUN-GOV-002 — AI intended-purpose, role, and classification record

- **Requirement:** Tuned shall maintain a versioned inventory and intended-purpose record for each AI-enabled function stating released behavior, suppliers, territorial scope, role hypotheses, risk-classification hypothesis, evidence, qualified-confirmation status, owner, and reassessment triggers.
- **Rationale:** Legal role and risk are fact-and-law determinations, not supplier or architecture choices.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** The record matches the candidate-controlled released product and public claims, marks unresolved provider, downstream-provider, and deployer roles as provisional, and cannot pass the affected market gate without the required confirmation.
- **Dependencies:** TUN-SCP-001
- **Decisions:** ND-18
- **Legal status:** CURRENT LEGAL HYPOTHESIS: the candidate-controlled purpose supports a provisional non-high-risk position for the current employment use; Tuned’s exact roles and classification are not settled and require qualified confirmation.

### TUN-GOV-003 — Applicable AI duties and non-deception

- **Requirement:** Tuned shall determine and implement the AI literacy, prohibited-practice, transparency, automation disclosure, generated-content marking, supplier-information, and regulatory-record duties applicable to each released use and channel and shall never falsely imply that automated communication was authored by a person.
- **Rationale:** A non-high-risk hypothesis does not make other AI duties irrelevant.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Each applicable duty has authority, owner, product evidence, timing, and review trigger; conservative channel tests support the duty set while legal wording remains open, and no message claims false human authorship.
- **Dependencies:** TUN-GOV-002, TUN-COM-004
- **Decisions:** ND-18, ND-19
- **Legal status:** REQUIRES QUALIFIED LEGAL CONFIRMATION by role, use, channel, market, and date.

### TUN-GOV-004 — Claims and commercial-law control

- **Requirement:** Tuned shall substantiate public, sales, onboarding, and in-product claims and shall implement applicable pricing, payment authorization, renewal, cancellation, refund, dispute, tax, invoicing, and electronic-marketing controls without guaranteeing coverage, accuracy, availability, improvement, interviews, income, engagement, or employment.
- **Rationale:** Consumer, subscription, tax, payment, and marketing duties attach independently of AI classification.
- **Priority:** LAUNCH
- **Provenance:** MATURITY_ADDITION
- **Acceptance intent:** Claims trace to current behavior and evidence; jurisdiction-specific checkout, recurring terms, cancellation, refund, dispute, tax presentation, and communication cases match approved policy, and unsupported guarantees are blocked or corrected.
- **Dependencies:** TUN-BIZ-001, TUN-OPS-004
- **Decisions:** ND-02, ND-11, ND-12, ND-21, ND-29
- **Legal status:** REQUIRES QUALIFIED LEGAL CONFIRMATION by offer, entity, message purpose, and jurisdiction.

### TUN-GOV-005 — Triggered formal AI governance or conformity

- **Requirement:** If an actual legal classification, market, contract, procurement, supervisory, or partner requirement triggers formal AI governance alignment, certification, conformity assessment, registration, or marking, Tuned shall complete the applicable gap assessment and controls without treating a voluntary framework as a substitute for statutory duties.
- **Rationale:** Formal regimes should follow a real trigger and must not distort launch architecture selection.
- **Priority:** TRIGGERED_LATER
- **Provenance:** DEFERRED_BY_TRIGGER
- **Acceptance intent:** Absent a trigger this requirement does not block launch; after trigger, the affected release or market is blocked until the applicable regime is evidenced, and ISO/IEC 42001 is never represented as automatic AI Act conformity.
- **Dependencies:** TUN-GOV-002, TUN-EVA-005
- **Decisions:** ND-18, ND-31
- **Trigger:** A confirmed legal role or classification, contract, procurement term, market-entry condition, partner condition, supervisory direction, or approved voluntary-governance decision requires it.
- **Legal status:** LATER LEGAL OR MARKET TRIGGER; ISO/IEC 42001 remains optional unless a specific trigger makes it necessary.

### Glossary

**Actively enter a jurisdiction:** Deliberately market to, contract with, charge, localize for, or otherwise serve a market under the approved ND-01 criteria; passive technical reachability alone is not approval.

**Candidate-controlled:** The individual customer directs the purpose and receives the recommendation; Tuned does not assess the person for an employer, recruiter, agency, or advertiser.

**Complete with results / complete with none / partial / delayed / failed / delivery-uncertain:** Distinct business outcomes: required research completed and supportable recommendations exist; required research completed without a supportable recommendation; only disclosed bounded coverage completed; work remains due beyond its objective; work could not validly finish; or a delivery effect remains unresolved.

**Customer-specific research plan:** The recorded areas, paths, time horizon, named inputs, evidence targets, and evaluation criteria derived for one customer and cycle.

**External effect:** A message, disclosure, charge, refund, subscription or entitlement change, supplier side effect, deletion instruction, submission, or other action beyond internal analysis that can affect a customer or third party.

**Hard constraint / material preference / soft preference:** Respectively a confirmed exclusion condition; a condition that materially influences fit and must be disclosed when mismatched; and a differentiator among otherwise suitable opportunities.

**Material:** Capable under an approved rubric of changing eligibility, ranking, actionability, customer decision, authority, legal scope, safety, cost band, or release status.

**Operative profile:** The current authoritative set of customer goals, facts, constraints, preferences, permissions, confirmed and assumed values, uncertainties, and effective-time rules used for personalization.

**Opportunity:** A potentially actionable role or adjacent career opportunity with stable identity, evidence, freshness, and lifecycle state.

**Research area:** A required part of the customer-specific plan whose coverage must end in one explicit outcome.

**Research cycle:** One accountable unit of customer-specific planning, discovery, evaluation, selection, checking, and outcome communication owed for a service period.

**Supplier-neutral durable state:** Tuned-controlled business meaning sufficient for cold resumption, correction, rights, audit, and replacement without relying on a supplier session, conversation, cache, or proprietary history.

**Technology-neutral:** Specifies observable outcome, authority, state, evidence, failure, or trigger without selecting a supplier, product, protocol, storage form, model, topology, or implementation mechanism.

### Release sequencing

All LAUNCH requirements are baseline for the affected capability. An unresolved launch-gating decision cannot be waived by omission. EARLY_SCALE requirements must have owned entry triggers before ordinary growth. TRIGGERED_LATER requirements remain monitored and become release blockers when their recorded trigger occurs.
