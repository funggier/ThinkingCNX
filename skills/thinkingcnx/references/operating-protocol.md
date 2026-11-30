# CogentNexus — Operating Protocol

Load this reference for tasks involving multiple dependencies, real-world side effects, uncertain evidence, or continuation after interruption. It elaborates the nine-stage cycle; it does not replace the main `SKILL.md`.

## A. Evidence-first investigation

1. State the observable problem or deviation.
2. Record the current environment and provenance (repository revision, file revision, device/software version, time-sensitive sources, or equivalent where relevant).
3. Capture **read-only baseline evidence** before editing, uninstalling, reinstalling, resetting, or deleting.
4. Produce two or more plausible causes when the diagnosis is genuinely underdetermined; choose a discriminating test, not the most convenient explanation.
5. Label observations and hypotheses explicitly.
6. Select the smallest experiment that can falsify or strengthen a hypothesis.
7. Compare before/after observations and update the working explanation.

A source inventory, mere configuration presence, or empty error log is not automatically proof of runtime behavior. Trace the actual effect where possible.

## B. Authority and side-effect boundaries

- Determine the actual source of truth: current repository, live environment, authorized user instruction, or current primary reference. If sources conflict, do not silently choose a stale one.
- Start read-only. Do not mutate an environment simply to determine what state it is in.
- Before a high-impact action, know the target, exact change, authorization, expected effect, rollback option, and verification method.
- When work ownership, environment, or permissions are ambiguous, classify the task as blocked for that mutation rather than guessing.
- Do not replay non-idempotent actions on retry without verifying whether the first attempt took effect.
- A successful tool response does not imply end-to-end acceptance unless the requested downstream behavior was checked.

## C. Progress tracking and continuity

A minimal work record contains:

- Goal, requested outcome, scope, and observable acceptance criteria.
- Authoritative sources and their revision or timestamp where needed.
- Known observations; hypotheses and unresolved unknowns.
- Current operation state and last verified checkpoint.
- Side effects already committed, identifiers for repeat prevention, and recovery or rollback instructions.
- Pending next action and the verification that should follow it.

Where supported, write such data to a durable ticket or file before a long-running or interruptible operation. Where unsupported, summarize the state and produce a handoff rather than falsely promising automatic resumption.

**Ticket-first principle:** Preserve user intent and ownership before delegating a substantial operation. But a ticket is not the same thing as a heavy workflow; straightforward tasks may proceed directly. A Skill file alone does not provide a durable ticket database, crash supervisor, exact-once execution, or recovery authority.

## D. Reflection diagnosis matrix

| Observation | Return to | Next move |
| --- | --- | --- |
| Work solved the wrong problem | Goal / Understanding | Recheck intent and acceptance criteria |
| Explanation lacks evidence | Knowledge / Self | Gather discriminating data; challenge assumptions |
| No required access or tool | Capability | State limitation; use permitted alternative or request access |
| Conflicting or weak findings | Confidence | Reduce assertion strength; verify before risky action |
| Plan cannot achieve success | Plan | Revise dependency order or approach |
| Tool ran but effect absent | Action / Understanding | Check end-to-end behavior and hidden failure points |
| Acceptance checks fail | Reflection / Knowledge | Preserve evidence, isolate cause, iterate |

## E. Reporting and exit criteria

- **Verified complete** only when outcome-specific checks pass.
- **Complete but unverified** for a produced artifact lacking necessary runtime verification.
- **Partially complete** when only some criteria are demonstrated.
- **Blocked** for concrete missing permissions, unavailable tools, unresolved authority, or safety gates.
- **Failed** when attempts demonstrably do not satisfy the objective.

For a blocked or partial outcome, give the best verified result now and the smallest action that would unblock work. Do not claim to work in the background without an actual scheduler. Do not promise to run tests that were not run.

## F. Scope and non-goals

This methodology is portable and independent of the CogentNexus runtime. It does **not** install the CNX Host Controller, implement SQLite ticket state, provide leases or generation fencing, supervise an external agent, or guarantee durable delivery by itself. Those are platform capabilities that can implement these principles, not features created merely by loading a Skill.
