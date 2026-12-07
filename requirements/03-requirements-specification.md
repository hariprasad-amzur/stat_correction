# Stat Correction requirements specification

Package version 1.0 · 2026-12-07 · Status: Baselined

Source: SRC-STAT-001, `F2MX _ Stat Correction (In-scope & Out-scope).docx`.

A rule marked **Confirmed** is either stated by the source or accepted by the requester’s Yes on 2026-12-07. The query id on a row is the decision that fixed it. See [05-open-queries.md](05-open-queries.md).

Verification for every rule below is a test, except the source-coverage table, which is an inspection.

## 1. Business need

Stat Correction corrects player statistics and the fantasy scoring that depends on them. It leaves settled commercial records and finished competitions as they were.

| Id | Statement | Status |
|---|---|---|
| BR-01 | The product shall correct a player’s statistics and the fantasy points that come from the corrected event. | Confirmed |
| BR-02 | The product shall leave historical buy and sell transactions, trade prices, wallet transactions, original ownership records, completed matchups, completed leagues, and dissolved leagues as they were. | Confirmed |
| BR-03 | The product shall accept corrections from the Sportradar feed and from an authorized Admin or Super Admin through break-glass. | Confirmed |
| BR-04 | The product shall attribute fantasy scoring to the user who owned the player when the event occurred. | Confirmed |
| BR-05 | The product shall apply automatic fantasy matchup and standings updates only when the correction is received before the cutoff. | Confirmed |
| BR-06 | The product shall show system-processed corrections and break-glass corrections on separate audit tabs. | Confirmed |

Success for this release is: a pre-cutoff correction changes the original owner’s active matchup and the standings that depend on it; a post-cutoff feed correction changes the NFL record only; break-glass is attributable to a named admin and a reason; excluded records compare equal before and after.

Stakeholders are not named in the source. Roles used here: product owner (answers the register), domain reviewer (fantasy and league rules), Admin, Super Admin, and the feed.

Constraints stated by the source: cutoff Tuesday 12:00 PM America/New_York; scoring configuration from the original game or matchup time; two audit presentations.

## 2. Glossary

| Term | Meaning | Status |
|---|---|---|
| Statistical event | The original play or stat occurrence being corrected. | Confirmed |
| Incident id | The identifier shown on break-glass and on the system audit tab. | Confirmed |
| Fantasy-point delta | The points difference caused by this corrected value against the last applied value. Unrelated periods are left as they were. The delta may be positive or negative. | Confirmed |
| Original owner | The user who owned the player when the event occurred. | Confirmed |
| Current owner | The user who owns the player now. A later sale does not make this user the recipient of the historical correction. | Confirmed |
| Active league | A league that is not Upcoming, Completed, or Dissolved. | Confirmed, from the out-of-scope league list |
| Active matchup | A matchup that is still in progress inside an active league. A completed matchup is not active, even inside an active league. | Confirmed by the “completed matchups in active leagues” exclusion |
| NFL record | The player statistic and its fantasy points in the Scoring & Stats module, distinct from a league matchup score. | Confirmed |
| Cutoff | Tuesday, 12:00 PM America/New_York. A receipt at exactly 12:00:00.000 PM is after the cutoff (Q-09). | Confirmed |
| Break-glass | A manual correction by an Admin or Super Admin, with a mandatory reason. | Confirmed |
| Correction history | The original event plus each later receipt. This is not the settled XP, badge, wallet, or matchup history, which stays unchanged. | Confirmed |
| Playoff matchup | A live, qualified, or completed playoff. Left unchanged (Q-10). | Confirmed |

## 3. Actors

| Actor | May do |
|---|---|
| Sportradar | Submit a feed correction. |
| Automatic processor | Validate, classify, route on the cutoff, apply the allowed column of the impact matrix, and write the system tab. |
| Admin, Super Admin | View corrections, open break-glass, apply or reject, and appear on the break-glass tab. |
| Original owner | Receive the fantasy delta when the path allows fantasy updates. Not an operator. |
| Current owner | No historical fantasy delta from an event that occurred under a previous owner. |

