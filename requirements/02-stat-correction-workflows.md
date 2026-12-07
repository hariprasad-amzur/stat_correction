# Stat Correction product workflows

Package version 1.0 · 2026-12-07 · Status: Baselined

These workflows describe how a correction is handled. They cite rule ids in [03-requirements-specification.md](03-requirements-specification.md). Query ids cite the decision that confirmed the step on 2026-12-07.

Actors: Sportradar feed, the automatic processor, Admin, Super Admin, and the original owner (a data subject, not an operator). The current owner after a sale does not receive historical points (RULE-OWN-03).

```mermaid
flowchart TD
  recv[WF-SC-01 Receive] --> valid[WF-SC-01 Validate player and event]
  valid -->|identified| classify[WF-SC-02 Classify]
  valid -->|not identified| pending[Stay Pending]
  classify -->|identical replay| hist[WF-SC-07 History only]
  classify -->|new or revised| cut[WF-SC-03 Cutoff]
  cut -->|before Tuesday 12:00 PM ET| pre[WF-SC-04 Full fantasy apply]
  cut -->|at or after cutoff| post[WF-SC-05 NFL record only]
  pre --> audit[WF-SC-07 System audit]
  post --> audit
  hist --> audit
  bg[WF-SC-06 Break-glass] --> auditbg[WF-SC-07 Break-glass audit]
```

The guard inside WF-SC-04, WF-SC-05, and WF-SC-06 is the impact matrix. An area marked unchanged is left as it was on every path.

---

## WF-SC-01 Receive and validate

**Trigger.** A player-stat correction arrives from Sportradar, or an Admin / Super Admin opens the break-glass popup. Break-glass continues in WF-SC-06 after the same player and event checks.

**Input.** Player, original statistical event, corrected statistics, incident id when the feed or popup has one, and the receipt timestamp in America/New_York.

**Steps.**

1. Store the correction as Pending (RULE-STA-01). Pending means it is waiting to be applied.
2. Bind it to the player and to the original statistical event (source processing steps).
3. Check that the correction is for that player and that the corrected statistics belong to that player (RULE-PLAY-01, RULE-PLAY-02).
4. If the event is reassigned to another player, follow WF-SC-04 / WF-SC-05 ownership for both players (RULE-PLAY-03, Q-04).
5. If the player or the original event cannot be identified, stop. Leave the correction Pending and do not change statistics or scores (RULE-VAL-01, Q-12).
6. Pass an identified correction to WF-SC-02.

**Exit.** Pending and identified, or Pending and blocked on identity.

---

## WF-SC-02 Classify duplicate or revision

**Trigger.** WF-SC-01 produced an identified correction.

**Decided in Q-01 (Yes, 2026-12-07).** Section 4.C forbids applying the same fantasy points twice and separates a revision from a duplicate. Section 4.F processes every correction inside the cutoff, including more than one correction of the same event. The baselined reading skips an identical replay and still applies every revised value.

**Steps.**

1. Compare the receipt with corrections already Applied for that incident and event.
2. **Identical replay.** The same incident and the same corrected value are already Applied. Append the receipt to correction history. Do not add the fantasy points again. Do not open a second Applied outcome. This check runs before and after the cutoff, so the NFL-record path cannot double-count either.
3. **Revised correction.** The same event arrives with a different corrected value. Treat it as its own correction. The fantasy-point change is the delta from the last applied value to the new value (RULE-DUP-03, RULE-SCR-02).
4. **New correction.** No Applied correction exists for that event. Process it.
5. There is no cap on how many new or revised corrections are processed inside the cutoff (RULE-MUL-01).

**Exit.** Either history-only (identical replay) or a correction that WF-SC-03 may route.

The rejected alternative, applying an identical replay a second time, was closed by Q-01. Reopening it requires RM-07.

---

## WF-SC-03 Route on the cutoff

**Trigger.** WF-SC-02 classified the correction as new or revised.

**Clock.** Tuesday, 12:00 PM America/New_York, including US daylight saving (RULE-CUT-01). Receipts before that instant take the full path. A receipt at exactly 12:00:00.000 PM is after the cutoff (Q-09, confirmed).

**Steps.**

1. Take the receipt timestamp in America/New_York.
2. If it is strictly before Tuesday 12:00:00.000 PM ET, route to WF-SC-04.
3. If it is at or after that instant, route to WF-SC-05.
4. Break-glass does not use this automatic route. WF-SC-06 has its own impact column.

**Exit.** One of the two automatic paths.

**Scoring clock, separate from the cutoff clock.** Fantasy-point math uses the scoring configuration from when the original matchup was scored, including after someone later changes the scoring rules (RULE-SCR-05, Q-11).

---

## WF-SC-04 Apply before the cutoff

**Trigger.** Receipt is before the cutoff, and the correction is new or revised.

**Steps.**

