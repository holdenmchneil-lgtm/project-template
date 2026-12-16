# Project Template

## Summary

A reusable project template for long-running coding-agent work. Provides standardized workflows, artifacts, and conventions so that any coding agent (Codex, Claude Code, OpenHands, etc.) can pick up a project and continue without guessing. Based on the [learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) course materials by WalkingLab.

---

## What This Template Provides

### Agent Workflow Conventions (`AGENTS.md`)
- **New Project Setup** — Interactive stack selection (Node.js, Java, Python, or other) with version, framework, and build tool detection; records choices in `STACK.md` and configures `init.sh`, `.gitignore`, and CI accordingly.
- **Startup Workflow** — Standard 6-step session initialization: verify directory, read progress log, pick highest-priority feature, review recent commits, run `./init.sh`, run verification.
- **Working Rules** — Single-feature focus, evidence-based completion, scope discipline, durable artifacts over chat summaries.
- **Required Artifacts** — `feature_list.json` (source of truth), `claude-progress.md` (session log), `init.sh` (startup/verify), `session-handoff.md` (milestone handoff).
- **Definition of Done** — Behavior implemented, verification run with evidence recorded, repository restartable from standard path.
- **Milestone Handoff** — Update `session-handoff.md` at every milestone so another agent can continue from repo files alone.
- **End of Session** — Update progress log and feature list, record risks, commit cleanly, leave repo runnable.

### Standardized Artifacts
| File | Purpose |
|------|---------|
| `feature_list.json` | Feature registry with priority, status, verification steps, and evidence. Starts empty — each project adds its own features. |
| `claude-progress.md` | Agent-agnostic session progress log (filename is a historical convention). Records verified state, session goals, completed work, verification evidence, commits, risks, and next steps. |
| `init.sh` | Standard startup script. Runs `INSTALL_CMD`, `VERIFY_CMD`, and prints `START_CMD`. Projects replace the placeholder commands (`true`/`false`/`true`) with stack-specific ones. |
| `session-handoff.md` | Compact handoff template: verified state, changes, broken/unverified items, next best step, and commands. |
| `clean-state-checklist.md` | 6-item checklist to verify repo is ready for the next session. |
| `evaluator-rubric.md` | 6-category rubric (Correctness, Verification, Scope Discipline, Reliability, Maintainability, Handoff Readiness) with Accept/Revise/Block verdict. |
| `STACK.md` | *(Created during New Project Setup)* Records chosen language, version, framework, build tool, configured commands, **versioning policy, and project license**. |

### Configuration Files
- **`CLAUDE.md`** — Single line: `@AGENTS.md` (delegates to the shared instructions).
- **`.gitignore`** — Ignores `.env`, `.env.*`, `*.local.md`, `*.jsonl` by default; projects add stack-specific build folders during setup.
- **`.github/workflows/verify.yml`** — GitHub Actions workflow running on push to `main` and pull requests. Checks out code and runs `./init.sh`. Requires `contents: read` permission. Fails on purpose for unconfigured projects (since `VERIFY_CMD=(false)`).

### Versioning & Releases (Required Gate in New Project Setup)
This template **does not enforce a versioning scheme by default**. The `v0.1-prototype` tag/release on this repository was created manually as a one-time action.

**However, the New Project Setup now includes a required gate (step 3) that forces every new project to explicitly choose a Versioning & Release Policy before any feature work begins.** The agent will not proceed until you select one:

| Policy | Description | Automation Level |
|--------|-------------|------------------|
| **None** | No version tags, no releases. History by commit hash only. | Manual |
| **Manual** | You create tags/releases manually (`git tag`, `gh release create`). | Manual |
| **Conventional Commits + Release Please** | Automated via Google's Release Please; requires conventional commit messages on every PR. | Automated |
| **Semantic Release** | Fully automated via `semantic-release`; requires conventional commits and CI configuration. | Fully Automated |
| **Changesets** | Contributors add change files per PR; `@changesets/cli` manages versions. | Semi-Automated |
| **Date-based on merge** | Lightweight workflow tags `vYYYY.MM.DD-<short-sha>` on every merge to `main`. | Automated |
| **PR-label bump** | Workflow reads `release: patch|minor|major` label on merged PR and increments accordingly. | Semi-Automated |

**Recommendation for agent-driven projects**: **Date-based on merge** or **PR-label bump** — both keep history readable without requiring conventional commit discipline from the agent.

The chosen policy is recorded in `STACK.md` and the corresponding workflow/config is added to `.github/workflows/`.

