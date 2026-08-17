---
title: Installation
description: Clone the Zuv repository and build the self-hosting compiler.
group: Getting Started
---

# Installation

Zuv's compiler is written in pure Zuv and emits machine code through an in-process LLVM engine,
so no external C toolchain invocation is required at link time.

## Get the source

```bash
git clone https://github.com/zuv-lang/zuv
cd zuv
```

## Repository layout

```text
zuv/
├── zuv.yml                 # Zuv project configuration
├── src/
│   ├── tokens.zv           # Token definitions and keyword map
│   ├── lexer.zv            # Source tokenizer & scanner
│   ├── parser.zv           # Recursive descent AST parser
│   ├── checker.zv          # Borrow checker & safety validator
│   ├── codegen.zv          # LLVM IR emitter
│   ├── cli.zv              # Build and validation helpers
│   └── main.zv             # Compiler entry point
```

## Build the self-hosting compiler

The current entry point builds `src/main.zv` in release mode:

```zuv
imp str, arr, fs
imp handleBuild, handleCheck frm cli

main {
    handleBuild "src/main.zv", 1, 0
}
```

## Run the generated binary

```bash
./output.exe
```

> **Note:** command-line subcommands such as `zuv build` and `zuv test` are not implemented yet —
> builds go through the compiler entry point above.

## Editor support

Install the [Zuv Developer Tools & LSP](https://github.com/zuv-lang/zuv-tools) for VS Code syntax
highlighting and language-server features.
