# Testing

Kirana uses [pytest](https://docs.pytest.org/) from `app/`. Tests are wired through `app/pyproject.toml` (`pythonpath = ["."]`), so imports match runtime modules such as `chat.service` and `ingestion.pipeline`.

## Run the suite

From `app/`:

```sh
uv sync
uv run pytest
```

Useful variants:

```sh
uv run pytest -q                              # quiet summary
uv run pytest app/tests/test_chat_tools.py    # single module (path relative to app/)
uv run pytest -k validate_finance_sql         # keyword filter
```

As of Dec 2026 the suite reports **82 passed, 1 skipped** on a clean checkout. The skipped case is the optional local embedding benchmark in `test_embedding_benchmark.py` (skipped when benchmark images are missing or `KIRANA_RUN_EMBEDDING_BENCHMARK` is unset).

## What is covered (by area)

| Area | Module(s) | Focus |
|---|---|---|
| Chat graph helpers | `tests/test_chat_service.py` | Tool-name extraction for LangGraph and Gemini paths, 429 detection, rate-limit retry backoff |
| Finance SQL tool | `tests/test_chat_tools.py` | `validate_finance_sql` allowlists, receipt vs Splitwise join rejection, D1 response shaping |
| D1 setup / views | `tests/test_db_setup.py` | Splitwise expense view columns, Cloudflare D1 JSON envelopes |
| Embeddings | `tests/test_embeddings.py` | Image resize rules for query-time and ingest embeddings |
| Splitwise import | `tests/test_ingest_kb.py` | Cent conversion, batched inserts, D1 variable limits |
| Ingestion core | `tests/test_ingestion_*.py` | Canonical logs, D1 SQL builders, Gemini prompt construction, rate limiter, schemas, disk/upload sources |
| Vectorize tools | `tests/test_vectorize_tools.py` | Embedding cache keys, receipt/item search tool contracts |
| Item vectors CLI | `tests/test_items_vectorize.py`, `tests/test_setup_vectorize.py` | Index metadata and load path |
| Observability | `tests/test_ingestion_observability.py` | Logfire disabled when `KIRANA_DISABLE_LOGFIRE` is set |

Tests intentionally mock Cloudflare, gateway, and heavy model calls. They do **not** require provisioned D1, Vectorize, or live API keys for the default run.

## Optional embedding benchmark

`tests/test_embedding_benchmark.py` loads real images from `app/utils/benchmarks/test-images/` and times local `Qwen3-VL` encoding. Enable with:

```sh
KIRANA_RUN_EMBEDDING_BENCHMARK=1 uv run pytest tests/test_embedding_benchmark.py
```

Use this for local performance checks only; it is not part of the routine CI-style gate.

## After code changes

Per [AGENTS.md](../AGENTS.md):

- Prefer the narrowest check: unit tests for the touched module, or `uv run python main.py` for app wiring smoke tests when no test exists yet.
- When adding finance validation, ingestion schema rules, or tool contracts, extend the matching `app/tests/test_*.py` file in the same change.

## Related docs

- [Evaluation](./evaluation.md) — benchmark harness against the live HTTP API (`bench.py`), separate from pytest.
- [Troubleshooting](./troubleshooting.md) — local env pitfalls that tests do not exercise (gateway, offline HF cache, empty indexes).