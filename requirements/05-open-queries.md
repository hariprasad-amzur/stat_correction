# Query register, assumptions, and decisions

Package version 1.0 · 2026-12-07 · Status: 15 queries Confirmed

This is the tracking log. A yes or no is official only after it is written here.

On 2026-12-07 the requester answered Yes to Q-01 through Q-15. Each Yes matched the recommendation, so the linked rules moved from Assumed to Confirmed with no wording change. Decision D-01 and change CR-002 record that baseline.

## How to record an answer

1. Set Answer to Yes or No.
2. Set Answered on (date) and Answered by (role or name).
3. Set Status to Confirmed when the answer matches the recommendation. The linked rules in the specification change from Assumed to Confirmed. No wording change is required.
4. Set Status to Rewritten when the answer differs. Rewrite the linked rules, acceptance criteria, and workflow steps. Add a decision-log row. Bump the package version in the README.
5. Keep the row. Do not delete a closed question.

Status values: Open, Confirmed, Rewritten, Deferred.

## Queries

### Q-01 Identical replay versus a revised value

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | Conflicting. Section 4.C forbids applying the same fantasy points twice and asks to separate a revision from a duplicate. Section 4.F says every correction inside the cutoff is processed, with no count limit, including multiple corrections of the same event. |
| Question | Should an identical correction that was already applied (same incident and same corrected value) be skipped so those fantasy points are not added again, while a revised value for that event is applied as a new points delta, with no limit on how many distinct corrections run before the cutoff? |
| Yes | Adopt WF-SC-02 as written. RULE-DUP-01, RULE-DUP-02, RULE-DUP-03, and RULE-MUL-01 become Confirmed. |
| No | Every receipt is applied again, including an identical replay. RULE-DUP-02 must be rewritten. This answer conflicts with section 4.C and needs a follow-up sentence from the owner. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-02, WF-SC-04, WF-SC-05, US-03, RULE-DUP-01, RULE-DUP-02, RULE-DUP-03, RULE-MUL-01 |

### Q-02 Break-glass matchup scores after the cutoff

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | The automatic post-cutoff path leaves matchup scores unchanged. The break-glass impact list names active matchups in active leagues. It does not say the Tuesday cutoff blocks that list. |
| Question | After Tuesday 12:00 PM ET, may break-glass update active matchup scores in active leagues? |
| Yes | Break-glass uses the break-glass column of IMP-04 even after the cutoff. |
| No | Break-glass after the cutoff updates the NFL record only. IMP-04 for break-glass becomes unchanged, same as the automatic post-cutoff path. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-06, US-13, IMP-04, RULE-BG-06 |

### Q-03 Rejected as a third status

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | Section 7 says the system supports two statuses, Pending and Applied. Section 10 says break-glass sets Applied or Rejected. |
| Question | Should Rejected be a third correction status, used when an admin declines break-glass, written to the audit log, and recorded with no change to statistics, points, matchups, or standings? |
| Yes | RULE-STA-03 becomes Confirmed. Reject requires a reason and does not require a corrected value (ASM-02). |
| No | Remove Rejected from the status model and from WF-SC-06. Section 10’s Rejected outcome must be replaced with another owner-supplied outcome. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-06, US-14, RULE-STA-03 |

### Q-04 Reassignment across two players

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | Section 4.A says a reassigned statistical event updates attribution. It does not spell out both owners. |
| Question | When a statistical event moves from one player to another, should the fantasy impact be removed from the first player’s original owner and added to the second player’s original owner? |
| Yes | Both sides follow the cutoff column that applies to the receipt. |
| No | Specify the other attribution rule before RULE-PLAY-03 can be confirmed. The current sentence is not specific enough to build. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-04, US-04, RULE-PLAY-03 |

### Q-05 Player had no owner

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | Silent. Ownership rules assume an original owner. |
| Question | If no user owned the player when the event occurred, should only the NFL statistics be updated, leaving matchup scores and standings unchanged? |
| Yes | RULE-OWN-04 becomes Confirmed on every path. |
| No | Define who receives the fantasy delta before the ownership stories can be baselined. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-04, WF-SC-05, US-08, RULE-OWN-04 |

### Q-06 Completed matchups under break-glass

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | Out of scope and the cutoff section both leave completed matchups unchanged. Break-glass names active matchups only. |
| Question | Must break-glass leave completed matchups unchanged, including completed matchups inside an active league? |
| Yes | IMP-06 stays unchanged on the break-glass column. |
| No | Break-glass may reopen completed matchups. That reverses the out-of-scope section and must be written as its own rule. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-04, WF-SC-06, US-11, US-13, IMP-06 |

### Q-07 Ownership and league details on the audit tabs

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | The field lists for both tabs omit ownership and affected leagues. A note says those details can be removed based on the GPI comment. |
| Question | Should original ownership and affected-league details be stored for traceability but omitted from the System Processed and Admin Break-Glass tabs? |
| Yes | RULE-AUD-04 becomes Confirmed. The tabs match the source field lists. |
| No | Either show the fields on the tabs, or stop storing them. State which one. Stopping storage weakens a later dispute about who received the points. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-07, US-16, RULE-AUD-04 |

### Q-08 Failure across several leagues

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | Silent. Section 4.E says each applicable league is processed. It does not say what happens when one league fails. |
| Question | If a correction cannot be applied to every affected active league, should it be applied to none of them and remain Pending? |
| Yes | RULE-LGE-03 becomes Confirmed. Engineering is the consultee on whether the transaction boundary can work this way. |
| No | Partial apply is allowed. The status model needs an outcome for “applied in some leagues”, which the source does not name. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-04, US-10, RULE-LGE-03 |

