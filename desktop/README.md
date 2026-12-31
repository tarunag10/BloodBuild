# BloodBuild native desktop app

A small native Blood UI over the BloodBuild domain kernel. It selects build targets with changed inputs from a supplied JSON build manifest; it executes no commands and inspects no files.

## Features

- Header and short description.
- Editable JSON input field (pre-filled with a built-in 3-target example).
- **Analyze** — validates the input and fills the summary panel; shows the domain error string on invalid/duplicate targets or the 4096-item limit, `Invalid JSON` on malformed input, `Input exceeds 1 MiB` on oversized input.
- **Load sample** — restores the built-in sample manifest.
- **Clear** — empties the input and resets the summary.
- Summary panel lines: selected targets, unchanged targets, total targets, rebuild required (yes/no), selected names and a status line.

## Kernel parity

`kernel.blood` is a namespace-renamed snapshot of the repository's `workflow.blood` up to `pub fn bench_workflow`. CI checks exact parity, so domain changes in the root must be mirrored here.

## Commands

```bash
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
blood build build_desktop.main -o desktop-app
blood bench
```

## Limitations

Exploratory headless-tested UI prototype; no networking, no persistence, no dependency graph.
