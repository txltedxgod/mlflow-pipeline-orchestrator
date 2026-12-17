# mlflow-pipeline-orchestrator

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/mlflow-pipeline-orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/mlflow-pipeline-orchestrator/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Lightweight drift-check service over **FastAPI** (`mlops/api.py`) that detects relative mean shifts (`> 5%`) between reference and current metrics and increments an in-memory model version counter.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `2` documented route(s) including `POST /api/v1/drift-check`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
mlops/ (__init__.py, api.py, pipeline.py)
pyproject.toml
requirements.txt
tests/ (test_mlops.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn mlops.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `POST /api/v1/drift-check`
- `GET /health`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