## 4. Business rules

### Player

| Id | The system shall | Source | Status |
|---|---|---|---|
| RULE-PLAY-01 | Apply the correction to the player the event belongs to. | 4.A | Confirmed |
| RULE-PLAY-02 | Keep the corrected statistics on that same player. | 4.A | Confirmed |
| RULE-PLAY-03 | When an event is reassigned, remove its fantasy impact from the first player’s original owner and add the new impact to the second player’s original owner. | 4.A | Confirmed, Q-04 |

### Ownership

| Id | The system shall | Source | Status |
|---|---|---|---|
| RULE-OWN-01 | Identify the user who owned the player when the event occurred. | 4.B | Confirmed |
| RULE-OWN-02 | Apply the fantasy correction to that original owner. | 4.B | Confirmed |
| RULE-OWN-03 | Leave the current owner’s historical scoring unchanged when they bought the player after the event. | 4.B, worked example | Confirmed |
| RULE-OWN-04 | When nobody owned the player at the event, update NFL statistics and leave matchup scores and standings unchanged. | Silent | Confirmed, Q-05 |

### Duplicate and repeat corrections

| Id | The system shall | Source | Status |
|---|---|---|---|
| RULE-DUP-01 | Treat a receipt as a duplicate when the same incident and the same corrected value are already Applied. | 4.C | Confirmed, Q-01 |
| RULE-DUP-02 | Leave fantasy points unchanged for that duplicate. | 4.C | Confirmed, Q-01 |
| RULE-DUP-03 | Treat a different corrected value for the same event as a revision, and apply the delta from the last applied value to the new value. | 4.C | Confirmed, Q-01 |
| RULE-MUL-01 | Process every new or revised correction received before the cutoff, with no cap on how many. | 4.F | Confirmed, Q-01 |

### Scoring

| Id | The system shall | Source | Status |
|---|---|---|---|
| RULE-SCR-01 | Recompute fantasy points from the corrected statistics. | 4.D | Confirmed |
| RULE-SCR-02 | Apply only the fantasy-point delta. | 4.D | Confirmed |
| RULE-SCR-03 | Leave unrelated scoring periods unchanged. | 4.D | Confirmed |
| RULE-SCR-04 | Retain the original statistical event and append each correction to its history. | 4.D, processing steps | Confirmed |
| RULE-SCR-05 | Use the scoring configuration that was in effect for the matchup when it was originally scored, and ignore a configuration changed later. | 4.G | Confirmed, Q-11 |

### Leagues

| Id | The system shall | Source | Status |
|---|---|---|---|
| RULE-LGE-01 | Identify every active league the correction affects. | 4.E, processing steps | Confirmed |
| RULE-LGE-02 | Process the correction for each of those leagues. | 4.E | Confirmed |
| RULE-LGE-03 | When any selected league cannot be updated, update none of them and leave the correction Pending. | Silent | Confirmed, Q-08 |

### Cutoff

| Id | The system shall | Source | Status |
|---|---|---|---|
| RULE-CUT-01 | Evaluate the cutoff at Tuesday 12:00 PM America/New_York, including daylight saving. | 5 | Confirmed. Time zone detail is ASM-03. |
| RULE-CUT-02 | Route a receipt strictly before that instant to the pre-cutoff column of the impact matrix. | 5 | Confirmed |
| RULE-CUT-03 | Route a receipt at or after that instant to the post-cutoff column. | 5 | Confirmed, Q-09 |

### Status

