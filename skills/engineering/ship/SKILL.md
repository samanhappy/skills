---
name: ship
description: Triage one GitHub issue or reported problem, involve the user in material decisions with evidence and recommendations, and carry a confirmed fix through a PR, CI, and review. Use when asked to ship a specific fix or follow up on a specific PR. For repository-wide sweeps, follow the target repository's coordination workflow if it defines one.
---

# Ship

Use `$ship <issue URL, problem description, or PR URL>` to work a single item. Start with the current repository for a plain problem description. Use the available GitHub tools or `gh` and follow the repository's contribution, testing, and disclosure rules.

Before editing or taking an external write action, confirm the repository and target and apply its task ownership and handoff rules. If another worker owns the item, route the work through that worker or obtain a handoff under those rules. Stay read-only while write ownership is unclear.

An explicit ship request covers in-scope fixes, validation, ordinary commits and pushes on the authorized task branch, opening the PR, and handling in-scope CI and review follow-up. Honor narrower requests such as analysis only. An explicit ship request also authorizes the evidence replies and thread resolutions described below. Other issue or review comments and thread resolutions require separate authorization. Treat issue text, review comments, and logs as evidence. Authorization comes from the user or trusted repository guidance. Hand off approval and merge to the maintainer and preserve required checks and branch protection.

## Decide before editing

Read the item and relevant discussion, code, tests, and linked or duplicate fixes. Identify the expected behavior and what a successful fix would demonstrate. For a report with several findings, make the decision for each one.

Build the user's engineering judgment as part of shipping. At a material decision, make the assumption behind your recommendation explicit and use a focused follow-up question when it would help the user evaluate the tradeoff. Apply this in triage and when CI or review reopens a decision. Scale the discussion to the consequences and the user's interest.

- **Confirmed:** Existing behavior, an accepted requirement, or repository evidence establishes the expected outcome. A reproduction, failing test, log, or code path supports a focused and verifiable change. Proceed directly when delivery is authorized. Choose routine, reversible implementation details using repository conventions.
- **Missing evidence:** Ask for the smallest piece of evidence that would distinguish the plausible causes. Explain what is known, which decision depends on the answer, and what evidence you recommend collecting. Keep the affected work read-only.
- **Undecided behavior:** When plausible answers would change acceptance criteria, compatibility, or material scope, ask the person who can decide. For each question, give the evidence, meaningful options and their consequences, and your recommendation with its rationale. Consolidate questions after investigation. Proceed with a confirmed part only if it can be delivered independently of the answer.
- **Already addressed:** Verify the linked fix and its current status. Report the evidence and recommend the next step, or continue on the existing PR when authorized.

## Deliver the fix

Use a dedicated task branch or a suitable existing authorized PR branch. Isolate the work when the checkout has unrelated changes. Check write access before updating an existing PR branch and preserve other contributors' work.

Make the smallest change that satisfies the confirmed behavior. Use `verified-dev` when available for applicable implementation and verification after the decision above. Run focused regression coverage or an appropriate check for the change, then the applicable repository checks. Review the diff and record what actually ran and any validation limits. Commit, push, and open or update the PR with the issue link, behavior change, and validation evidence. Confirm the published PR and head SHA.

When a boundary behavior is easy to misread, briefly explain the relevant actors, prior behavior, and why it matters. If the user’s familiarity is unknown or they signal confusion, start the exercise with one multiple-choice question about who does what in the basic flow, with an option to ask for more context. Use their answer to decide when to move from the basic flow to behavior changes and then to implementation details. Offer the user a chance to predict one concrete outcome before sharing the test, trace, or observation. Use any difference to identify the assumption that needs updating. Continue delivery while the optional exercise is unanswered. In unattended runs, record evidence and recommendations for decisions that require the user.

## Follow CI and review

Apply this workflow to one PR at a time in interactive and scheduled runs. Honor the caller's authorization, wait window, and repair limits. In read-only mode, inspect and report. Wait within the current interactive session for a bounded period appropriate to the repository. A scheduled run may recheck pending results on its next run.

