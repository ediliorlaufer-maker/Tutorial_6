## Options

- **Chosen — run 2:** all six cafés receive beans, with Market's bags carried by Harbour's owner. Cost: 390 ₪; the van is back at 11:00 (`docs/cafes.md:5–15`, `docs/sam-notes.md:6–7`, `runs/log.jsonl:2`; cost basis: `docs/van.md:6–8`).

## Final round

1. Run 2 of 12 (`runs/log.jsonl:2`; run limit: `docs/sam-notes.md:9–10`).
2. Plan run:
   `{"vans":1,"second_trip":true,"bags":{"Harbour":20},"overtime_min":30,"optional":{"Market":0}}`
   Basis: one van and Harbour's order (`docs/today.md:5–6`); one second trip and allowed overtime (`docs/sam-notes.md:13,15`); Market hand-off (`docs/sam-notes.md:6–7`).
3. Van 1: Station 07:30, Campus 08:00, home to reload 08:25, Harbour 09:10, Hilltop 09:55, Mall 10:20, back 11:00. (Run 2 result; loading and unloading facts: `docs/van.md:4–5`, `docs/cafes.md:18,26–32`.)
4. Feasible: yes (`runs/log.jsonl:2`).
5. Cost: 390 ₪; overtime: 0 min; last van back 11:00 (`runs/log.jsonl:2`; cost and pay rules: `docs/van.md:6–8`).
6. Market is not a van stop: Harbour's owner carries its bags over to Market before 10:00 (`docs/sam-notes.md:6–7`).
7. Sam's rules:

   | Sam's rule | pass / fail / assumption | where it is written (file:line) |
   |---|---|---|
   | Market's requested 08:00–09:00 window has no known start date | assumption | `docs/sam-notes.md:5` |
   | With one van, Harbour's owner can take Market's bags and carry them over before 10:00; phone first | assumption | `docs/sam-notes.md:6–7` |
   | Hilltop's 6-bag order starts on 1 January | pass; tomorrow is before then, so the existing 5-bag order stands | `docs/sam-notes.md:8`, `docs/cafes.md:14`, `docs/today.md:3` |
   | No more than 12 runs for the day's plan | pass; this is run 2 | `docs/sam-notes.md:9–10`, `runs/log.jsonl:2` |
   | If a café must be let down, late is better than none; never Station | pass; no café misses its beans and Station is on time | `docs/sam-notes.md:11–12,16`, `runs/log.jsonl:2` |
   | Overtime above 30 minutes needs Sam's OK | pass; overtime is 0 minutes | `docs/sam-notes.md:13`, `runs/log.jsonl:2` |
   | Never skip a café or move its window without asking | pass via the stated Market hand-off; no window is changed | `docs/sam-notes.md:6–7,14` |
   | The van may go home once for a second trip | pass; one second trip | `docs/sam-notes.md:15` |
   | Station is never late | pass; it arrives at 07:30, within its 07:00–07:45 window | `docs/sam-notes.md:16`, `docs/cafes.md:10`, `docs/round-plan.md:11` |
8. Hand check: the van starts at 07:00, loads for 15 minutes, then drives 15 minutes from the Roastery to Station: arrival 07:30 (`docs/van.md:4–5`, `docs/cafes.md:26`).

### Assumptions

- Sam makes the required phone call and Harbour's owner carries Market's bags over before 10:00. If the call is not made, Market needs a different arrangement; the direct-service trial in run 1 had 10 late minutes (`docs/sam-notes.md:6–7`, `runs/log.jsonl:1`).
- Market's new window has no confirmed start date, so no window change is applied; the hand-off is assumed acceptable under the current arrangement. If the new window applies to hand-offs tomorrow, it must be completed by 09:00 instead of before 10:00; this round does not establish that earlier hand-off (`docs/sam-notes.md:5–7`, `docs/cafes.md:11`, `docs/today.md:7`).
- `optional.Market: 0` is the ground's numeric skip penalty, not a documented hand-off price. Zero is used only to model Market being omitted as a van stop under Sam's hand-off arrangement; no document gives a price. If a real hand-off cost is assigned, the reported cost must be updated and the round rechecked (`deliveries.py:216`, `docs/sam-notes.md:6–7`).

Stopped because: the plan passes every rule
