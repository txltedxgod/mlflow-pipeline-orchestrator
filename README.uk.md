# mlflow-pipeline-orchestrator

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/mlflow-pipeline-orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/mlflow-pipeline-orchestrator/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Легкий сервіс перевірки дрифту метрик на **FastAPI** (`mlops/api.py`), який виявляє відносне зміщення середнього (`> 5%`) між базовими та поточними значеннями й інкрементує версію моделі в пам’яті.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `2` маршрутів, зокрема `POST /api/v1/drift-check`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
mlops/ (__init__.py, api.py, pipeline.py)
pyproject.toml
requirements.txt
tests/ (test_mlops.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn mlops.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `POST /api/v1/drift-check`
- `GET /health`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
