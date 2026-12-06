# Live SWOT backend

FastAPI, SQLAlchemy and PostgreSQL coordinate crawler and LLM adapters, competitor research, scheduled refresh, GitHub feature sync and costs. See [developer guide](../DEVELOPERS.md) for complete local setup, testing, configuration, deployment and troubleshooting.

From the repository root run `./setup.sh`, then `cd backend && .venv/bin/python -m uvicorn app.main:app --reload --reload-dir app`. Use Python 3.12 and the sibling scraper and LLM packages. Interactive API documentation: `http://localhost:8000/docs`; schema: `/openapi.json`; liveness: `/health`. Research is asynchronous; a successful individual run can precede comparison and cost updates.

Build with repository root context: `docker build -f Dockerfile -t live-swot-api .` (run at root). Configure Railway with the root Dockerfile and environment-specific database URL; never build with `backend/` alone as context. The startup command creates missing tables, not migrations.

Run offline tests from `backend/` with `DATABASE_URL=sqlite:///:memory: RUN_LIVE_PIPELINE_TEST=0 .venv/bin/python -m pytest tests/ -q`. Use a disposable PostgreSQL `_test` database for integration tests as described in the developer guide.

For GitHub App setup and manifest validation see [GitHub setup](docs/github-app-setup.md). For scraper/LLM contracts see [research pipeline](../docs/research-pipeline.md). The [main README](../README.md) covers the current product workflows and NFR evidence.

## API layer

The API layer is the only part of the backend the frontend talks to. It validates requests, reads data through the repository, starts background research, and converts database rows into the JSON the frontend expects.

| File | Responsibility |
| --- | --- |
| `app/main.py` | Creates the app: Swagger metadata (`API_DESCRIPTION`, `OPENAPI_TAGS`), CORS, error handlers, routers and background workers. |
| `app/api/routes/` | One router per area: `competitors`, `runs`, `swot`, `company`, `github`, `settings`. Routes stay thin: validate input, call the repository or orchestrator, return a serializer result. |
| `app/api/schemas.py` | Pydantic request and response models. These define the API contract and the Swagger schemas. |
| `app/api/serializers.py` | Converts SQLAlchemy rows and stored analysis JSON into response models. Logic for derived data (score charts, conflicting data, "since last run" changes) lives here, not in routes. |
| `app/api/errors.py` | Maps exceptions to HTTP errors so routes never build error responses by hand. |
| `app/db/repository.py` | All database reads and writes. Routes call `repo.*` functions instead of writing queries. |
| `app/services/orchestrator.py` | Runs research in the background (crawl, analyze, save, compare). Routes only queue it. |

### Conventions

- **camelCase JSON.** Response and request models extend `ApiModel`, which converts `snake_case` Python fields to camelCase (`last_researched_at` becomes `lastResearchedAt`). Keep frontend types in `frontend/lib/api/types.ts` in sync with `schemas.py`.
- **String IDs** in responses (`"id": "12"`), even though the database uses integers. Path parameters are integers validated with `ge=1`.
- **One error shape.** Every error is `{"detail": "<message>"}`. Raise an exception and let `errors.py` choose the status:

  | Raise | Status |
  | --- | --- |
  | `repo.NotFoundError` | 404 |
  | `repo.DuplicateCompetitorError`, `ConflictError`, `ResearchAlreadyActiveError` | 409 |
  | invalid request body or query (automatic) | 422 |
  | any unexpected exception | 500 with `"Internal server error."`, details logged only |

- **Long work runs in the background.** An endpoint that starts research returns right away (201 or 202) after queuing the run; the frontend polls `GET /runs` or the competitor profile for status. Never call the crawler or LLM inside a request.
- **Never leak internals.** Run errors shown to users go through `serializers.safe_run_error`. Treat links from crawled or LLM content as untrusted: conflicting-data links are only returned if they are `http(s)`.
- **Protected writes** (GitHub, settings, cancellation) use a FastAPI dependency that checks a server-side token, for example `require_settings_admin` in `routes/settings.py`.

### How to add an endpoint

`GET /competitors/{competitor_id}/changes` is a small, complete example to copy.

1. **Schema.** Add the response model to `schemas.py`, extending `ApiModel`. Use `X | None` for values that can be missing and give lists a default of `[]`.
2. **Serializer.** If the response needs more than copying columns, write a function in `serializers.py` that takes ORM objects and returns the model. Keep it free of database queries so it is easy to test.
3. **Route.** Add it to the matching router in `app/api/routes/`. Set `response_model`, `summary=`, a docstring (it becomes the Swagger description), `responses=` for documented errors (e.g. `{404: {"model": ErrorResponse}}`), and `description=` on `Path` or `Query` parameters. Get the session with `db: Session = Depends(get_db)`. A new router also needs `app.include_router(...)` and a tag in `OPENAPI_TAGS` in `main.py`.
4. **Frontend contract.** Add the matching TypeScript type to `frontend/lib/api/types.ts` and a client function in `frontend/lib/api/`, including a mock-mode response.
5. **Tests.** In `tests/test_api.py`, the `client` and `store` fixtures replace the repository with an in-memory `FakeStore`, so tests need no database and never call a real crawler or LLM. Cover the happy path, the empty or missing-data case, and each error status. If your endpoint is part of a core workflow, add it to `tests/test_openapi.py`, which checks that it has a summary and description.
6. **Check Swagger.** Run the server and open `http://localhost:8000/docs` to confirm the endpoint, its description and its response schema look right.

Run `.venv/bin/python -m pytest tests/test_api.py tests/test_openapi.py -q` before opening a PR.
