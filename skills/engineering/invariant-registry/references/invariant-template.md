# Project Invariant Record Template

Use this template **in the target project**, not as a repository-wide collection of project facts in `samanhappy/skills`. Match the project's existing file format if one exists.

```markdown
## AUTH-001 — Protected tool invocation

- **Status:** Candidate
- **Risk:** Critical — unauthorized execution could cross a security boundary
- **Domain / owner:** Authorization / TBD
- **Statement:** For every user and invocation path, an operation requiring
  `tool:invoke` must not execute unless the effective authorization policy
  grants that operation at the time defined by the project's policy.
- **Scope:** Direct API, aggregated endpoints, internal forwarding, async jobs
- **Preconditions / exceptions:** Define service identities and explicit
  administrative overrides, if applicable; do not assume exemptions.
- **Temporal semantics:** TBD — clarify when policy changes take effect and
  how in-flight requests are treated.
- **Rationale / failure mode:** A missing check on any entry point could
  permit unauthorized tool execution or side effects.
- **Source evidence:** TBD — requirement or policy decision needed. Existing
  implementation/test behavior is not sufficient to approve this rule.
- **Conflicts / unknowns:** Clarify applicable policy, identity propagation,
  and any legitimate delegated authorization.
- **Verification oracle:** Independently approved permission matrix and
  denial requirements; test direct and indirect paths, including negative cases.
- **Linked tests / evidence:** None verified yet; do not invent paths.
- **Approval:** Not approved; reviewer, date, and decision link TBD
- **Supersedes / superseded by:** None
```

The example is **illustrative only**. It is not an assertion about MCPHub or any other project's approved contract. Keep exact statements as narrow as the available evidence supports.

## Required record practices

- Choose stable IDs within a documented namespace (`AUTH-001`, `DATA-002`, etc.); verify uniqueness before assigning new IDs.
- Express falsifiable outcomes. Avoid broad statements like “permissions must be secure.”
- Include a real citation to a requirement, approved policy, ADR, issue, test, or code location for each claimed source. Label inferences as inferences.
- Do not imply a test passed unless executed and observed. An intended verification strategy is not evidence of execution.
- Status transitions: `Candidate` → `Accepted` after explicit approval; `Accepted` → `Deprecated` after explicit independent approval, including reason and superseding ID when relevant.
- Maintain history using the repository's standard change tracking. Do not silently rewrite approval or remove contradictory evidence.