| Id | The system shall | Source | Status |
|---|---|---|---|
| RULE-STA-01 | Keep a correction Pending while it is waiting to be applied. | 7 | Confirmed |
| RULE-STA-02 | Set Applied when every update allowed for that path has succeeded. On the post-cutoff feed path, Applied means the NFL record was updated. | 7 | Confirmed |
| RULE-STA-03 | Set Rejected when break-glass is declined, write the audit row, and leave statistics, points, matchups, and standings unchanged. | 10, conflicts with 7 | Confirmed, Q-03 |

### Admin visibility

| Id | The system shall | Source | Status |
|---|---|---|---|
| RULE-ADM-01 | Show stat corrections in the Scoring & Stats module. | 9 | Confirmed |
| RULE-ADM-02 | Show correction details and processing status there. | 9 | Confirmed |
| RULE-ADM-03 | Provide a break-glass correction action. | 9 | Confirmed |
| RULE-ADM-04 | Capture the reason for a break-glass intervention. | 9, 10 | Confirmed |

### Break-glass

| Id | The system shall | Source | Status |
|---|---|---|---|
| RULE-BG-01 | Show player name, game / match, event type, original value, and incident id as read-only. | 10 | Confirmed |
| RULE-BG-02 | Accept a corrected value from the admin. | 10 | Confirmed |
| RULE-BG-03 | Require a reason before Apply or Reject is saved. | 10 | Confirmed |
| RULE-BG-04 | Auto-fill the fantasy-point impact preview from the delta. The admin does not type it. | 10 | Confirmed |
| RULE-BG-05 | Allow only Admin and Super Admin to complete the action, and record name, role, and timestamp. | 10 | Confirmed |
| RULE-BG-06 | On Apply after the cutoff, update active matchup scores in active leagues for the original owner. | 10 impact list | Confirmed, Q-02 |

### Audit

| Id | The system shall | Source | Status |
|---|---|---|---|
| RULE-AUD-01 | Keep a System Processed tab and an Admin Break-Glass tab. | 11 | Confirmed |
| RULE-AUD-02 | On the system tab, show timestamp, incident id, reason, player, game / match, event type, original value, corrected value, fantasy-points delta, and status. | 11 | Confirmed |
| RULE-AUD-03 | On the break-glass tab, show admin name, admin role, timestamp, NFL player, game / match, event type, original value, corrected value, fantasy points, reason, and correction status. | 11 | Confirmed |
| RULE-AUD-04 | Store original ownership and affected-league details, and omit them from both tabs. | 11 note | Confirmed, Q-07 |

### Identity failure

| Id | The system shall | Source | Status |
|---|---|---|---|
| RULE-VAL-01 | When the player or the original event cannot be identified, leave the correction Pending and leave statistics and scores unchanged. | Silent | Confirmed, Q-12 |

## 5. Impact matrix

This matrix is normative. The three apply workflows read their column and do nothing else.

Update = write the corrected value for the original owner where a person is involved. Unchanged = the stored value compares equal before and after.

| Id | Area | Before cutoff, automatic | After cutoff, automatic | Break-glass Apply |
|---|---|---|---|---|
| IMP-01 | Player statistics | Update | Update | Update |
| IMP-02 | Fantasy points in league scoring | Update | Unchanged | Update |
| IMP-03 | Fantasy points on the NFL record in Scoring & Stats | Update | Update | Update |
| IMP-04 | Active matchup scores in active leagues | Update | Unchanged | Update (Q-02 confirmed) |
| IMP-05 | Active league standings | Update | Unchanged | Update (Q-15 confirmed) |
| IMP-06 | Completed matchups, including inside an active league | Unchanged | Unchanged | Unchanged (Q-06 confirmed) |
| IMP-07 | Upcoming, completed, and dissolved leagues | Unchanged | Unchanged | Unchanged |
| IMP-08 | Wallets, trades, buy/sell transactions, trade prices, ownership records | Unchanged | Unchanged | Unchanged |
| IMP-09 | Settled history: XP, badges, playoffs (live, qualified, completed), closed matchups, historical results, historical standings, transactions | Unchanged | Unchanged | Unchanged (Q-10 confirmed) |
| IMP-10 | Player price | Unchanged | Unchanged | Unchanged |

