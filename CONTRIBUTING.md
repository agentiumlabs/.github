# Contributing to Agentium

Thank you for your interest in contributing! We welcome contributions to all public repositories.

## Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/my-feature`
3. Make your changes
4. Run tests: `npm test` (TypeScript) or `pytest` (Python)
5. Commit using conventional commits: `feat(sdk): add streaming support`
6. Push and open a Pull Request

## Commit Convention

We use [Conventional Commits](https://www.conventionalcommits.org/):

| Type | Description |
|------|-------------|
| `feat(scope)` | New feature |
| `fix(scope)` | Bug fix |
| `docs` | Documentation only |
| `chore` | Maintenance |
| `test` | Tests only |
| `refactor` | Code restructuring |

Scopes: `sdk`, `cli`, `docs`, `api`, `billing`, `trust`

## Code Style

- **TypeScript**: Biome for linting and formatting
- **Python**: Ruff for linting and formatting
- **Commits**: Conventional commits format
- **PRs**: Use the PR template

## Terminology

Please use these terms consistently:

| Use | Don't use |
|-----|-----------|
| Infrastructure exchange | Marketplace |
| Layers | Pillars |
| Billing | Settlement (in UI) |
| Compute units | Tokens (billing context) |
| Lean founding team | Solo founder |

## Questions?

- Join our [Discord](https://discord.gg/agentium)
- Email: labs@agentium.space