1. Find every active league affected by the player and the event (RULE-LGE-01). An active league is one that is not Upcoming, Completed, or Dissolved.
2. Inside those leagues, select matchups that are still active. Completed matchups stay unchanged, including completed matchups inside an active league (IMP-06).
3. Leave live, qualified, and completed playoff matchups unchanged (IMP-09, Q-10).
4. For each selected matchup, find who owned the player when the event occurred (RULE-OWN-01).
5. Apply the correction to that original owner (RULE-OWN-02). If the player was sold later, the buyer does not receive the historical points (RULE-OWN-03).
6. If nobody owned the player at the event, update NFL statistics only and leave matchup scores and standings unchanged (RULE-OWN-04, Q-05).
7. Compute the fantasy-point delta from the corrected statistics, using the historical matchup scoring configuration (RULE-SCR-01, RULE-SCR-02, RULE-SCR-05). The delta may raise or lower points. Unrelated scoring periods stay as they were (RULE-SCR-03).
8. On success, update player statistics, league fantasy points, active matchup scores, and active league standings (IMP-01 through IMP-05, pre-cutoff column).
9. Leave the unchanged areas in the impact matrix as they were: wallets, trades, buy/sell, ownership records, player price, and preserved history.
10. If any selected league cannot be updated, update none of them and leave the correction Pending (RULE-LGE-03, Q-08).
11. On full success, set status to Applied (RULE-STA-02) and continue to WF-SC-07.

**Exit.** Applied, or still Pending after a failed multi-league apply.

**Worked example from the source.** User A owns Player X and later sells Player X. A correction for an event in User A’s ownership window is applied to User A.

**Reassignment (Q-04).** When the event moves from Player A to Player B, remove that event’s fantasy impact from Player A’s original owner and add Player B’s impact to Player B’s original owner. Both sides use the same cutoff column.

---

## WF-SC-05 Apply after the cutoff

**Trigger.** Receipt is at or after Tuesday 12:00 PM ET, and the correction is new or revised.

**Steps.**

1. Run the same player, duplicate, ownership, and historical-scoring checks as WF-SC-04. Ownership still determines the NFL fantasy-point record. It does not open a matchup update.
2. Update the player’s corrected statistics (IMP-01).
3. Update fantasy points on the NFL record in the Scoring & Stats module only (IMP-03).
4. Leave league fantasy points, active matchup scores, and active league standings unchanged (IMP-02, IMP-04, IMP-05, post-cutoff column).
5. Leave every other excluded area unchanged. The source states this directly.
6. On success, set status to Applied. Applied on this path means the NFL-record update succeeded. It does not mean matchups were updated.
7. Continue to WF-SC-07.

**Exit.** Applied on the NFL-record path, with matchups and standings untouched.

**Later fantasy repair.** A post-cutoff fantasy change, when one is authorized, goes through WF-SC-06 rather than through this automatic path (Q-02, Q-15).

---

## WF-SC-06 Break-glass correction

**Trigger.** An authorized Admin or Super Admin chooses the break-glass action in the Scoring & Stats module (RULE-ADM-03, RULE-BG-05).

**Who.** Admin and Super Admin. The reason is mandatory.

**Steps.**

1. Open the break-glass popup from the admin panel.
2. Show read-only: player name, game / match, event type, original value, incident id (RULE-BG-01).
3. Accept an editable corrected value (RULE-BG-02).
4. Require a reason before a decision can be saved (RULE-BG-03).
5. Show the fantasy-point impact preview as an auto-filled delta. The operator does not type the delta (RULE-BG-04).
6. Show impact context for active matchups in active leagues, resolved with original ownership, and for the NFL record in the admin Scoring & Stats module.
7. **Apply.** Require both a corrected value and a reason (ASM-02). Run player and ownership checks. Then apply the break-glass column of the impact matrix:
   - Update the NFL record in Scoring & Stats.
   - Update active matchup scores in active leagues for the original owner, including after the cutoff (Q-02, confirmed).
   - Update active league standings to match those scores (Q-15, confirmed).
   - Leave completed matchups unchanged (Q-06).
   - Leave playoffs, wallets, trades, price, ownership records, and the rest of preserved history unchanged.
8. **Reject.** Require a reason. A corrected value is not required (ASM-02). Write the audit row, set status to Rejected, and leave statistics, points, matchups, and standings unchanged (RULE-STA-03, Q-03).
9. Record the operator’s name, role, timestamp, and reason.
10. Continue to the Admin Break-Glass tab in WF-SC-07.

**Exit.** Applied or Rejected, with an audit row either way.

**Zero delta.** If the admin submits the value that is already applied, the delta is zero and scores do not move. The action is still audited because a person gave a reason (ASM-04).

---

## WF-SC-07 Audit and correction history

**Trigger.** Any terminal outcome: Applied, Rejected, or an identical replay that did not change points.

**Steps.**

1. Keep the original statistical event and append this correction to its history (RULE-SCR-04). An identical replay is part of that history even though points are not added again.
2. Write the outcome to one of the two tabs. The tabs stay separate (RULE-AUD-01).

**System Processed tab** (automatic paths and identical replays):

Timestamp, incident id, reason, player, game / match, event type, original value, corrected value, fantasy-points delta, status.

**Admin Break-Glass tab:**

Admin name, admin role, timestamp, NFL player name, game / match, event type, original value, corrected value, fantasy points, reason, correction status.

3. Store original-owner details and affected-league details for traceability. Omit them from both tabs (RULE-AUD-04, Q-07, confirmed). The GPI note removes them from the screen. The stored record keeps them.
4. If the feed sends no reason, store `Sportradar stat correction` on the system tab (ASM-01).

**Exit.** History contains the original event and this receipt. Exactly one tab holds the visible row.

**Preserved history, separate from correction history.** XP, badges, playoffs, wallets, leagues, trades, matchups, and transactions that were already settled stay as they were. Correction history is the new audit of the correction itself. The two uses of “history” in the source are kept distinct so a later editor does not overwrite settled results while “maintaining history.”