Break-glass Reject writes an audit row and uses Unchanged for every impact row (Q-03).

An identical replay writes history and uses Unchanged for every impact row (Q-01).

## 6. Epics and user stories

Priority is Must for in-scope behavior. Exclusions are Won’t for this release and remain specified in the impact matrix so they are not built by accident. Story points are not set.

### EPIC-SC-1 Intake and validation

Objective: a feed correction becomes a Pending, identified, classified correction, or it stays Pending with nothing applied.

| Story | Title |
|---|---|
| US-01 | Receive a Sportradar correction |
| US-02 | Validate the player and the event |
| US-03 | Classify a duplicate or a revision |
| US-04 | Reassign an event to another player |

#### US-01 Receive a Sportradar correction

**As a** scoring operator, **I want** feed corrections to be stored as soon as they arrive, **so that** nothing is applied before it is validated and nothing is lost.

- **AC-01-1.** Given a Sportradar correction payload, when it is received, then a Pending correction record exists with the player, event, corrected statistics, incident id, and receipt time.
- **AC-01-2.** Given that record, when no further step has succeeded, then statistics, fantasy points, matchups, and standings are unchanged.

Depends on BR-03, RULE-STA-01. Planned test TC-US-01.

#### US-02 Validate the player and the event

**As a** scoring operator, **I want** a correction to bind to the right player and event, **so that** another player’s record is left as it was.

- **AC-02-1.** Given a payload whose player and event both exist, when validation runs, then the correction remains bound to that pair and may proceed to classification.
- **AC-02-2.** Given a payload whose player or original event cannot be identified, when validation runs, then the correction stays Pending and no statistic or score changes (Q-12).

Depends on RULE-PLAY-01, RULE-PLAY-02, RULE-VAL-01. Planned test TC-US-02.

#### US-03 Classify a duplicate or a revision

**As a** league participant, **I want** the same points correction to count once, **so that** a replayed feed message does not move my matchup twice.

- **AC-03-1.** Given an Applied correction with the same incident and the same corrected value, when the same payload arrives again, then fantasy points stay the same and the new receipt is appended to correction history (Q-01).
- **AC-03-2.** Given an Applied correction for an event, when a new corrected value arrives for that event, then the points change equals the delta from the last applied value to the new value (Q-01).
- **AC-03-3.** Given several different revisions before the cutoff, when they arrive in order, then each revision is processed. There is no maximum count (Q-01).

Depends on RULE-DUP-01, RULE-DUP-02, RULE-DUP-03, RULE-MUL-01. Planned test TC-US-03.

#### US-04 Reassign an event to another player

**As a** league participant, **I want** a reassigned play to leave the first player and land on the second, **so that** each original owner’s score matches the official event.

- **AC-04-1.** Given Player A’s original owner received points for the event, when the event is reassigned to Player B, then those points are removed from Player A’s original owner and the corrected points are added to Player B’s original owner (Q-04).
- **AC-04-2.** Given the receipt is after the cutoff, when the same reassignment arrives on the feed, then only the two NFL records change. Matchup scores stay as they were.

Depends on RULE-PLAY-03. Planned test TC-US-04.

### EPIC-SC-2 Cutoff and impact

Objective: the receipt clock selects one column of the impact matrix, and every other cell stays unchanged.

| Story | Title |
|---|---|
| US-05 | Route on the cutoff |
| US-06 | Apply the pre-cutoff column |
| US-07 | Apply the post-cutoff column |
| US-11 | Leave excluded records unchanged |

#### US-05 Route on the cutoff

**As a** scoring operator, **I want** the Tuesday cutoff to choose the path, **so that** late feed corrections do not reopen league scores.

