---
name: invariant-registry
description: 'Explicitly discover, define, review, and maintain project system invariants with traceable evidence and human approval. Use when asked to initialize an invariant registry, audit invariants, review candidates, or assess registry drift. Do not auto-trigger for ordinary coding or PR reviews.'
argument-hint: 'Project path and optional intent: discover, review, register, or maintain.'
---

# Invariant Registry

Manage **what must remain true** across changes to a software system. This is a **standalone, explicitly invoked** maintenance skill, not a mandatory pre-step for other engineering skills.

**Core rule:** observed behavior is not necessarily intended behavior, and neither is an accepted invariant. An agent may discover and propose; humans approve. A passing implementation-derived test is not an independent oracle.

## When to use

Invoke explicitly to bootstrap a project's registry, analyze candidate invariants, review proposed changes, or reconcile a registry with current requirements and evidence. Do not automatically run from `verified-dev`, `ship`, `continuous-review`, or ordinary implementation work. Do not modify production code or tests unless separately authorized.

## 1. Inspect and locate the source of truth

1. Read local `AGENTS.md`, existing invariant registries, architecture documents, ADRs, requirements, policy documents, relevant code, and tests. Follow repository conventions and any existing authoritative registry; do not create a parallel source of truth.
2. Identify owners and approval mechanisms, if documented. If an approval authority is unclear, mark it as unknown rather than making one up.
3. Record evidence with concrete file paths/links, relevant symbols or line ranges, and revision where possible. Distinguish requirements/decisions, architecture contracts, tests, runtime observations, and implementation inferences; note evidence gaps and contradictions.
4. Never claim that an observed implementation, passing test, or agent-generated explanation establishes the intended security or business contract.

## 2. Discover and classify

Look for durable, externally meaningful constraints: authorization, tenant isolation, data integrity, secrets, state transitions, idempotency, concurrency, and other consequential contracts. Ignore incidental implementation choices, aspirations, style rules, vague platitudes, and duplicates.

For each finding distinguish:

- **Candidate invariant:** a testable rule proposed from explicit requirements or inference, pending human approval.
- **Accepted invariant:** a rule explicitly approved according to the project's process, with evidence of that decision.
- **Potential defect / open question:** an observed condition or contradictory evidence that may violate a *proposed* expectation; do not quietly reframe it as a rule or silently repair it.

Do not assume that project-specific examples in this skill are facts about the target project.

## 3. Define a verifiable contract

Use [the invariant template](references/invariant-template.md) for the project's record. Each invariant should have:

- Stable, unique ID and concise title; lifecycle status (`Candidate`, `Accepted`, or `Deprecated`). Preserve IDs through revisions.
- Precise statement with quantifier/scope, preconditions, expected outcome, and important exceptions or temporal boundary.
- Rationale and risk (`Critical`, `High`, `Medium`, `Low`) with a short, grounded justification.
- Provenance: linked source evidence, its type, and any uncertainty or conflicting evidence.
- Proposed verification oracle/approach, test references when they actually exist, and uncovered paths or failure modes.
- Owner/approver and decision reference when known. Never fabricate approvals, evidence, tests, or execution results.

Prefer observable behavior over internal variables. Separate **safety** (a bad outcome must never happen) from **liveness** (a good outcome must eventually happen) when relevant. For time-sensitive claims, define exactly when the guarantee takes effect (e.g., permission revocation acknowledged before a *new* request begins). If the proposed contract cannot be tested or falsified, refine it or mark the gap.

## 4. Prioritize and review incrementally

Rank candidates primarily by potential security/customer impact, breadth of affected paths, irreversibility, and evidence of plausible failure; use likelihood and detectability as supporting factors. Do **not** rank only by file size, code churn, or raw test coverage. Explain high-risk prioritization rather than implying a precise quantitative score.

Present **the top 5–10 candidates per review batch**, including evidence, risk, ambiguity, and a proposed verification approach. Keep the complete deduplicated candidate backlog available in the project's draft location **only when writing there is authorized**; otherwise provide the remaining candidate list in the handoff. Never discard lower-ranked findings merely because they were not shown first.

For each candidate request a decision: **accept**, **revise**, **defer**, or **reject**. Do not treat silence, agent confidence, test success, or the act of running this skill as human approval. Do not block a review of the current batch on unrelated questions.

## 5. Register without moving the goalposts

Follow local conventions. If no registry exists, propose `docs/invariants/README.md` as an index and domain-focused Markdown files such as `authorization.md` and `data-integrity.md`; keep this skill's methods in the skills repository, but **project-specific invariant facts in the project repository**.

- New discoveries start as **Candidate**. Promote to **Accepted** only after an explicit human decision; record who/when/where if available.
- Changing, weakening, deleting, or deprecating **Accepted** constraints requires explicit independent human review; for security-critical constraints, flag the risk and require an identifiable approval record. The agent cannot approve its own proposal.
- Mark approved retirements as **Deprecated** with a rationale and superseding ID when applicable. Do not erase decision history or silently remove a test requirement.
- When updating a rule, inspect dependent tests, docs, entry points, and related constraints; propose follow-up work rather than silently editing implementation or tests.
- Keep stable IDs, links, and an index of states; prefer updating existing entries to introducing duplicate near-synonyms.

## 6. Maintain and report

In an explicit maintenance run, compare accepted contracts with new requirements and current evidence. Surface contradictions, unsupported claims, newly exposed execution paths, missing verification, and likely drift. A mismatch between code and a proposed rule is a finding to investigate, not license for an automatic fix. A mismatch against an **Accepted** rule is a possible violation requiring triage.

Report succinctly:

1. Registry location and evidence inspected.
2. Number of candidates/accepted/deprecated (where known), plus top 5–10 risk-ranked proposals and remaining backlog location.
3. Decisions required and uncertainties/contradictions.
4. Verification proposed versus **actually executed**, clearly distinguished.
5. Files changed, with approval evidence for any status/contract modifications.

For deeper guidance on review and verification choices see [review guidelines](references/review-guidelines.md). This skill does not replace independent acceptance testing, security review, policy owners, or a project's change-control process.
