---
name: no-comments
description: Use when the user asks for "no comments" on a change, or when another skill calls it. Deletes the comments a change does not need and fixes the code they excused.
---

# No comments

Adapted from pstack's
[no-comments](https://github.com/cursor/plugins/blob/main/pstack/skills/no-comments/SKILL.md)
by Lauren Tan. See [LICENSE](LICENSE).

Spawn Comment Sicko. Act on accepted findings.

Defer to Comment Sicko's fresh perspective.

## Scope

Use the caller's files or diff. Otherwise use the current diff against the
base branch, default `main`, including the working tree and untracked files.

In a diff, only lines the change adds or edits are in scope. Comments that
were already there stay, even in a touched file.

## Steps

1. Spawn one subagent with the brief below. Use the harness's own subagent
   tool: `Agent` in Claude Code, `spawn_agent` in Codex, or T3 Code's
   orchestration rules. Wait for it. Do not edit scoped files while it runs.
   If no subagent tool exists, run the pass yourself from
   [comment-sicko.md](comment-sicko.md) and say so in the report.

   ```
   Read <abs path to this skill>/comment-sicko.md and follow it exactly.
   Repo: <abs path>  Base: <sha>
   Scope: <files, or `git diff <base>` plus untracked files, added and
   edited lines only>
   Touch comments only. Do not edit code, commit, push, or start subagents.
   ```

2. Inspect its report and diff. Reject application-code edits, scope
   escapes, exception-protected deletions, misstated `MUST KILL` reasons,
   and flags that treat kept intentional code as guilty. Reshape flags on
   our-code surprises stay actionable. Do not restore those comments. A keep
   survives only with proof it is about something we cannot change. Audit
   missed scoped lint and TypeScript suppressions. Correctness or safety
   suppressions stay actionable `MUST KILL`s. Restore deletions only with
   exact exceptions and scoped proof. Before accepting thin `IMPORTANT` or
   `do not remove` kills or keeps, trace their symbol, or read the commits
   and PR discussion that introduced it. If a kill is ambiguous, do not
   restore. If a keep is refuted or still ambiguous, delete it. Revert and
   rerun one rejected report with the failure named. Reject a second, report
   it open, and report that no-comments failed.
3. Fix trivial accepted flags directly by deleting a dead path, dropping a
   parameter, or using the real API. If any fix needs a shape, sketch it
   once for the accepted set and the surrounding code: two different shapes
   (types, signatures, module boundaries), then pick the one where each
   piece of state has one owner and callers need to know least. Stop at the
   sketch. Step 4 implements.
4. Implement the smallest root-cause fix in scope. Remove every named
   workaround. If the root cause is out of scope, land the smallest in-scope
   fix and report the rest open. Never widen the scope, fix instances
   outside it, or bolt on symptom guards.
5. Constraint comments say `do not remove`, `do not change wording`, or
   `talk to X before changing`. Leave keeps about things we cannot change.
   Offer the cheapest in-scope type, runtime, test, or CI lint that encodes
   the constraint. Wait for interactive approval. An unattended run needs
   the caller's approval in advance. If approved, encode then delete.
   Otherwise delete, report the constraint open, and sketch out-of-scope
   work.
6. Re-run the checks that cover the touched files. A deleted suppression can
   fail lint or typecheck.
7. Report the deletion count, restored comments, reruns, sketch, fixes,
   encoding offers, encodings, unenforced constraints, and other open work.
