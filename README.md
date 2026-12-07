# nightly-sync-monitor

Heartbeat log for a workstation job that is expected to run inside a fixed
daily window. One line per day; nothing but timestamps and a status enum.

**Window compliance (last 0 working days): —**

| date | window | first seen | last seen | status |
| --- | --- | --- | --- | --- |

<sub>Generated automatically. `idle` = outside the job's schedule; `gap` = no event recorded inside the window.</sub>
