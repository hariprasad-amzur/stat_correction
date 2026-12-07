# Traceability matrix

Package version 1.0 · 2026-12-07

Legend: Draft = specified, not built. Confirmed = stated by the source or accepted by the requester on 2026-12-07. There is no implementation in this package, so the implementation column is empty on purpose.

Planned test ids are reserved for QA. They are not written tests yet.

## Business need

| Requirement | Story | Acceptance criteria | Planned test | Implementation | Matrix status |
|---|---|---|---|---|---|
| BR-01 | US-06, US-07 | AC-06-1, AC-07-1 | TC-US-06, TC-US-07 | | Confirmed |
| BR-02 | US-11 | AC-11-1, AC-11-3 | TC-US-11 | | Confirmed |
| BR-03 | US-01, US-13 | AC-01-1, AC-13-2 | TC-US-01, TC-US-13 | | Confirmed |
| BR-04 | US-08 | AC-08-1 | TC-US-08 | | Confirmed |
| BR-05 | US-05, US-06, US-07 | AC-05-1, AC-05-2, AC-07-2 | TC-US-05, TC-US-07 | | Confirmed |
| BR-06 | US-15, US-16 | AC-15-1, AC-16-1 | TC-US-15, TC-US-16 | | Confirmed |

## Rules

| Requirement | Story | Acceptance criteria | Planned test | Query | Matrix status |
|---|---|---|---|---|---|
| RULE-PLAY-01 | US-02 | AC-02-1 | TC-US-02 | | Confirmed |
| RULE-PLAY-02 | US-02 | AC-02-1 | TC-US-02 | | Confirmed |
| RULE-PLAY-03 | US-04 | AC-04-1, AC-04-2 | TC-US-04 | Q-04 | Confirmed |
| RULE-OWN-01 | US-08 | AC-08-1 | TC-US-08 | | Confirmed |
| RULE-OWN-02 | US-08 | AC-08-1 | TC-US-08 | | Confirmed |
| RULE-OWN-03 | US-08 | AC-08-1 | TC-US-08 | | Confirmed |
| RULE-OWN-04 | US-08 | AC-08-2 | TC-US-08 | Q-05 | Confirmed |
| RULE-DUP-01 | US-03 | AC-03-1 | TC-US-03 | Q-01 | Confirmed |
| RULE-DUP-02 | US-03, US-17 | AC-03-1, AC-17-2 | TC-US-03, TC-US-17 | Q-01 | Confirmed |
| RULE-DUP-03 | US-03 | AC-03-2 | TC-US-03 | Q-01 | Confirmed |
| RULE-MUL-01 | US-03 | AC-03-3 | TC-US-03 | Q-01 | Confirmed |
| RULE-SCR-01 | US-09 | AC-09-1 | TC-US-09 | | Confirmed |
| RULE-SCR-02 | US-09 | AC-09-1 | TC-US-09 | | Confirmed |
| RULE-SCR-03 | US-09 | AC-09-3 | TC-US-09 | | Confirmed |
| RULE-SCR-04 | US-17 | AC-17-1 | TC-US-17 | | Confirmed |
| RULE-SCR-05 | US-09 | AC-09-2 | TC-US-09 | Q-11 | Confirmed |
| RULE-LGE-01 | US-10 | AC-10-1 | TC-US-10 | | Confirmed |
| RULE-LGE-02 | US-10 | AC-10-1 | TC-US-10 | | Confirmed |
| RULE-LGE-03 | US-10 | AC-10-2 | TC-US-10 | Q-08 | Confirmed |
| RULE-CUT-01 | US-05 | AC-05-1, AC-05-3 | TC-US-05 | | Confirmed |
| RULE-CUT-02 | US-05, US-06 | AC-05-1, AC-06-1 | TC-US-05 | | Confirmed |
| RULE-CUT-03 | US-05, US-07 | AC-05-2, AC-07-1 | TC-US-05 | Q-09 | Confirmed |
| RULE-STA-01 | US-01, US-02 | AC-01-1, AC-02-2 | TC-US-01 | Q-12 for the failure case | Confirmed |
| RULE-STA-02 | US-06, US-07 | AC-06-1, AC-07-1 | TC-US-06 | | Confirmed |
| RULE-STA-03 | US-14 | AC-14-1 | TC-US-14 | Q-03 | Confirmed |
| RULE-ADM-01 | US-12 | AC-12-1 | TC-US-12 | | Confirmed |
| RULE-ADM-02 | US-12 | AC-12-1 | TC-US-12 | | Confirmed |
| RULE-ADM-03 | US-12 | AC-12-2 | TC-US-12 | | Confirmed |
| RULE-ADM-04 | US-13 | AC-13-4 | TC-US-13 | | Confirmed |
| RULE-BG-01 | US-13 | AC-13-1 | TC-US-13 | | Confirmed |
| RULE-BG-02 | US-13 | AC-13-1 | TC-US-13 | | Confirmed |
| RULE-BG-03 | US-13, US-14 | AC-13-4, AC-14-2 | TC-US-13 | | Confirmed |
| RULE-BG-04 | US-13 | AC-13-1 | TC-US-13 | | Confirmed |
| RULE-BG-05 | US-12, US-16 | AC-12-2, AC-16-1 | TC-US-12 | | Confirmed |
| RULE-BG-06 | US-13 | AC-13-2 | TC-US-13 | Q-02 | Confirmed |
| RULE-AUD-01 | US-15 | AC-15-1 | TC-US-15 | | Confirmed |
| RULE-AUD-02 | US-15 | AC-15-1 | TC-US-15 | | Confirmed |
| RULE-AUD-03 | US-16 | AC-16-1 | TC-US-16 | | Confirmed |
| RULE-AUD-04 | US-16 | AC-16-2 | TC-US-16 | Q-07 | Confirmed |
| RULE-VAL-01 | US-02 | AC-02-2 | TC-US-02 | Q-12 | Confirmed |