### Project License (Required Gate in New Project Setup)
The template itself is **MIT-licensed** (from WalkingLab). The MIT License permits sublicensing, so **your project can use any license**. The New Project Setup includes a required gate (step 5) that forces you to explicitly choose:

| License | Type | Notes |
|---------|------|-------|
| **MIT** | Permissive | Same as template; simple and widely used. |
| **Apache-2.0** | Permissive | Includes patent grant; good for corporate use. |
| **BSD-3-Clause** | Permissive | No endorsement clause. |
| **GPL-3.0** | Copyleft | Requires derivatives to be GPL-licensed. |
| **LGPL-3.0** | Weak Copyleft | Allows linking from proprietary code. |
| **MPL-2.0** | File-level Copyleft | Middle ground between MIT and GPL. |
| **Unlicense** | Public Domain | Maximum freedom; no warranty. |
| **Custom** | You decide | You provide your own `LICENSE` file. |

**What happens**:
- If you choose a standard license, it's written to `LICENSE` (replacing `harness-LICENSE`).
- If you choose **Custom**, `harness-LICENSE` is kept (documenting template origin) and you provide `LICENSE`.
- The choice is recorded in `STACK.md` (`license:` field).

The WalkingLab MIT notice is preserved in `harness-LICENSE` (or in your `LICENSE` if you include it) per the template's license terms.

---

## Origin

This template is derived from the **English templates** in [`docs/en/resources/templates`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/docs/en/resources/templates) of the [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) repository (MIT License, copyright 2025 WalkingLab).

Modifications made to the original templates:
- `feature_list.json`: `"features"` set to empty array (projects add their own).
- `init.sh`: `INSTALL_CMD=(true)`, `VERIFY_CMD=(false)`, `START_CMD=(true)` with comment that each project must replace them.
- `AGENTS.md`: Added **Milestone Handoff** section (update `session-handoff.md` at every milestone) and **New Project Setup** section (interactive stack configuration).
- `CLAUDE.md`: Created with single line `@AGENTS.md`.
- `.gitignore`: Added standard ignores for local config and logs.
- `.github/workflows/verify.yml`: Created with CI that runs `./init.sh` on push/PR to `main`.
- `harness-LICENSE`: Copied from source repository LICENSE.

---

## Usage

### As a GitHub Template
Click **"Use this template"** on GitHub to create a new repository pre-populated with these files. The new repository will have its own independent history — the `v0.1-prototype` tag and release **do not transfer** (GitHub templates copy files only, not git history or tags).

### Manual Setup
```bash
git clone https://github.com/holdenmchneil-lgtm/project-template my-project
cd my-project
# Remove .git and re-init if you want a clean history
# rm -rf .git && git init
```

### First Session (New Project Setup)
When you open the project for the first time, the agent will:
1. Detect that `STACK.md` does not exist.
2. Ask you to choose a language (Node.js, Java, Python, or other), version, framework, and build tool.
3. **Ask you to choose a Versioning & Release Policy** (required gate):
   - **None** — No version tags, no releases.
   - **Manual** — You create tags/releases manually.
   - **Conventional Commits + Release Please** — Automated via Release Please; requires conventional commits.
   - **Semantic Release** — Fully automated via `semantic-release`.
   - **Changesets** — Contributors add change files per PR.
   - **Date-based on merge** — Tags `vYYYY.MM.DD-<short-sha>` on every merge to `main`.
   - **PR-label bump** — Workflow reads `release: patch|minor|major` label on merged PR.
4. **Ask you to choose a Project License** (required gate):
   - **MIT, Apache-2.0, BSD-3-Clause, GPL-3.0, LGPL-3.0, MPL-2.0, Unlicense** — Written to `LICENSE`.
   - **Custom** — `harness-LICENSE` kept; you provide `LICENSE`.
5. Record all answers in `STACK.md` (including `versioning:` and `license:` fields).
6. Configure `INSTALL_CMD`, `VERIFY_CMD`, `START_CMD` in `init.sh`.
7. Add stack-specific build folders to `.gitignore`.
8. Update `.github/workflows/verify.yml` if needed.
9. If versioning is not "None", add the chosen release workflow/config to `.github/workflows/` and document it in `STACK.md`.
10. Write chosen license to `LICENSE` (or keep `harness-LICENSE` + ask for custom `LICENSE`).

After setup, the standard **Startup Workflow** applies for every session.

---

## License

**Template origin**: MIT License — see `harness-LICENSE` for full text. Copyright (c) 2025 WalkingLab (original templates); modifications copyright their respective contributors.

**Your project**: Choose any license during New Project Setup (step 5). The MIT License permits sublicensing, so your project is not bound to MIT.