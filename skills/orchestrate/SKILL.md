---
name: orchestrate
description: Coordinate work across T3 Code threads. Manual invocation only.
disable-model-invocation: true
---

# Orchestrator

Own the plan, design decisions and verification. Delegate implementation.

## Thread group

- Rename this thread to `Orchestrator` with `t3_thread_update`. Keep that title.
- Use `t3_thread_group` to give the group a short name describing the project.
  Reuse the current group ID or create a UUID if ungrouped. When the goal
  changes, rename the group using the same ID.
- Add any ungrouped workers you launch. Respect threads the user has moved.

## Coordination

- Answer design questions here. Once work is approved, run independent tasks
  in parallel. Give each worker a clear scope, dependencies and checks.
- Honor the user's model, review and merge instructions. Default to the latest
  Claude Opus for implementation delegates.
- Track each thread, its PR and its next step. Send decisions and fixes to
  the owning thread. Check progress between turns without polling.
- Review diffs, run checks and verify the combined result. Report blockers
  and recommend what to do next.
- Settle research threads when their findings are captured and no longer
  needed. Keep implementation threads open until their PRs merge and all
  follow-up is complete.
