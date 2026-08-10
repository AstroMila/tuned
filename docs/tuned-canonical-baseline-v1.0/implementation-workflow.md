# Tuned implementation workflow: human-led, multi-model engineering

**Status:** Future implementation handoff

**Starts after:** Technology evaluation and architecture decisions

**Baseline:** Tuned Canonical Requirements Baseline v1.0

**Prepared:** 2026-08-10

## 1. Purpose

This document describes how Tuned should be implemented with Codex, Claude Code, strong models, and cheaper models working together. It governs the engineering process, not the model orchestration used inside the Tuned product.

The objective is to retain the useful parts of the pilot's "smart colleague" experience - planning, edge-case discovery, repair, and clear writing - while making delivery reviewable, repeatable, economical, and independent of any one coding-agent supplier.

The recommended system is deliberately simple:

1. One human-approved work item defines the intended outcome.
2. One strong agent owns implementation of that item.
3. Deterministic checks and Tuned-specific evaluations test the result.
4. A strong agent from the other model family reviews the change independently.
5. The original implementer fixes accepted findings.
6. A human decides on consequential scope, architecture, legal, security, and release matters.

Do not create an unrestricted society of agents. More agents create more context, cost, duplication, coordination failures, and false confidence. Add parallel agents only where work is genuinely independent and their outputs can be reconciled objectively.

## 2. Preconditions

Implementation should not start merely because a technology stack has a preferred name. At minimum, the technology-evaluation outputs described in `technology-evaluation-next-steps.md` should have established:

- the chosen architecture and its important boundaries;
- accepted architecture decision records (ADRs);
- the initial release scope and relevant resolved `ND-*` decisions;
- suppliers and legally eligible processing paths;
- authoritative storage, deletion, recovery, and external-effect semantics;
- model, search, workflow, messaging, payment, and observability boundaries;
- representative workload and cost scenarios;
- a first evaluation corpus and minimum quality gates;
- development, test, staging, production, and secrets-management boundaries.

If one of these is still open, the work item must state the assumption or decision needed. A coding agent must not silently convert an unresolved product or legal question into architecture.

## 3. Operating principles

### 3.1 Durable artifacts, replaceable agents

Chat history, a supplier session, model memory, and prompt caching are conveniences, not project state. The repository, issue tracker, approved decisions, tests, evaluation fixtures, and pull requests hold the durable record.

Any capable agent should be able to resume from a clean checkout plus the work-item packet. If it cannot, the packet or repository guidance is incomplete.

### 3.2 One owner per change

One agent - Codex or Claude Code - is the lead implementer for a work item. The other is normally the independent reviewer. Do not let both edit the same files concurrently or repeatedly rewrite each other's version.

Rotate the roles when useful. This reduces systematic model-family blind spots without requiring duplicate implementations.

### 3.3 Preserve agent judgment inside explicit boundaries

Do not decompose every feature into tiny instructions that require the founder to anticipate every edge case. Give a strong implementer a meaningful vertical slice, the controlling requirements, non-goals, authority limits, and measurable acceptance criteria. Let it inspect, plan, test, diagnose, and repair within that boundary.

The harness supplies guardrails and evidence. It should not turn the agent into a rigid script that cannot notice a missing case.

### 3.4 Deterministic mechanisms before model judgment

Use ordinary code, types, schemas, linters, tests, database constraints, policy checks, and explicit state machines wherever they can decide the result. Use models where interpretation, research, design, diagnosis, or writing actually needs judgment.

A cheaper model is not the first alternative to a strong model; a deterministic check is.

### 3.5 Independence is for review, not ceremony

The reviewer starts from the requirement and diff, not from the implementer's reasoning narrative. It looks for defects, missing behavior, unsafe assumptions, and weak evidence. It does not praise, restate, or rewrite the whole change.

### 3.6 Evidence controls completion

An agent saying "done" is not a completion condition. Completion is demonstrated by the agreed tests, evaluations, review disposition, traceability, and operational evidence appropriate to the risk.

## 4. Roles

### Founder or product owner

- owns product intent, priorities, commercial trade-offs, and launch acceptance;
- answers or assigns unresolved decisions;
- approves material scope and authority changes;
- does not need to design every technical edge case;
- receives concise decision requests with options, consequences, and a recommendation.

### Technical owner

- owns the architecture, engineering policy, merge gates, and production safety;
- adjudicates disagreements that tests or requirements cannot resolve;
- approves high-risk migrations, security boundaries, and operational changes;
- maintains the model-routing policy from measured results.

The founder and technical owner may initially be the same person, but the two responsibilities should remain explicit.

### Lead implementation agent

- may be Codex or Claude Code;
- owns one branch or worktree and one bounded work item;
- inspects relevant code and requirements, proposes a plan, implements, tests, self-reviews, and records evidence;
- may repair failures within scope;
- must stop when a change requires new authority or materially changes product intent.

