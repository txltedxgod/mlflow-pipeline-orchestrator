# mlflow-pipeline-orchestrator

[English](README.md) · [Українська](README.uk.md)

Легкий сервіс перевірки дрифту метрик на **FastAPI** (`mlops/api.py`), який виявляє відносне зміщення середнього (`> 5%`) між базовими та поточними значеннями й інкрементує версію моделі в пам’яті.

---

## Ендпоїнти

- `GET /health` — Перевірка стану сервісу
- `POST /api/v1/drift-check` — Перевірка зміщення середнього й оновлення версії

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn mlops.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
