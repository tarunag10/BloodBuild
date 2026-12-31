# Changelog

## v1.0.0 (2026-12-31)

- Toolchain pinned to Blood `0.0.28` (root + desktop packages, CI workflows and SHA-256).
- Domain completion: derived fields `selected_list` (ordered selection), `selected_count`, `unchanged_count`, `total_targets` and `rebuild_required` added alongside the unchanged `ok`/`error`/`selected` contract.
- Validation: item limit 4096, input text limit 1 MiB (`input too large`), blank and trimmed-duplicate names rejected with the existing `invalid or duplicate target` string, overflow-checked counters via `bloodworks.fits`, and a selected-is-subset-of-manifest check.
- `workflow_tests.blood`: 15 tests covering existing cases, empty manifest, all changed, all unchanged, mixed order, duplicates, trimmed duplicates, whitespace-only names, 4096/4097 boundaries, oversized input, determinism and derived counts.
- Desktop app: header, description, editable input, Analyze / Load sample / Clear buttons, summary panel lines (selected, unchanged, total, rebuild required, selected names) and status line; 9 UI tests.
- Evaluation harness in `evals/` (18 held-out cases, scorer helpers, native eval binary, Python runner, 5 scorer tests).
- Benchmarks: added `bench_selection` alongside `bench_workflow`.
- Integration fixtures expanded to 10 cases with the new response shape; docs (`README.md`, `CONTRIBUTING.md`, `docs/ARCHITECTURE.md`, `desktop/README.md`, `evals/README.md`), examples, `LICENSE`.

## v0.1.0

- Initial experimental BloodBuild CLI: `Item`/`Request`/`Response`, `plan`, `process_json`, 3 workflow tests, desktop prototype and integration fixtures.
