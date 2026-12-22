---
name: review-loop
description: Repeatedly clean up and review the current branch's changes until the PR review finds no critical or important issues. Each iteration runs /sanitize-comments and /pr-review-toolkit:review-pr simplify in subagents, then /pr-review-toolkit:review-pr all in a fresh subagent, and applies only the findings worth their complexity. Use when the user runs /review-loop, optionally with a reviewer model and an iteration cap, or when the user or the instructions an agent was given ask to review and fix the changes in a loop until the review is clean. Do not use for a single review pass, because each iteration launches three subagents.
argument-hint: [model] [max-iterations]
allowed-tools: Agent Read Edit Grep Glob Bash(git diff:*) Bash(git status:*)
---

# Review loop

Clean up, review, and fix the current changes in a loop. The goal is a PR that is correct and still simple. A fix that adds more complexity than the problem it solves is not worth applying.

Do not run git commands that change state, and do not commit. All edits stay in the working tree for the user to review.

## Inputs

- `$0` (optional): the model for the review subagent. One of `fable`, `opus`, `sonnet`, `haiku`. Default `fable`.
- `$1` (optional): the maximum number of iterations, a positive integer. Default `3`.

If either value is invalid, stop and ask the user. Do not guess.

## Steps

Run iterations `1..max`. Each iteration runs the steps below in order. Wait for each subagent to finish before starting the next one, because each edits or reads the same files.

1. **Sanitize comments.** Launch a subagent with `subagent_type: general-purpose` and no `model`, so it runs on this session's model. Prompt:

   > Run /sanitize-comments. Do not run git commands that change state. Report the comments you deleted or rewrote.

2. **Simplify.** Launch a new subagent with `subagent_type: general-purpose` and no `model`. Prompt:

   > Run /pr-review-toolkit:review-pr simplify. Do not run git commands that change state. Report the changes you made.

3. **Review.** Launch a new subagent with `subagent_type: general-purpose` and `model: <$0>`. Never continue a previous review subagent. The prompt is exactly the text below, with no other context:

   > /pr-review-toolkit:review-pr all

4. **Evaluate the findings.** Read every critical issue, important issue, and suggestion from the review. For each one, check the claim against the code, then decide:
   - **Apply** it when the problem is real and the fix is small and local.
   - **Reject** it when the claim is wrong, when the fix adds abstractions, options, defensive checks for impossible cases, or tests beyond what the change needs, or when the cost outweighs the benefit. Severity alone is not a reason to apply.

   Record each decision with a one-line reason. Keep the ledger of rejected findings across iterations, and reject a repeated finding again without re-evaluating it unless the code it points at changed.

5. **Apply** the accepted fixes with the Edit tool. Follow the user's comment and writing rules in any code you write.

6. **Decide whether to continue.** Stop when any of these holds:
   - The review in step 3 reported no critical and no important issues.
   - This was iteration `max`.
   - Step 5 applied no fix to a critical or important issue. A new review would report the same issues.

   Otherwise start the next iteration.

## Report

End with a short summary:

- For each iteration, the number of critical, important, and suggestion findings, then the applied and rejected findings as `file:line` with a few words each. Mention notable edits from the sanitize and simplify steps in one line.
- Why the loop stopped.
- Any critical or important issues still open, with the reason each was rejected.
- If the last iteration applied fixes, say that those fixes have not been reviewed.
- `git diff --stat` of the working tree.