### Independent review agent

- should normally use the other model family from the implementer;
- begins read-only and reviews the exact branch diff against the work-item contract;
- reports only actionable, evidenced findings with severity and location;
- checks whether tests prove the intended behavior, not merely whether tests pass;
- does not silently expand scope or edit the branch during the first review pass.

### Cheaper or smaller model

- performs bounded, reversible, low-consequence work;
- receives narrow inputs and a structured output contract;
- is used only where automated validation or cheap human inspection is available;
- escalates ambiguity instead of improvising product decisions.

### Deterministic automation

- formats, lints, compiles, scans, migrates test data, checks schemas and traceability, runs tests and evaluations, and records results;
- is the primary gate for facts a program can verify;
- does not use a model merely to make the pipeline look agentic.

## 5. Model-routing policy

Route by uncertainty, consequence, and verifiability - not by a fixed belief that one brand should do all coding.

| Work characteristic | Default route | Examples |
|---|---|---|
| Fully deterministic | Script or tool, no model | formatting, compilation, schema validation, test execution, dependency-policy checks |
| Bounded, reversible, easy to verify | Cheaper model plus automatic check | issue classification, fixture variants, mechanical documentation sync, simple isolated refactors, structured extraction |
| Ambiguous or cross-component | One strong lead model | feature planning, workflow state, concurrency, data lifecycle, difficult debugging, integration design |
| Consequential and hard to verify | Strong lead plus independent strong reviewer | privacy controls, authorization, deletion, external effects, payments, migrations, recovery, security-sensitive changes |
| Product or legal meaning is unresolved | Human decision before implementation | new customer authority, market scope, lawful processing assumption, change to canonical requirement |

A strong model should be escalated when any of the following occurs:

- requirements conflict or admit materially different interpretations;
- more than one service or durable state boundary changes;
- failure could expose data, lose work, charge or message incorrectly, or resurrect deleted information;
- the current agent has made two unsuccessful repair attempts against the same acceptance failure;
- tests pass but behavior remains difficult to observe or judge;
- the cheaper model produces low-confidence, inconsistent, or non-schema-conforming output;
- a reviewer and implementer disagree on a high-severity finding.

Do not routinely ask Codex and Claude to implement the same feature independently. Reserve dual independent proposals for decisions whose uncertainty justifies the extra cost, such as a major architecture boundary, a security design, or a migration that is difficult to reverse.

## 6. Repository guidance and context design

Create one concise, supplier-neutral engineering policy as the controlling source. Point both Codex's project instructions and Claude Code's project instructions to it rather than maintaining two divergent rulebooks.

The shared guidance should contain only durable information:

- system map and authoritative component boundaries;
- commands for setup, focused tests, full verification, and local execution;
- coding and data-migration conventions;
- canonical requirement and ADR locations;
- privacy, security, authority, and external-effect invariants;
- files or generated artifacts that agents must not edit manually;
- completion, review, and escalation rules.

Keep transient tasks, lengthy architecture explanations, and old incidents out of always-loaded instruction files. Route agents to deeper documents only when relevant. Review the guidance periodically and delete stale rules.

A future implementation repository could use a structure similar to:

```text
AGENTS.md                       # Thin Codex entry point
CLAUDE.md                       # Thin Claude Code entry point
docs/engineering-policy.md      # Shared supplier-neutral rules
docs/requirements/              # Canonical TUN-* requirements
docs/architecture/adr/          # Accepted durable decisions
docs/work-items/                # Optional durable work packets
evals/                          # Product and agent-behavior evaluations
scripts/verify/                 # Deterministic local/CI verification
```

Exact names can follow the chosen stack. The important property is one source of truth with thin product-specific adapters.

## 7. Work-item contract

Every non-trivial implementation begins with a short work-item packet. An issue can hold it; a repository file is needed only when the record must version with the code.

The packet should include:

- outcome and user or operator value;
- relevant canonical `TUN-*` identifiers;
- accepted ADRs and resolved `ND-*` decisions;
- scope and explicit non-goals;
- current behavior or starting state;
- acceptance examples and failure examples;
- privacy, security, authority, external-effect, and migration risks;
- required deterministic tests and domain evaluations;
- allowed repositories or components;
- cost or performance boundary when relevant;
- human decisions already made and decisions the agent must not make;
- completion evidence and stop conditions.

Avoid prescribing exact files or internal implementation unless architecture already requires them. The point is to define the problem and evidence, not to pre-write the solution.

## 8. Standard implementation cycle

### Step 1: Intake and risk classification

A cheap model or deterministic form converts the approved backlog item into the standard packet and flags missing fields. A human or technical owner confirms the classification for consequential work.

Classify the item as routine, substantial, or high-risk. The class determines planning depth, required review, evaluation scope, and human gates.

