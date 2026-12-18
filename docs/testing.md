# Testing

Kirana uses `pytest` for automated checks under `app/tests/`. Tests cover ingestion helpers, finance SQL validation, Vectorize tool wiring, chat service behavior, and database setup SQL without requiring a running FastAPI server or live Cloudflare credentials for most cases.

## Run tests

From `app/`:

```sh
uv sync
uv run pytest
```

Narrow runs:

```sh
uv run pytest tests/test_chat_service.py -q
uv run pytest tests/test_ingestion_d1.py -q
```

Recent full-suite expectation: **82 passed, 1 skipped** (skipped case is environment-dependent).

## What is not covered by pytest

- End-to-end chat against Cloudflare D1, Vectorize, and AI Gateway (use a running `uv run python main.py` and [evaluation](./evaluation.md) benchmarks).
- Receipt or item ingestion against live APIs (use [ingestion](./ingestion.md) dry-run and single-image flags first).

## Smoke check after doc or config changes

For a minimal application import and lifespan path without live backends:

```sh
cd app
KIRANA_DISABLE_LOGFIRE=1 uv run python -c "import main"
```

Starting `uv run python main.py` still requires valid `.env` and remote resources for meaningful grocery QA answers; see [setup](./setup.md).