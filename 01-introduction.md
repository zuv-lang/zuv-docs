---
title: Introduction
description: Zuv is a statically typed, LLVM-backed language built so code reads like chat.
group: Getting Started
---

# Introduction

**Zuv** (`.zv`) is a modern, high-performance, statically typed compiled language built on top of LLVM.
It is designed around a single motive: strip away unnecessary syntax and ceremony so you can express
logic as quickly and naturally as sending a text message.

> Typing code should feel as fast, direct, and natural as chatting on a social media app.

```zuv
imp str, arr

main {
    prnt "Welcome to Zuv!"

    mut items = [10, 20]
    items.push 30
    lg items.len
}
```

## Why Zuv

- **Zero unnecessary parentheses** — direct declarations (`add a, b { -> a + b }`) and direct calls (`factorial 5`).
- **Minimalist keywords** — `prnt`, `mut`, `ret` / `->`, `obj`, `wh`, `fr`, `brk`, `cont`, `asc`, `awt`, `spn`, `jn`, `wrk`.
- **Memory safety without GC** — a static borrow checker (`&` and `&mut`) with zero runtime latency.
- **Blazing fast native code** — AOT compiled to optimized binaries through an in-process LLVM engine.
- **100% pure self-hosting** — the compiler is written entirely in Zuv.

## Where to next

Head to [Installation](/docs/installation) to build the compiler, then work through the
[Language Tour](/docs/language-tour).
