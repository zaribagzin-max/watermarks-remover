# Repository Instructions

## Project
This repository is a Python application for inspecting and cleaning AI provenance marks.

## Project structure
- Core service code: service/scripts/
- Tests: tests/
- Existing project skills: skills/
- Codex skills: .agents/skills/

## Development rules
- Preserve existing application behavior.
- Inspect implementation and tests before changing code.
- Keep changes focused and minimal.
- Prefer Python standard-library solutions for core scripts.
- Avoid unnecessary dependencies.
- Do not overwrite or delete user data.
- Never expose secrets, credentials, or API keys.

## Python and quality
- Support Python 3.10+.
- Add regression tests when changing behavior.
- Run tests with python3 -m pytest -q.
- Run Ruff using the existing repository configuration.
- Report exactly which checks were executed.

## Git workflow
- Work only in the explicitly selected branch.
- Do not modify main directly.
- Do not merge or force-push without explicit permission.
- Keep commits focused and explain their purpose.
