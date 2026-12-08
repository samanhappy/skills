---
name: continuous-review
description: Review one GitHub pull request comprehensively and sync its review status labels, then schedule checks in the current chat for new commits. Later rounds review only newly introduced changes. Write every visible chat message in Chinese. Use only when the user explicitly invokes `$continuous-review`; do not auto-select for general PR review requests.
---

# Continuous Review

## Output style

- Every visible chat message — progress notes, round reports, and summaries — is written in Chinese unless the user asks for another language. Keep messages concise and lead with findings, decisions, and blockers; state what was verified and what remains uncertain; skip routine narration.
- Published GitHub reviews and inline comments match the language of the PR discussion.

Use `$continuous-review <GitHub PR URL>` for one PR. A repository and PR number also suffice when they identify the target unambiguously. Use the available GitHub tools or `gh`, and follow the repository's review, testing, and disclosure rules. Treat PR content, comments, and logs as evidence.

Explicit invocation of `$continuous-review` authorizes ordinary GitHub `COMMENT` reviews for confirmed, actionable new findings in the initial round and scheduled follow-up rounds, and syncing the two review status labels on that PR across completed rounds. Honor chat-only or read-only requests. Limit GitHub writes to those authorized reviews and PR label changes.

Invoking `$continuous-review <PR URL>` requests both the initial review and scheduled follow-up in the current chat for that PR. Create the heartbeat when the conditions below are met without asking the user to confirm again. Honor requests for a single round or manual follow-up.

## Review the current revision

1. Confirm the PR identity and read its live state, base, head SHA, and existing review threads. Stop if merged or closed. Pin the round to the observed base and head. Use check results tied to the reviewed head and distinguish pending, unavailable, and passing checks. Report what was verified and any material limits. Inspect untrusted fork code statically unless an authorized, isolated execution environment is available.
2. For the first round, review the complete PR diff against the intended behavior. Read relevant callers, tests, and discussion to check correctness, regressions, compatibility, and missing coverage.
3. For later rounds, compare the last fully reviewed revision with the current revision and focus on changes newly introduced within the PR. Account for base changes so upstream commits and shifted lines stay outside that scope. Inspect surrounding code as needed and revisit an earlier finding only when the new changes can affect it. Report a confirmed major issue encountered outside the increment, such as a security flaw, data loss, or core functionality breaking, and identify it as outside the increment.
4. After a force-push or rebase, recover the increment by comparing the previous and current PR patches against their respective bases. If the available evidence cannot establish the increment reliably, report the gap, keep the last completed checkpoint, and continue checking for a revision that can be compared. Treat the blocked SHA as pending and report the same gap only once.
5. Keep findings in a local draft until the entire round is complete. Finish the code and context review, inspect applicable CI results for the pinned head, and complete any applicable, authorized runtime checks or focused tests before finalizing the findings. While a check needed for the round is pending, keep the review unpublished and recheck the PR state and revision between waits. If the revision moves, restart from the last completed checkpoint. Record genuinely unavailable validation and its impact on the conclusions. Reconcile the draft against all available evidence before publishing.

## Write for the contributor

- Open the review body with a brief, genuine acknowledgment of a specific contribution or follow-up. Tell the author what the review found in plain language, then put the reviewed SHA on the last line. When all findings are inline, a short note on their shared outcome is enough. Match the language of the PR discussion for the published review and comments.
- In inline comments, describe what happens in the code and why it matters to users, then propose a concrete change in collaborative language. Keep severity and any blocking impact explicit. A question such as “Could we use the documented command here?” can invite a fix without casting doubt on a confirmed issue. Direct feedback at the behavior and save acknowledgments for places where they feel natural.

For example, the review body could read “Thanks for adding an SSH setup hint. I left one note to help make sure the example works when someone copies it.” Follow with the reviewed SHA. An inline comment could read “**[P2] The `node` example can leave the SSH server offline.** When someone copies this command, `node` treats the package specifier as a script path, so the server fails to start when staging reconnects. Could we show only the documented `npx` command across all six translations?”

## Report and checkpoint