### Q-09 The exact cutoff instant

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | The cutoff is Tuesday, 12:00 PM America/New_York. Full fantasy processing is for corrections received before that time. The exact second is not stated. |
| Question | Should a correction received at exactly Tuesday 12:00:00 PM America/New_York be treated as after the cutoff? |
| Yes | Only a receipt strictly before 12:00:00.000 PM ET uses WF-SC-04. RULE-CUT-03 becomes Confirmed. |
| No | The 12:00:00.000 PM receipt uses the full fantasy path. Change RULE-CUT-03. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-03, US-05, RULE-CUT-01, RULE-CUT-03 |

### Q-10 Playoff matchups

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | The out-of-scope history line includes playoffs that are live, qualified, or completed. “Active matchup” is not defined against a live playoff. |
| Question | Should live, qualified, and completed playoff matchups be left unchanged by both automatic and break-glass corrections? |
| Yes | IMP-09 includes live playoffs on every column. |
| No | A live playoff matchup that is otherwise active can receive the same scoring update as a regular active matchup. Rewrite IMP-09 and US-11. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-04, WF-SC-06, US-11, IMP-09 |

### Q-11 Which scoring configuration

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | Section 4.G says the system uses the scoring configuration applicable at the original game or matchup time. It does not choose between those two clocks, and it does not mention a configuration changed later. |
| Question | Should fantasy-point deltas use the scoring configuration from when the original matchup was scored, and ignore scoring rules that were changed later? |
| Yes | RULE-SCR-05 becomes Confirmed. Today’s configuration is not used to recompute that event. |
| No | Name the other clock (game time, or the configuration in force today) before scoring stories are baselined. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-03, WF-SC-04, US-09, RULE-SCR-05 |

### Q-12 Player or event cannot be identified

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | Silent. Processing says to identify the player and the original event, and to validate the correction. It does not name the failure outcome. |
| Question | If the player or the original statistical event cannot be identified, should the correction stay Pending and not be applied? |
| Yes | RULE-VAL-01 becomes Confirmed. No partial stat write. |
| No | Name the other outcome (drop the message, or a new status) before intake can be baselined. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-01, US-02, RULE-VAL-01, RULE-STA-01 |

### Q-13 Missing sections 6 and 8

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | The Word document numbers sections 1, 2, 3, 4, 5, 7, 9, 10, and 11. Sections 6 and 8 have no body. |
| Question | Are sections 6 and 8 only a numbering gap, with no missing requirements? |
| Yes | Coverage is complete for SRC-STAT-001. No further extract is required for those numbers. |
| No | The owner supplies the missing section text. RM-01 runs again before baseline. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | RM-01, source-coverage table. No product rule. Coverage accepted. |

### Q-14 The cited picture

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | The document lists `Stat_Correction.jpg` as a source. That file is not in this folder. |
| Question | Does Stat_Correction.jpg add no requirements beyond the text in the Word document? |
| Yes | The Word text remains the sole source for this package. |
| No | Add the picture to the folder. RM-01 extracts anything it shows that the text does not. |
| Recommendation | Yes, until a different picture is provided. |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | RM-01, README source list. |

### Q-15 Break-glass standings after the cutoff

| | |
|---|---|
| Status | Confirmed |
| Asked | 2026-12-07 |
| Source position | Pre-cutoff automatic processing updates active league standings. Break-glass names active matchups and the NFL record. It does not name standings. |
| Question | After a break-glass correction updates active matchup scores, should active league standings be updated to match those scores? |
| Yes | IMP-05 on the break-glass column is Update. Standings stay aligned with the matchups break-glass just changed. |
| No | Break-glass may change active matchup scores and leave standings as they were. IMP-05 for break-glass stays unchanged. Call out that scores and standings can then disagree. |
| Recommendation | Yes |
| Answer | Yes |
| Answered on | 2026-12-07 |
| Answered by | Requester |
| Affects | WF-SC-06, US-13, IMP-05 |

## Assumptions that were not separate questions

Overturning one is a decision-log entry and a version bump.

| Id | Status | Detail | Used by |
|---|---|---|---|
| ASM-01 | Still open | When Sportradar sends no reason, the System Processed reason is `Sportradar stat correction`. | WF-SC-07 |
| ASM-02 | Accepted with Q-03 | Break-glass Apply requires a corrected value and a reason. Reject requires a reason and does not require a corrected value. | WF-SC-06 |
| ASM-03 | Accepted with Q-09 | The cutoff time zone is America/New_York, including daylight saving, because the source says ET. | RULE-CUT-01 |
| ASM-04 | Still open | A break-glass submit whose delta is zero is still audited. Scores do not move. | WF-SC-06 |

## Decision log

| # | Date | Decision | Context | Options | Decided by | Outcome |
|---|---|---|---|---|---|---|
| D-00 | 2026-12-07 | Draft 0.1 follows every recommendation above so the workflows are readable. | 15 questions were unanswered at draft time. | Wait for answers before writing any flow, or write the recommended flow and tag it Assumed. | Requirements draft | Superseded by D-01. The draft text was kept because every answer was Yes. |
| D-01 | 2026-12-07 | Accept Q-01 through Q-15 as Yes and baseline the requirements at version 1.0. | The requester answered the confirmation set. Each answer matched the recommendation. | Keep draft 0.1 unapproved, or promote the same wording to baseline 1.0. | Requester | CR-002. Linked rules are Confirmed. ASM-01 and ASM-04 remain open. |

Baselined rules are owner-accepted. ASM-01 and ASM-04 are the only items still open, and neither blocks the correction paths above.
