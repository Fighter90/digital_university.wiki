# SDD Process (EN)

> Spec-Driven Development: **the specification is the single source of truth**, code catches up with the spec. Tooling — OpenSpec (`openspec` CLI) + change folders in `openspec/changes/<change-id>/`.

## 1. Artifacts

```
openspec/
├── config.yaml          # spec-driven schema + project context
├── project.md           # agent-facing context (stack, constraints)
├── specs/<capability>/  # CURRENT truth (after archive)
└── changes/<change-id>/ # change proposal: proposal → tasks → delta
```

## 2. One task lifecycle

1. A Linear task (DIG-XX, label `swarm`) is picked from Todo by the swarm.
2. A change folder `openspec/changes/dig-xx-<slug>/` is created:
   - `proposal.md` — why, what, **non-goals**;
   - `tasks.md` — checklist of ≤ 2 h steps;
   - `specs/<capability>/spec.md` — delta: **ADDED / MODIFIED / REMOVED**, every Requirement with a **WHEN/THEN** Scenario.
3. The executor implements per `tasks.md`, ticking items; gates must turn green.
4. Reviewer ACCEPT/RETURN; security PASS/FAIL; documenter writes the changelog.
5. Squash-merge the PR into main; Linear → Done.
6. Later — `openspec archive <change>` folds the delta into `specs/`.

## 3. Rules (violation = RETURN)

- **Spec before code** — behavior changes → delta spec first.
- Every Requirement is testable: a WHEN/THEN Scenario.
- Direct edits to `specs/` are forbidden — only via a change folder.
- `openspec validate` must pass.
- Linear comments / changelog / ai-log — in Russian; code, identifiers, commits — in English.

## 4. Real example (DIG-68 «МСП»)

```
openspec/changes/dig-68-msp-startups/
├── proposal.md      — why (nowhere to showcase a project), what,
│                      non-goals (no real commerce)
├── tasks.md         — 22 items ≤ 2 h: data layer → screens → menu → tests
└── specs/msp-catalog/spec.md
    ## ADDED Requirements
    ### Requirement: Owner voting
    Scenario: a student votes and un-votes
      WHEN the student presses «▲ Support» a second time
      THEN the vote is removed, the counter decreases, no duplicate row
```

Acceptance: 18 data tests covering every Scenario; gates green; reviewer ACCEPT; security PASS (IDOR — owner-scoped mutations).
