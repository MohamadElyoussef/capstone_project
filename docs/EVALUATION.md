# Scheduling performance and next steps

[Project overview](../README.md) · [Regular solver](../grad-project-main/backend/scripts/ga_schedule_sections.py) · [Conflict checks](../grad-project-main/backend/app/services/scheduling.py)

The team report sets a 30-second target for 200 sections (§3.4). The test plan describes 10, 50 and 100 sections (§5.2). These additional runs check the target directly. They are separate from the original submission.

## Regular semester trial

| Sections | Assigned | Unassigned | Elapsed | CP-SAT status | Room / instructor conflicts |
| ---: | ---: | ---: | ---: | --- | ---: |
| 10 | 10 | 0 | 1.82 s | Optimal | 0 / 0 |
| 50 | 50 | 0 | 18.00 s | Optimal | 0 / 0 |
| 100 | 100 | 0 | 24.75 s | Optimal | 0 / 0 |
| 200 | 200 | 0 | 33.23 s | Optimal | 0 / 0 |
| 200 | 174 | 26 | 35.25 s | Feasible | 0 / 0 |
| 200 | 190 | 10 | 35.84 s | Feasible | 0 / 0 |

The median time for the three largest runs was **35.25 seconds**. None met the target in this environment. One run placed every section. The other two show why zero detected overlaps alone cannot establish that a timetable is complete.

### Method and limits

- Source revision [934707c](https://github.com/MohamadElyoussef/capstone_project/commit/934707c37f6ee830c4b260804f61417a7b79ec2d). Python 3.12.16, OR-Tools 9.15.6755, SQLite and automatic worker selection on a shared Linux runner.
- For each trial, start from a fresh disposable copy of the same snapshot. Keep all 73 rooms and the first N sections ordered by ID. Clear prior meeting rows and section day and time fields in the copy. These nested samples are not random or representative of every department.
- Call `run_ga_schedule(lecture_limit=10, tutorial_limit=8, lab_limit=6, solver_time_seconds=30)`. Time the entire function using a monotonic clock, including candidate construction and database writes. Run `detect_schedule_conflicts` afterwards. HTTP, interface rendering and export time are excluded.
- The 200-section model produced 79,966 candidate assignments. A solver limit starts after model construction. The API's regular default is 180 seconds. These runs deliberately applied a shorter solver budget to study the report target.
- The check counts room and instructor overlaps only. The small sample and parallel search make this an exploratory result. Repeat on fixed hardware before publishing a performance guarantee.

## Recommended work

1. **Separate draft results from published schedules.** Keep the last accepted version. Display solver status, assigned and unassigned counts, elapsed time and any relaxed constraints. Require explicit review before replacing a complete schedule with a partial one.
2. **Budget the whole request.** Measure candidate generation, model construction, solving and persistence separately. Remove infeasible room and time combinations early. Reserve time for writing the result and give any retry only the remaining budget. Record whether the instructor gap rule was relaxed.
3. **Make imports reversible.** The [import handler](../grad-project-main/backend/app/api/admin_import.py) replaces existing records. Preview affected rows, validate the whole file and stage the new semester separately. Test that invalid data leaves the published schedule unchanged.
4. **Verify all three exports.** Use a fixture with a manual edit, a summer class and an unassigned section. Compare instructor, course, room, day and time in PDF, DOCX and XLSX against the same saved timetable. Test long names and Arabic text.
5. **Update the report before adding new features.** Bulk import already exists. Document the actual admin routes, browser-side export libraries and demo database options. Then prioritize instructor availability before a student portal or mobile client.
