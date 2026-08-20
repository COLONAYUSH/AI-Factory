# Operator's Manual — Your Job as CEO

The factory does everything except judgment. This manual is your entire job description.

## Your five decisions

### Gate 1 — Vision (once, at /inception)
You are asked: is this the product, the user, and the win condition? Read `factory/product/VISION.md`. Check the labeled assumptions hardest — those are the strategist's guesses about YOUR business. Bad answers here are the most expensive mistakes the factory can make.

### Gate 2 — Architecture (once, at /inception)
You are shown 2-3 stacks with trade-offs. You are not asked to be a technologist — you are asked about consequences: hiring, cost, lock-in, speed vs. robustness. If unsure, ask the architect to argue against its own recommendation; it must comply honestly.

### Gate 3 — Spec (every feature)
The one that keeps garbage out of the codebase. Read the STORY first (plain language — is this the right problem, are the acceptance criteria what you mean by done?), then the spec summary and risks. Look for: business rules the agents invented (they must be flagged as questions, not assumed), missing failure cases, scope bloat. "Request changes" is cheap here; it is 10x more expensive at the merge gate.

### Gate 4 — Merge (every feature)
You get: coverage table (every AC → passing test), security verdict, validation summary, PR review verdict. Your question is not "is the code good" — the factory has evidenced that — it is "do I want this behaviour in my product now?"

### Gate 5 — Release (when you say so)
Ship / hold / drop. Red checklist items require your written risk acknowledgement. That is deliberate friction: the factory will not let risk ship silently under your name.

## How to answer a gate

Always one of: **approve** / **request changes** (say what, in plain language) / **reject** (say why — it becomes factory memory). Silence never advances anything; the factory is built to wait.

## When things go wrong

| Symptom | Do this |
|---|---|
| Feature stuck, escalated after 3 fix loops | Read the escalation summary; usually the spec was wrong — revise via Gate 3, or kill the feature |
| Session crashed / context died mid-feature | Open a fresh session; the ritual resumes from PROGRESS.md + git. If confused: `/converge` |
| You edited code yourself, or reality drifted from records | `/converge` |
| Factory feels dumb, repeats a mistake | `/retro` — turn the mistake into a rule; that is how it gets smarter |
| Agents arguing with a past decision | They must write a superseding ADR and ask you. If they didn't, point at CONSTITUTION Art. V.4 |
| Hooks blocking something you actually want | Only you can allow constitution edits (FACTORY_ALLOW_CONSTITUTION=1). For anything else, prefer changing the rule via /retro over bypassing it |

## Habits that make the factory compound

1. Run `/retro` after every feature for the first ten features. The factory tunes itself only if you harvest mistakes.
2. Never approve a spec you haven't read. The whole system rests on gates 3 and 4 being real.
3. Keep features small. If a story doesn't fit on a page, it is two features — split it at the story level, never mid-pipeline.
4. One feature at a time is a law, not a preference. Parallelism comes later (worktrees), correctness comes first.
5. Ask the factory to explain anything back to you at any time — "explain what was built and why" is always a legitimate CEO request.
