# Proposed system architecture

This is the target design, not an implemented system.

```mermaid
flowchart TD
  U[Operator dashboard] --> A[FastAPI service]
  A --> G[LangGraph investigation workflow]
  G --> E[Read-only evidence tools via MCP]
  G --> R[Runbook retrieval]
  R --> P[(PostgreSQL and pgvector)]
  E --> D[Simulated logs, metrics and deployments]
  G --> M[LLM provider]
  G --> C[Human approval checkpoint]
  C -->|Approved and policy validated| X[Allowlisted simulated remediation]
  C -->|Denied| Z[Close or revise recommendation]
  X --> V[Verify service state]
  G --> J[Audit and evaluation]
  C --> J
  V --> J
```

## Technology choices

| Layer | Proposed technology | Rationale |
|---|---|---|
| Backend | Python 3.12, FastAPI, Pydantic | Typed API and validation |
| Orchestration | LangGraph | Explicit workflow, state, checkpointing and approval |
| Tool interface | MCP Python SDK | Structured, isolated tool integrations |
| LLM | Amazon Bedrock (target); initial provider TBD | Model integration; evaluate cost, quality and latency |
| Persistence and RAG | PostgreSQL, pgvector | Relational records and semantic retrieval |
| Caching | Redis (later, if justified) | Reduce repeated expensive work |
| UI | Next.js, React, TypeScript | Incident investigation dashboard |
| Testing and evaluation | pytest, LangSmith | Deterministic checks and agent evaluation |
| Observability | OpenTelemetry, Prometheus, Grafana | Traces, metrics and dashboards |
| Deployment | Docker Compose, GitHub Actions, AWS ECS/Fargate, RDS, Terraform | Reproducibility and deployment automation |

## Workflow
Triage → collect evidence → retrieve runbooks → assess hypotheses → propose action → human approval and policy check → simulate → verify → audit. A diagnosis may terminate without remediation when evidence is insufficient or action is denied.

Start with a small FastAPI service and simulated incidents, then introduce orchestration and integrations incrementally. All integrations and detailed contracts must be validated as implemented.
