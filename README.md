# ⚙️ Async Analytics Job API

A Flask REST API that accepts long-running analytics jobs, processes them **in the background**, and lets clients poll for status and fetch results when ready. Built to practise API design, input validation, background processing and error handling.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)

## How it works

1. `POST /jobs` validates the request, gives the job a **UUID**, and returns `202 Accepted` straight away.
2. A background thread runs the (simulated, ~8 s) analytics task: `QUEUED → RUNNING → SUCCEEDED`.
3. The client polls `GET /jobs/<id>` and fetches `GET /jobs/<id>/results` once it has succeeded. Asking too early returns `409 RESULT_NOT_READY`.

This is the same submit-then-poll pattern used by real batch and big-data services, so a client never sits waiting on a slow request.

## Run it

```bash
pip install -r requirements.txt
python app.py
```

The API runs on `http://localhost:5000`.

## API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Service health |
| `GET` | `/metadata` | Supported tasks and engines |
| `POST` | `/jobs` | Submit a job → `202` with `job_id` |
| `GET` | `/jobs/<job_id>` | Job status |
| `GET` | `/jobs/<job_id>/results` | Job result (`409` until finished) |

### Submit a job

```bash
curl -X POST http://localhost:5000/jobs \
  -H "Content-Type: application/json" \
  -d '{"task": "regional-summary", "engine": "spark", "input_reference": "s3://bucket/sales.csv"}'
```

```json
{"job_id": "3f2b…", "status": "QUEUED"}
```

Required fields: `task` (non-empty string), `engine` (`mapreduce` or `spark`), `input_reference` (non-empty string). Optional: `parameters` (JSON object).

### Errors

Every error returns a machine-readable code and a message:

| Status | Code | When |
|---|---|---|
| `400` | `INVALID_REQUEST` / `INVALID_JSON` | Body isn't valid JSON |
| `400` | `MISSING_FIELDS` | Lists which required fields are missing |
| `400` | `INVALID_TASK` / `INVALID_ENGINE` / `INVALID_INPUT_REFERENCE` / `INVALID_PARAMETERS` | A field has the wrong type or value |
| `404` | `JOB_NOT_FOUND` | Unknown `job_id` |
| `409` | `RESULT_NOT_READY` | Results requested before the job succeeded |

## Limitations

Jobs are kept in memory, so they are lost on restart. A production version would use a persistent store (e.g. Redis or a database) and a proper task queue (e.g. Celery).
