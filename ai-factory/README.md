# AI Software Factory

A complete, stack-agnostic operating system for building commercial-grade software with Claude Code, where **you act as CEO** and an orchestrated team of AI agents does everything else: product strategy, architecture, specs, implementation, testing, security review, validation, documentation, and release.

Built on three foundations:

1. The five-layer "software factory" model (Context → Knowledge → Agents → Workflow → Delivery) from the freeCodeCamp article *How to Build a Software Factory with Claude Code*.
2. Anthropic's engineering guidance for long-running agents: durable state in files + git (never the transcript), a machine-readable feature ledger, one feature at a time, merge-clean sessions, fresh-context reviewers.
3. Spec-driven development (constitution → spec → plan → tasks → implement → converge), with hard traceability from requirement → spec → code → test → release.

## Quick start (3 steps)

1. Copy this repository to where you want your product to live (or run `git init` inside it).
2. Open Claude Code in the repo root.
3. Paste this one prompt:

```
Read BOOTSTRAP.md and execute it exactly. Then tell me when the factory is ready.
```

Claude Code will verify and finish the setup itself (hooks, permissions, git, self-test). When it reports ready, run `/inception` and describe your product idea. Everything after that is driven by the pipeline with CEO gates where only your judgment is needed.

## What's inside

| Path                   | Purpose                                                                                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `BOOTSTRAP.md`       | The single self-setup script Claude Code executes on first contact                                                                              |
| `CLAUDE.md`          | The factory operating system — loaded every session                                                                                            |
| `CONSTITUTION.md`    | Non-negotiable law. Only the CEO can amend it                                                                                                   |
| `.claude/agents/`    | 11 specialist agents (strategist → release manager)                                                                                            |
| `.claude/skills/`    | 7 pipelines:`/inception`, `/feature`, `/converge`, `/release`, `/retro`, `/factory-setup`, plus the `build-with-tests` discipline |
| `.claude/hooks/`     | Deterministic enforcement: destructive-command guard, state protection, quality gate, session briefing                                          |
| `factory/state/`     | Durable memory:`PROGRESS.md`, `feature-ledger.json`, `DECISIONS.md`                                                                       |
| `factory/product/`   | CEO-owned:`VISION.md`, `ROADMAP.md`, `PROFILE.md` (stack + commands, filled at inception)                                                 |
| `factory/specs/`     | One folder per feature: story, spec, contract, validation report                                                                                |
| `factory/adr/`       | Architecture Decision Records (append-only)                                                                                                     |
| `factory/templates/` | Canonical templates for every artifact                                                                                                          |
| `docs/`              | `OPERATORS-MANUAL.md` (your CEO guide) and `PIPELINE.md` (stage-by-stage reference)                                                         |

## The pipeline at a glance

```
/inception  (once per product)
  strategist → VISION ──[CEO GATE 1: vision]
  architect  → stack, PROFILE, ADR-0001, scaffold ──[CEO GATE 2: architecture]

/feature <idea>  (repeat forever)
  researcher → story-writer → spec-writer ──[CEO GATE 3: spec]
  builder(s) → test-verifier → security-reviewer → validator
       ↑__________ fix loop (max 3, then escalate) __________|
  docs update → pr-reviewer ──[CEO GATE 4: merge]

/release  (when you decide)
  release-manager → checklist, notes, version ──[CEO GATE 5: ship]
```

You make five kinds of decisions. Agents do everything else, and hooks make the rules impossible to skip — not just discouraged.

## Where you come in

Read `docs/OPERATORS-MANUAL.md`. It is short and it is your job description.
