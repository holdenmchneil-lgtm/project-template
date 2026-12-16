# AGENTS.md

This repository is designed for long-running coding-agent work. The goal is not
to maximize raw code output. The goal is to leave the repo in a state where the
next session can continue without guessing.

## New Project Setup

Applies when STACK.md does not exist. Skip it in the project-template folder.
Complete it before the Startup Workflow.

1. Ask me: "Which language should this project use: Node.js, Java, Python, or
   something else?" Also ask about the version, framework and build tool.
   Stop and wait for my answer. Never guess or pick a default.
2. If the folder already has code, say what you detect and ask me to confirm.
3. Check that the tools are installed. Ask before installing anything.
4. **Versioning & Release Policy** — Ask me to choose one:
   - **None** — No version tags, no releases. History by commit hash only.
   - **Manual** — I create tags/releases manually (`git tag`, `gh release create`).
   - **Conventional Commits + Release Please** — Automated via Google's Release Please; requires conventional commit messages on every PR.
   - **Semantic Release** — Fully automated via `semantic-release`; requires conventional commits and CI configuration.
   - **Changesets** — Contributors add change files per PR; `@changesets/cli` manages versions.
   - **Date-based on merge** — Lightweight workflow tags `vYYYY.MM.DD-<short-sha>` on every merge to `main`.
   - **PR-label bump** — Workflow reads `release: patch|minor|major` label on merged PR and increments accordingly.
   Stop and wait for my answer. Never guess or pick a default.
5. **Project License** — Ask me to choose a license for *my project* (the template itself remains MIT-licensed from WalkingLab; my project can use any license):
   - **MIT** — Permissive, same as template.
   - **Apache-2.0** — Permissive with patent grant.
   - **BSD-3-Clause** — Permissive, no endorsement.
   - **GPL-3.0** — Copyleft.
   - **LGPL-3.0** — Weak copyleft.
   - **MPL-2.0** — File-level copyleft.
   - **Unlicense** — Public domain dedication.
   - **Custom** — I'll provide my own LICENSE file.
   Stop and wait for my answer. Never guess or pick a default.
   If not "Custom", write the chosen license to `LICENSE` (replacing `harness-LICENSE` which documents the template's origin). If "Custom", keep `harness-LICENSE` and ask me to provide `LICENSE`.
6. Record my answers in STACK.md (including `versioning:` and `license:` fields).
7. Set INSTALL_CMD, VERIFY_CMD and START_CMD in init.sh for that stack, add
   its build folders to .gitignore, and update .github/workflows/verify.yml
   if it exists.
8. If versioning is not "None", add the chosen release workflow/config to
   `.github/workflows/` and document it in STACK.md.

## Startup Workflow

Before writing code:

1. Confirm the working directory with `pwd`.
2. Read `claude-progress.md` for the latest verified state and next step.
3. Read `feature_list.json` and choose the highest-priority unfinished feature.
4. Review recent commits with `git log --oneline -5`.
5. Run `./init.sh`.
6. Run the required smoke or end-to-end verification before starting new work.

If baseline verification is already failing, fix that first. Do not stack new
feature work on top of a broken starting state.

## Working Rules

- Work on one feature at a time.
- Do not mark a feature complete just because code was added.
- Keep changes within the selected feature scope unless a blocker forces a
  narrow supporting fix.
- Do not silently change verification rules during implementation.
- Prefer durable repo artifacts over chat summaries.

## Required Artifacts

- `feature_list.json`: source of truth for feature state
- `claude-progress.md`: session log and current verified status
- `init.sh`: standard startup and verification path
- `session-handoff.md`: optional compact handoff for larger sessions

## Definition Of Done

A feature is done only when all of the following are true:

- the target behavior is implemented
- the required verification actually ran
- evidence is recorded in `feature_list.json` or `claude-progress.md`
- the repository remains restartable from the standard startup path

## Milestone Handoff

At every milestone, update `session-handoff.md` so another agent can continue
from repo files alone. Read `session-handoff.md` at startup to understand the
current verified state, what changed, what is broken or unverified, the next
best step, and the commands to run.

## End Of Session

Before ending a session:

1. Update `claude-progress.md`.
2. Update `feature_list.json`.
3. Record any unresolved risk or blocker.
4. Commit with a descriptive message once the work is in a safe state.
5. Leave the repo clean enough for the next session to run `./init.sh`
   immediately.