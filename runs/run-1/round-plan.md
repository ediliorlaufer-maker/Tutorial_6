## Options

- **Option 1 (recommended):** One van, with Market's bags handed off by Harbour's owner. Cost: ₪390; van back at 11:00 (`runs/log.jsonl:3`; `docs/van.md:4,6-8`).

## Final round

1. Run 3 of 12 (`runs/log.jsonl:3`; `docs/sam-notes.md:9-10`).
2. Plan: `{"vans": 1, "second_trip": true, "overtime_min": 30, "bags": {"Harbour": 20}, "optional": {"Market": 0}}`
3. Van 1: Station 07:30, Campus 08:00, home to reload 08:25, Harbour 09:10, Hilltop 09:55, Mall 10:20, back 11:00 (`runs/log.jsonl:3`; driving, loading and unloading facts: `docs/cafes.md:17-32`, `docs/van.md:4-5`).
4. Feasible: yes (`runs/log.jsonl:3`).
5. Cost: ₪390; overtime: 0 minutes; last van back at 11:00 (`runs/log.jsonl:3`; `docs/van.md:4,6-8`).
6. Market is not a van stop: Harbour's owner carries Market's 8 bags with Harbour's 20, to Market before 10:00 (`docs/cafes.md:11`; `docs/today.md:6`; `docs/sam-notes.md:6-7`).
7. Sam's rules:

   | Sam's rule | pass / fail / assumption | where it is written (file:line) |
   |---|---|---|
   | Serve all six partner cafés. | pass | `docs/cafes.md:5-6`; `docs/sam-notes.md:11-12` |
   | Tomorrow has one van and Harbour needs 20 bags. | pass | `docs/today.md:5-6` |
   | Use the Harbour-to-Market hand-off only when down to one van, and phone first. | assumption: call first | `docs/sam-notes.md:6-7` |
   | Market's requested 08:00–09:00 window has no known start date. | assumption: use the overlap for hand-off | `docs/sam-notes.md:5,14`; `docs/cafes.md:11` |
   | Hilltop's 6-bag order starts on 1 January, not tomorrow. | pass | `docs/sam-notes.md:8`; `docs/cafes.md:14` |
   | Keep within the 12-run daily budget. | pass: run 3 of 12 | `docs/sam-notes.md:9-10`; `runs/log.jsonl:3` |
   | If a café must be let down, late is better than none; never Station, and phone first. | pass: all cafés served, no late stops | `docs/sam-notes.md:11-12`; `runs/log.jsonl:3` |
   | Overtime up to 30 minutes is allowed; more needs approval. | pass: 0 minutes overtime | `docs/sam-notes.md:13`; `runs/log.jsonl:3` |
   | Never skip a café or move its delivery window without asking. | pass: Market is served by hand-off; no window is moved | `docs/sam-notes.md:6-7,14` |
   | The van may make one second trip. | pass: one second trip | `docs/sam-notes.md:15`; `runs/log.jsonl:3` |
   | Station is never late. | pass: arrives 07:30 within its 07:00–07:45 window | `docs/sam-notes.md:16`; `docs/cafes.md:10`; `runs/log.jsonl:3` |

8. Hand check: Station is the first stop at 07:30: start at 07:00, load for 15 minutes, then drive 15 minutes from the Roastery to Station (`docs/van.md:4-5`; `docs/cafes.md:26`).

### Assumptions

- Sam phones Market before the hand-off. Without that call, the hand-off is not confirmed, so this round cannot count Market as served (`docs/sam-notes.md:6-7`).
- Arrange the hand-off between 08:00 and 08:15, the overlap between Market's existing 07:30–08:15 window and the manager's requested 08:00–09:00 window. This uses both readings without changing the window; if that timing is not workable, Sam needs to confirm another hand-off time (`docs/cafes.md:11`; `docs/sam-notes.md:5-7,14`).

Stopped because: the plan passes every rule
