# AI Workflow Orchestrator

[![CI](https://github.com/Cappuccino-san/Workflow-Orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/Cappuccino-san/Workflow-Orchestrator/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/fastapi-API-009688?logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/langchain-LLM-1C3C3C?logo=langchain&logoColor=white)
![Pydantic](https://img.shields.io/badge/pydantic-v2-E92063?logo=pydantic&logoColor=white)
![SQLite](https://img.shields.io/badge/sqlite-audit-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/docker-ready-2496ED?logo=docker&logoColor=white)
<br>
[![License](https://img.shields.io/github/license/Cappuccino-san/Workflow-Orchestrator?label=License&color=9e9e9e)](https://github.com/Cappuccino-san/Workflow-Orchestrator/blob/main/LICENSE)
![Deterministic Rules](https://img.shields.io/badge/Triage-Deterministic_Rules_P1--P4-1B4F72)
![Confidence Gate](https://img.shields.io/badge/Gate-Human--in--the--Loop-1B4F72)

Unified triage for **tickets, emails, and log alerts**: every incoming item is
classified, prioritized by **deterministic business rules**, routed to the
right team, and recorded in a full audit trail.

> Most AI demos stop at "the model answered." This one shows the part real
> operations teams actually need: classification → rules → action → audit,
> with a human gate wherever the model isn't confident enough to act.

## What it does

1. **Ingest** — tickets, emails, and log alerts are normalized into one schema.
2. **Classify** — a LangChain LLM (or a deterministic fallback) returns a
   structured classification: category, urgency, sentiment, confidence.
3. **Prioritize** — a plain-Python rules engine assigns P1–P4 and picks the
   owning queue. The LLM never decides priority. Same input → same priority, every run.
4. **Gate** — confidence below threshold → human review queue instead of auto-routing.
5. **Act** — mocked, safe actions: route to queue, draft an acknowledgement.
6. **Audit** — every step is stored in SQLite: item, classification, rule fired,
   actions, timestamp. Any decision can be replayed and explained.

## Quick start (no API key needed)

```bash
pip install -e ".[dev]"
python -m workflow_orchestrator.cli data/sample_items.json
pytest -q
```

Run the API:

```bash
uvicorn workflow_orchestrator.api:app --reload
# then open http://127.0.0.1:8000/docs
```

Run with Docker:

```bash
docker build -t ai-workflow-orchestrator .
docker run -p 8000:8000 ai-workflow-orchestrator
```

To use the LLM classifier instead of the fallback, copy `.env.example` to
`.env`, set `CLASSIFIER_MODE=llm` and your `OPENAI_API_KEY`, and install the
LLM extra: `pip install -e ".[llm]"`.

## Sample output

```
T-1001     ticket  -> security           high      P1  queue=security          rule=high_urgency_security_or_outage  conf=0.88  [auto-routed]
L-2001     log     -> outage             critical  P1  queue=platform-oncall   rule=critical_urgency                  conf=0.88  [auto-routed]
T-1003     ticket  -> other              medium    P3  queue=general-triage    rule=default                           conf=0.40  [HUMAN REVIEW]
```

## Architecture

```
            ┌────────────┐   ┌──────────────┐   ┌─────────────┐
 WorkItem ─▶│ Classifier │──▶│ Rules engine │──▶│ Confidence  │
            │ LLM/rules  │   │ deterministic│   │ gate        │
            └────────────┘   └──────────────┘   └──────┬──────┘
                                                       │
                                        ┌──────────────▼──────────────┐
                                        │ Actions (mocked) + Audit log │
                                        └─────────────────────────────┘
```

| Module | Job |
|---|---|
| `schemas.py` | Pydantic models — the contract at every boundary |
| `ingest.py` | Load + normalize raw items into `WorkItem`s |
| `classify/` | LLM classifier (LangChain, structured output) + rules fallback |
| `rules/engine.py` | Ordered deterministic rules → priority, queue, rule fired |
| `orchestrator.py` | Wires the stages together, owns the run ID |
| `actions.py` | Mocked side effects (swap one function for a real integration) |
| `audit.py` | SQLite audit log (standard library only) |
| `api.py` | FastAPI: `/triage`, `/triage/batch`, `/audit`, `/health` |

See [DESIGN.md](DESIGN.md) for the design decisions and tradeoffs.

## Tech

Python · LangChain (structured outputs) · Pydantic · FastAPI · SQLite ·
pytest · Docker · GitHub Actions

## Roadmap

- [ ] Labeled eval set with category/priority accuracy scoring
- [ ] Streamlit dashboard for the review queue
- [ ] Duplicate detection via embeddings + vector DB
- [ ] Real integration behind `actions.py` (Jira / ServiceNow / Slack)

## Limitations

Actions are mocked by design — nothing here sends email or opens real
tickets. Sample data is synthetic. In production this would sit behind a
queue (e.g. SQS/Celery) with per-source ingestion connectors; see DESIGN.md.
