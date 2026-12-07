# Management workflows

Package version 1.0 · 2026-12-07 · Status: Baselined

These seven workflows are how Stat Correction requirements are understood and kept current. They follow ISO/IEC/IEEE 29148 (elicit, analyze, specify, verify, validate, manage) and the project chain from business need to epic, user story, acceptance criteria, and traceability.

Roles:

| Role | Responsibility |
|---|---|
| Author | Extracts the source, writes rules and stories, keeps ids stable. |
| Product owner | Answers the yes/no register and approves a baseline. |
| Domain reviewer | Confirms fantasy, ownership, cutoff, and league behavior. |
| Engineering | Confirms a rule can be built and tested. Consulted on Q-08. |
| QA | Owns the planned test column in the traceability matrix. |

A workflow is finished only when its exit artifact exists in this folder. Conversation notes do not replace the register.

```mermaid
flowchart LR
  intake[RM-01 Intake] --> clarify[RM-02 Clarify]
  clarify --> analyze[RM-03 Analyze]
  analyze --> specify[RM-04 Specify]
  specify --> baseline[RM-05 Validate and baseline]
  baseline --> trace[RM-06 Trace]
  trace --> change[RM-07 Change control]
  change --> clarify
```

---

## RM-01 Intake

**Purpose.** Freeze a source and extract its statements without silently repairing them.

**Entry.** A new or revised source: the Word document, a GPI comment, or a decision already recorded in the query register.

**Steps.**

1. Copy the source into the project unchanged. The current evidence is `F2MX _ Stat Correction (In-scope & Out-scope).docx`, id SRC-STAT-001.
2. Give the source an id and a date. Do not edit the Word file to “clean up” numbering.
3. Extract each statement in source order. Keep section numbers, including gaps.
4. Mark three kinds of extract notes: conflict, missing definition, and numbering gap.
5. Pass the notes to RM-02. Do not resolve them inside the extract.

**Exit.** Source id recorded in the README, and an extract whose conflicts are visible. The specification’s source-coverage table is the maintained extract.

**Known extract notes from SRC-STAT-001.**

- Sections 6 and 8 are absent (Q-13).
- Section 7 lists Pending and Applied. Section 10 also lists Rejected (Q-03).
- Section 4.C says the same fantasy points must not be applied twice. Section 4.F says every correction inside the cutoff is processed, including repeated corrections of the same event (Q-01).
- `Stat_Correction.jpg` is named as a source and is not in the folder (Q-14).
- “Active league”, “active matchup”, “same correction”, and “revised correction” are used without definitions. Definitions in the specification are labeled as such.

---

## RM-02 Clarify

**Purpose.** Turn every gap into one yes/no question and keep the answer attached to the rules it changes.

**Entry.** Extract notes from RM-01, or a later change that creates a new gap.

**Steps.**

1. Write one question that a product owner can answer with Yes or No.
2. Record what Yes changes, what No changes, the recommended answer, and the rule ids it blocks.
3. State the source position: Conflicting, Silent, or a reading of an existing sentence.
4. Leave Status as Open until an answer is written in [05-open-queries.md](05-open-queries.md).
5. Tag every rule that depends on the question as Assumed. Do not present an assumption as confirmed text.
6. When the answer arrives, follow the update procedure in the query register. Then return to RM-03 for the affected rules only.

**Exit.** A register row with recommendation, impact, and status. No orphan question outside that file.

**Rule.** One question, one decision. A compound question is split so a No has a single meaning.

---

## RM-03 Analyze

**Purpose.** Turn statements into singular, testable rules and one impact matrix.

**Entry.** Extract plus any answers already on the register. Open questions stay attached; analysis does not wait for all of them.

**Steps.**

1. Name the actors and the records they may read or update.
2. Build the impact matrix: each affected area against pre-cutoff automatic, post-cutoff automatic, and break-glass.
3. Split compound sentences. “Update scores and standings” becomes one rule for scores and one rule for standings when the source treats them separately.
4. Write excluded areas as “leave unchanged”, with the same three columns.
5. Define terms that the source uses and does not define. Mark each definition Assumed until the owner confirms it, or Confirmed when the source already fixes the meaning.
6. Draw the status model from the statuses the source actually names, and flag any status that appears in only one section.

