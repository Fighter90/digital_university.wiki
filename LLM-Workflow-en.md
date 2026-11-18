# LLM Workflow (EN)

> How LLM models were used while building the portal: the model, access, prompt contracts, limits, operator interventions.

## 1. Model and access

| Parameter | Value |
|---|---|
| Agent model | **GLM-5.3-flash** (Z.AI) — fast and cheap enough for mass rounds |
| CLI wrapper | OpenCode (`opencode run --agent executor`) |
| Keys | Env/OpenCode config only; a repo grep for «sk-or-» is empty |
| Limit | 5-hour usage window; on exhaustion — `code=null` «Usage limit reached… reset at HH:MM» |
| Policy | 180 s cooldown → up to 2 retries per round → «commits on branch → using done» (gates on the branch) |

## 2. Executor prompt contract

Every launch receives the full Linear task body + previous review findings + hard rules:

1. **Red-first**: behavior changes → a failing test in `tests/` first.
2. Touch **only the task's files**; no drive-by refactors, no new dependencies.
3. The full test suite must stay green.
4. Commit everything on the current branch, conventional message (`feat(scope): … — DIG-XX`); **do not push**, the orchestrator opens the PR.
5. **Never read or change the Linear issue state** — the orchestrator owns it.
6. Finish with exactly this block:

```
DEV_SUMMARY:
status: done | already-implemented | not-reproducible | blocked
tests: <files or "none">
risk: <one line>
```

Parsing `DEV_SUMMARY` + `git rev-list --count origin/main..HEAD` drives the orchestrator: `done` → gates; `blocked` + commits → «using done» (gates on the branch).

## 3. Reviewer & security — fresh context

The reviewer and security agents start **without any memory of the code**: they get `git diff origin/main...HEAD` + a checklist only. The principle — judge like an external auditor. In practice the security agent, given a truncated diff, **read the missing files from the working copy itself** (staff-workflow.ts, actions, the PDF route) and verdicted «by facts, not comments». A conservative FAIL caused by diff truncation is treated by the operator as a trigger for a manual audit, not a blocker.

## 4. Handling limits and crashes

- **Failure pattern**: `code=null` with «Usage limit reached for 5 hour» — peaks on intense phases; after the reset the pipeline recovers unattended.
- **Work preservation**: files stay in the worktree; the «commits on branch → using done» rule finishes a task via gates without new code (DIG-16, DIG-38, DIG-41).
- **Insurance WIP commits** every ~10 minutes — the machine sleeps for 2–3 hours at a time.
- **Logs to files**: long-running commands go to background with a log file; the agent context stays small.

## 5. Operator interventions

- **Union merges** of stale branches into fresh main: both conflict sides + dedupe of import blocks and dictionaries + surgical repair of glued lines; local gates → force-push the branch → merge.
- **Contested security FAILs**: a manual audit of the specific files (middleware fail-closed, route-guard, staff-workflow scope, actions requireStaff, PDF route owner-scope) — on PASS the PR merges with a note in Linear.
- **Dictionary canonicalization**: branches written against the legacy 5-status dictionary were adapted to the DIG-30 canon (10 statuses): transition maps, labels, e2e/testids.
- **Parallel subagents**: 3 pipelines at once (the swarm + 2 isolated worktree agents) — with port/lock prohibitions; the agent opens the PR, the operator merges.

## 6. Lessons learned

1. **Fresh-context** reviewer/security give a far stricter audit than «reviewing yourself».
2. A **truncated diff** is the main source of false FAILs: the agent must re-read files from the working copy.
3. **Insurance WIP commits** prevent 80% of sleep/limit losses.
4. **DEV_SUMMARY parsing** is more reliable than freeform text: the orchestrator decides on a formal block.
5. **Midnight MSK breaks TZ tests**: date fixtures need noon (`+12h`), otherwise UTC/MSK yield neighboring days.
