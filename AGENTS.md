# Working on ProbeStep

Start with the [project context](docs/context.md) and the [evaluation](docs/evaluation.md).
The tagged previews preserve the historical skill.

## Design and development philosophy

Give AI agents real engineering work with clear acceptance checks. Build workflows that adapt as models improve, and test them with the models you use today.

Keep workflows as simple as their acceptance checks allow. Test behavior
changes with a representative task on the affected models and clients in current
use. For each workaround, record the affected setup, the observed failure, and
a removal check. Recheck as models and clients improve, and retire the
workaround when the affected setups pass without it.

## Context maintenance

```text
Method: context-docs
Adopted: 2026-11-26
Entry point: docs/context.md
```

Use the context-docs skill for documentation audits and after meaningful changes to project facts, decisions, procedures, blockers, or next actions. Read the skill before maintenance. Update the affected canonical sections and keep the existing progress view current. Check links and preserve evidence and decision status. Keep audit requests read-only.
