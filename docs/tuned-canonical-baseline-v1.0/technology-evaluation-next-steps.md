# Tuned technology evaluation: future work

**Status:** Deferred handoff plan  
**Baseline:** Tuned Canonical Requirements Baseline v1.0  
**Prepared:** 2026-08-10

## 1. Purpose

Technology selection is intentionally deferred. When work resumes, the evaluation must begin from the canonical requirements, ledger, and open-decisions register in this folder. It must not infer permanent requirements from the pilot repositories or assume that the pilot's Anthropic-, session-, file-, or Git-shaped mechanisms must survive.

The objective of the future evaluation is to select a production architecture that satisfies Tuned's product quality, legal, privacy, reliability, operating-cost, and portability requirements with proportionate complexity for a small company that intends to scale.

## 2. Controlling inputs

Read these before comparing suppliers:

1. `tuned-canonical-requirements-specification.md` — the controlling product and production requirements.
2. `tuned-canonical-requirements-ledger.md` — source traceability and requirement-disposition history.
3. `tuned-open-decisions-register.md` — unresolved founder, product, legal, operational, and technology-selection matters.
4. `claude-canonical-verification.md` — independent verification of the baseline and its stated audit limitations.

The open-decisions register controls readiness for comparison:

- **EXACT ANSWER:** fix the stated semantic boundary before making a decision-quality comparison.
- **BOUNDED SCENARIO:** define named low, expected, and demanding cases and compare every option against the same cases.
- **NO CURRENT ANSWER:** retain the capability and trigger, but do not force a premature choice.

Exploratory supplier research may start before every decision closes. Final selection may not silently settle founder, product, or legal questions.

## 3. Freeze the comparison boundary

Before scoring architectures, record the assumptions that materially change the result:

- initial United States launch jurisdictions and meaning of active market entry;
- operating entity, merchant, and high-level commercial flow, or explicit scenarios for them;
- adult/minor scope and treatment of sensitive circumstances;
- launch feature boundary, especially customer-supplied or authenticated sources and any third-party action;
- minimum operative-profile and constraint semantics;
- customer, reviewer, operator, and external-effect authority;
- delivery cadence, launch communication channels, and support boundary;
- research coverage contract and minimum quality dimensions;
- data retention, erasure, processor, location, transfer, and supplier eligibility rules;
- plausible approved source classes and source-use constraints;
- accessibility target;
- workload, recovery, capacity, isolation, and cost scenarios.

When an exact value is not justified, use explicit scenario ranges rather than inventing a default.

## 4. Define representative workloads and economics

Model the service as bursty, low-average-throughput work with long research cycles rather than as a high-QPS chat application. At minimum, define low, expected, and demanding cases for:

- onboarding research and profile construction;
- each recurring customer-specific opportunity-research cycle;
- wide discovery, obscure-source deepening, page retrieval, verification, ranking, and presentation;
- feedback interpretation, named-miss diagnosis, and profile correction;
- customer email and support handling;
- payment, renewal, cancellation, refund, and dispute processing;
- retries, source failures, model failures, delivery ambiguity, and human escalation;
- storage, backups, deletion, observability, and compliance operations.

For each case, estimate input and output tokens, search or retrieval calls, pages inspected, runtime, storage, messages, payment fees, operator minutes, retry load, and allocated fixed cost. Report distributions and demanding-customer tails, not only averages. Show cost per customer per month, gross margin by price scenario, and the effect of quality-preserving budget caps.

Caching discounts may be modeled as an optimization but must not be required for correctness or durable state. Weekly or otherwise separated customer work should not be assumed to receive a high cache-hit rate without evidence.

## 5. Build the evaluation harness first

Before judging model or search quality, create a sanitized or synthetic representative evaluation corpus and shared scoring contract. It should cover materially different customer profiles, sparse and abundant opportunity fields, difficult constraints, contradictory evidence, stale or fraudulent listings, obscure sources, genuine empty results, and demanding research cases.

Evaluate at least:

- customer-specific planning and profile-substitution sensitivity;
- hard-, material-, and preferential-constraint behavior;
- search breadth, adaptive tactics, coverage accounting, and retrieval-failure semantics;
- grounding, freshness, non-fabrication, deduplication, recurrence, and actionability;
- ambiguity handling, minimal clarification, pre-delivery self-checking, bounded repair, and escalation;
- clean, warm, concise, customer-specific communication;
- interruption, cold resumption, duplicate triggers, ambiguous external effects, missed work, restore, and deletion non-resurrection;
- quality, cost, latency, variance, and human-review load for routine and demanding cases;
- regression and drift after supplier, model, prompt, source, or configuration changes.