- **AC-05-1.** Given a new correction received at 11:59:59 AM ET on Tuesday, when it is routed, then it is eligible for the pre-cutoff column.
- **AC-05-2.** Given a new correction received at 12:00:00 PM ET on Tuesday, when it is routed, then it is eligible for the post-cutoff column only (Q-09).
- **AC-05-3.** Given a correction received on Wednesday, when it is routed, then it uses the post-cutoff column.

Depends on RULE-CUT-01, RULE-CUT-02, RULE-CUT-03. Planned test TC-US-05.

#### US-06 Apply the pre-cutoff column

**As a** league participant who owned the player at the time of the event, **I want** an early correction to update my active matchup and my standings, **so that** the league follows the corrected statistics.

- **AC-06-1.** Given a validated new correction before the cutoff, an active league, and an active matchup, when processing succeeds, then player statistics, league fantasy points, that matchup score, and the league standings reflect the delta, and the status is Applied.
- **AC-06-2.** Given the same correction, when processing succeeds, then IMP-06 through IMP-10 compare equal to their previous values.

Depends on IMP-01 through IMP-05, pre-cutoff column. Planned test TC-US-06.

#### US-07 Apply the post-cutoff column

**As a** scoring operator, **I want** a late feed correction to fix the NFL record, **so that** official stats are current without moving league scores.

- **AC-07-1.** Given a validated new correction at or after the cutoff, when automatic processing succeeds, then player statistics and the NFL-record fantasy points in Scoring & Stats are updated, and the status is Applied.
- **AC-07-2.** Given that success, when league fantasy points, active matchup scores, and active league standings are compared, then they equal their previous values.

Depends on IMP-01 through IMP-05, post-cutoff column. Planned test TC-US-07.

#### US-11 Leave excluded records unchanged

**As a** league participant with a finished matchup, **I want** a later stat correction to leave that result alone, **so that** settled weeks, playoffs, wallets, and prices stay as they were.

- **AC-11-1.** Given a completed matchup inside an otherwise active league, when any automatic or break-glass Apply runs, then that matchup score is unchanged (Q-06).
- **AC-11-2.** Given a live, qualified, or completed playoff, when any path runs, then that playoff is unchanged (Q-10).
- **AC-11-3.** Given wallets, trades, buy/sell rows, ownership rows, player price, XP, and previously awarded badges, when any path runs, then each of those records is unchanged.

Depends on IMP-06 through IMP-10, BR-02. Planned test TC-US-11.

### EPIC-SC-3 Ownership and scoring

Objective: points follow the original owner and the historical scoring rules, across every affected active league.

| Story | Title |
|---|---|
| US-08 | Attribute points to the original owner |
| US-09 | Apply the historical points delta |
| US-10 | Fan out across active leagues |

#### US-08 Attribute points to the original owner

**As a** user who owned the player during the game and later sold them, **I want** the correction on my score, **so that** the buyer does not inherit a game they did not own.

- **AC-08-1.** Given User A owned Player X at the event and later sold Player X to User B, when a pre-cutoff correction for that event is applied, then the delta is on User A and User B’s score for that event is unchanged.
- **AC-08-2.** Given nobody owned the player at the event, when the correction is applied, then NFL statistics are updated and matchup scores and standings are unchanged (Q-05).

Depends on RULE-OWN-01, RULE-OWN-02, RULE-OWN-03, RULE-OWN-04. Planned test TC-US-08.

#### US-09 Apply the historical points delta

**As a** league participant, **I want** the points change to use the scoring rules from that matchup, **so that** a rule edited this week does not rewrite that game.

- **AC-09-1.** Given a corrected stat line, when fantasy points are updated, then the matchup changes by the delta only.
- **AC-09-2.** Given a scoring configuration that was edited after the matchup was scored, when the delta is computed, then the configuration from the original scoring of that matchup is the one used (Q-11).
- **AC-09-3.** Given the correction touches one scoring period, when it is applied, then other scoring periods are unchanged.

