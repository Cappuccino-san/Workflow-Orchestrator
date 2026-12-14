# AI Workflow Orchestrator

[![CI](https://github.com/Cappuccino-san/Workflow-Orchestrator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Cappuccino-san/Workflow-Orchestrator/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Cappuccino-san/Workflow-Orchestrator)](https://github.com/Cappuccino-san/Workflow-Orchestrator/releases)
![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/fastapi-API-009688?logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/pydantic-v2-E92063?logo=pydantic&logoColor=white)
![Ruff](https://img.shields.io/badge/ruff-lint%20%26%20format-D7FF64?logo=ruff&logoColor=black)
![SQLite](https://img.shields.io/badge/sqlite-audit-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/docker-ready-2496ED?logo=docker&logoColor=white)
[![License](https://img.shields.io/github/license/Cappuccino-san/Workflow-Orchestrator?label=License&color=9e9e9e)](https://github.com/Cappuccino-san/Workflow-Orchestrator/blob/main/LICENSE)

Unified triage for **tickets, emails, and log alerts**: every incoming item is classified, prioritized by **deterministic business rules**, routed to the right team, and recorded in a full SQLite audit trail.

> Most AI demos stop at "the model answered." This orchestrator separates probabilistic classification from deterministic business rules, enforces a confidence gate for human-in-the-loop review, and logs every decision for full replayability.

## Key Systems & Features

- **Unified Ingestion**: Normalizes tickets, emails, and log alerts into a single Pydantic v2 schema.
- **Pluggable Classification**: Uses a LangChain LLM (`CLASSIFIER_MODE=llm`) or a zero-dependency deterministic fallback classifier (`CLASSIFIER_MODE=fallback`).
- **Deterministic Rules Engine**: Plain-Python rules assign `P1`–`P4` priority and owning queue—the LLM never decides priority.
- **Confidence Gate**: Routes low-confidence classifications to a human review queue instead of auto-executing actions.
- **Audit Trail**: Persists every item, classification, rule fired, action, and timestamp in SQLite for full replay and explainability.

## Quick Start / Installation

```bash
cd ai-workflow-orchestrator
pip install -e ".[dev]"
python -m workflow_orchestrator.cli data/sample_items.json
```

Run the FastAPI service:

```bash
uvicorn workflow_orchestrator.api:app --reload
# Open http://127.0.0.1:8000/docs
```

Run with Docker:

```bash
cd ai-workflow-orchestrator
docker build -t ai-workflow-orchestrator .
docker run -p 8000:8000 ai-workflow-orchestrator
```

## Verification / Testing

```bash
cd ai-workflow-orchestrator
ruff check .
ruff format --check .
pytest -q
```

## Latest Release Highlights (`v0.1.0`)

- Initial public release of `ai-workflow-orchestrator` (`v0.1.0`) with CLI (`triage-demo`), FastAPI service, deterministic rules engine, and SQLite audit log.
- Full GitHub Actions CI pipeline (`ruff` + `pytest` + CLI smoke test), Dependabot weekly updates, and automated release packaging.

## Roadmap

- Webhook and queue adapters (Slack, PagerDuty, Jira) beyond mocked actions.
- Expanded evaluation harness in `eval/` for regression testing prompt and rule changes.
- Configurable SLA timers and escalation policies per queue.
