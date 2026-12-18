---
name: sanitize-comments
description: Review every code comment added or changed in the current repo's diff against the comment and writing rules in the user's CLAUDE.md and the repo's own guidelines, then delete or tighten the ones that break them. Use when the user runs /sanitize-comments, optionally with a base ref, or asks to clean up the comments in their changes. Defaults to the fork point from the primary branch.
argument-hint: [base-ref]
allowed-tools: Bash(git diff:*) Bash(git ls-files:*) Bash(git merge-base:*) Bash(git symbolic-ref:*) Bash(git show-ref:*) Read Edit
---

# Sanitize comments

Check each comment touched by the current changes against the user's rules and fix the ones that break them.

Keep it simple. Prefer deleting a comment over rewriting it. Do not add new comments, change code, or touch comments outside the diff.

## Steps

1. **Load the rules.** The rules are the "Code comments" and "Writing style" sections of `~/.claude/CLAUDE.md`, plus any comment or style rules in the repo's `CLAUDE.md` or `AGENTS.md` (repo root and the directories of changed files). They are usually already in your context. Read a file only if its rules are not. Do not restate the rules to the user.

2. **Find the base.** Use `$0` when given. Otherwise find the primary branch:

   ```bash
   git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null
   git show-ref --verify --quiet refs/remotes/origin/main && echo main
   git show-ref --verify --quiet refs/remotes/origin/master && echo master
   ```

   `<primary>` is the branch named by `origin/HEAD` without the `origin/` prefix, else `main`, else `master`. If none exists, ask the user. Then take the fork point as `<base>`:

   ```bash
   git merge-base HEAD origin/<primary>
   ```

3. **Collect the changes.**

   ```bash
   git diff -U0 <base>
   git ls-files --others --exclude-standard
   ```

   The first command covers the branch's commits plus staged and unstaged changes. Treat untracked files from the second command as fully added and read them.

4. **Find touched comments.** A comment is touched when any of its lines is added or modified in the diff. This includes doc comments and docstrings. Ignore removed comments, generated files, and vendored code. If there are none, say so and stop.

5. **Review each one.** Read enough of the surrounding code to judge it. For each comment, pick one action:
   - **Keep** it if it follows every rule.
   - **Delete** it if the rules say it should not exist.
   - **Rewrite** it only when it states a real constraint but breaks a style rule. Make the smallest edit that fixes it.

   When unsure, delete.

6. **Apply the edits** with the Edit tool. Do not run any git command that changes state.

7. **Report** a short list of the deleted and rewritten comments as `file:line` with a few words on why. Do not list kept comments.
