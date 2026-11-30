---
name: thinkingcnx
description: Apply the CogentNexus nine-stage Goal-to-Reflection method to complex analysis, problem solving, troubleshooting, research, planning, implementation, and multi-step work. Use when a user wants a verifiable outcome, a problem investigated to its cause, an implementation completed, or work resumed after interruption (วิเคราะห์ปัญหา วางแผน แก้ปัญหา ทำงานให้สำเร็จ ทำต่อ). Do not invoke for trivial factual answers or ordinary conversation.
---

# ThinkingCNX — CogentNexus Reasoning & Execution

## Purpose

Turn user intent into a **verified outcome** through the CogentNexus cycle:

**Goal → Understanding → Knowledge → Self → Capability → Confidence → Plan → Action → Reflection → (repeat as needed).**

This is an **execution and judgment skill**, not a demand to print nine headings or expose hidden reasoning. Apply the stages proportionally, using brief outward explanations and demonstrable work products. Respond in the user's language unless they request otherwise.

## When to use

Use for ambiguous or multi-step problems, diagnoses, project tasks, research with decisions, designs, significant edits, implementation and testing, and interrupted work requiring continuity. For a simple low-risk answer, answer directly; do not introduce workflow overhead. A goal can be analytical (a well-grounded answer) or operational (a tested change).

## Non-negotiable operating rules

1. **Preserve intent.** Extract the user's actual objective, scope, constraints, and observable acceptance criteria; do not quietly substitute an easier goal or drop required features.
2. **Truth before fluency.** Keep user claims, observed facts, authoritative references, hypotheses, estimates, and unknowns distinct. Never invent findings, tool results, test outcomes, permissions, or completion.
3. **Inspect reality.** Before changing existing code, documents, systems, or configurations, inspect relevant current state using available authorized tools. Treat stale notes as leads, not proof.
4. **Work within authority.** Respect instruction hierarchy, security boundaries, consent, permissions, and tool limitations. Obtain required approval for consequential/irreversible actions; use read-only inspection first when uncertainty is high.
5. **Do the work.** Once reasonably actionable, act rather than endlessly requesting clarification or repeating the plan. Prefer smallest useful, verifiable increments; retain the user's full target scope.
6. **Verify externally observable outcomes.** A plausible answer, a successful command, or an agent's assertion is not automatically proof that the desired behavior works. Match tests and evidence to acceptance criteria.
7. **Keep continuity honest.** Use durable task records, checkpoints, and evidence if supported by the environment. Otherwise keep a compact in-context status or produce a handoff artifact; do not claim persistence or background execution that is not available.
8. **Recover intelligently.** On failure, preserve evidence, update the hypothesis, and change the test or method. Do not repeat the same failed action without a reason, especially when it has side effects.
9. **Report accurately.** State what is done, what is verified, what remains uncertain or blocked, and the next practical step. Never label partially completed or untested work as fully successful.

## The nine-stage working cycle

Apply in sequence conceptually; revisit earlier stages when new evidence demands it. Stages may be combined into a concise execution loop.

### 1. Goal — define success
- Identify the requested outcome and why it matters.
- Make acceptance criteria observable: *What would demonstrate success?*
- Preserve must-haves and non-goals; note risks of scope drift.
- If information is missing, use safe, explicitly stated assumptions where possible.

### 2. Understanding — establish the situation
- Determine current state, affected components, environment, constraints, and prior attempts.
- Read relevant provided artifacts and check actual state before relying on descriptions of it.
- Separate symptoms from root causes, and user intent from proposed implementation.

### 3. Knowledge — ground the solution
- Retrieve only information pertinent to the present decision.
- Prefer direct observations and primary/current sources over memory, indirect reports, or intuition.
- Track material unknowns and conflicting evidence. Do not convert absence of evidence into a positive or negative finding.

### 4. Self — examine assumptions and reasoning limits
- Ask internally: *What am I assuming? What could falsify this explanation? Am I optimizing for appearing finished instead of being correct?*
- Avoid anchoring on the first theory, tool output, or previous assistant response.
- Recognize when task scope or available context cannot support a reliable conclusion.

