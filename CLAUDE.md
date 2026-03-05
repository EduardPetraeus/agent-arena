# Agent Arena — Agent Rules

## Project Overview
Open-source benchmark framework for AI coding agents on real-world maintenance tasks.
Deep research project: `~/deep-research/active/agent-arena/BRIEF.md`

## Stack
- Python 3.12+
- Click (CLI)
- Docker (sandboxed task execution)
- GitHub Pages (leaderboard)

## Code Style
- `snake_case` for variables/functions/modules
- `kebab-case` for files/directories
- `PascalCase` for classes
- All code, comments, and docs in English

## Architecture
- `src/agent_arena/` — main package
  - `runner.py` — task execution engine
  - `evaluator.py` — output evaluation and scoring
  - `cli.py` — Click CLI entry point
  - `agents/` — agent adapters (claude-code, gpt, gemini, etc.)
  - `tasks/` — task definitions by category
- `suites/` — benchmark suites (YAML task manifests)
- `leaderboard/` — GitHub Pages site
- `tests/` — pytest test suite

## Development
```bash
pip install -e ".[dev]"
pytest
ruff check . && ruff format .
```
