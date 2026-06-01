# AGENTS.md

## Repository overview

This repository (`test4`) is a **placeholder**: it currently contains only `README.md` with the project title. There is no application source, dependency manifests, CI configuration, or runnable services yet.

When application code is added, update this file with service-specific run/lint/test instructions.

## Cursor Cloud specific instructions

### What is (and is not) in this repo

- **Present:** `README.md`, Git history on `main`.
- **Not present:** `package.json`, `pyproject.toml`, `go.mod`, `Dockerfile`, `docker-compose.yml`, `Makefile`, `.devcontainer/`, or pre-commit hooks.

### Services

| Service | Required | Notes |
|---------|----------|--------|
| *(none)* | — | No dev servers or databases are defined in this repository. |

### Environment verification (current state)

Until an app is added, “environment working” means:

1. **Git** — `git status`, `git pull origin main`, and `git push` succeed against `origin`.
2. **Toolchain on the VM** — Node.js (via nvm), npm, pnpm, and Python 3 are available for future scaffolding; no install step is required for this repo today.

### Lint / test / build / run

No scripts exist yet. Do not invent commands until the project adds a stack (for example npm, Python, or Go) and documents them in `README.md`.

### Adding a real application later

When code lands here, future agents should:

1. Add the appropriate lockfile and install command to the VM **update script** (via `SetupVmEnvironment`).
2. Document required services, env vars, and dev commands in this section.
3. Run lint, tests, and the dev server per `README.md` or package scripts.
