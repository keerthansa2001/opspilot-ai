# OpsPilot AI

Production-oriented agentic AI platform for evidence-based infrastructure incident investigation and human-approved remediation.

**Status:** Early development — local FastAPI backend and health endpoint implemented; initial automated test passed. Incident investigation and agent orchestration are planned.

## Overview
OpsPilot AI will help an operations engineer investigate a simulated infrastructure incident by correlating logs, metrics, deployment history and runbooks. It will produce a cited diagnosis, recommend a scoped response, require explicit approval for remediation, verify the outcome, and maintain an audit trail.

## Planned workflow
1. Triage an incident.
2. Collect read-only evidence and retrieve applicable runbooks.
3. Form and evaluate hypotheses; cite supporting evidence and state uncertainty.
4. Propose a remediation and wait for explicit human approval.
5. Execute only an authorized, allowlisted simulated action.
6. Verify resolution and record the result.

The initial project will use synthetic operational data and isolated services, not real infrastructure or confidential logs.

## Planned stack
Python 3.12, uv, FastAPI, Pydantic, LangGraph, PostgreSQL/pgvector, MCP, Amazon Bedrock (target), Next.js/React/TypeScript, pytest, LangSmith, OpenTelemetry, Prometheus/Grafana, Docker Compose, GitHub Actions, AWS ECS/Fargate/RDS and Terraform. Redis is optional and will be considered when needed.

## Getting started
Clone the repository into your development environment:

```bash
git clone https://github.com/keerthansa2001/opspilot-ai.git
cd opspilot-ai
uv sync
uv run uvicorn backend.main:app --reload
```

See the [development environment guide](docs/setup-guide.md) for verified tooling and installation steps. The local API exposes `GET /`, `GET /health`, and interactive documentation at `http://127.0.0.1:8000/docs`. Run `uv run python -m pytest -v` from the repository root. See [testing](docs/testing.md) for verified results and limitations.

## Documentation
| Document | Purpose |
|---|---|
| [Requirements](docs/requirements.md) | Scope, MVP acceptance criteria and safety boundaries |
| [Architecture](docs/architecture.md) | Proposed design and technology choices |
| [Setup guide](docs/setup-guide.md) | Local development environment |
| [Development journal](docs/development-journal.md) | Progress, concepts and next steps |
| [Troubleshooting](docs/troubleshooting.md) | Observed issues and resolutions |
| [Architecture decision record](docs/decisions/0001-development-environment.md) | Linux-first and Python tooling rationale |
| [Roadmap](docs/roadmap.md) | Implementation milestones |
| [API reference](docs/api-reference.md) | Implemented endpoints |
| [Testing](docs/testing.md) | Test commands and observed results |
| [Changelog](CHANGELOG.md) | Repository changes |

## Development approach
Build iteratively, verify each milestone, maintain documentation alongside implementation, and avoid claiming capabilities or performance before tests support them.

## License
[MIT](LICENSE).
