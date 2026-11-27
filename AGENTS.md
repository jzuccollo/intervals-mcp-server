# Contributor Guide

This project is a Python 3.12 backend service built with FastMCP and httpx. All source code lives under `src/intervals_mcp_server` and tests live under `tests`.

## Development Environment
- Use [uv](https://github.com/astral-sh/uv) to create and manage the virtual environment.
  - `uv venv --python 3.12`
  - `source .venv/bin/activate`
- Sync dependencies including dev extras with `uv sync --all-extras`.
- When editing or running the server manually use `mcp run src/intervals_mcp_server/server.py`.

## Testing Instructions
- Run unit tests with `pytest` from the repository root.
- Ensure linting passes with `ruff .` (no configuration file means default rules).
- Run static type checks using `mypy src tests`.
- All three steps (`ruff`, `mypy`, and `pytest`) should succeed before committing.

## PR Instructions
- Use concise commit messages.
- Title pull requests using the format `[intervals-mcp-server] <brief description>`.
- Describe any manual testing steps performed and mention whether `pytest`, `ruff`, and `mypy` passed.

There is currently no frontend code in this repository. If a frontend is added in the future (for example with React or another framework), document how to run and test it within this file.

## Fork conventions

- **Downstream consumer (`~/code/coach-copilot`):** `coach-copilot` runs this server as an editable MCP install (`--with-editable`), with no version pinning. Any rename, removal, or signature change to an `@mcp.tool()` immediately affects `coach-copilot` — check and update its `.agents/skills/` call sites and permissions whenever the tool surface changes.
- **Merging upstream (`mvilanova/intervals-mcp-server`):** When upstream and this fork introduce overlapping or duplicate features, consolidate toward upstream's implementation rather than carrying both, keeping fork-specific behaviour only where dropping it would lose capability. Confirm before deleting existing fork code or tests.
- **Active refactors elsewhere:** When the user is refactoring a downstream consumer repo separately, do not run sweeping greps or edits over that other working tree.