## Impact rows

| Requirement | Story | Acceptance criteria | Planned test | Query | Matrix status |
|---|---|---|---|---|---|
| IMP-01 | US-06, US-07, US-13 | AC-06-1, AC-07-1, AC-13-2 | TC-US-06 | | Confirmed |
| IMP-02 | US-06, US-07 | AC-06-1, AC-07-2 | TC-US-06 | | Confirmed |
| IMP-03 | US-06, US-07, US-13 | AC-06-1, AC-07-1, AC-13-2 | TC-US-07 | | Confirmed |
| IMP-04 | US-06, US-07, US-13 | AC-06-1, AC-07-2, AC-13-2 | TC-US-13 | Q-02 on break-glass | Confirmed |
| IMP-05 | US-06, US-07, US-13 | AC-06-1, AC-07-2, AC-13-3 | TC-US-13 | Q-15 on break-glass | Confirmed |
| IMP-06 | US-11, US-13 | AC-11-1 | TC-US-11 | Q-06 | Confirmed |
| IMP-07 | US-10, US-11 | AC-10-3, AC-11-3 | TC-US-10 | | Confirmed |
| IMP-08 | US-11 | AC-11-3 | TC-US-11 | | Confirmed |
| IMP-09 | US-11 | AC-11-2, AC-11-3 | TC-US-11 | Q-10 | Confirmed |
| IMP-10 | US-11 | AC-11-3 | TC-US-11 | | Confirmed |

## Source questions closed without a new rule

| Query | Decision | Result |
|---|---|---|
| Q-13 | Sections 6 and 8 are a numbering gap. | Confirmed Yes on 2026-12-07. No rule row. |
| Q-14 | The cited picture adds no requirements beyond the Word text. | Confirmed Yes on 2026-12-07. |

## Coverage summary

| Item | Count | Notes |
|---|---:|---|
| Business requirements | 6 | Each has a story and a planned test. |
| Business rules | 40 | All 40 are Confirmed. 13 were accepted by Q-01 through Q-12 and Q-15. |
| Impact rows | 10 | All columns Confirmed, including break-glass on IMP-04, IMP-05, IMP-06, and IMP-09. |
| User stories | 17 | Points not estimated. |
| Acceptance criteria | 41 | Each criterion sits on a story that has a planned test id. |
| Planned tests written | 0 | Ids are reserved. |
| Implementation files | 0 | No build has started. |
| Open queries | 0 | Q-01 through Q-15 answered Yes on 2026-12-07. |

## Gaps

| Gap | Issue | Resolution |
|---|---|---|
| No automated tests exist | Traceability stops at planned ids TC-US-01 through TC-US-17. | QA writes those tests when a story is scheduled. RM-06 then fills the result. |
| No implementation files | The matrix cannot name handlers or tables the source does not describe. | Leave the column empty until the first change set. Do not invent file names. |
| Q-13 and Q-14 | Closed on 2026-12-07. Sections 6 and 8 have no body. The cited picture adds no further rules. | No extract action. Reopen only if new source text arrives, through RM-07. |
| Feed contract | Payload fields beyond the audit list are not in the source. | Add a requirement only when a schema source exists. |
