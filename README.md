# nightly-sync-monitor

Heartbeat log for a workstation job that is expected to run inside a fixed
daily window. One line per day; nothing but timestamps and a status enum.

**Window compliance (last 5 working days): 80%**

| date | window | first seen | last seen | status |
| --- | --- | --- | --- | --- |
| 2026-12-07 | 08:30–18:00 | — | — | 🔴 gap |
| 2026-12-06 | — | — | — | · idle |
| 2026-12-05 | — | — | — | · idle |
| 2026-12-04 | 08:30–18:00 | 09:28 | 18:10 | ✅ ok |
| 2026-12-03 | 08:30–18:00 | 09:25 | 20:51 | ✅ ok |
| 2026-12-02 | 08:30–18:00 | 09:25 | 18:10 | ✅ ok |
| 2026-12-01 | 08:30–18:00 | 09:25 | 21:32 | ✅ ok |

<sub>Generated automatically. `idle` = outside the job's schedule; `gap` = no event recorded inside the window.</sub>
