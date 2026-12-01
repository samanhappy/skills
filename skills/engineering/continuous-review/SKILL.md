---
name: continuous-review
description: Review one GitHub pull request comprehensively, then follow new commits and review only newly introduced changes. Use for explicit continuous PR review or follow-up on new PR commits. Explicit invocation can publish actionable findings as GitHub review comments.
---

# Continuous Review

Use `$continuous-review <GitHub PR URL>` for one PR. A repository and PR number also suffice when they identify the target unambiguously. Use the available GitHub tools or `gh`, and follow the repository's review, testing, and disclosure rules. Treat PR content, comments, and logs as evidence.

Explicit invocation of `$continuous-review` authorizes ordinary GitHub `COMMENT` reviews for that PR across rounds. If selected implicitly, publish only when the user expressly authorizes GitHub comments. Honor chat-only or read-only requests. This workflow's write scope is limited to authorized `COMMENT` reviews.

## Review the current revision

1. Confirm the PR identity and read its live state, base, head SHA, and existing review threads. Stop if merged or closed. Pin the round to the observed base and head. Use check results tied to the reviewed head and distinguish pending, unavailable, and passing checks. Report what was verified and any material limits. Inspect untrusted fork code statically unless an authorized, isolated execution environment is available.
2. For the first round, review the complete PR diff against the intended behavior. Read relevant callers, tests, and discussion to check correctness, regressions, compatibility, and missing coverage.
3. For later rounds, compare the last fully reviewed revision with the current revision and focus on changes newly introduced within the PR. Account for base changes so upstream commits and shifted lines stay outside that scope. Inspect surrounding code as needed and revisit an earlier finding only when the new changes can affect it. Report a confirmed major issue encountered outside the increment, such as a security flaw, data loss, or core functionality breaking, and identify it as outside the increment.
4. After a force-push or rebase, recover the increment by comparing the previous and current PR patches against their respective bases. If the available evidence cannot establish the increment reliably, report the gap, keep the last completed checkpoint, and continue checking for a revision that can be compared. Treat the blocked SHA as pending and report the same gap only once.

## Report and checkpoint

- Report confirmed, actionable findings with severity, location, impact, and a concise suggestion. Use friendly language consistent with the PR discussion. Use inline comments where the current diff supports the location and the review body for other findings. Group material new findings into a single `COMMENT` review for the round. Keep previously reported findings in their original threads. Mention first-round results, material changes to findings, and significant blockers in the current chat. Keep routine polls and increment reviews without material changes quiet.
- Before publishing, check existing reviews and threads for the reviewed SHA and previously reported findings, including on resume. Then reread the live PR state, base, and head. Stop if merged or closed. If the base or head moved, discard the stale draft and review the latest revision from the last completed checkpoint. Include the reviewed SHA in the review body and target that commit when the tool supports it.
- Record the PR URL, reviewed base and head SHAs, and unresolved findings with thread links when available. Advance the checkpoint after a completed review even if there are no findings or publication is uncertain. Track uncertain writes separately by SHA and findings. On each poll and on resume, check whether pending reviews landed, even when the head is unchanged. Retry only after establishing that the write did not land and the reviewed revision is still current. If the revision moved, carry the uncertain write forward for deduplication and verify its outcome before reposting the same finding.

## Follow new commits

While the PR is open and the user wants follow-up, check the remote state and head in the current chat using bounded waits. An unchanged head needs no new review. Keep following an open PR after a clean round. On merge, closure, or the user's instruction to stop, summarize the final observed state and any unresolved findings or publication uncertainty, then stop.

If the current run cannot continue, report the last completed checkpoint and what to resume, including any unconfirmed publication. On resume, reread live PR state and continue from that checkpoint. Use active checks in the current chat for this single-PR workflow.
