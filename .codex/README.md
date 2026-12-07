# Codex Configuration

This directory contains configuration and documentation for OpenAI Codex.

## Current setup
- `config.toml` contains conservative agent settings.
- Repository-wide instructions are defined in the root `AGENTS.md`.
- Project maintenance workflow is documented in `.agents/skills/project-maintenance/SKILL.md`.

## Hooks
The existing `hooks/hooks.json` belongs to the Claude Code integration.
It must not be treated as a Codex hook configuration.

Do not connect or copy Claude Code hooks into Codex without verifying
compatibility with the installed Codex version and its official documentation.

## Rules and agents
Keep repository-wide instructions in `AGENTS.md`.
Add specialized agents or additional rules only when their format
and compatibility are verified.
