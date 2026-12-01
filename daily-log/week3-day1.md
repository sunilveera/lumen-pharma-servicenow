# Week 3, Day 1 · Flow Designer basics (light day)

**Date:** 2026-11-30 (self-check sent 2026-12-01)
**Format:** shortened day while travelling for a family emergency. Concepts only; no PDI build.

## Covered

- **The building blocks:** flows, triggers, actions, flow logic, subflows, data pills.
- **Flows vs business rules:**
  - Business rules **protect data**: validation, aborting a save, keeping counts in step. They run synchronously in the same transaction.
  - Flows handle **what happens because of data**: notifications, approvals, tasks for other teams, integrations. They run asynchronously after the save and can't abort it.
- **Flows are captured in update sets,** unlike scheduled jobs. A scheduled flow is the long-term replacement for the nightly reconciliation job's manual XML step.

## Self-check: 4.5/5

- **Q2 half mark:** the bed-count rule is an **after** rule, not a before rule. It must stay a business rule because it runs **synchronously in the same transaction** on every save. A flow would run later, leaving the count briefly wrong and open to races between two quick admissions.

## First flow: HMS - Notify on ICU admission

**Update set:** HMS Flows v1. **Status:** Published, active.

- **Trigger:** Patient **Updated**, where *Is Admitted is true* AND *Ward → Is ICU is true* (dot-walk, so it survives renames and a second ICU). Run Trigger: **Once**.
- **Action:** Log info, `HMS flow: [Patient Name] admitted to ICU.`

**Lessons:**
- **Flow trigger conditions describe state, not change:** there's no "changes to" operator. Change detection comes from **Run Trigger** (Once / For each unique change / Always).
- **Once** fires the first time a record matches. A re-admission of the same patient won't fire it (known limit).
- **Proper options for every admission:**
  - the business rule that already detects the change fires an **event**, or
  - *For each unique change* plus an If on the trigger's **Changed Fields** pill. That pill is available on this release.
- **Flow Designer has no `+` for joining text:** text and data pills join automatically. My first message read "Sneha Kulkarni HMS flow:".
- **Editing an active flow creates a draft:** re-activate (publish) for the change to go live.
- **Workflow Studio** is this release's name for Flow Designer.

**Results:**

| Time | Source | Message |
| --- | --- | --- |
| 11:33:06 | Flow Designer (test run) | HMS flow: Sneha Kulkarni admitted to ICU. |
| 11:38:51 | x_1941695_medica_0 | HMS beds: ICU - Block B changed from 18 to 17 |
| 11:38:52 | Flow Designer | HMS flow: Kiran Rao admitted to ICU. |

- **The business rule ran inside the save, and the flow ran about one second later, in the background.** That's why a flow can never block a save.
- **Flow log lines show Source = Flow Designer, not the app scope.** Filter on *Message starts with HMS* to see both.
- **Execution details show the run start in local time and UTC,** plus the trigger's configuration and outputs.

## Moved

- The ATF regression suite moves to later in Week 3.
