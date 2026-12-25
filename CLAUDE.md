# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

**Tess.Thread** — the thread library for the Tess language. It is a Tess L2 plugin (`tess_thread`) that encapsulates OS-level multithreading primitives, following the engineering structure of the sibling `../http` (Tess.Http) repository and the dual-backend layout of `../net` (Tess.Net). Library code is written in Tess (`.tess`).

## Reference documentation

- [doc/Tess开发手册-v0.6.7.md](doc/Tess开发手册-v0.6.7.md) — the Tess v0.6.7 usage manual (language syntax, type system, stdlib, toolchain, FFI/plugins). Read it before writing or modifying `.tess` code; Tess deliberately differs from mainstream languages (mandatory `;`, parenthesized conditions, explicit `return`, no exceptions/null/overloading/macros, `Result`/`Option` instead, no function pointers/closures).
- [README.md](README.md) — full usage, API table and platform notes.

## Current state

Implemented as a Tess L2 plugin (`tess_thread`) with two platform backends. Source is at `src/thread/`:

- `src/thread/thread.tess` — pure logic layer (control-block layout constants, error message construction/predicates, wait outcome codes, native memory & UTF-8 helpers). No `extern`; directly unit-tested.
- `src/thread/handle.tess` — control-block management (192-byte native blocks: magic/kind/closed header, validate, mark closed, release).
- `src/thread/sync.tess` — sync primitives (mutex, condvar, rwlock, semaphore, event, atomic object). Atomics are a native mutex-protected `Int` cell (Windows does not export `Interlocked*`; POSIX kept identical for cross-platform consistency).
- `src/thread/worker.tess` — thread lifecycle (`thread_spawn`/`thread_wait`/`thread_join`/`thread_exit_code`/`thread_detach`/`thread_close`), thread tools (`sleep_ms`/`yield_now`/`current_thread_id`/`hardware_concurrency`/`tick_ms`), `symbol_address`.
- `src/thread/win.tess` — Windows x86-64 backend over kernel32.dll (CRITICAL_SECTION, CONDITION_VARIABLE, SRWLOCK, CreateSemaphoreW, CreateEventW, CreateThread, GetModuleHandleA/LoadLibraryA/GetProcAddress, GetSystemInfo, GetTickCount64).
- `src/thread/posix.tess` — Linux x86-64 backend over libc.so.6 / glibc 2.34+ (pthread_mutex/cond/rwlock, sem_*, inline mutex+cond event, pthread_create/pthread_timedjoin_np/pthread_join/pthread_detach, nanosleep, sched_yield, sysconf, clock_gettime, dlopen/dlsym/dlerror).
- `src/thread/tess.thread.tess` — plugin root module and flat FFI export layer (67 exports). Metadata: `package_name` = `tess.thread`, `package_version` = `0.1.0`, `package_platform` = `win-x64`/`posix-x64`.

Tests: `tests/thread_logic_test.tess` and `tests/thread_backend_test.tess` (`tessc test`; backend test exercises real native threads via `kernel32!Sleep` / `GetCurrentThreadId`) and `tests/thread_plugin_smoke.tess` (`tessc run`, covers all exports). Examples: `examples/` with its own `tess.toml`, `build.ps1`, `src/main.tess` and `README.md`. Build: root `build.ps1` produces `dist/tess.thread.<version>.tlb` (win default, `-Platform posix` stages and swaps backend).

Toolchain: `tessc 0.6.15` on PATH; verified on Windows 11 x64. POSIX backend compiled via `build.ps1 -Platform posix` on this host but not run on Linux yet.

## Important constraints

