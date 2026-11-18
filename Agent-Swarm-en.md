# Agent Swarm (EN)

> An automated development pipeline built on OpenCode CLI and the **GLM-5.3-flash** model (Z.AI). The orchestrator takes tasks from Linear (label `swarm`, status Todo), creates a branch, and runs the task through an agent pipeline up to a squash-PR into main.

## 1. Agents and roles

| Agent | File/process | Role |
|---|---|---|
| **supervisor** | `scripts/swarm/supervisor.sh` | Infinite loop: run orchestrator `--max 1 --rounds 3`, restart 60 s after crashes, exit on «queue empty». Single-instance lock, survives SIGKILL. |
| **orchestrator** | `scripts/swarm/orchestrator.mjs` | Task selection → branch `pochtasergeia/dig-XX-…` from `origin/main` → executor rounds → gates → reviewer → security → documenter → push + PR → auto-merge. Verbose per-step logging. |
| **executor** | GLM worker (OpenCode) | Implements the Linear task description + previous review findings. 30-min timeout; on `code=null` (rate limit) — 180 s cooldown, up to 2 retries; after rounds «commits on branch: N; blocked → using done» — gates run on the branch as-is. |
| **reviewer** | fresh context | Reviews the diff against SDD/IDOR/edge-case checklists. Verdict **ACCEPT** or **RETURN** with a findings list fed back to the executor. |
| **security** | fresh context | IDOR/owner-scope, secrets, CSRF, denial audits. **PASS/FAIL**; FAIL blocks merge. |
| **documenter** | fresh context | `CHLOG_FIXED` / `CHLOG_NOTES` / `STORY` → Linear comment + `docs/ai-log/`. |

## 2. Quality gates

`scripts/swarm/gates.mjs`: `npm run lint` → `tsc --noEmit` → `next build` (under `.next-build.lock`, serialized) → `vitest run`. Criterion: `GATES_SUMMARY: green`. Red gates are fed back to the executor with full output.

## 3. Setup (how it was brought up)

1. OpenCode CLI + Z.AI provider (GLM-5.3-flash); the executor agent is defined by a prompt inside `orchestrator.mjs` («You are the EXECUTOR agent…» + full task body + previous review findings).
2. Supervisor in background: `nohup bash scripts/swarm/supervisor.sh > /tmp/swarm-supervisor-dig.log 2>&1 &`. Step log — `/tmp/swarm-orch-digital-university.log` (tee).
3. Linear project wired by the `swarm` label: Todo = queue, In Progress = taken, Done = closed. Only the orchestrator changes statuses; contested cases — a human.
4. Insurance WIP commits every ~10 minutes — the machine sleeps and executors die on timeouts.
5. GLM rate limit (5-hour window) is the main source of `code=null`: the orchestrator detects «Usage limit reached», cools down 180 s, retries up to 2×, then falls back to gates-on-branch.

## 4. RETURN → rework cycle (real example: DIG-37)

Round 1 — executor built «Directory», gates green → reviewer **RETURN** with 2 findings («Upcoming classes only for staff», «exact set of My teachers»). Round 2 — executor closed both («round 5» commit), gates green → reviewer **ACCEPT** → security **PASS** (IDOR impossible by construction — catalog allow-list) → documenter → PR #50 → merge. Totals: 8 commits, 3 rounds, 5 executor launches including rate-limit timeouts.

## 5. Salvage procedure (orphaned branches)

When an executor is orphaned (machine slept / rate limit) and main moved ahead:

1. Commit the saved files (`wip: … salvage`).
2. `git merge origin/main` into the branch.
3. **Union resolution**: keep both conflict sides + dedupe import blocks and dictionaries + surgical repair of glued lines like `})),  getO` / `});  it(`.
4. `tsc` → gates until **green**.
5. `git push -f` the branch (GitHub re-computes DIRTY→CLEAN) → merge the PR.

Applied in one session to DIG-37, 38, 41, 42, 43, 48 (DIG-48: 47 files, +4868 lines).

## 6. Parallel agents

Final sprint: 3 pipelines at once — the main swarm (DIG-41) + isolated worktree agents (DIG-69 EN localization, DIG-70 guide; then DIG-43, DIG-42). Isolation: dedicated worktree + branch + no ports 3000–3010 and no `.next-build.lock`; the agent opens a PR, the **merge is done by the operator** (salvage + gates).

## 7. Commands

```bash
node scripts/swarm/orchestrator.mjs --max 1        # one task
node scripts/swarm/orchestrator.mjs --dry-run      # show the queue
nohup bash scripts/swarm/supervisor.sh > /tmp/swarm-supervisor-dig.log 2>&1 &
```
