# BloodBuild architecture

## Layers

1. **Domain (`workflow.blood`)** — pure, capability-free functions and records.
   - `Item { name: str, changed: bool }`, `Request { items: Vec<Item> }`, `Response { ok, error, selected, selected_list, selected_count, unchanged_count, total_targets, rebuild_required }` with `@derive(std.Json)` so decode/encode are generated.
   - `plan(req: Request) -> Response`: validates in one pass. Rejects manifests over `MAX_ITEMS` (4096) with `"item limit"`; trims each name and rejects blank or trimmed-duplicate names with `"invalid or duplicate target"`; increments `total_targets`, `selected_count` and `unchanged_count` with `bloodworks.fits` overflow checks; appends selected names to both `selected` (legacy) and `selected_list` in input order. After the pass it verifies every selected name exists in the manifest (subset check) and sets `rebuild_required = selected_count > 0`.
   - `process_json(text) -> str fails { std.json.Bad }`: rejects text over 1 MiB with an encoded `bad("input too large")`, then decodes, plans, encodes.
   - Constants `MAX_ITEMS = 4096`, `MAX_INPUT_BYTES = 1048576`.
   - Error responses are constructed by `bad(message)` with all counters zero and `rebuild_required: false`, keeping the original strings (`invalid or duplicate target`, `item limit`).
2. **CLI (`main.blood`)** — reads stdin up to `MAX_INPUT_BYTES + 1`, writes `process_json(text)` to stdout. Exit codes: `0` processed (including `ok: false`), `1` I/O error, `2` malformed input or JSON decode failure.
3. **Desktop (`desktop/`)** — `kernel.blood` is the namespace-renamed prefix of `workflow.blood` up to `pub fn bench_workflow` (CI asserts byte parity). `main.blood` adds `State`/`Summary`, `analyze_summary`, `analyze`, `draw` and `on` (messages `Edit`, `Analyze`, `LoadSample`, `Clear`), with lines for selected, unchanged, total, rebuild required, selected names and status.
4. **Evals (`evals/`)** — `eval.blood` (namespace `blood_build`) defines `EvalCase`, `EvalReport`, `score_bps`, `threshold_ok`, `str_vecs_equal`, `responses_equal`, `eval_main` and an `eval_app.main` wrapper; `eval_tests.blood` unit-tests the scorer helpers; `run.py` builds and runs the binary.

## Data flow

```
stdin JSON -> Request (std.json.decode) -> plan -> Response -> std.json.encode -> stdout
```

Error path: oversized text short-circuits before decode; malformed JSON raises `std.json.Bad` which the CLI maps to exit code `2`; domain errors return `ok: false` with a nonzero-free error response at exit code `0`.

## Why two list fields

`selected` is the original v0.x field and is kept for compatibility. `selected_list` exposes the same deterministic input-ordered selection under an explicit list name so consumers can adopt it without relying on the legacy field. Both are generated in the same loop and are covered by equality checks in tests and evals.

## Limitations

- No dependency graph: `changed` is supplied by the caller; BloodBuild does not inspect source files, timestamps or VCS history.
- No command execution: the tool only selects targets.
- Integer-only counters; no floating point.
- The desktop app is a local prototype for headless-tested layout/interaction.