**Exit.** Rules and the impact matrix in [03-requirements-specification.md](03-requirements-specification.md), each with a source pointer and a status.

**Check before exit.** Every rule is necessary, singular, and verifiable. A rule that cannot be tested is sent back to RM-02.

---

## RM-04 Specify

**Purpose.** Publish the business need, epics, stories, and acceptance criteria the build will use.

**Entry.** Analyzed rules.

**Steps.**

1. Write the business requirements: the outcome, the two correction sources, the cutoff, ownership, and the audit split.
2. Group rules into epics. An epic is a body of behavior a reviewer can accept together.
3. Write each story as As a / I want / So that.
4. Write acceptance criteria as Given / When / Then. One criterion, one outcome.
5. Put field rules on the break-glass story: read-only, editable, mandatory, auto-filled.
6. Point every criterion at the rule or impact-row id it proves.
7. Set priority with MoSCoW. In-scope behavior is Must. Excluded behavior is Won’t for this release, and it remains specified so it is not built by accident.

**Exit.** Epics, stories, and acceptance criteria in the specification. Story points are left unset until a team estimates them. Invented points are not recorded.

---

## RM-05 Validate and baseline

**Purpose.** Prove the specification matches the source, then freeze a version.

**Entry.** Draft specification and the open-query register.

**Verification (wording).**

1. Forward check: every source section maps to at least one id in the coverage table.
2. Backward check: every rule maps to a source section or to a query id. A rule with neither is removed or sent to RM-02.
3. Conflict check: no two Confirmed rules contradict. Assumed rules may contradict the alternate reading; the query states that.

**Validation (stakeholder need).**

4. The product owner reviews the impact matrix and the open questions.
5. Approval is recorded as a decision-log row, with the date and the version.

**Baseline.**

6. Version 1.0 is allowed only when every rule is Confirmed or explicitly deferred, and the owner has accepted the set.
7. Until that happens the package stays `0.x-draft`.
8. Baselined sentences are not edited in place. A change creates the next version through RM-07.

**Exit.** Met for version 1.0 on 2026-12-07. Q-01 through Q-15 were answered Yes, and CR-002 records that acceptance. A later source change goes through RM-07 and opens a new version.

---

## RM-06 Trace

**Purpose.** Keep a line from the source sentence to the planned test, and later to the implementation.

**Entry.** A specified rule. Tracing starts during the draft; it does not wait for baseline.

**Steps.**

1. Add a row: requirement id, story, acceptance-criterion ids, planned test id.
2. Leave Implementation empty until code exists. Do not name files that have not been created.
3. Set Status to Draft, then to Confirmed, In progress, or Covered as the work moves.
4. A Must rule with no story, no acceptance criterion, or no planned test is a gap and is listed in the gap table.
5. When implementation starts, fill the file column from the real change, then point tests at those files.

**Exit.** [04-traceability-matrix.md](04-traceability-matrix.md) has no Must rule without a story and a planned test. Implementation coverage is honestly empty in this draft.

---

## RM-07 Change control

**Purpose.** Change the specification without losing history.

**Entry.** Any change to the Word file, a GPI comment, a query answer that rejects the recommendation, or a defect that shows a rule is wrong.

**Steps.**

1. Open a change row: id `CR-nnn`, date, requester, reason, and the source paragraph.
2. List the rule, story, workflow, and test ids affected. Include the impact-matrix cells.
3. Apply the edit to a new package version. Quote the previous wording in the decision log when a Confirmed rule changes.
4. Retire ids that are no longer true. Status becomes Retired. The id is never given to a new rule.
5. If the change introduces ambiguity, open a new query and set the affected rules back to Assumed.
6. Re-run the forward check for the paragraphs that changed.
7. Tell QA which planned tests moved.

**Exit.** New version noted in the README change log, decision log updated, traceability matches the new text.

**Current change register.**

| Change | Date | State |
|---|---|---|
| CR-001 | 2026-12-07 | Initial draft created from SRC-STAT-001. No prior baseline to revise. |
| CR-002 | 2026-12-07 | Requester confirmed Q-01 through Q-15 as Yes. Draft 0.1 promoted to baseline 1.0. Rule wording unchanged. |
