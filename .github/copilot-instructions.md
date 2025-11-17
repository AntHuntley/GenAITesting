<!--
Repository: GenAITesting
Purpose: Short, actionable guidance for AI coding agents working in this repo.
-->
# Copilot / AI Agent Instructions

- **Repo Snapshot**: This repository currently contains a single file: `README.md` with the content `# GenAITesting` and no visible source code, build scripts, or tests.

- **Primary goal for agents**: Explore the workspace, surface missing information, and *ask* the human owner for guidance before scaffolding new projects or making large structural changes.

- **Quick discovery checklist** (run before making edits):
  - Check current branch: `git branch --show-current` (default branch is `main`).
  - List top-level files: `ls -la` — note whether a `src/`, `pkg/`, or language-specific files exist.
  - Search for common entry points: `rg --hidden --glob '!node_modules' "package.json|pyproject.toml|setup.py|go.mod|Cargo.toml|Makefile|Dockerfile" || true`.

- **When you find nothing**: If no language files or build configs are present (as now), do NOT scaffold a full project without confirmation. Instead, create a short proposal comment listing options (which language/framework, layout, CI) and ask the repo owner which they prefer.

- **Editing guidance**:
  - Keep changes minimal and focused; avoid inventing conventions the repo owner didn’t request.
  - Reference `README.md` when summarizing repository intent for PR descriptions.
  - When creating new files, place them under logical folders (`src/`, `cmd/`, `tests/`) and include a brief README or header explaining purpose.

- **PR / commit conventions**:
  - Target branch: `main` (confirm with `git remote show origin` if uncertain).
  - Use concise commit messages describing the high-level change and rationale.

- **What to document in this file**: Only include patterns discoverable from the repo contents or from explicit owner instructions. If you need conventions (language, test runner, CI), propose options and ask.

- **Examples from this repo**:
  - `README.md` content: the repository contains only the header `# GenAITesting` — there are no source files to reference or infer architecture from.

- **If asked to implement features**:
  - First reply with an implementation plan (short TODO list) and ask for confirmation.
  - After approval, create minimal, runnable code plus a small test harness and update `README.md` with run/build instructions.

- **Safety / limits**:
  - Do not push large scaffolding or opinionated frameworks without explicit confirmation from the owner.
  - If external services or credentials are needed, stop and request access details; do not guess secrets or tokens.

If anything here is unclear or you want the file to include extra conventions (formatting, CI, language choices), tell me what to add and I will iterate.
