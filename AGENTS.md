# AGENTS.md; group-kit

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Multi-entity consolidation over the double-entry stack: intercompany matching that surfaces mismatches instead of guessing, eliminations that must cancel (a non-cancelling elimination is surfaced, never absorbed), same-currency matching first. The group close sits above the entity close (recon-kit -> report-kit -> group-kit). Registered 2026-10-24.

| Registry | |
|---|---|
| area | money |
| status | core |
| crates.io | `group-kit` |
| site | https://group-kit.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Contract, hard rules, known traps | `AGENTS.md` |
| Crate entry point | `src/lib.rs` |
| Core implementation | `src/translation.rs` |
| Test suite | `tests/translation.rs` |
| Supply-chain audits | `supply-chain/audits.toml` |
| Release history | `CHANGELOG.md` |
