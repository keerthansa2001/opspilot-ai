# Implementation roadmap

All software phases are planned unless marked complete through verified work.

| Phase | Deliverable | Status |
|---|---|---|
| 1 | Development environment, Git, minimal FastAPI service and tests | In progress |
| 2 | Synthetic incident dataset and typed data models | Planned |
| 3 | LangGraph investigation workflow, initial LLM integration and state | Planned |
| 4 | PostgreSQL/pgvector runbook retrieval with citations | Planned |
| 5 | MCP tool integration, durable approval and simulated remediation | Planned |
| 6 | Operations dashboard | Planned |
| 7 | Tests, agent evaluation, security controls and observability | Planned |
| 8 | Containerization, CI/CD, AWS deployment and infrastructure as code | Planned |

Testing and security begin with the first implementation, not only phase 7. Use small, demonstrable milestones; add Redis and other optional components only when their need is established.

## Phase 1 completion criteria
- [x] WSL2, Ubuntu, Linux Git, uv and Python 3.12 installed and verified.
- [x] VS Code connected to WSL and integrated terminal verified.
- [x] GitHub repository created.
- [x] Repository cloned locally.
- [x] Python project metadata and dependency lock initialized.
- [x] Minimal FastAPI endpoint implemented and initial test passed.
- [x] Application code pushed to GitHub.
- [x] Developer confirmed warning-free test rerun after migrating to httpx2.
- [ ] Docker development environment configured when needed.
