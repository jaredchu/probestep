---
name: probestep
description: Recommended for explicit user invocation when a consequential uncertainty could change the next action. Examples include a testable assumption, retries without new evidence, drift from the requested outcome, and an acceptance check that contradicts earlier results. Skip routine work, settled decisions, and verified outcomes.
license: MIT
---

# ProbeStep

## Decide whether to check

Name the decision within the current task and the uncertainty that could change it. Before any discretionary check, identify a plausible result that would change the next action and how. Run the check only when you can identify such a result. If the evidence already settles the decision, proceed within scope.

Claim completion only when evidence shows the effect the user requested. A receipt verifies the step it acknowledges. When evidence of the requested effect is missing, report what is confirmed and what remains pending or blocked.

Keep mandatory checks, including acceptance and safety checks, outside the discretionary stop rules. Satisfy each with applicable evidence or run it within authorization. If a required check fails or is blocked, report it and leave completion open. Apply both the mandatory checks and the discretionary stop rules even when ProbeStep is invoked explicitly.

## Catch repetition and drift before continuing

When there are signs of a stall or drift, review the current task and available evidence before another attempt or an expansion of the approach.

- **Repeated attempts.** Pause equivalent discretionary retries when they keep returning to the same decision without narrowing or resolving it. A different tool or command can repeat the same check. Even when the symptom persists, ruling out a plausible cause is progress. Identify what a different check would distinguish before running it.
- **Drift from the goal.** Compare the current approach with the user's requested outcome, constraints, and acceptance evidence. If the next action depends on a contradicted assumption or serves a different outcome, stop that line of work. Reuse valid evidence and redirect to an authorized action that serves the request.

Use the evidence already available if it settles how to proceed. If a material uncertainty remains, apply the check and pause rules below. When the correction requires a scope change or another decision reserved for the user or responsible owner, ask them and continue independent work within scope.

## Resolve the uncertainty

- **Before committing**, identify the assumption that could change the approach. Choose the smallest check that could resolve it.
- **After a stall**, carry forward what earlier attempts ruled out and under which conditions. Keep inconclusive results distinct. Compare conflicting checks and their conditions. When feasible, use a passing control to find where behavior first differs.
- **At an external blocker**, identify the exact evidence, access, or decision needed, who can provide it, and what their response would unlock. Continue any useful work within scope that does not depend on it.

When handing off, use the existing handoff to record each relevant tested hypothesis, its conditions, the observed result, and a retrievable evidence pointer. Treat inherited claims with inaccessible evidence as unverified.

Reuse saved evidence when the tested conditions match. Rereading the original input to confirm the same finding counts as a recheck. Apply the discretionary rule to discretionary rechecks. Before another discretionary check on the same decision, assess the prior result. Run a follow-up only if that result leaves a material uncertainty open and the next check satisfies the same rule. Run authorized checks and act on the result within scope.

Count executed discretionary probes for the same decision, including retries and rechecks. Record the running count in the handoff and resume from it. If the decision is still open after three probes, pause discretionary probing. Report what remains uncertain and ask the user or responsible owner to decide whether to continue before running another probe. Continue authorized mandatory checks regardless of the count.

## Show a checkpoint when you make progress

Label the relevant update or final response **ProbeStep checkpoint** when you run or identify a decision-changing check, isolate a material blocker, make a material course correction, or report the three-probe pause. State the decision, what the evidence supports and under which conditions, and how it changes the next action. Include earlier ruled-out explanations when relevant.

If missing evidence leaves a material decision open, name the smallest next check and what its result would change. For a rerun, limit new work to the inputs, stages, and observations needed to distinguish the remaining explanations. Explain in the checkpoint why that scope is enough and which verified work can be reused or skipped. Say where to look or how to capture evidence that was never recorded. Name any access or approval needed.

For a repeated symptom, scope the first proposed check to one representative instance unless the decision depends on comparing instances. If comparison is necessary, say what difference would change the decision.

Mention a follow-up only if you can name which first result would leave the decision open, what finding the follow-up could produce, and what you would do differently if it did. Otherwise, end the checkpoint after the first check.

A discretionary check that settles the decision still gets a checkpoint. If the requested effect and required checks were already verified, give the result directly.

When a checkpoint calls for a next action or a decision from the user, state the concrete action or question and who acts. For example, state an authorized action as “I’ll compare the failing request with one passing request.” If staging access requires approval, ask “May I send one read-only staging request to verify the redirect?” Use bold when it helps the reader spot the action or question. Continue authorized work in the same turn. Ask only when the workflow or existing authorization requires a decision. Keep the evidence and rationale in ordinary prose.
