# Tuned canonical baseline — independent verification audit

**Audit date:** 2026-08-10
**Scope:** Fidelity of the canonical specification, ledger and open-decisions register to the controlling adjudication, and suitability as the requirements baseline for a technology-stack comparison.
**Nature:** Audit only. No canonical document was modified. No technology was selected. No new external legal research was conducted.

## 1. Verdict

**PASS — suitable for technology-stack comparison.**

No BLOCKER and no MAJOR findings. Three MINOR findings are recorded in Section 2. Each is a concrete internal inconsistency worth repairing; none changes an obligation, an authority boundary, a legal qualification, or a release-blocking acceptance condition, and none would make a stack comparison invalid or unsafe.

The three canonical documents faithfully implement the controlling adjudication. The Candidate A structural and legal spine is used; the Candidate B behavioral, reliability, evaluation and cost-tail detail identified as stronger is restored as separate identified requirements; Candidate B's absolutes, mechanism-shaped wording and premature launch sequencing are removed or re-sequenced; and the 32 normalized decisions are carried forward with their class, owner, timing and trigger intact.

## 2. Material findings

### Finding 1 — MINOR

- **Severity:** MINOR
- **Affected:** TUN-JRN-001 (Eligible, low-friction first contact); ledger row TUN-JRN-001
- **Problem:** Adjudication §11 row 8 directs the writer to "Separate legal/operational eligibility from low-friction first contact." The canonical text keeps both in one requirement (disposition recorded as MERGE-SPLIT). Market and age eligibility is a legal gate owned by the market-entry and legal owners under ND-01 and ND-03, with a blocking negative path; minimum-necessary inquiry, channel coverage and optional-document handling is a product decision under ND-08 and ND-11 with a conversion-shaped failure mode.
- **Why it matters:** The requirement combines two owners and two unrelated failure modes, which is the atomicity rule the adjudication applies elsewhere (§10 canonical rule 1, §15 identifier rules). A future amendment to the eligibility gate cannot be made without reopening the inquiry-design obligation.
- **Smallest correction:** Split into an eligibility-determination requirement (ND-01, ND-03, legal-status label retained) and a minimum-necessary first-contact requirement (ND-08, ND-11), retaining both existing acceptance sentences unchanged, one per new requirement. Update the corresponding ledger row into two rows.

### Finding 2 — MINOR

- **Severity:** MINOR
- **Affected:** Open-decisions register, Section 3 "Comparison timing summary"
- **Problem:** The summary's two enumerations do not partition the 32 decisions consistently with the per-record technology-comparison fields. ND-22 (opportunity-risk policy) appears in neither the "requires exact answers or explicit bounded scenarios" list nor the "may remain open" list. ND-12 and ND-19 are listed as able to remain open although their own records are classified BOUNDED SCENARIO and require, respectively, an exact high-level commercial flow and the conservative duty set.
- **Why it matters:** A comparison author reads this summary first. As written, they could conclude that the minimum exclude/warn/escalate safety capability (ND-22) has no comparison-timing status, or that the high-level commercial flow may be left unbounded. The individual records remain correct and controlling, which is why this is not MAJOR.
- **Smallest correction:** Restate Section 3 by classification field rather than by enumeration — EXACT ANSWER and BOUNDED SCENARIO decisions must be fixed or explicitly scenario-bounded; NO CURRENT ANSWER decisions may remain open under their stated conditions — or add ND-22 to the first list and move ND-12 and ND-19 into it.

### Finding 3 — MINOR

- **Severity:** MINOR
- **Affected:** Open-decisions register, "Requirement families" field (ND-01 and ND-02 in particular)
- **Problem:** The field is presented alongside verified traceability data but is not itself verified against the specification. ND-01 claims the COM, DAT and BIZ families and ND-02 claims the DAT and EXT families, yet no requirement in those families carries an ND-01 or ND-02 reference. The register's reading rules do not state whether the field is a crosswalk or an indicative impact list.
- **Why it matters:** A reader tracing decision coverage by family will find apparent gaps and may conclude a launch gate is unimplemented. The substantive gate is in fact intact — TUN-GOV-001 directly prohibits acquiring or charging in an unapproved jurisdiction and carries ND-01 — so no obligation is lost.
- **Smallest correction:** Add one sentence to the register's reading rules stating that "Requirement families" is an indicative impact list and that the authoritative decision linkage is the per-requirement **Decisions** field and the ledger crosswalk.

## 3. Cross-document consistency

Checked directly, with no contrary evidence found:

