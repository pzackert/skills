---
name: "promote-prototype-into-package"
description: "Promote a flat prototype script into an existing well-structured Python package without duplicating logic or building a parallel fork."
version: 1
created: "2026-07-29"
updated: "2026-07-29"
---
## When to Use
When you have a working flat prototype (often in a test/ or scratch dir) and the target project turns out to already have a real, packaged structure (CONTEXT.md/AGENTS.md, module dirs, existing adapters). Before dumping the prototype in, integrate it.

## Procedure
1. STOP and read the existing architecture first: CONTEXT-MAP/AGENTS/module CONTEXT.md, existing adapters, CLI entry point, and the data model. Nearly every 'build it fresh' impulse is wrong here.
2. Diff prototype vs package: identify what is GENUINELY NEW (the auth fix, the LLM logic, quality gates) vs. what the package ALREADY has (Excel profiling, GTIN normalization, models). Reuse the package's helpers; do not re-import a parallel copy.
3. Make new adapters drop-in compatible with existing interfaces (same method names/signatures, e.g. download()/metadata()) so existing callers work unchanged.
4. Tolerate legacy data columns (accept both packaged input_*/output_* and prototype raw_*/target_* names) with a small normalizer function.
5. Add new deps to the project's real dependency file (root pyproject.toml + uv sync), not ad-hoc pip installs. Restore any dev-only deps the sync prunes.
6. Wire new functionality into the existing CLI as a subcommand, not a separate script.
7. Leave the prototype in place but add a deprecation banner in its README pointing to the promoted modules; freeze the superseded files.
8. Update the module CONTEXT.md/STATUS.md/RUNBOOK.md to document the new modules and the operational steps.
9. Write unit tests in the package's existing test style (unittest vs pytest) covering the new branching logic; run the FULL suite.

## Pitfalls
- Do not create parallel folders (inputs/downloads/templates) next to an existing package — check for a pre-existing structure first.
- Do not reimplement Excel/CSV/GTIN logic the package already has; import it.
- Do not commit without explicit user request when the user said they want to review first.
- uv sync can prune manually-installed deps (e.g. pytest) not in pyproject — add them as a dev group and re-sync.

## Verification
1. Full test suite passes (all pre-existing + new tests).
2. Each new module's __main__ self-check passes.
3. All new modules import cleanly as package modules.
4. CLI --help lists the new subcommand; a small --dry-run exercises the whole chain end-to-end.