Use identical cases and scoring for every candidate. A cheaper option is viable only if it passes the minimum quality and safety contract.

## 6. Compare complete architectures

Compare coherent production options, not isolated model prices. Each option must specify how it supplies:

- legally eligible hosting and contractual data processing;
- durable workflow orchestration for tens-of-minutes jobs, retries, schedules, checkpoints, and human cases;
- an authoritative data store with per-record correction, retention, export, erasure, backup, and non-resurrection behavior;
- model access and routing for planning, extraction, classification, reasoning, verification, and writing;
- web discovery, retrieval, source-policy enforcement, evidence capture, and freshness checks;
- messaging, delivery receipts, suppression, threading, and support intake;
- payments and reconciled commercial events;
- identity, roles, tenant isolation, secrets, and egress controls;
- monitoring independent enough to detect work that never started or silently stopped;
- cost attribution by customer, cycle, capability, outcome, and human effort;
- portability, supplier exit, and cold resumption without supplier sessions, caches, or proprietary histories.

Hybrid architectures are allowed. For example, a strong premium model may be retained only for tasks where measured quality justifies it, while cheaper or open-weight models handle bounded tasks. Search, inference, and orchestration may come from different suppliers or from an integrated supplier if the same observable contracts, deletion rules, evaluation, and exit tests are satisfied.

## 7. Supplier and legal evidence

At evaluation time, obtain current primary evidence for each serious candidate:

- production contract and data-processing terms;
- processor and sub-processor roles and lists;
- processing and storage locations;
- cross-border transfer mechanisms;
- training or service-improvement use of customer data;
- retention, deletion, incident, rights-request, and audit support;
- model, search, quota, versioning, deprecation, and regional availability;
- current pricing, minimum commitments, rate limits, and support terms;
- source-access, quotation, caching, reuse, attribution, and removal constraints.

Treat Tuned's AI role and risk classification, privacy roles and lawful bases, representative duties, employment-service or fee regulation, accessibility duties, and market-specific obligations as matters for qualified confirmation. A cloud or model supplier does not determine Tuned's legal role merely by contract or branding.

## 8. Score and validate

Use pass/fail gates first for legal eligibility, deletion, security, customer authority, durable resumption, source legality, and minimum quality. Score only the candidates that pass those gates.

Then compare, with documented weights:

- personalized research and communication quality;
- reliability and recovery;
- privacy and security fit;
- fully loaded routine and tail cost;
- operational complexity for the actual team;
- scalability and isolation;
- observability and supportability;
- portability and supplier concentration;
- implementation effort and migration risk.

Claims based only on documentation should remain assumptions. Run targeted prototypes for the uncertainties most capable of reversing the result: wide job discovery, long-horizon instruction fidelity, smart-colleague behavior, cold resumption, deletion, delivery ambiguity, and demanding-customer cost.

## 9. Required outputs of the future evaluation

The evaluation should produce:

1. A requirements-to-architecture evaluation matrix linked to canonical `TUN-*` identifiers.
2. A decision-readiness sheet for all `ND-*` items, showing answers, scenarios, owners, and unresolved blockers.
3. A workload and per-customer cost model with routine, expected, and demanding cases.
4. An evaluation-corpus description, scores, uncertainty, failures, and regression policy.
5. A supplier legal and security eligibility register with primary-source evidence and confirmation status.
6. Two or three coherent shortlisted architectures, including hybrid model-routing options.
7. A scored recommendation with sensitivity analysis and explicit reasons for rejected options.
8. Architecture decision records for the chosen boundaries and suppliers.
9. A production migration plan from the pilot, including data migration, deletion verification, rollback, and supplier exit.
10. A list of canonical requirements or open decisions that need amendment because validated evidence changed the understanding of the product.

## 10. Completion condition

Technology selection is ready only when at least one complete architecture passes the legal and product gates, meets the shared evaluation threshold, supports cold resumption and deletion from Tuned-controlled state, has measured routine and demanding-customer economics compatible with the intended price, and has an acceptable implementation and exit path.

Until then, supplier exploration is evidence gathering rather than a technology decision.
