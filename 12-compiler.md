---
title: Compiler Architecture
description: Self-hosting Zuv compiler pipeline, LLVM-C/LLD emission, CLI workflow, and diagnostic error codes.
group: Internals
---

# Compiler Architecture

Zuv compiles source code into native executables and shared libraries through a self-hosting compiler under `src/bootstrap/`, backed by LLVM-C and LLD.

## Pipeline stages

1. **Lexer & scanner** (`E0001–E0099`) — Tokenizes `.zv` files, literals, comments, templates, and operators.
2. **Parser** (`E0100–E0199`) — Builds the AST supporting parenthesis-free and parenthesized syntax (`src/bootstrap/parser/`).
3. **Scope, ownership & borrow checker** (`E0200–E0299`) — Enforces scope rules, `UPPER_CASE` constants, `&` / `&let` borrows, lifetimes, and `unsafe` boundaries (`src/bootstrap/checker/borrow.zv`, `src/BorrowChecker.cpp`).
4. **Semantic & type checker** (`E0300–E0399`) — Validates types, operator operands, call arity, and capitalization export visibility (`src/bootstrap/checker/infer.zv`, `src/bootstrap/checker/checker.zv`).
5. **Metaprogramming & macros** (`E0400–E0499`) — Handles attributes, decorators, and macro expansion.
6. **LLVM IR codegen & linker** (`E0500–E0699`) — Emits native object files (and optional textual `output.ll` via `--emit-llvm`) and links via LLD (`lld-link.exe`, `ld.lld`, or `ld64.lld`).

## Diagnostic format

```text
error[E0204]: Cannot mutate 'count' while it is borrowed
  --> src/main.zv:5:5
   |
 5 |     count = count + 1
   |     ^^^^^
   = help: cannot assign to borrowed variable; release active reference first
```

## Active error codes

| Code | Meaning |
| :--- | :--- |
| `E0101` | Expected valid expression or top-level declaration |
| `E0102` | Expected specific token, delimiter, or identifier |
| `E0201` | Duplicate declaration in scope |
| `E0202` | Undefined identifier or use/borrow of a moved value |
| `E0203` | Cannot mutate immutable binding, `UPPER_CASE` constant, or immutable borrow |
| `E0204` | Borrow conflict or lifetime escape violation |
| `E0205` | Raw pointer dereference or memory intrinsic outside `unsafe { ... }` |
| `E0301` | Cannot import unexported (lowercase) symbol from external module |
| `E0302` | Property/field does not exist on object type |
| `E0303` | Unary operator requires numeric operand |
| `E0304` | Arithmetic operator requires numeric operands |
| `E0305` | Comparison operator requires comparable types |
| `E0306` | Type mismatch in assignment, initialization, or argument |
| `E0307` | Invalid array index type (must be numeric) |
| `E0308` | Function call argument count mismatch |

## Verification commands

```bash
zuv check path/to/file.zv
zuv checkall
zuv test
zuv verify
```