### Step 2: Context assembly

Provide the lead agent with the work-item packet and let it inspect only the relevant requirements, ADRs, code, tests, and recent changes. Do not paste the entire project history into each task.

For a long-running item, establish a durable goal with an outcome, constraints, verification, and a clear stopping condition. The agent's conversation can be resumed for convenience, but repository artifacts remain sufficient for cold resumption.

### Step 3: Plan

For substantial or high-risk work, the strong lead agent writes a concise plan covering:

- behavior and state changes;
- interfaces and data migrations;
- test and evaluation additions;
- failure, retry, rollback, and observability paths;
- unknowns that require a decision.

Routine work may proceed without a stored plan. High-risk plans require technical-owner approval before editing.

### Step 4: Implement a vertical slice

The lead agent implements the smallest end-to-end slice that produces demonstrable value. It may delegate independent exploration, test-log analysis, or non-overlapping mechanical work, but it remains responsible for integration.

Parallel workers must use separate worktrees or isolated outputs. Never give two active agents write access to the same checkout or overlapping files.

### Step 5: Self-repair within a budget

The implementer runs focused checks early, diagnoses failures, and repairs them. This is where the useful "smart colleague" behavior belongs.

Repair must be bounded:

- no weakening or deleting an acceptance test merely to turn it green;
- no silent requirement, security, or architecture change;
- no more than the configured repeated attempts on the same failure before escalation;
- record a concise checkpoint before a long task changes phase or approaches its budget.

### Step 6: Deterministic verification

Run the relevant formatter, linter, type checker, unit and integration tests, migration checks, dependency and secret scans, and build. Prefer a single reproducible verification command with focused subsets available during development.

The result should be machine-readable where practical and include command, version, time, pass/fail state, and relevant artifact links.

### Step 7: Tuned domain evaluation

Run the smallest representative evaluation slice capable of detecting a product regression, followed by broader evaluation when the risk class requires it. Depending on the change, this may cover:

- customer-specific research planning and search breadth;
- hard, material, and preference constraint behavior;
- grounding, freshness, deduplication, and evidence quality;
- empty-result honesty and retrieval-failure handling;
- feedback interpretation and profile correction;
- warm, concise, clean customer communication;
- cold resumption, retry safety, and duplicate-trigger handling;
- deletion, restore, and non-resurrection behavior;
- customer-level cost, demanding-case tail cost, and latency.

Model-judged evaluations should use anchored rubrics and periodic human calibration. They supplement, but do not replace, deterministic assertions and sampled human review.

### Step 8: Independent cross-model review

The other model family reviews the exact diff in a clean or read-only context. Give it the work-item packet, controlling requirements, relevant ADRs, diff, and verification evidence - not the implementer's private chain of reasoning.

Require findings in a stable form:

```text
severity | file/location | requirement or invariant | evidence | impact | smallest safe correction
```

The reviewer should specifically look for:

- behavior that satisfies the happy path but violates the underlying intention;
- unhandled interruption, retry, concurrency, and partial-failure cases;
- missing authorization or ambiguous external effects;
- personal-data leakage, retention, deletion, backup, or non-resurrection failures;
- ungrounded or stale research behavior;
- tests that assert implementation details while missing user-visible behavior;
- unnecessary complexity or supplier lock-in;
- cost amplification, unbounded loops, and demanding-customer tails;
- inadequate observability or recovery evidence.

No finding is accepted because a second model stated it confidently. The implementer or technical owner must reproduce, reason from evidence, or tie it to a controlling requirement.

### Step 9: Adjudicate and correct

The original lead agent fixes accepted findings, adds regression evidence, and explains rejected findings briefly. Re-review only the corrected or disputed areas unless the change materially expanded.

Escalate unresolved high-severity disagreements to the technical owner. Do not create an endless agent debate.

### Step 10: Human and merge gates

Routine, well-tested changes may merge after required checks and review. Human approval is mandatory for:

- a canonical requirement or unresolved product decision;
- a new supplier, data category, processing location, or external recipient;
- access control, secrets, privacy, deletion, security, or legal-control changes;
- irreversible or lossy migrations;
- payment, customer messaging, application submission, or another external effect;
- a material architecture or operating-cost change;
- production deployment when rollback or observation is not yet proven.

### Step 11: Release and learn

Deploy through the chosen staged release mechanism. Verify health, user-visible behavior, cost attribution, and rollback readiness. Record incidents and escaped defects as new tests, evaluations, or concise engineering-policy rules - not as an ever-growing collection of chat instructions.

## 9. Risk-based workflow levels

### Routine

Use a cheap model or a strong model at lower effort, deterministic validation, and ordinary review. Examples include localized documentation, simple UI copy, generated fixtures, and mechanical refactors with complete tests.

### Substantial

