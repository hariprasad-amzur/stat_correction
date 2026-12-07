# Stat Correction — requirements package

| | |
|---|---|
| Package version | 1.0 |
| Date | 2026-12-07 |
| Status | Baselined. All 15 queries confirmed Yes. |
| Source | `F2MX _ Stat Correction (In-scope & Out-scope).docx` |
| Source id | SRC-STAT-001 |
| Picture cited by the source | `Stat_Correction.jpg` — not in this folder (see Q-14) |

This package is the working requirements baseline for Stat Correction. The Word file stays the unchanged evidence. These files are what the team maintains.

Two kinds of workflow are documented:

1. **Management workflows** — how a requirement is ingested, clarified, specified, baselined, traced, and changed.
2. **Product workflows** — how a stat correction moves through validation, cutoff, scoring, break-glass, and audit.

## Standards used

The lifecycle follows ISO/IEC/IEEE 29148: elicit, analyze, specify, verify the wording, validate with the owner, then manage baseline, traceability, and change.

The breakdown follows the project requirements chain:

Business need → epic → user story → acceptance criteria → traceability

Each requirement is written so it can be checked on its own: one behavior, a stable id, a source pointer, a verification method, and a status of Confirmed or Assumed.

Out-of-scope areas are written as positive constraints: those records stay unchanged.

## How to maintain this package

Record every answer in [05-open-queries.md](05-open-queries.md). That register is the only place a yes or no is official.

When an answer arrives:

1. Fill Answer, Answered on, and Answered by.
2. If the answer matches the recommendation, change the linked rules from Assumed to Confirmed.
3. If the answer differs, rewrite the linked rules, stories, and acceptance criteria. Add a row to the decision log in the same file. Bump the package version.
4. Leave the question row in place. Do not reuse a requirement id after it is retired.
5. Update [04-traceability-matrix.md](04-traceability-matrix.md) in the same change.

When the Word document changes, run management workflow RM-07 in [01-management-workflows.md](01-management-workflows.md) before editing product rules.

Do not baseline version 1.0 while any query that blocks a rule is still Open. Partial confirmation is allowed: a rule moves to Confirmed on its own, and the package version stays a draft until the owner accepts the set.

## Contents

| File | What it holds |
|---|---|
| [01-management-workflows.md](01-management-workflows.md) | RM-01 through RM-07. How requirements stay maintainable. |
| [02-stat-correction-workflows.md](02-stat-correction-workflows.md) | WF-SC-01 through WF-SC-07. The correction paths. |
| [03-requirements-specification.md](03-requirements-specification.md) | Business requirements, rules, impact matrix, epics, stories, acceptance criteria. |
| [04-traceability-matrix.md](04-traceability-matrix.md) | Source sentence → rule → story → planned test. |
| [05-open-queries.md](05-open-queries.md) | Yes/no register, assumptions, and decision log. |

## Current baseline

Version 1.0 records the requester’s Yes on all 15 queries on 2026-12-07. Every rule those questions gated is Confirmed. The behavior in the workflows is the baselined behavior.

Two working details were not separate questions and stay assumptions: the default feed reason text (ASM-01) and auditing a break-glass action whose points delta is zero (ASM-04).

Implementation and tests have not started. The traceability matrix still has empty implementation cells and reserved test ids.

## Change log

| Version | Date | Change |
|---|---|---|
| 0.1-draft | 2026-12-07 | Initial decomposition of SRC-STAT-001. Queries opened. Not baselined. |
| 1.0 | 2026-12-07 | Requester answered Yes on Q-01 through Q-15. Assumed rules promoted to Confirmed. Requirements baselined. CR-002. |
