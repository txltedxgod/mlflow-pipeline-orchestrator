# mlflow-pipeline-orchestrator

[English](README.md) · [Українська](README.uk.md)

Lightweight drift-check service over **FastAPI** (`mlops/api.py`) that detects relative mean shifts (`> 5%`) between reference and current metrics and increments an in-memory model version counter.

---

## Endpoints

- `GET /health` — Service health check
- `POST /api/v1/drift-check` — Evaluate mean shift and return drift status & next version

## Quick Start

```bash
pip install -r requirements.txt
uvicorn mlops.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
