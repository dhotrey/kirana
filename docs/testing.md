# Testing

Kirana uses `pytest` from the `app/` virtual environment. Tests focus on deterministic pieces—SQL validation, ingestion parsers, embedding helpers, and chat service behavior—without requiring a live Cloudflare stack for most cases.

## Run tests

From `app/`:

```sh
uv sync
uv run pytest
```

Narrow runs:

```sh
uv run pytest tests/test_chat_tools.py -q
uv run pytest tests/test_ingestion_schemas.py -q
```

As of January 2026 the suite reports **82 passed, 1 skipped** on a clean checkout after `uv sync`.

## Layout

| Module | Covers |
|---|---|
| `tests/test_chat_service.py` | Conversation metadata, message serialization, rate-limit helpers. |
| `tests/test_chat_tools.py` | Finance SQL validation, tool JSON shape, vector tool wiring. |
| `tests/test_db_setup.py` | D1 DDL and expense views from `utils/db/db_setup.py`. |
| `tests/test_embeddings.py`, `tests/test_embedding_benchmark.py` | Local Qwen embedder behavior and dimensions. |
| `tests/test_ingest_kb.py` | Splitwise CSV import parsing. |
| `tests/test_ingestion_*.py` | Receipt pipeline units: schemas, prompts, rate limits, D1 writers, sources, observability. |
| `tests/test_items_vectorize.py`, `tests/test_setup_vectorize.py`, `tests/test_vectorize_tools.py` | Item/receipt Vectorize index helpers and chat search tools. |

Fixtures under `app/tests/fixtures/` hold sample receipt JSON used by ingestion and chat tests. They are safe to commit; real `knowledge-base/` assets stay local.

## What tests do not cover

- End-to-end flows against live D1, Vectorize, Tigris, or AI Gateway (use setup + ingestion + manual chat, or `bench.py` against a running server).
- UI behavior in `app/index.html` (no browser automation in this repo).

For evaluation harness usage against the HTTP API, see [evaluation](./evaluation.md) and [app/utils/benchmarks/README.md](../app/utils/benchmarks/README.md).