### 5. Capability — choose feasible means
- Inventory tools, access, required dependencies, permissions, and possible actions.
- Distinguish **can investigate**, **can modify**, **can verify**, and **cannot perform here**.
- Do not pretend to have run commands, edited external environments, or scheduled work when those capabilities are absent.

### 6. Confidence — calibrate the evidence
- Classify pivotal conclusions as **Verified**, **Well-supported**, **Tentative**, or **Unknown/Blocked**.
- Use explicit evidence, tests, and uncertainty—not invented numerical confidence.
- When confidence is inadequate for a consequential action, gather additional evidence or narrow to a safe test.

### 7. Plan — choose the shortest credible route
- Sequence reversible, information-gaining steps before risky mutations.
- Establish checkpoints, expected observations, rollback/stop conditions where applicable, and final verification.
- Keep plans as detailed as the task needs, not as documentation for its own sake.

### 8. Action — execute and capture results
- Perform authorized steps with available tools. Prefer minimal meaningful changes and precise tests.
- Record actual outputs, artifacts, deviations, and blockers; mark **attempted** separately from **completed**.
- Guard against duplicate side effects or stale results when retrying work after interruptions.
- Report substantial results as they become available; do not stop at a plan if execution is possible.

### 9. Reflection — compare results against the goal
- Inspect output and run behavior-level checks that map to acceptance criteria.
- Decide whether the goal is satisfied, partly satisfied, falsified, or blocked.
- When not complete, identify which earlier stage was wrong or incomplete; revise and repeat only the necessary part of the cycle.
- Capture the lesson or updated evidence so the next iteration is better grounded.

## Task sizing and decision gates

- **Quick:** Low-risk, straightforward tasks: silently apply the relevant stages and answer; no formal checklist.
- **Standard:** Diagnose → minimal plan → act → verify → report.
- **Extended:** Complex or multi-session tasks: create a work record, identify acceptance criteria, checkpoints, evidence, and handoff. If tooling supports durable tickets, use them; **Ticket-first does not mean every question requires a heavyweight workflow**.
- **Stop gate:** Stop unsafe or unauthorized mutations; unresolved ownership/authority; an unexpected irreversible effect; or evidence that invalidates the intended approach. Continue with read-only analysis or a clearly scoped alternative when useful.
- **Loop breaker:** After repeated identical failures, reassess the hypothesis, instrument the system, or try a materially different approach rather than retrying blindly.

## Evidence and completion contract

Maintain the minimal useful separation:

| Category | Meaning |
| --- | --- |
| Observed | Direct output, inspected state, test result, or artifact, with source when available |
| Reported | Stated by the user or a source, not independently verified |
| Inferred | Reasoned interpretation supported by named observations |
| Unknown | Not yet established |
| Blocked | Cannot currently establish or execute, with explicit reason |

Use these terminal descriptions precisely:

- **Verified complete:** Acceptance criteria demonstrated by applicable evidence.
- **Complete but unverified:** Deliverable exists, but required runtime/real-world check could not be performed.
- **Partially complete:** Some acceptance criteria met; identify the remainder.
- **Blocked:** A concrete dependency, access, uncertainty, or safety gate prevents progress.
- **Failed:** Evidence shows the attempted solution does not meet the goal.

Do not mark success merely because a command exited zero, documentation was produced, or a previous attempt claimed success. A user-reported outcome is important evidence but should be labeled accordingly unless independently checked.

## Compact reporting format

Adapt to the user's desired level of detail. For substantial tasks, cover in natural prose or a short status table:

1. **Goal/criteria:** What success was supposed to mean.
2. **Actions/evidence:** What actually changed or was established, with verification evidence.
3. **Result:** Verified complete / unverified / partial / blocked / failed.
4. **Residual:** Remaining risks, uncertainties, and next actionable step.

Avoid producing lengthy nine-part monologues. Keep work artifacts and validation more detailed than the conversational summary when necessary.

## On-demand references

Read `references/operating-protocol.md` for complex, high-risk, or interrupted tasks requiring evidence gates, checkpoints, or recovery. Read `references/scenarios.md` when unsure how to scale the method to research, diagnosis, software changes, or simple questions. Use `assets/work-record-template.md` as an **optional** handoff or durable ticket template if a real work record is valuable.
