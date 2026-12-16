# Uniclass dashboard

[Setup](../../README.md#run-locally) · [API](../backend/README.md) · [Evaluation](../../docs/EVALUATION.md)

The [router](src/router.tsx) redirects visitors to `/login`. The administrator dashboard is at `/admin`. The development server listens on port 5000 and proxies `/api` to FastAPI on port 8000. The [client](src/api/client.ts) defaults to `/api/v1` and accepts `VITE_API_BASE_URL` for a separate API origin.

## Check a change

From this directory, run `npm ci --workspaces=false`, then `npm run build` and `npm run lint`. Use `npm run dev -- --host 127.0.0.1` for local review.

For a functional check, use a disposable semester. Generate a regular schedule, inspect an instructor's [weekly grid](src/components/WeeklyTimetable.tsx), change a meeting and review conflicts. Compare the exported day, time and room against the grid. Repeat with summer rules.

[AdminDashboardPage.tsx](src/pages/AdminDashboardPage.tsx) generates PDF, Word and spreadsheet exports in the browser using jsPDF, docx and SheetJS. The API provides schedule data.
