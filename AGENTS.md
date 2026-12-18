# AGENTS.md

This repo holds personal Claude Code skills. There is no build or test step.

## Layout

- Each skill is a top-level directory containing a `SKILL.md`. The directory name is the skill name.
- `install.sh` symlinks every `*/SKILL.md` directory into `~/.claude/skills/`. Run it after adding a skill. It never overwrites an existing entry.
- Keep helper files a skill needs inside that skill's directory.

## Writing a skill

- Frontmatter `name` must match the directory name.
- `description` says what the skill does and when to use it ("Use when ..."). Claude picks skills from this text, so name the triggers explicitly.
- `allowed-tools` lists the narrowest set of tools the skill needs, space separated (e.g. `Bash(git fetch:*) Read`).
- Set `disable-model-invocation: true` for skills meant only as user slash commands, and add `argument-hint` when they take arguments.
- Write the body as numbered steps with the exact commands to run. Say when to stop and ask the user instead of guessing.
- A skill that runs state-changing git commands must state that invoking it authorizes those commands, list them, and forbid any others. The user's global instructions forbid such commands otherwise.

## Style

- No em dashes. Use commas, parentheses, or separate sentences.
- No colon before an explanation. Colons before a list or a quote are fine.
- Prefer subject-verb-object sentences and keep prose short.

## Checking changes

- Run `bash -n install.sh` after editing the script.
- Run `./install.sh` with `CLAUDE_SKILLS_DIR` pointed at a temp directory to confirm a new skill is linked.
- Do not commit. The user reviews the diff and commits.