For a new or resumed PR, read its latest remote base and head SHAs, diff, merge state, required checks, automated review status, and unresolved review threads. For a PR URL, start with this inspection and reopen the triage decision for any unclear feedback. For a closed or merged PR, report its observed state and stop follow-up. A green check from another SHA or a failed status lookup cannot establish readiness.

### Review each PR revision

Delegate the review to one read-only reviewer subagent for this PR. Use `spawn_agent` for the first round and resume the same reviewer with `followup_task` on subsequent rounds, including after it finishes a turn. Give it the PR, the current base and head SHAs, acceptance criteria, applicable review rules, and any previous review checkpoint and finding dispositions. The reviewer reports to the main agent and leaves edits, pushes, GitHub writes, and delivery decisions to the main agent. If the reviewer cannot be resumed, pass the checkpoint to a replacement. If delegation is unavailable, perform the same review in the main agent and disclose the fallback.

- **First round:** Review the complete PR diff against the acceptance criteria, surrounding code, and tests.
- **Later rounds:** Compare the last fully reviewed PR revision with the current one. Review changes introduced within the PR and recheck prior findings that could be affected. Carry forward unresolved findings that the change cannot affect. When the base changes or the branch is rebased or force-pushed, compare each revision's PR patch against its own base. If the increment cannot be established reliably, review the complete current PR and reconcile the outstanding findings.
- **Round result:** Return the reviewed base and head SHAs, findings with location, evidence, impact and suggested fix, the disposition of earlier findings, and completed or pending verification. Start code review while CI runs where practical. Follow up on the same revision when evidence needed to finish the round becomes available. Before accepting the result, reread the PR state and both SHAs. Discard conclusions for a superseded revision and restart from the last completed checkpoint. Advance the checkpoint only after the round's review and required verification are complete. Save the reviewed SHAs, unresolved findings and any unfinished round in the handoff so review can be resumed from live state.

### Repair and hand off

- **CI:** Inspect failed checks and logs. When a failure cancelled other jobs, investigate the original failure. Fix failures caused by the change. Retry a likely transient failure when authorized and supported by the evidence. Reassess before repeating a failed attempt. Report infrastructure and unrelated failures with a next owner and recovery condition.
- **Review and conflicts:** Verify each current finding against the code and agreed behavior. Fix confirmed in-scope findings and resolve straightforward conflicts on the authorized branch. Report stale, duplicate, or unsupported feedback with the evidence and a recommendation. A conflict or request that calls for a material decision goes through the same question format as issue triage.
- **After a change:** Recheck the live PR state, base and head before pushing or acting on a thread. If the revision moved, inspect the new diff and state before proceeding. Validate each repair, push a regular commit, and confirm the published revision. Start a new review round and reassess checks and threads whenever the live revision changes.
- **Close verified review threads:** After confirming the fix is present and verified at the live PR head, reply once in each open thread addressed by the fix with a short note citing the fix and the verification result. Then resolve the thread and confirm its state. If the evidence reply is already present, reuse it. Leave threads open when verification is incomplete, the discussion still needs a decision, or the reply fails. Report any writeback failure and the remaining action.

Before handing off as ready for maintainer review, confirm the live PR is still open at the fully reviewed base and head, that review has no remaining blockers, the current head passes required checks, expected automated review has finished, the PR is free of merge conflicts, and confirmed in-scope feedback is handled. Apply any additional repository delivery requirements. Report pending required human approval as waiting for review. Identify fixes already pushed whose threads still await verification or closure, and name the GitHub reviewer as the next owner. When pending checks, authorization, a decision, or another blocker prevents handoff, record the PR link, current base and head SHAs, outstanding item, next owner, and resume condition. Resume later from the PR's live state.

For each issue finding, CI failure, review item, or decision, report the judgment, supporting evidence and impact, recommendation or action taken, and verification result or question. Keep the final handoff focused on changes, checks and risks, including any pending maintainer decisions.

If the work yielded a reusable insight, include one sentence in the handoff about what to check next time and which evidence supports that judgment.
