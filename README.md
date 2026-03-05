# Agent Benchmark Arena

An open-source benchmark framework that measures AI coding agents on *real* repo maintenance tasks — not synthetic benchmarks. Standardized tasks, reproducible results, public leaderboard.

## Why Not SWE-bench?

SWE-bench measures bug fixes. HumanEval measures code generation. But *nobody* measures the daily work that is 80% of what coding agents are actually used for:

- PR reviews
- Issue triage
- Test writing
- Doc updates
- Refactoring
- Feature additions

Agent Arena fills this gap.

## Usage

```bash
# Run a specific agent on the maintenance suite
arena run --agent claude-code --suite maintenance

# Run all agents on a specific category
arena run --suite test-writing --all-agents

# View the leaderboard
arena leaderboard
```

## Task Categories

| Category | Tasks | Description |
|----------|-------|-------------|
| Bug Fix | 20+ | Fix real bugs from real repos |
| Feature Add | 15+ | Add features based on issue descriptions |
| PR Review | 15+ | Review pull requests for quality |
| Test Writing | 20+ | Write tests for uncovered code |
| Doc Update | 15+ | Update outdated documentation |
| Refactoring | 15+ | Improve code quality without changing behavior |

## Leaderboard

Coming soon at [agent-arena.github.io](https://eduardpetraeus.github.io/agent-arena/)

## Contributing Tasks

Tasks are sourced from real repos (with permission). See [CONTRIBUTING.md](CONTRIBUTING.md) for how to submit tasks.

## Status

Early development. See [BRIEF.md](~/deep-research/active/agent-arena/BRIEF.md) for project plan.

## License

MIT