Depends on RULE-SCR-01, RULE-SCR-02, RULE-SCR-03, RULE-SCR-05. Planned test TC-US-09.

#### US-10 Fan out across active leagues

**As a** participant in more than one league that used that player, **I want** each active league updated together, **so that** one league is not corrected while another is left behind.

- **AC-10-1.** Given three active leagues with an active matchup affected by the player, when a pre-cutoff correction succeeds, then all three matchups reflect the delta.
- **AC-10-2.** Given one of those leagues fails during apply, when processing ends, then none of the three leagues have changed and the correction is still Pending (Q-08).
- **AC-10-3.** Given one of the leagues is completed or dissolved, when processing runs, then that league is skipped and the active leagues are still eligible.

Depends on RULE-LGE-01, RULE-LGE-02, RULE-LGE-03, IMP-07. Planned test TC-US-10.

### EPIC-SC-4 Admin, break-glass, and audit

Objective: an authorized person can see corrections, apply or reject a break-glass change with a reason, and both paths remain separately auditable.

| Story | Title |
|---|---|
| US-12 | View corrections in Scoring & Stats |
| US-13 | Apply a break-glass correction |
| US-14 | Reject a break-glass correction |
| US-15 | Read the system audit tab |
| US-16 | Read the break-glass audit tab |
| US-17 | Keep correction history |

#### US-12 View corrections in Scoring & Stats

**As an** Admin, **I want** corrections and their status in Scoring & Stats, **so that** I can see what the feed did before I intervene.

- **AC-12-1.** Given corrections in Pending, Applied, and Rejected, when an Admin opens Scoring & Stats, then each row shows its details and status.
- **AC-12-2.** Given that screen, when it renders, then a break-glass action is available to Admin and Super Admin.

Depends on RULE-ADM-01, RULE-ADM-02, RULE-ADM-03. Planned test TC-US-12.

#### US-13 Apply a break-glass correction

**As a** Super Admin, **I want** to correct a value with a reason and see the points delta before I confirm, **so that** an authorized fix is deliberate and explained.

- **AC-13-1.** Given the popup, when it opens, then player name, game / match, event type, original value, and incident id are read-only, the corrected value is editable, the reason is empty and required, and the points preview is filled by the system.
- **AC-13-2.** Given a corrected value and a reason, and a receipt after the cutoff, when Apply is confirmed, then the NFL record is updated and the active matchup scores for the original owner are updated (Q-02).
- **AC-13-3.** Given AC-13-2 succeeded, when standings are read, then active league standings match the updated matchup scores (Q-15).
- **AC-13-4.** Given a missing reason, when Apply is attempted, then nothing is saved.

Field catalog:

| Field | Access | Required to Apply |
|---|---|---|
| Player name | Read-only | Shown |
| Game / match | Read-only | Shown |
| Event type | Read-only | Shown |
| Original value | Read-only | Shown |
| Incident id | Read-only | Shown |
| Corrected value | Editable | Yes (ASM-02) |
| Reason | Editable | Yes |
| Fantasy-point impact preview | Auto-filled | Display only |

Depends on RULE-BG-01 through RULE-BG-06, RULE-ADM-04, IMP-04, IMP-05. Planned test TC-US-13.

#### US-14 Reject a break-glass correction

**As an** Admin, **I want** to decline a break-glass correction with a reason, **so that** the decision is recorded and the scores stay as they were.

- **AC-14-1.** Given a reason and no corrected value, when Reject is confirmed, then the status is Rejected, the audit tab has the row, and statistics, points, matchups, and standings are unchanged (Q-03).
- **AC-14-2.** Given no reason, when Reject is attempted, then nothing is saved.

Depends on RULE-STA-03, RULE-BG-03. Planned test TC-US-14.

#### US-15 Read the system audit tab

**As an** Admin, **I want** a tab of feed-processed corrections, **so that** I can separate them from manual ones.

