---
title: Introduction
description: Zuv is a statically typed, LLVM-backed language built so code reads like chat.
group: Getting Started
---

# Introduction

**Zuv** is a statically typed, LLVM-compiled programming language with parenthesis-free syntax, compile-time ownership and borrow checking, native OS threads, async/await with promises, C FFI, and metaprogramming.

```zv
imp str, arr

MAX_ITEMS = 100

main {
    prnt "Welcome to Zuv!"

    items = [10, 20]
    items.push 30
    lg items.len

    msg = "Hello World"
    if msg.contains "World" {
        lg msg.len
    }
}
```

## Why Zuv

- **Minimal syntax ceremony**: Direct assignments are mutable by default, `UPPER_CASE` names are constants, parentheses are optional on calls/conditions/functions, and `->` returns values.
- **Static safety, zero GC**: Ownership and borrow checking (`&` and `&let`) catch invalid mutations and escapes at compile time, while `unsafe` blocks unlock raw pointers and manual memory control.
- **Native machine code**: Compiles directly through LLVM-C and LLD into native executables or C-compatible shared libraries (`--cdylib`).
- **Concurrency built in**: Multi-threaded work-stealing async (`asc` / `awt`), single-threaded event-loop coroutines (`@st` / `ascST`), first-class promises (`new Prm`, `Prm.all`, `Prm.race`, `Prm.allSettled`), OS threads (`wrk` / `spn` / `jn`), mutexes (`mtx`), channels (`chan`), and atomics (`atmc`).
- **Systems & FFI ready**: Link static `.lib` and dynamic `.dll`/`.so`/`.dylib` libraries with `extern`, load symbols dynamically with `ffi`, export symbols with `pub extern "C"`, and use built-in `fs`, `os`, `net`, `dns`, `http`, `ipc`, `term`, `pty`, and `os/signal`.

## Documentation map

- **Getting Started**: Installation, Build from Source, Quick Start
- **Language**: Language Tour, Types & Operators, Functions & Generics, Memory Safety, Error Handling & Meta, Concurrency & Async
- **Deep Dive**: Syntax & Scoping, Comments & Logging, Numbers & BigInt, Strings & Templates, Arrays, Conditions, Pattern Matching (`sw`), Loops & Iteration, Objects & `obj` Types, Destructuring/Spread/Rest, Globals (`glb`), Operators & Precedence
- **Ecosystem**: Modules & C FFI
- **Standard Library**: Overview + dedicated pages for `str`, `arr`, `fs`, `os`, `time`, `math`, `debug`, `net`/`dns`/`http`, `ipc`/`mmap`, `term`/`pty`, and `os/signal`
- **Internals & Community**: Compiler Architecture & Diagnostics, Contributing
