# Testing

Automated tests live under `app/tests/`. They cover chat routing and tools, finance SQL validation, ingestion schemas and pipeline helpers, Vectorize tool wiring, and database setup DDL. Tests do not provision Cloudflare resources or call live gateways by default.

## Run the suite

From `app/`:

```sh
uv sync
uv run pytest
```

Quiet summary:

```sh
uv run pytest -q
```

Target one module:

```sh
uv run pytest tests/test_vectorize_tools.py -q
```

As of December 2026 the suite reports **82 passed, 1 skipped** on a clean `uv sync` (skipped case is environment-specific in the embedding benchmark test).

## Logfire during tests

Some chat tests exercise rate-limit retry helpers and may emit `LogfireNotConfiguredWarning` when Logfire is not configured. For local runs either configure `LOGFIRE_TOKEN` per [setup](./setup.md#logfire-setup) or disable instrumentation:

```sh
KIRANA_DISABLE_LOGFIRE=1 uv run pytest -q
```

## Smoke check without pytest

The project skeleton check from [AGENTS.md](../AGENTS.md) is still valid for a quick import/start path:

```sh
uv run python main.py
```

Stop the server after confirming it binds; full grocery answers still require setup and ingestion from [setup](./setup.md).

## What each test module focuses on

| Module | Covers |
|---|---|
| `test_chat_service.py` | Rate-limit retries, Gemini tool-name stats extraction |
| `test_chat_tools.py` | Tool registration and chat-adjacent helpers |
| `test_vectorize_tools.py` | Receipt/item vector tools, embedding cache keys, filters |
| `test_db_setup.py` | D1 DDL for receipts, items, splits, expense views |
| `test_ingestion_*.py` | Ingestion schemas, D1 writers, prompts, rate limit, sources |
| `test_items_vectorize.py` | Item-name Vectorize indexing helpers |
| `test_ingest_kb.py` | Splitwise CSV import |
| `test_embeddings.py` | Local embedding configuration |

Benchmark JSON under `benchmark-results/` and the harness in `app/utils/benchmarks/` are evaluation assets, not pytest fixtures. See [evaluation](./evaluation.md).