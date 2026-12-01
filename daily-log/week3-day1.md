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

## Not done today

- The optional first flow (*HMS - Notify on ICU admission*, update set HMS Flows v1). It carries over to the next full session.
- The ATF regression suite moves to later in Week 3.
