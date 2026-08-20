# Pipeline Reference

Full stage-by-stage detail lives in `.claude/skills/feature-factory/SKILL.md` (the executable truth). This file is the human-readable map.

## The production line

```
                         /inception (once)
  CEO idea → strategist → VISION ═[GATE 1]═ architect → stack options
           ═[GATE 2]═ ADR-0001 + PROFILE.md + walking skeleton + Article VII

                         /feature <idea> (the loop)
  intake → ledger entry (proposed)
  → codebase-researcher ──────────── research.md
  → story-writer ─────────────────── story.md   (AC-1..n)     [story_drafted]
  → spec-writer ──────────────────── spec.md + contract.md
  ═[GATE 3: SPEC]═ story+spec frozen (Status: APPROVED)        [spec_approved]
  → builder (only code-writing agent, task by task, commits)   [building]
  → test-verifier (AC-tagged acceptance tests, e2e-style)      [verifying]
  → security-reviewer (adversarial, PASS/FAIL)
  → implementation-validator ─────── validation-report.md
        ↑ fix loop: findings → builder → re-verify (MAX 3, then escalate)
  → docs update → pr-reviewer (merge checklist)                [validated]
  ═[GATE 4: MERGE]═ merge to main                              [merged]
  → /retro (harvest rules)

                         /release (when CEO decides)
  release-manager (evidence check, notes, rollback) + security release pass
  ═[GATE 5: RELEASE]═ tag                                      [released]
```

## Design principles (why it is shaped this way)

1. **State lives in files + git, never in the chat.** Any session can die at any moment and the next one resumes from `PROGRESS.md`, the ledger, and `git log`. (Anthropic long-running-agent guidance.)
2. **Separation of duties.** The agent that writes code never judges it; verifier tests the STORY not the implementation; validator is a fresh context comparing disk vs. approved artifacts; reviewers cannot edit. Same reason human orgs do it.
3. **Hooks over promises.** Prompt rules are direction; hooks are enforcement. Force pushes, constitution edits, frozen-spec edits, secret staging — blocked deterministically, not discouraged politely.
4. **Traceability spine.** AC IDs flow story → spec tasks → tests → validation table → ledger. Any behaviour in the product traces back to a criterion the CEO approved, and vice versa.
5. **Bounded loops.** Every retry cycle has a hard ceiling (3) and an escalation path. Autonomy without ceilings is how agents burn a weekend producing garbage.
6. **Contract-first boundaries.** Consumers build against `contract.md`, not against prose summaries — the classic frontend-invents-endpoints failure is structurally prevented.
7. **One feature at a time, merge-clean sessions.** Parallelism only via read-only agents (or git worktrees, deliberately out of scope until the factory has run for a while).

## File map

| Path | Role |
|---|---|
| `CLAUDE.md` | Loaded every session: ritual, gates, laws, delegation map |
| `CONSTITUTION.md` | CEO-only law; hook-protected |
| `factory/product/PROFILE.md` | Stack + commands; imported into CLAUDE.md; filled at inception |
| `factory/state/feature-ledger.json` | Machine-readable feature truth + traceability |
| `factory/state/PROGRESS.md` | Append-only journal; the resume point |
| `factory/state/DECISIONS.md` + `factory/adr/` | Why the past happened |
| `factory/specs/<slug>/` | Per-feature: research, story, spec, contract, validation |
| `.claude/agents/` | The 11 specialists and their contracts |
| `.claude/skills/` | The 7 pipelines |
| `.claude/hooks/` | Deterministic enforcement |

## Extending the factory

Add specialists as the product demands (a11y-reviewer, perf-reviewer, migration-writer, design-system-reviewer...): copy an existing agent file's shape — purpose, process, output contract, boundaries — wire it into the relevant skill stage, and record the addition in DECISIONS.md. Keep the roster lean; every agent must earn its stage.
