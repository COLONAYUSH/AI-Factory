# factory/specs

One folder per feature, named by slug. Canonical contents:

| File | Written by | Purpose |
|---|---|---|
| `research.md` | codebase-researcher | Map of relevant code, patterns, risks |
| `story.md` | story-writer | User story + acceptance criteria with stable AC IDs |
| `spec.md` | spec-writer | Technical design, task breakdown, file list |
| `contract.md` | spec-writer | Exact interface shapes (consumers build against THIS) |
| `validation-report.md` | test-verifier + implementation-validator | Coverage table, findings, traceability |

Files marked `Status: APPROVED` are frozen (hook-enforced). Changes go in a `## Revision` section and require CEO re-approval at the spec gate.

Ledger entry schema (factory/state/feature-ledger.json):

```json
{
  "id": 1,
  "slug": "invoice-reminders",
  "title": "Overdue invoice reminder emails",
  "status": "building",
  "created": "2026-08-20",
  "gates": {
    "spec": {"by": "CEO", "date": "2026-08-21"},
    "merge": null
  },
  "trace": {
    "spec": "factory/specs/invoice-reminders/spec.md",
    "acceptance_criteria": ["AC-1", "AC-2"],
    "files": [],
    "tests": [],
    "validation": "factory/specs/invoice-reminders/validation-report.md"
  },
  "fix_loop_iterations": 0
}
```
