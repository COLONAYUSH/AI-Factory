# BOOTSTRAP — Factory Self-Setup

You are Claude Code, and you have just been pointed at the AI Software Factory repository. Execute the following steps **exactly and in order**. Do not skip verification. Do not ask the user questions during setup unless a step fails in a way you cannot repair.

## Step 1 — Verify the repository structure

Confirm every one of these paths exists. If any is missing, recreate it from the description in `docs/PIPELINE.md` and `README.md`, matching the style of sibling files.

- `CLAUDE.md`, `CONSTITUTION.md`, `README.md`
- `.claude/settings.json`
- `.claude/agents/` — exactly these 11 files: `product-strategist.md`, `architect.md`, `codebase-researcher.md`, `story-writer.md`, `spec-writer.md`, `builder.md`, `test-verifier.md`, `security-reviewer.md`, `implementation-validator.md`, `pr-reviewer.md`, `release-manager.md`
- `.claude/skills/` — `factory-setup/`, `inception/`, `feature-factory/`, `build-with-tests/`, `converge/`, `release/`, `retro/` (each containing `SKILL.md`)
- `.claude/hooks/` — `guard-bash.sh`, `protect-state.sh`, `post-edit-quality.sh`, `session-brief.sh`
- `factory/state/` — `PROGRESS.md`, `feature-ledger.json`, `DECISIONS.md`
- `factory/product/` — `VISION.md`, `ROADMAP.md`, `PROFILE.md`
- `factory/specs/README.md`, `factory/adr/README.md`
- `factory/templates/` — `story.md`, `spec.md`, `contract.md`, `adr.md`, `validation-report.md`, `release-checklist.md`
- `docs/OPERATORS-MANUAL.md`, `docs/PIPELINE.md`

## Step 2 — Make hooks executable and valid

1. `chmod +x .claude/hooks/*.sh`
2. Syntax-check each: `bash -n .claude/hooks/<file>` — all four must pass.
3. Check whether `jq` is installed (`command -v jq`). The hooks have a python3 fallback, but if neither `jq` nor `python3` exists, report this to the user as a warning and continue.

## Step 3 — Validate machine-readable state

1. `feature-ledger.json` must parse as JSON (`python3 -m json.tool factory/state/feature-ledger.json` or `jq . ...`).
2. `.claude/settings.json` must parse as JSON.

## Step 4 — Initialize git (if not already a repo)

1. If `.git` does not exist: `git init -b main`.
2. Ensure a `.gitignore` exists covering at minimum: `.env`, `.env.*`, `*.key`, `*.pem`, `node_modules/`, `dist/`, `build/`, `__pycache__/`, `.DS_Store`. Create it if missing.
3. Commit everything: `git add -A && git commit -m "chore(factory): bootstrap AI software factory"`.

## Step 5 — Self-test the enforcement layer

Run these checks and confirm the expected outcome. These prove the hooks actually protect the factory:

1. Attempt (via the Bash tool) `echo test >> CONSTITUTION.md` — the guard should NOT block plain echo through bash guard, but the Write/Edit hook protects tool-based edits. Instead verify by simulating: run `echo '{"tool_name":"Edit","tool_input":{"file_path":"CONSTITUTION.md"}}' | bash .claude/hooks/protect-state.sh`; expect exit code 2.
2. Run `echo '{"tool_name":"Bash","tool_input":{"command":"git push --force origin main"}}' | bash .claude/hooks/guard-bash.sh`; expect exit code 2.
3. Run `echo '{"tool_name":"Bash","tool_input":{"command":"ls"}}' | bash .claude/hooks/guard-bash.sh`; expect exit code 0.
4. Run `echo '{"tool_name":"Edit","tool_input":{"file_path":"src/normal-file.ts"}}' | bash .claude/hooks/protect-state.sh`; expect exit code 0.

If any expectation fails, fix the hook script until it passes, then re-run all four.

## Step 6 — Record bootstrap in the ledger

Append to `factory/state/PROGRESS.md` under a new dated entry:

```
## <today's date> — Factory bootstrapped
- Structure verified, hooks executable and self-tested, git initialized.
- Next: CEO runs /inception to define the product.
```

Commit: `git add -A && git commit -m "chore(factory): bootstrap verified"`.

## Step 7 — Report readiness

Tell the user, briefly:

1. "Factory is ready." plus anything that needed repair.
2. The single next action: **run `/inception` and describe the product idea in a few sentences** — the strategist agent will interview them from there.
3. Point them to `docs/OPERATORS-MANUAL.md` for their role at each CEO gate.

Do not start inception yourself. Inception begins only when the CEO invokes it.
