# Invariant Discovery and Review Guidelines

## Evidence is not approval

Use a clear distinction when gathering evidence:

| Evidence | What it supports | What it cannot prove alone |
| --- | --- | --- |
| Approved requirement, policy, or decision record | Intended contract within its stated scope | That the system implements it correctly |
| Architecture document / ADR | Design constraints and trade-offs at its revision | That the design is still current or verified |
| Existing acceptance test | Behavior the test expects | That expectation is independently approved |
| Code path / unit test | Current implementation or tested case | Intended policy, completeness, or correctness |
| Logs, bug report, or observed behavior | A potential counterexample or investigation lead | A general guarantee or an approved exception |

Check versions and conflicts. If requirements disagree with implementation, preserve both with source links, then ask for a decision. Never turn a discovered security gap into an accepted permissive policy.

## Candidate review rubric

For each proposed invariant, ask:

1. **Is it durable?** Would changing this behavior constitute a meaningful product, safety, data, or architectural contract change?
2. **Is it specific?** Are actors, operation, state, paths, timing, and exceptions defined enough to falsify it?
3. **Is it grounded?** Is it an explicit requirement, a plausible inference, or an observed behavior? What evidence is missing?
4. **Is it independent?** Could implementation and tests both be wrong in the same way? Is there an external acceptance oracle?
5. **Is it non-duplicative?** Does an existing rule subsume or conflict with it?
6. **Is the review proportional?** What is the plausible impact, exposure, reversibility, likelihood, and detection difficulty?

Prefer the 5–10 highest-risk *reviewable* candidates in the visible batch. Preserve remaining candidates in a deduplicated backlog when permitted. Keep unresolved findings separate from approved constraints. Never infer approval from a user approving the **workflow** rather than an individual rule.

## Select verification without overengineering

| Failure mode | Candidate verification |
| --- | --- |
| Clear business behavior | Table-driven unit tests and independent acceptance cases |
| Multiple ingress paths / integrations | Integration and end-to-end tests across entry points |
| Broad combinations of users, tools, policies | Property-based tests of a precisely stated property |
| Retry, concurrency, event ordering, revocation | Deterministic race/fault-injection tests; state model or model checking when warranted |
| Sensitive security boundary | Negative/abuse cases, policy review, independent security validation |

Verification should address the **risk and invariant**, not mechanically apply every technique. Model checking is optional and does not prove the real implementation correct unless model assumptions and correspondence are independently validated.

## Approval and lifecycle

- **Candidate:** discovery only. Allowed actions: draft, deduplicate, collect evidence, propose tests, request review.
- **Accepted:** approved authoritative contract. Record decision link, reviewer, scope, and approval date when available.
- **Deprecated:** retired contract with approved reason, date, and replacement if one exists.

Only a reviewer authorized by the project's process can approve status changes or weakening of an accepted contract. Explicitly flag high-risk or security-critical changes for independent review. Do not self-approve, delete history, bypass tests, or change implementation/test expectations solely to make a failing check pass.

## Sample concise handoff

```text
Registry: docs/invariants/ (proposed, not yet created)
Evidence inspected: [paths/links and revision]
Discovered: 24 candidate rules, 2 potential defects, 3 duplicates
Review batch: 7 highest-risk candidates; 17 queued for later
Accepted this run: 0 (approval pending)
Open decision: AUTH-001 authorization scope and revocation semantics
Verification: proposed only; no tests executed
```

Numbers and paths above are examples, not observations about a real project. If the repository cannot be written or approval is absent, deliver the draft in the response without pretending it was saved.
