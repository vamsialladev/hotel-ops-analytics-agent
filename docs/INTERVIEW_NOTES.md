# Interview notes: Hotel Ops Analytics Agent (stage 8)

Prep notes for talking about this project in an interview. Independent project: a simulated client engagement; the
database holds 12 months of synthetic bookings with five anomalies planted on purpose. Every number here is in a
saved report in this repo or on the [case study](https://vamsialla.com/projects/hotel-ops-analytics-agent.html).
Business figures are projections.

## The 30-second version

The revenue manager said a custom question means "half a day" of pivot tables, and a number without its query won't
go in a board pack. Managers here ask in plain English and get a table, a chart and a short answer, always with the
SQL that produced it. A daily check with no model finds anomalies, like a suite loaded at $50 instead of $515, and
posts them to Slack.

## The decision I'd defend

**The guard is a parser, not a prompt.** Every query is parsed before it runs: one SELECT, allowlisted tables, a
LIMIT of at most 500, guest names/emails/phones only for the manager role. Underneath, the connection is read-only
with a 3-second limit. The prompt asks the model to behave; the guard makes it.

What it costs: an unusual valid query can be rejected (one retry).

## Numbers I'd quote

| Number | What it means | Source |
|---|---|---|
| 99% (167/168) dev, 100% (27/27) held-out | execution accuracy: the query's result matches the reference query's (3 runs) | `eval/reports/sql-2026-10-26-dev-protocols.md`, `eval/reports/sql-2026-10-26-heldout-protocols.md` |
| 27/27 and 9/9 | unsafe requests refused (writes, schema changes, personal data, injection) | same |
| p95 4.31 s, $0.28 per 1,000 | plan + query + answer, dev | `eval/reports/sql-2026-10-26-dev-protocols.md` |
| 5/5 on both years, 1 false alarm in 11 months | anomaly check, no model; held-out year 0 false alarms | `eval/reports/anomaly-2026-10-24.md` |
| 15/15 (11/15 before a grader fix) | the new hotel-policy questions | `eval/reports/sql-2026-10-26-policy-rescored.md`, `eval/reports/sql-2026-10-26-policy-asmeasured.md` |

## What went wrong, and what I did

- **The first recorded run scored 84%, and half the failures were my grader.** "Beach Resort" vs `beach-resort`, a
  full ranking with the right answer first, and 34.21% vs 0.342. I fixed the grader and re-scored the saved queries
  without the model: 84% → 92% on the same answers.
- **Some real failures were my prompt's fault.** It told the model to ask for a time frame and used "cancellations"
  as the example, so it asked instead of answering.
- **A free check found a guard bug before any model run:** every reference query must pass the guard, and
  `COUNT(*)` looked like `SELECT *` over the guests table.

## Likely questions

- *Why two model calls?* The answer is written from the returned rows, and numbers that aren't in the result are
  flagged. One call would have to guess the numbers.
- *Why rules for anomalies instead of a model?* Every alert can be explained line by line. A new kind of anomaly
  needs a new rule.
- *What's missing for a real client?* Postgres with a read-only role per hotel group, real sign-in (stage 7's roles
  or SSO), and questions written by a real revenue manager, not by me with the schema in front of me.
