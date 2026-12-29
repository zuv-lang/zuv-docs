---
title: Build from Source
description: Clone the Zuv repository, download the bootstrap release binary from GitHub Releases, and compile the self-hosting compiler.
group: Getting Started
---

# Build from Source

Building Zuv's self-hosting compiler from source also requires downloading the bootstrap release archive from **[GitHub Releases](https://github.com/zuv-lang/zuv/releases)**.

## Prerequisites

1. **Release bootstrap archive (`zuv-windows-x64.zip`)** from [github.com/zuv-lang/zuv/releases](https://github.com/zuv-lang/zuv/releases), containing:
   - `zuv.exe`
   - `lld-link.exe`
2. **Git** to clone the source repository.
3. Optional: install **LLVM 22.1.8** if you plan to work with LLVM toolchains directly.

Follow the [Installation](/docs/installation/) guide to place `zuv.exe` and `lld-link.exe` in `C:\Users\<username>\zuv\bin` (on your `PATH`), or keep them next to your build command.

## 1. Clone the repository

```powershell
git clone https://github.com/zuv-lang/zuv.git
cd zuv
```

### Repository layout

```text
zuv/
├── zuv.yml              # Project configuration
├── tests/               # Automated *.test.zv test suite
└── src/
    └── bootstrap/       # Self-hosting Zuv compiler source
        ├── tokens.zv
        ├── lexer.zv
        ├── parser/
        ├── checker/
        ├── codegen/
        ├── cli.zv
        └── main.zv
```

## 2. Build the self-hosting compiler

Using the downloaded `zuv.exe` (either on `PATH` or from the extracted folder alongside `lld-link.exe`):

```powershell
zuv build src/bootstrap/main.zv -o zuv_selfhost.exe
```

To replace your installed `zuv.exe` with the newly built self-hosting compiler:

```powershell
Copy-Item .\zuv_selfhost.exe "$HOME\zuv\bin\zuv.exe" -Force
```

## 3. Run checks and tests

```powershell
# With the installed/bootstrap compiler
zuv test
zuv checkall

# With the newly built self-hosting compiler
.\zuv_selfhost.exe test
.\zuv_selfhost.exe checkall
.\zuv_selfhost.exe verify
```

*(Note: negative diagnostic tests such as `redecl_error.test.zv` and `semantic_errors.test.zv` are expected to report compile errors.)*

## 4. Common build workflows

```powershell
# Build a single program
zuv build tests/functions.test.zv -o my_app.exe

# Build and run immediately
zuv run tests/functions.test.zv

# Release build (-O3)
zuv build src/main.zv --release -o my_app.exe

# Shared C library (.dll / .so / .dylib)
zuv build math.zv --cdylib -o math.dll

# Emit textual LLVM IR (output.ll)
zuv build src/main.zv --emit-llvm

# Cross-compile an object file (.o) — linking requires a target sysroot
zuv build src/main.zv --target linux-x64 -o output_linux.o
zuv build src/main.zv --target linux-arm64 -o output_arm64.o
zuv build src/main.zv --target macos-arm64 -o output_macos.o
```
