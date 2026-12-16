# Uniclass Scheduler

**Ajman University · Senior capstone · Spring 2025–2026**

Uniclass Scheduler helps university coordinators turn section and room lists into weekly timetables. It uses Google OR-Tools CP-SAT to assign times and rooms. Administrators can review unmatched sections, adjust meetings and export instructor schedules.

[Run locally](#run-locally) · [Scheduling API](grad-project-main/backend/README.md) · [Dashboard](grad-project-main/frontend/README.md) · [Evaluation and next steps](docs/EVALUATION.md)

![Regular timetable generation summary showing 255 scheduled sections and zero reported conflicts](docs/images/schedule-summary.png)

*Figure 8 from the team report. This example shows the outcome of one schedule. The [timing study](docs/EVALUATION.md) uses a separate dataset slice.*

## Coordinator workflow

1. Import a rooms CSV and a course list in CSV or XLSX format.
2. Choose regular or summer scheduling and set room limits.
3. Review the weekly timetable, unresolved sections and room or instructor conflicts.
4. Adjust an assignment, inspect the instructor view and export the result.

> **Data warning** — Import replaces semester records. A course-only import keeps rooms but clears existing sections, meetings, enrollments and related course data. The tracked SQLite snapshot contains existing records. Work on a separate demo database and keep a backup.

## Run locally

Use Python 3.12 and Node.js 22.12+ with npm. Start each terminal at the repository root.

### Terminal 1 · FastAPI

```bash
cd grad-project-main/backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -c "import secrets; from pathlib import Path; Path('.env').open('x').write('DATABASE_URL=sqlite:///./local-demo.db\nSECRET_KEY='+secrets.token_hex(32)+'\n')"
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

In Windows PowerShell, replace the activation command with `.\.venv\Scripts\Activate.ps1`. The configuration command creates a new `.env` once and refuses to overwrite an existing file. If you have an existing configuration, verify the database URL before starting the API.

### Terminal 2 · React

```bash
cd grad-project-main/frontend
npm ci --workspaces=false
npm run dev -- --host 127.0.0.1
```

Open the [admin sign-in page](http://127.0.0.1:5000/login) or [interactive API documentation](http://127.0.0.1:8000/docs). The [startup initializer](grad-project-main/backend/app/db/init_db.py) creates the development account. Replace demo credentials before sharing any environment. Use synthetic data for demonstrations.

## Implementation

| Component | Responsibility |
| --- | --- |
| [Admin dashboard](grad-project-main/frontend/src/pages/AdminDashboardPage.tsx) | Imports, generation controls, manual editing and document exports |
| [Schedule API](grad-project-main/backend/app/api/admin_schedule.py) | Job status, timetable retrieval, conflict reports and audit events |
| [Regular solver](grad-project-main/backend/scripts/ga_schedule_sections.py) and [summer solver](grad-project-main/backend/scripts/ga_schedule_summer.py) | Candidate assignments and CP-SAT constraints |
| [Scheduling service](grad-project-main/backend/app/services/scheduling.py) | Conflict detection and alternative placements |
| [Data model](grad-project-main/backend/app/db/models/) | SQLAlchemy entities for rooms, sections, scheduled meetings and users |

The current [frontend routes](grad-project-main/frontend/src/router.tsx) expose sign-in and an administrator dashboard. Student registration logic exists in the backend. Student and instructor self-service interfaces remain future work.

## Project team

Shahem Fadi led backend and solver work. Omar Ali developed the frontend. Othman Alaliy designed the database. Mohamad Ahmad worked on testing, documentation and exports. Dr. Mahmoud Hammad supervised the project.
