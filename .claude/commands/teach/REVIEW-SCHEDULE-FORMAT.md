# REVIEW-SCHEDULE.md Format

`REVIEW-SCHEDULE.md` tracks concepts due for spaced retrieval practice. It lives at the workspace root alongside `MISSION.md`. At the start of every session, this file is checked before any new teaching begins.

## Template

```md
# {Topic} Review Schedule

| Concept | Evidence | Learned | Last Reviewed | Next Review | Interval |
|---------|----------|---------|---------------|-------------|----------|
| Progressive overload | Explained it in own words | 2026-06-01 | 2026-06-08 | 2026-06-22 | 14d |
| RPE | LR-0003 | 2026-06-03 | 2026-06-03 | 2026-06-10 | 7d |
| Deload week | Planned one correctly in an exercise | 2026-06-05 | 2026-06-05 | 2026-06-08 | 3d |
```

## Columns

| Column | Description |
|--------|-------------|
| **Concept** | The specific concept being tracked — match the glossary term or learning record title |
| **Evidence** | How the user showed they understand it: a learning record (e.g. `LR-0001`), or a one-line note when the glossary entry is the only record (e.g. "Explained it in own words") |
| **Learned** | Date the concept was first confirmed understood |
| **Last Reviewed** | Date of the most recent retrieval practice attempt |
| **Next Review** | Date on or after which this concept should be tested again |
| **Interval** | Current spacing interval (3d, 7d, 14d, 28d, 56d, 90d) |

## Interval Schedule

Use a doubling schedule with a floor and cap:

- Starting interval: **7d** (after a concept is first learned)
- After a **partial** retrieval: keep the current interval
- After a **poor** retrieval: reset to **3d**
- After a **good** retrieval: double the interval (7d → 14d → 28d → 56d → cap at **90d**)

A concept at 90d is considered stable. It stays in the schedule but is rarely surfaced.

## Rules

- **Add on glossary entry.** Every time a term is added to `GLOSSARY.md`, add a corresponding row here with `interval: 7d` and `next_review` set to 7 days from today.
- **Update after every review.** After retrieval practice, update `last_reviewed`, `next_review`, and `interval` immediately — do not defer.
- **Max 3 per session.** If more than 3 concepts are overdue, prioritise the oldest `next_review` date. The rest carry over.
- **Do not add concepts that were merely covered.** Only concepts the user has shown they understand belong here, and the `Evidence` column says how.
- **Poor recall is useful data.** When a reset occurs, add a brief note to the relevant learning record (create one if the concept has none): what was forgotten and what the user said when tested.