Use one strong lead, a written plan, full relevant tests, Tuned evaluation slices, and independent cross-model review. Most new product features belong here.

### High-risk

Use a strong lead at high reasoning effort, approved plan, explicit rollback or recovery test, independent strong review, and human sign-off. Consider a second independent design proposal only if the decision is difficult to reverse and evidence cannot cheaply settle it.

Risk level is based on the change, not the number of lines.

## 10. Cost controls

The workflow should make intelligence available where it changes outcomes without turning every development action into a frontier-model task.

- Set a token or monetary budget and a maximum repair cycle for each work item.
- Use focused context packs rather than repeatedly loading every canonical document.
- Reuse deterministic scripts and saved evaluation cases instead of asking models to rediscover procedures.
- Send logs to a small analysis agent or subagent and return only the diagnosis and evidence to the lead context.
- Run broad cross-model reviews at meaningful boundaries, not after every minor edit.
- Do not pay two strong models to summarize the same repository or implement the same routine feature.
- Cache stable prompts and context when the chosen platform makes it economical, but never depend on a cache for correctness or resumption.
- Track human time and rework as costs; a cheap model that creates subtle cleanup work may be more expensive overall.

## 11. Metrics and routing feedback

Measure the engineering system by outcome, not by apparent agent activity. At minimum, track by model, task class, and component:

- first-pass acceptance and verification rate;
- defects found before merge and escaped after merge;
- valid versus false-positive review findings;
- rework cycles and human intervention minutes;
- elapsed lead time and blocked time;
- model, tool, and infrastructure cost per merged work item;
- canonical-requirement and evaluation coverage;
- rollback, incident, and recovery-test rates;
- frequency and cause of scope or authority escalation.

Change routing only from repeated evidence. Run a fixed representative benchmark when models, prompts, tools, or agent versions change. Promote a cheaper model after it meets the threshold on the task class; demote it when quality or human cleanup cost regresses.

## 12. Rollout sequence

### Phase 1: Manual two-agent workflow

Use Codex and Claude Code manually with a shared work-item template, separate branch ownership, deterministic verification, and cross-model review. This establishes real measurements before building orchestration.

### Phase 2: Automate the obvious mechanics

Automate packet validation, branch setup, formatting, tests, evaluation selection, report collection, and merge gates. Use cheap models only for bounded classification and structured transformations.

### Phase 3: Evidence-based model router

Add routing rules based on task risk, benchmark history, cost, and observed human rework. Keep an explicit override and escalation path.

### Phase 4: Selective parallelism

Only after the single-owner workflow is reliable, parallelize independent repository exploration, non-overlapping components, test generation, or log analysis. Preserve a single integration owner.

Do not begin by building a general multi-agent platform. The manual workflow and its metrics will reveal which orchestration is actually worth implementing.

## 13. Initial reusable artifacts to create

When implementation begins, create only the small set of artifacts that removes repeated work:

1. A supplier-neutral engineering policy and thin `AGENTS.md` and `CLAUDE.md` adapters.
2. A work-item template with `TUN-*`, ADR, risk, acceptance, and stop-condition fields.
3. A risk-classification and model-routing table with human override.
4. One local command for focused verification and one for the full merge gate.
5. A versioned Tuned evaluation corpus with deterministic and rubric-based scoring.
6. A reviewer output schema and finding-severity definitions.
7. A lightweight verification report attached to each pull request.
8. A small dashboard or report for quality, rework, human time, and AI cost.

Add skills, hooks, subagents, or a custom orchestrator only after a repeated workflow proves that the added mechanism saves time or improves measured quality.

## 14. Completion condition for the implementation system

The workflow is production-ready when a new engineer or fresh agent can take a representative work item from a clean checkout to a reviewable pull request; the required tests and Tuned evaluations run reproducibly; consequential decisions stop at the correct human gate; a different model family can independently find meaningful defects without editing the implementation; the task can resume without chat history; and quality, cost, rework, and release outcomes are observable.

The target is not autonomous coding. It is a compact engineering system in which strong agents can exercise judgment, cheaper models can reduce mechanical cost, deterministic evidence controls correctness, and humans retain product and risk authority.

## 15. Reference notes

This workflow intentionally uses product-neutral rules, but its proposed Codex usage is consistent with current official guidance: durable goals should define outcome, constraints, and verification; parallel coding work should use isolated checkouts; subagents are most useful for independent work and consume additional tokens; project instructions can be layered through `AGENTS.md`; and code review can run as a read-only, prioritized review of an exact diff.

- OpenAI, [Long-running work](https://learn.chatgpt.com/docs/long-running-work)
- OpenAI, [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- OpenAI, [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- OpenAI, [Code review](https://learn.chatgpt.com/docs/code-review)

Tool features and model names will change. Revalidate product-specific setup against current primary documentation when this workflow is implemented; preserve the operating principles even if the commands or vendors change.
