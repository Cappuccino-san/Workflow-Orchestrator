# Contributing to Workflow-Orchestrator

Thank you for your interest in contributing!

## Development Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/Cappuccino-san/Workflow-Orchestrator.git
   cd Workflow-Orchestrator/ai-workflow-orchestrator
   ```
2. Create a virtual environment and install development dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -e ".[dev]"
   ```

## Branch & Commit Conventions

- Create short-lived branches off `main`:
  - `feat/<topic>` for new features
  - `fix/<topic>` for bug fixes
  - `docs/<topic>` for documentation updates
  - `chore/<topic>` for maintenance or CI changes
- Format commit messages using [Conventional Commits](https://www.conventionalcommits.org/):
  - `<type>(<scope>): <imperative summary>` (e.g., `feat(rules): add SLA escalation rule`)

## Verification

Before opening a pull request, ensure all checks pass locally:

```bash
cd ai-workflow-orchestrator
ruff check .
ruff format --check .
pytest -q
```

## Pull Request Process

1. Ensure your branch is up to date with `main`.
2. Fill out the Pull Request template completely.
3. Confirm all CI checks pass.
