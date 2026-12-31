# BloodBuild

Status: **complete v1.0.0**. Native Blood JSON CLI and desktop app that select build targets with changed inputs from a supplied build manifest. It performs **no command execution** and inspects no filesystem or VCS state.

Part of [BloodWorks](https://github.com/tarunag10/BloodWorks). Toolchain: Blood `0.0.28`.

## What it does

Given a JSON manifest of build targets `{ "items": [ { "name": <non-blank target name>, "changed": <bool> } ] }`, BloodBuild validates each entry and reports:

- `selected`: names of targets whose `changed` flag is true, in input order (legacy field, unchanged from v0.x)
- `selected_list`: same ordered selection as an explicit list field (deterministic input order)
- `selected_count`: number of selected targets
- `unchanged_count`: number of targets with `changed: false`
- `total_targets`: number of manifest entries (`selected_count + unchanged_count`)
- `rebuild_required`: `true` when at least one target is selected, `false` otherwise
- `ok`: whether the manifest was accepted
- `error`: `""` on success, otherwise a fixed reason string

Selection is a strict subset of the manifest (checked in `plan`). Target names are trimmed for blank/duplicate validation; the original name is emitted in the selection.

On validation failure the response is `{ "ok": false, "error": "<reason>", "selected": [], "selected_list": [], "selected_count": 0, "unchanged_count": 0, "total_targets": 0, "rebuild_required": false }`. Error strings: `"invalid or duplicate target"`, `"item limit"`, `"input too large"`.

## JSON contract

Input (stdin for the CLI):

```json
{"items":[{"name":"app","changed":true},{"name":"lib","changed":false}]}
```

Output (stdout):

```json
{"ok":true,"error":"","selected":["app"],"selected_list":["app"],"selected_count":1,"unchanged_count":1,"total_targets":2,"rebuild_required":true}
```

Example files: `examples/valid.json` and `examples/invalid.json`.

CLI exit codes: `0` valid input processed (including `ok: false` validation responses), `1` I/O failure, `2` malformed JSON or non-UTF-8 input.

## Limits

- `items` length: at most **4096**; a longer list returns `"item limit"`.
- Input text: at most **1 MiB** (1,048,576 bytes); larger input returns `"input too large"`.
- `name`: must be non-blank after trimming and unique after trimming across the manifest; otherwise `"invalid or duplicate target"`.
- `changed`: must be a JSON boolean.
- Counters are checked with `bloodworks.fits` so they cannot overflow `u64`.

## Quickstart

```bash
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
blood build blood_build.main -o app
python3 tests/integration.py
blood bench
python3 evals/run.py
```

Run the CLI directly:

```bash
./app < examples/valid.json
```

## Desktop app

`desktop/` is a native Blood UI mirror of the domain kernel (`desktop/kernel.blood` is a namespace-renamed snapshot of the workflow logic, parity-checked in CI). It provides a header, description, editable JSON field, **Analyze**, **Load sample** and **Clear** buttons, and a summary panel with selected count, unchanged count, total targets, rebuild required, selected names and a status line.

```bash
cd desktop
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
blood build build_desktop.main -o desktop-app
blood bench
```

## Architecture

- `workflow.blood`: `Item`, `Request`, `Response`, `plan`, `process_json`, benchmarks (`bench_workflow`, `bench_selection`).
- `main.blood`: stdin -> stdout JSON CLI with exit-code mapping.
- `workflow_tests.blood`: 15 unit tests for selection, ordering, limits, duplicates, blank names, determinism and derived counts.
- `desktop/`: UI app (`main.blood`), mirrored kernel (`kernel.blood`), UI tests (`desktop_tests.blood`).
- `evals/`: held-out evaluation harness (`eval.blood`, `eval_tests.blood`, `cases.json`, `run.py`, `README.md`).
- `tests/`: golden integration fixtures (`cases.json`, `integration.py`).
- `docs/ARCHITECTURE.md`: deeper design notes.

## Evaluation method

`evals/cases.json` holds 18 held-out golden cases (single/empty manifests, all changed, all unchanged, mixed order, blank/whitespace names, duplicate and trimmed-duplicate names, capacity boundaries 4096/4097, and large mixed manifests). `evals/eval.blood` decodes each case, runs `process_json`, compares the decoded `Response` field-by-field, computes `pass_rate_bps` in basis points (rounded) and prints `{total, passed, failed, pass_rate_bps, failed_ids}`. The runner `python3 evals/run.py` builds the eval binary with `blood build blood_build.eval_app.main -o evals/eval_app` (Blood only allows a binary entry with capabilities to be named `main`; `eval_main` stays the public scorer entry and `eval_app.main` wraps it) and asserts `pass_rate_bps >= 9000`. See `evals/README.md`.

## Limitations

- Pure manifest validation and selection only: no command execution, no filesystem walking, no VCS access, no network.
- Target names are opaque strings; there is no dependency graph or build-order inference beyond input order.
- Selection order is exactly input order; there is no sorting or topological ordering.
- Manifest must fit in 1 MiB of UTF-8 JSON text and at most 4096 entries.
- The desktop app is a local prototype for headless-tested layout/interaction, not a production GUI.

## Blood fleet

Part of the [BloodWorks](https://github.com/tarunag10/BloodWorks) Blood fleet — hub README, [catalog](https://github.com/tarunag10/BloodWorks/blob/main/catalog.json) and the generated [verification ledger](https://github.com/tarunag10/BloodWorks/blob/main/docs/FLEET_VERIFICATION.md).

<details>
<summary>All 30 Blood repositories</summary>

- [BloodWorks](https://github.com/tarunag10/BloodWorks) — hub: catalog, ledger, shared packages
- [Blood-AI-Switchboard](https://github.com/tarunag10/Blood-AI-Switchboard)
- [BloodAPI](https://github.com/tarunag10/BloodAPI)
- [BloodAgentOS](https://github.com/tarunag10/BloodAgentOS)
- [BloodBenchmark](https://github.com/tarunag10/BloodBenchmark)
- [BloodBrowser](https://github.com/tarunag10/BloodBrowser)
- [BloodBuild](https://github.com/tarunag10/BloodBuild)
- [BloodCache](https://github.com/tarunag10/BloodCache)
- [BloodCode](https://github.com/tarunag10/BloodCode)
- [BloodContextForge](https://github.com/tarunag10/BloodContextForge)
- [BloodContract](https://github.com/tarunag10/BloodContract)
- [BloodDB](https://github.com/tarunag10/BloodDB)
- [BloodDeploy](https://github.com/tarunag10/BloodDeploy)
- [BloodDocument](https://github.com/tarunag10/BloodDocument)
- [BloodDrive](https://github.com/tarunag10/BloodDrive)
- [BloodEvidence](https://github.com/tarunag10/BloodEvidence)
- [BloodFlow](https://github.com/tarunag10/BloodFlow)
- [BloodGit](https://github.com/tarunag10/BloodGit)
- [BloodInference](https://github.com/tarunag10/BloodInference)
- [BloodLegalLint](https://github.com/tarunag10/BloodLegalLint)
- [BloodObserve](https://github.com/tarunag10/BloodObserve)
- [BloodQueue](https://github.com/tarunag10/BloodQueue)
- [BloodReason](https://github.com/tarunag10/BloodReason)
- [BloodRegulatory](https://github.com/tarunag10/BloodRegulatory)
- [BloodResearch](https://github.com/tarunag10/BloodResearch)
- [BloodStudio](https://github.com/tarunag10/BloodStudio)
- [BloodTerminal](https://github.com/tarunag10/BloodTerminal)
- [BloodTest](https://github.com/tarunag10/BloodTest)
- [BloodTransaction](https://github.com/tarunag10/BloodTransaction)
- [BloodVector](https://github.com/tarunag10/BloodVector)

</details>

## License

MIT, see `LICENSE`.
