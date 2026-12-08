---
name: human-understanding
description: Preserve and compound human understanding in AI-assisted engineering. Use when explicitly consolidating knowledge, assessing understanding, identifying intellectual debt, or preparing an understanding-focused handoff for a consequential technical decision or architectural change. Do not trigger for routine result-only requests. Write visible chat messages in Chinese unless the user requests another language.
---

# Human Understanding

Treat human understanding as an outcome distinct from task delivery. Completing a task, reading an explanation, and approving a PR do not establish understanding.

## Identify what matters

Start from the actual work, current source evidence, and the user's goal. Reuse existing knowledge records when available. Select only topics with meaningful decision impact, security or operational consequences, lasting relevance, transferability, or an important knowledge gap. Propose a target level:

- L0 — Delegation: no dedicated learning needed.
- L1 — Awareness: know what changed, why it matters, and when to revisit it.
- L2 — Comprehension: explain the conceptual model, rationale, constraints, and important failure modes.
- L3 — Mastery: independently reason about unfamiliar scenarios, defend trade-offs, and diagnose failures within the stated scope.

Choose depth based on consequences and lasting value, not code size. Do not interrupt routine work or impose universal learning gates. A target is not an achieved level.

## Establish understanding

Inspect relevant evidence before teaching. Start with the essential model in plain language: what it does, how the actors interact, why the approach was chosen, and what must remain true. Distinguish observed facts, assumptions, decisions, and open questions. Add concrete examples, trade-offs, and failure modes progressively, only as useful.

Use `learn-through-coding` when available for interactive learning, predictions, or deeper reasoning; otherwise follow the same lightweight approach. Use `explain-diff-html` when available and a rich code-change walkthrough is requested. Neither is a required dependency.

Lead with the key insight and keep visible messages brief. Do not turn a handoff into an unsolicited lesson or quiz.

## Assess without pretending

Track the target and demonstrated level separately. Use these assessment states:

- Not assessed: no human evidence yet.
- Self-reported: the user explicitly reports understanding; no independent demonstration is implied.
- Demonstrated: the user's own explanation, prediction, comparison, or diagnosis supports a specific level within a stated scope.
- Stale: a material change invalidates or calls into question previous evidence.

When useful, invite one focused, optional check using a concrete scenario. For L2, ask for the rationale or a boundary condition; for L3, use a novel scenario or failure and look for independent reasoning. Compare the response with source evidence; explain any mismatch and preserve remaining gaps. Do not supply the answer before a prediction intended as a check. Stop when the user declines or the goal is met. Never infer demonstrated understanding from silence, reading, correct AI-generated answers, or task approval. In unattended work, leave assessment pending unless existing human evidence supports it.

## Consolidate and maintain

Use [the understanding record template](references/understanding-record.md) for durable topics. Organize by knowledge topic rather than individual issue or task. Find and update an existing record instead of creating duplicates. Link canonical documentation, ADRs, source revisions, and relevant verification rather than copying them. Keep the record compact and distinguish the knowledge itself from evidence of the user's understanding.

Store records only in an authorized project or personal knowledge location, following its local conventions. If none is established, provide a proposed record instead. Do not place private project details or personal assessment records in a public skill repository or publish them without authorization.

Reassess when relevant contracts, assumptions, architecture, or evidence materially change; mark affected assessments stale and explain why. Retain unaffected knowledge and prior evidence. Do not mark records stale solely because a new commit exists.

## Handoff

Report the key mental model, target and current assessment, remaining gaps, and the proposed or saved record location. If learning is deferred, make the next useful step clear. Keep this distinct from engineering verification, required approvals, security review, and delivery status; the skill neither replaces those safeguards nor creates a new mandatory gate.