- **Never run Tess code on worker threads**: the Tess runtime is single-threaded (its allocator is not thread-safe, ARC refcounts are non-atomic). Thread entries only accept native function addresses (`Int`, resolved e.g. via `symbol_address`) plus one `Int` param; all Tess-side calls happen on the host thread.
- **FFI-safe export types only**: `&String`, `&[UInt8]`, `String`, `[UInt8]`, `Int`, `Bool`, `Unit`, `Result<String|Int|Unit|Bool, Error>`. `Result<[UInt8], Error>` is rejected (`E9002`), structs/enums are not exported types.
- **Function parameters must not share the function's name**; literals must be bound to locals before taking `&`; `&T` is only valid as a function parameter on a local variable/field. Use `format(...)`, not `format!(...)`; `where` is a reserved keyword.
- Module dependency graph is strictly acyclic: `thread.tess ← handle.tess ← sync.tess / worker.tess ← tess.thread.tess`; `win.tess`/`posix.tess` import only `thread.tess`.
- **Backend parity**: `win.tess` and `posix.tess` must expose identical public APIs. Sync-object functions take a storage pointer (`storage = block + CB_OFF_STORAGE`); thread functions take the control block pointer. Control blocks are 192 bytes; storage offsets live in `thread.tess`.
- **Cross-module consts in `tessc test` / MIR**: binary operations on two compile-time consts from another module (e.g. `RTLD_LAZY | RTLD_GLOBAL`) can fail MIR lowering with `E4008`; use a single const or typed locals. In test files, bind cross-module consts to typed locals before comparing. Empty `{ }` blocks are illegal; match statements as statements take no trailing `;`; `unsafe { ... };` blocks do.
- **Closed handle semantics**: closing frees native resources and marks the block closed but keeps the 192-byte control block allocated so later calls safely return `closed:` (no use-after-free); blocks are only freed when initialization fails.
- Windows: `Interlocked*` is not exported by kernel32/ntdll/kernelbase on Windows 11 — do not declare it. Thread exit codes are 32-bit DWORDs; `CloseHandle` does not terminate a thread.
- POSIX: `memset` is a Tess unsafe builtin — do not declare `extern fn memset`. `pthread_cond_timedwait`/`sem_timedwait`/`pthread_timedjoin_np` use CLOCK_REALTIME absolute time; retry on `EINTR`. `pthread_mutex` is non-recursive by default and POSIX semaphores do not enforce `maximum`.
- `tessc build --plugin-mode=dynamic` matches inputs against the manifest; the posix build stages sources in a temp dir, copies `posix.tess` over `win.tess`, swaps the `package_platform` literal and rewrites `[plugins.tess_thread].tlb`. Manifest `.tlb` paths must not contain `..`.
- `.mcp.json` is gitignored and holds an auth token — never commit it.
- Build artifacts are ignored: `dist/`, `output/`, `examples/libs/*.tlb`, `*.exe`; staging is always in a temp dir and never written to the repo.

## Commands

```bash
# Logic unit tests (no plugin build needed)
tessc test tests/thread_logic_test.tess

# Sync/worker + Windows backend tests (real native threads; no plugin build needed)
tessc test tests/thread_backend_test.tess

# Build plugin .tlb (Windows host default)
powershell -File build.ps1
powershell -File build.ps1 -OutputDir examples/libs   # also place tlb for examples

# Build POSIX-variant .tlb (stage + swap backend; run on Linux host to use)
powershell -File build.ps1 -Platform posix

# Plugin export smoke test (run from repo root; requires dist/tess.thread.0.1.0.tlb)
tessc run tests/thread_plugin_smoke.tess

# Examples
powershell -File examples/build.ps1
examples/dist/tess_thread_examples.exe demo

# Static checks
tessc check --diagnostics=json src/thread tests
tessc fmt --check src tests examples/src
```

`build.ps1` (repo root) parameters: `-SourceDir src/thread`, `-OutputDir dist`, `-Platform win|posix`.

## Layout and conventions

- Package name `tess_thread`, plugin alias `tess_thread`, artifact `tess.thread.<version>.tlb`, sources under `src/thread/`.
- Root `tess.toml`: `[package]`, `[lib]` (`kind="cdylib"`, `root="src/thread/tess.thread.tess"`), `[lib.exports]` (symbols `tess_thread_<fn>`), `[build] plugin-mode="static"`, `[plugins.tess_thread] tlb = "dist/tess.thread.0.1.0.tlb"`. When adding/removing a `pub fn` in the root module, keep `[lib.exports]` in sync.
- Error messages use category prefixes (`invalid argument:`, `closed:`, `timeout:`, `out of memory:`, `deadlock:`, `wait failed:`, `native error:`, `not found:`, `permission denied:`) matched by `is_*` export predicates.
- Wait outcome codes: 0 = signaled, 1 = timeout, 2 = error. `timeout_ms < 0` means infinite wait; `0` means immediate poll.
- Keep `thread.tess` free of `extern` imports so pure tests run without platform dependencies.
- `.gitignore` spells the packaging dir `deploy/debain/packages` (not `debian`) and ignores `examples/libs/*.tlb`; keep consistent if relying on it.
- `.claude/skills/eazy-rag-*` target EAZY.RAG project **Tess.Thread** (project ID 18); do not edit skill/MCP files unless the task asks for it.
