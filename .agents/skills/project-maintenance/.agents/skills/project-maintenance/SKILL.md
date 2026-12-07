---
name: project-maintenance
description: Safely maintain this Python repository, inspect its architecture, make focused changes, and verify them with tests and lint.
---

# Project Maintenance

## Before making changes
- Read the root AGENTS.md.
- Read CONTRIBUTING.md and relevant project documentation.
- Inspect existing implementation and tests before editing.
- Check existing skills before creating new workflows.

## Development rules
- Keep changes focused and minimal.
- Preserve existing application behavior.
- Prefer standard-library solutions for core scripts.
- Avoid unnecessary dependencies.
- Do not expose secrets or overwrite user data.
- Add regression tests for behavior changes.

## Verification
- Run relevant tests using `python3 -m pytest -q`.
- Run Ruff using the repository configuration.
- Report exactly which checks were executed.
- Never claim a test passed unless it was actually run.