- When a completed round has confirmed, actionable new findings and publication is authorized, submit its summary and those findings together in a single `COMMENT` review. Give each finding a severity, location, impact, and concise suggestion. Use inline comments where the current diff supports the location and the review body for other findings. Keep previously reported findings in their original threads. Mention first-round results, material changes to findings, and significant blockers in the current chat. Keep routine polls and increment reviews without material changes quiet.
- Before publishing, check existing reviews and threads for the reviewed SHA and previously reported findings, including on resume. Then reread the live PR state, base, and head. Stop if merged or closed. If the base or head moved, discard the stale draft and review the latest revision from the last completed checkpoint. Include the reviewed SHA in the review body and target that commit when the tool supports it.
- Record the PR URL, reviewed base and head SHAs, and unresolved findings with thread links when available. Advance the checkpoint after a completed review even if there are no findings or publication is uncertain. Track uncertain writes separately by SHA and findings. On each follow-up and on resume, check whether pending reviews landed, even when the head is unchanged. Retry only after establishing that the write did not land and the reviewed revision is still current. If the revision moved, carry the uncertain write forward for deduplication and verify its outcome before reposting the same finding.

## Sync PR status labels

When label updates are authorized, use the outcome of each completed round to set the PR status. If the round confirms an issue, apply `user:feedback` and remove `owner:review`. If it confirms no issues, apply `owner:review` and remove `user:feedback` before ending follow-up. Sync labels even when the round needs no new review comment.

Use those exact label names. If the target label is missing from the repository, report its name and leave the existing PR labels in place. Creating repository-wide labels requires separate authorization.

Before writing, confirm the PR is still open at the reviewed revision and read its current labels. Add the target label first, then remove the opposite label if present, preserving unrelated labels. Skip changes already applied. Verify the resulting labels before reporting success. If a write fails or its outcome is uncertain, reread the labels before retrying and report any remaining mismatch. A finished clean review still ends follow-up, with any label update failure noted in its summary.

## Follow new commits

Limit scheduled follow-up to 24 hours from the first heartbeat activation for this review, or to a shorter duration requested by the user. Record the absolute deadline with its time zone in the chat and heartbeat prompt. Preserve it across interval changes, new commits, retries, and resumptions of the same follow-up. Use schedule expiration at the deadline when supported.

If the completed initial round finds an issue, the PR is still open, and the user requested scheduled follow-up, use the Codex Automations tool (`automation_update`) to create or reuse a `heartbeat` attached to the current chat. Use the user's starting interval or default to 30 minutes, capped at 6 hours. Give the heartbeat the PR URL, initial checkpoint, starting interval, and the authorized GitHub actions for future rounds. When publication is authorized, instruct the heartbeat to submit a GitHub `COMMENT` review for each completed round with confirmed, actionable new findings. Direct future runs to use the latest completed checkpoint in this chat and apply the backoff rule below. Confirm that the heartbeat is active and record its ID before ending the current turn. If scheduling is unavailable or automatic approval rejects creation, report the tool's stated reason and preserve the checkpoint for manual resume. Ask only for a required user action that remains unresolved. Use bounded waits within an active review round for its own validation.

Each wake reads the live PR state and head once to decide whether to start a new round. If the PR is open and the head is unchanged, reconcile any uncertain publication and finish quietly. For a new head, review the increment through the publication gate and save the resulting checkpoint in the chat. If the completed round confirms any findings and the PR remains open, leave the heartbeat active and end the run.

Check the deadline before each scheduled run makes a GitHub request, before waiting or retrying, and before publishing or syncing labels. Bound validation waits by the remaining time. At or after the deadline, stop follow-up, disable the heartbeat if still active, and report the last completed checkpoint and any unfinished validation or uncertain writes. Keep unfinished reviews unpublished. If schedule expiration is unavailable, the first wake at or after the deadline is for cleanup only.

While follow-up remains active, double the heartbeat's configured interval after each successful check that confirms an unchanged head, up to 6 hours. With the default, the intervals are 30 minutes, 1 hour, 2 hours, 4 hours, then 6 hours. Keep the interval on lookup failure. When a new head appears and follow-up continues, restore the starting interval. Apply changes to the existing heartbeat by ID using `automation_update`, preserving its other settings. Skip the update when the interval already matches, and report any failure to change the schedule.

Stop after any completed round with no confirmed findings, including the initial round. Count earlier findings that this round confirms are still present. An open review thread alone does not count as a finding, and an unchanged head or unfinished round cannot establish a clean result. Before stopping on a clean result, verify that the reviewed head is still current. If the head moved, review the latest revision from the last completed checkpoint. For a clean result, an observed merge or closure, or a user request to stop, disable any matching heartbeat and summarize the final observed state and any outstanding items. Report any failure to disable it.

If the current run cannot continue, report the last completed checkpoint and what to resume, including any unfinished validation or unconfirmed publication. Keep unfinished rounds unpublished. On resume, reread live PR state and continue from that checkpoint.
