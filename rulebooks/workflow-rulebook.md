# Development Workflow

_*Review the design before planning the work.*_

Use the full workflow when the outcome, approach or consequences are uncertain. For routine work with a clear outcome, state the expected result and verify it directly.

## 1. Design

_*Are we solving the right problem?*_

Start with the task. Who needs what result, under what conditions? Describe success independently of any proposed solution. If the task is already performed, trace how. Separate observations from assumptions. For interface design, use the [API design rulebook](api-design-rulebook.md).

Compare viable approaches, including leaving things as they are. State what each can guarantee, what it depends on and what happens if it fails.

Give an independent reviewer the task, constraints and evidence. Ask for their expectations before showing the options. Withhold your preference and rationale.

> Walk through the task. What outcome would you expect, and why? Then compare each option with that expectation. Which differences matter, if any? Can each option distinguish cases that require different outcomes and treat equivalent cases alike?

Check the review against the evidence. Explain what determines the choice. If a missing fact could change it, name the smallest check and what each result would mean. Refer unresolved tradeoffs to whoever owns the decision.

## 2. Plan

_*Will these steps deliver the intended result?*_

Write for someone without access to prior discussion. State the intended result, constraints, decisions and open questions. Check what already works and what needs to change. For any tests you rely on, verify what they exercise and which outcomes they check.

Order steps by dependency. State what each produces, where it is used and how to verify it. Trace changes to affected users, dependent work and required checks. Verify any commands against the intended environment. Group changes that must take effect together. Identify what can proceed independently.

Give a new independent reviewer the task, design, plan and relevant source material.

> Work backward from each intended result. Which step delivers it? Where does each input come from? What else could be affected? If work stopped partway through, what would remain and how could it resume? Could every check pass while the task still fails?

Revise the plan where the evidence warrants it. Turn credible counterexamples into checks with observable outcomes. Pause only work that depends on a missing fact or decision. Say what would let it proceed.

## 3. Implement

_*Did the work achieve the intended result?*_

Once authorized, compare the starting state with the plan. Preserve unrelated work. Try to reproduce reported defects with a check you can repeat.

Make the smallest change that delivers each result. Verify it before relying on it. If evidence contradicts the plan, adjust within scope. Withhold changes that would break a requirement and continue independent work.

Exercise the original task and any required recovery. Check both the intended result and what should stay unchanged. Report what changed, what you verified directly and what remains uncertain. If interrupted, state where to resume safely.
