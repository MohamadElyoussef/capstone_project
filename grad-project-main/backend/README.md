# Uniclass API

[Local setup](../../README.md#run-locally) · [Evaluation](../../docs/EVALUATION.md)

FastAPI mounts the [router](app/api/router.py) under `/api/v1`. The [settings](app/core/config.py) load from the environment and a local `.env`. SQLite is the development default. Set `DATABASE_URL` for a separate PostgreSQL database and use an independent `SECRET_KEY` for each environment.

## Scheduling flow

| Endpoint relative to the API prefix | Purpose |
| --- | --- |
| `POST /admin/import` | Replace course data and optionally rooms. Back up first. |
| `POST /admin/schedule/generate-async` | Start a regular timetable job |
| `POST /admin/schedule/generate-summer-async` | Start a summer timetable job |
| `GET /admin/schedule` | Read the weekly timetable |
| `GET /admin/schedule/conflicts` | Check room and instructor overlaps |
| `GET /admin/schedule/suggestions` | Review options for unresolved sections |
| `GET /admin/schedule/audit-logs` | Review recorded operations |

Both solver scripts use CP-SAT despite the historical `ga_` filenames. The regular solver can retry without the instructor gap limit. Inspect the outcome and active rules before treating the result as final. Job state lives in the API process.

## Tests

Run the following from this directory with the virtual environment active. Use a disposable database because startup and tests write records.

```bash
python -m pip install -r requirements.txt -r requirements-dev.txt
DATABASE_URL=sqlite:///./local-test.db python -m pytest tests
```

For PowerShell, set `$env:DATABASE_URL="sqlite:///./local-test.db"` before running pytest. The [scheduling tests](tests/test_scheduling_phase4.py) cover overlaps, Friday restrictions, room eligibility, enrollment estimates and suggestions.