- **AC-15-1.** Given an Applied feed correction, when the System Processed tab is opened, then the row shows timestamp, incident id, reason, player, game / match, event type, original value, corrected value, fantasy-points delta, and status.
- **AC-15-2.** Given a feed payload with no reason, when the row is stored, then the reason is `Sportradar stat correction` (ASM-01).

Depends on RULE-AUD-01, RULE-AUD-02. Planned test TC-US-15.

#### US-16 Read the break-glass audit tab

**As a** product owner, **I want** the admin’s identity and reason stored with the change, **so that** a break-glass action can be explained later.

- **AC-16-1.** Given an Applied or Rejected break-glass action, when the Admin Break-Glass tab is opened, then the row shows admin name, role, timestamp, player, game / match, event type, original value, corrected value, fantasy points, reason, and status.
- **AC-16-2.** Given ownership and affected-league details were used to apply the change, when either tab is shown, then those two details are absent from the tab and still present in the stored record (Q-07).

Depends on RULE-AUD-03, RULE-AUD-04. Planned test TC-US-16.

#### US-17 Keep correction history

**As an** auditor, **I want** the original event and every receipt kept, **so that** a later revision can be explained from the last applied value.

- **AC-17-1.** Given an event that is corrected twice with two different values, when history is read, then the original event and both receipts are present, in order.
- **AC-17-2.** Given an identical replay, when history is read, then the replay is present and the Applied points were not incremented a second time.

Depends on RULE-SCR-04, RULE-DUP-02. Planned test TC-US-17.

## 7. Status model

```mermaid
stateDiagram-v2
  [*] --> Pending: correction received
  Pending --> Applied: allowed updates succeeded
  Pending --> Rejected: break-glass declined
  Pending --> Pending: identity unknown or a league apply failed
```

Applied and Rejected are terminal for that receipt. A later revision is a new receipt. It does not reopen the previous row.

Rejected is part of the model. Q-03 was confirmed Yes on 2026-12-07.

## 8. Source coverage

| Source | Covered by |
|---|---|
| §1 Purpose and exclusions | BR-01, BR-02, IMP-06, IMP-07, IMP-08 |
| §2 Sportradar and break-glass | BR-03, US-01, US-13 |
| §3 Processing steps | WF-SC-01 through WF-SC-07 |
| §4.A Player | RULE-PLAY-01, RULE-PLAY-02, RULE-PLAY-03 |
| §4.B Ownership and the sale example | RULE-OWN-01, RULE-OWN-02, RULE-OWN-03, AC-08-1 |
| §4.C Duplicate | RULE-DUP-01, RULE-DUP-02, RULE-DUP-03, Q-01 |
| §4.D Scoring | RULE-SCR-01 through RULE-SCR-04 |
| §4.E Multiple leagues | RULE-LGE-01, RULE-LGE-02 |
| §4.F Multiple corrections | RULE-MUL-01, Q-01 |
| §4.G Historical scoring | RULE-SCR-05, Q-11 |
| §5 Cutoff and both impact lists | RULE-CUT-01, RULE-CUT-02, RULE-CUT-03, IMP-01 through IMP-10 |
| §6 | No body. Q-13 |
| §7 Statuses | RULE-STA-01, RULE-STA-02, Q-03 |
| §8 | No body. Q-13 |
| §9 Admin | RULE-ADM-01 through RULE-ADM-04 |
| §10 Break-glass flow and field list | RULE-BG-01 through RULE-BG-06, US-13, US-14 |
| §11 Both audit tabs and the GPI note | RULE-AUD-01 through RULE-AUD-04, Q-07 |
| Out of scope: price, league status, completed matchups, history | IMP-06 through IMP-10 |
| Cited picture `Stat_Correction.jpg` | Not extracted. Q-14 |

## 9. What this draft does not specify

The source does not define the feed payload schema, retry timing, who is notified, or retention length. Those stay unspecified until a source sentence or a new query exists. They are not filled in with invented values.
