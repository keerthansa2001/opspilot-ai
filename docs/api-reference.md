# API reference

Current implementation: commit 563f4fd. Base URL for local development: `http://127.0.0.1:8000`.

| Method | Route | Purpose |
|---|---|---|
| GET | / | Basic root response |
| GET | /health | Application liveness check |
| GET | /docs | Automatically generated Swagger UI |
| GET | /openapi.json | Machine-readable OpenAPI specification |

`GET /` returns `{"Hello":"World"}`.

`GET /health` returns HTTP 200 with:

```json
{"status":"healthy","service":"OpsPilot AI"}
```

The health check currently confirms only that the application can serve the request. It does not verify external dependencies, database connectivity, or AI readiness. Incident endpoints are planned.
