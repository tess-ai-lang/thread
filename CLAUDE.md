# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

**Tess.Thread** — the thread library for the Tess language. The repository is in its bootstrap stage: it currently contains only documentation, the project workflow skills, and `.gitignore`; no library source code, build scripts, or tests exist yet. Library code is expected to be written in Tess (`.tess`).

## Reference documentation

- [doc/Tess开发手册-v0.6.7.md](doc/Tess开发手册-v0.6.7.md) — the Tess v0.6.7 usage manual (language syntax, type system, stdlib, toolchain, FFI/plugins). Read it before writing or modifying `.tess` code; Tess deliberately differs from mainstream languages (mandatory `;`, parenthesized conditions, explicit `return`, no exceptions/null/overloading/macros, `Result`/`Option` instead).
- [README.md](README.md) — one-line project description.

## Toolchain commands

Tess programs are built with `tessc` (installed via the Tess release package; `tessc --version`). The standard loop from the manual:

```bash
tessc check --diagnostics=json src/file.tess   # lex + parse + semantic checks, JSON Lines diagnostics
tessc fmt src/                                 # canonical formatter (the formatter output is the only valid format)
tessc test --format=json tests/                # run `test "..." { ... }` blocks
tessc run file.tess -- arg1 arg2               # compile and run; args after `--`
tessc build -o out/file file.tess              # native executable
```

- Exit codes: `0` success, `1` compile error / test failure, `2` argument / IO / toolchain error.
- `tessc check`, `test`, `fmt`, `doc` accept files or directories; `build` and `run` accept a single file.
- `tessc build --lib` / `--plugin-mode=dynamic|static` require a `tess.toml` manifest; plugin libraries may be packaged as `.tlb` and referenced via `[plugins.<alias>]`.
- Diagnostics use stable codes (`E1xxx`–`E9xxx`, `R1xxx` runtime); fix issues from the diagnostic output rather than guessing.
- Supported targets: `x86_64-unknown-linux-gnu` and `x86_64-pc-windows-msvc` (`--target` for cross-OS `build`, `run`/`test`/`--lib` host-only).
- Environment overrides if the toolchain is not on PATH: `TESS_LINK`, `TESS_RUNTIME_ARCHIVE`, `TESS_RUNTIME_DIR`, `TESS_STDLIB`, `TESS_LLDB_DAP`.

## Repository conventions

- `.gitignore` reserves build/deploy output paths (`compiler/target/`, `compiler-tess/build/`, `runtime/prebuilt/`, `output/`, `dist/`, `deploy/debain/packages`, `deploy/win64/packages`, `demo/**/*.exe`, `examples/*.tlb`, `*.exe`) — these are generated artifacts and are not tracked.
- `.claude/skills/eazy-rag-*/SKILL.md` — project workflow skills backed by the EAZY.RAG MCP server (project ID 18, "Tess.Thread"); `.mcp.json` holds the MCP connection config and is gitignored. Do not edit skill or MCP files unless the task asks for it.
