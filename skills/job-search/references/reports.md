# Reports, alerts and the final report

Read this before building, delivering or retrying a report, and before the final report. `SKILL.md` steps 5 and 6 say when. The privacy and approval rules (`Permissions` in `SKILL.md`) apply to every report and alert.

## 1. Build a report

Report from a consistent snapshot of `openaidom/job-search/jobs/summary`, reading full job records only for the jobs shown in detail: totals, new discoveries since confirmed delivery, disclosed-pay and verified-open counts; configured top opportunities with suitability, gaps, eligibility, pay and direct links; new discoveries; ranking/status changes; search coverage and gaps. Exclude expired/withdrawn jobs from active top opportunities; label uncertainty. Use discovery/material-update cutoffs and a saved ranking baseline to identify changes. Keep reports concise. The final report also provides the complete collection and search statistics.

## 2. Save, deliver, retry

Save the immutable report before delivery. Retry a pending report unchanged and check whether an uncertain delivery arrived before retrying; use idempotency keys where supported. Advance the delivered cutoff/baseline only on confirmation. Deliver unresolved earlier reports before newer ones. A report covers everything since the last confirmed delivery, so a late report is one cumulative report, not one per missed report time. Never assume exactly-once delivery.

## 3. Alerts

Daily reports are the default; immediate alerts require an explicit user rule. Save qualifying verified-job/rule delivery records and suppress unchanged duplicates.
