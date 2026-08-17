---
title: Compiler Architecture
description: How Zuv source becomes native machine code through a pure-Zuv, self-hosting pipeline.
group: Internals
---

# Compiler Architecture

The Zuv compiler is 100% self-hosting: every stage is written in Zuv itself.

```text
main.zv  ──▶  lexer.zv  ──▶  parser.zv  ──▶  checker.zv  ──▶  codegen.zv  ──▶  native binary
             tokens        AST            borrow rules     LLVM IR
```

## Stages

| File | Responsibility |
| :-- | :-- |
| `tokens.zv` | Token definitions and the keyword map. |
| `lexer.zv` | Scans source text into a token stream. |
| `parser.zv` | Recursive-descent parser producing the AST. |
| `checker.zv` | Compile-time borrow checking and safety validation. |
| `codegen.zv` | Emits LLVM IR through in-process `LLVM-C` bindings. |
| `cli.zv` | Build and validation helpers (`handleBuild`, `handleCheck`). |
| `main.zv` | Compiler entry point. |

## Driving a build

```zuv
imp str, arr, fs
imp handleBuild, handleCheck frm cli

main {
    prnt "==========================================="
    prnt "        Zuv Self-Hosting Compiler (zuv)"
    prnt "==========================================="

    handleBuild "src/main.zv", 1, 0
}
```

`handleBuild` takes the entry file, a release flag, and a verbosity flag. `handleCheck` runs the
lexer, parser, and borrow checker without emitting code.

## In-process LLVM

Codegen calls the LLVM C API directly from Zuv rather than shelling out to `clang` or `llc`,
so a build is a single process with no temporary IR files on disk.
