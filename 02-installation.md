---
title: Installation
description: Install or build Zuv and use the zuv CLI to run, check, test, and compile projects.
group: Getting Started
---

# Installation

Clone the Zuv repository and build the compiler, or add a prebuilt `zuv` binary directory to your `PATH`.

## Get the source

```bash
git clone https://github.com/zuv-lang/zuv.git
cd zuv
```

## Repository layout

- `src/bootstrap/` — Self-hosting Zuv compiler source (`parser/`, `checker/`, `diagnostics.zv`, and related modules)
- `src/BorrowChecker.cpp`, `src/Diagnostics.cpp` — C++ bootstrap components
- `tests/` — Automated `*.test.zv` language, stdlib, FFI, concurrency, and diagnostic tests
- `docs/` — CLI reference, error code guide, importing libraries, shared libraries, and language guide

## CLI commands

The `zuv` CLI supports compiling, running, checking, and testing Zuv source files:

| Command | Usage | Description | Status |
| :--- | :--- | :--- | :--- |
| `build` | `zuv build [file.zv]` | Compile into a native executable or shared library | Implemented |
| `run` | `zuv run [file.zv]` | Compile and execute immediately (`zuv file.zv` shortcut) | Implemented |
| `check` | `zuv check [file.zv]` | Fast syntax, type, and borrow check without linking | Implemented |
| `checkall` | `zuv checkall` | Batch-check all test files | Implemented |
| `test` | `zuv test [filter]` | Run automated `*.test.zv` test suites | Implemented |
| `verify` | `zuv verify` | Run the 19-stage self-hosting verification suite | Implemented |
| `fmt` | `zuv fmt [file.zv]` | Auto-format indentation (4-space) | Partial |
| `init` | `zuv init [name]` | Scaffold `zuv.yml` and starter `src/main.zv` | Stub |
| `lsp` | `zuv lsp` | Language Server Protocol over `stdin`/`stdout` | Planned |

## `zuv build` flags

| Flag | Description |
| :--- | :--- |
| `-o, --output <file>` | Output filename (defaults to `output.exe` or `output.dll`) |
| `--release, -r, -O3` | Enable `-O3` release optimizations |
| `--cdylib, --lib` | Emit a shared dynamic library (`.dll` / `.so` / `.dylib`) with C exports |
| `--emit-llvm, -S` | Emit textual LLVM IR (`output.ll`) |

```bash
zuv run src/main.zv
zuv check src/main.zv
zuv build src/main.zv --release -o my_app.exe
zuv build math.zv --cdylib -o math.dll
zuv test
zuv checkall
```

## Editor support

Install the Zuv VS Code extension (`zuv-lang.vscode-zuv`) from `zuv-lang/zuv-tools` for `.zv` syntax highlighting and editor integration.