- **Decision references.** Spot checks across every family confirm the specification's per-requirement **Decisions** field matches the ledger's "Applicable ND decisions" column, including the deliberate `None` entries at TUN-DOM-001 and TUN-INT-005.
- **Dependency graph.** Every dependency resolves to a defined canonical identifier. No dependency cycle exists. No LAUNCH requirement depends on an EARLY_SCALE or TRIGGERED_LATER requirement — the sequencing contract in the specification's closing "Release sequencing" note is internally sound.
- **Trigger completeness.** Each TRIGGERED_LATER requirement (TUN-SCP-003, TUN-RES-002, TUN-SEC-005, TUN-GOV-005) carries a named observable trigger and a release effect, as required by adjudication §15.
- **Disposition fidelity.** The ledger dispositions match the adjudication's directions in the cases examined, including the merge-and-split pairs at TUN-AUT-002/003, TUN-INT-005 with TUN-SEC-003/004, and TUN-OPS-005/006. The single divergence found is Finding 1.
- **Non-finding, noted for the record.** The adjudication's executive summary (§1) refers to "the 34 decisions in Section 12," while its own Section 12 concludes "Normalization result: 32 decisions." The canonical documents correctly follow the operative figure of 32. This is a defect in the controlling document, not in the canonical set, and requires no canonical change.

## 4. Smart-colleague and reliability preservation

All twelve behaviors in adjudication §9 survive as separately identified requirements with behavioral acceptance intent: customer-specific planning (TUN-RES-001), wide and profile-specific discovery with bounded deepening (TUN-RES-003), materially adaptive research and lead pursuit (TUN-RES-004), coverage accounting (TUN-RES-005), retrieval-failure semantics (TUN-RES-006), grounding and non-fabrication (TUN-RES-007), constraint integrity (TUN-DOM-003, TUN-RES-008), actionability (TUN-RES-011), ambiguity management (TUN-INT-004), pre-delivery self-check with independence for high-impact facts (TUN-INT-006), bounded repair (TUN-INT-007), decision-ready escalation (TUN-INT-008), communication quality (TUN-COM-001, TUN-COM-003), and feedback adaptation with named-miss diagnosis and anti-narrowing (TUN-INT-001 to TUN-INT-003).

TUN-INT-003 is EARLY_SCALE, which matches adjudication §11 row 21 explicitly; its launch-critical component — that assumed or unconfirmed values never exclude — is carried at LAUNCH by TUN-DOM-003.

Reliability behavior is preserved without weakening: cold resumption with no supplier session or cache (TUN-REL-002, TUN-EXT-004), duplicate-safe and ambiguous external effects (TUN-REL-003), classified bounded retry (TUN-REL-005), missed-work and monitor-liveness detection stated without prescribing topology (TUN-REL-006), the business completion predicate including valid no-op (TUN-REL-007), and restore that reapplies deletion decisions before ordinary use (TUN-DAT-006, TUN-REL-008).

Business safeguards are intact: full cost attribution including human time (TUN-BIZ-002), bounded budgets with disclosed sacrificed coverage (TUN-BIZ-003), explicit demanding-customer tail action with no silent quality reduction (TUN-BIZ-004), and sustained non-delivery requiring an explicit customer-respecting decision rather than default billing (TUN-BIZ-006).

## 5. Business and legal-baseline preservation

The controlling baseline is preserved without drift. Tuned remains a personalized recurring opportunity-research service for individual job seekers, United States first with state-by-state approval (TUN-GOV-001), candidate-controlled (TUN-SCP-001), personalized using justified customer information with minimization framed as constraining unjustified processing rather than requiring anonymity (specification §2 and §10 preamble, TUN-DAT-002), not employer-facing, not an employment decision-maker, and not an application-submission service at launch (TUN-SCP-002), with separate explicit customer authority preserved as a necessary future condition (TUN-SCP-003). No requirement reopens the anonymous, minimal-data or reduced-data alternatives.

The legal posture is correctly layered. PRODUCT FACT, PRODUCT POLICY, CURRENT LEGAL HYPOTHESIS, REQUIRES QUALIFIED LEGAL CONFIRMATION and LATER LEGAL OR MARKET TRIGGER are defined in §1 and applied per matter. The EU non-high-risk position appears only as a labeled hypothesis at TUN-GOV-002, and provider, downstream-provider and deployer roles are marked provisional. No unresolved founder, product or legal decision is presented as settled; each is bound to a normalized decision with an owner. ISO/IEC 42001 remains optional and trigger-dependent at TUN-GOV-005 and ND-31, and is expressly never represented as automatic AI Act conformity.

No technology, supplier, model, cloud, database, workflow engine, search service, messaging service or payment service is selected. TUN-EXT-002 explicitly permits an integrated supplier, correcting Candidate B's separate-contracting requirement as directed. TUN-DAT-009 records supplier count and procurement form as implementation choices.

## 6. Residual limitations of this audit

- This audit verified fidelity, internal consistency and baseline preservation. It did not re-run the mechanical counts (108 requirements, 108 ledger rows, 82 and 105 source identifiers, 72 source decisions to 32 normalized decisions), and found no evidence contradicting them.
- Candidate A and Candidate B source specifications were not consulted. Claims that a specific source obligation survives were verified against the adjudication's characterization of it, not against the source text.
- No implementation repository was examined; nothing here speaks to whether any system satisfies these requirements.
- No legal research was performed. Every legal observation concerns how the specification labels a matter, not whether the underlying position is correct.
- Dependency, decision-reference and priority checks were exhaustive for structure and systematic by spot check for content; a defect confined to wording in an unsampled requirement remains possible.
