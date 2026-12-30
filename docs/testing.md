# Testing

Run from the repository root:

```bash
uv sync
uv run python -m pytest -v
```

## Current coverage
`tests/test_health.py` uses FastAPI TestClient to check that GET /health returns status 200 and the exact expected JSON. The test does not require a running Uvicorn process.

## Observed results (2026-12-30)
- Manual GET /health via curl and Swagger UI: successful, HTTP 200 observed.
- Initial pytest run: 1 passed, 1 Starlette deprecation warning, 0.37 seconds.
- The committed project uses httpx2 as a dev dependency to address the warning. The developer subsequently confirmed that the rerun completed without warnings.

A passing liveness test does not establish full application readiness, security, model quality or end-to-end incident investigation. Add tests as new behavior is built.
