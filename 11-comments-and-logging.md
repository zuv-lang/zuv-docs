---
title: Comments & Logging
description: Deep dive into single-line and inline block comments plus Zuv's built-in logging calls (prnt, lg, inf, wrn, err).
group: Deep Dive
---

# Comments & Logging

Zuv supports C-style comments and five built-in output/logging calls with optional parentheses.

## Comments

Single-line (`//`) and inline/block (`/* ... */`) comments are supported anywhere whitespace is valid:

```zv
x = 10 // End-of-line comment
y = x + /* inline comment */ 20

/* Multi-line
   block comment */
```

## Built-in logging calls

| Call | Purpose |
| :--- | :--- |
| `prnt` | Plain standard output |
| `lg` | Standard log message |
| `inf` | Informational status message |
| `wrn` | Warning message |
| `err` | Error message |

Parentheses are optional on every logging call:

```zv
prnt "Print output message"
lg "Standard lg message"
inf "System status operational"
wrn "Resource usage is high"
err "Unhandled exception occurred"

prnt("Parenthesized prnt")
lg("Parenthesized lg")
```

## Combining values

Strings coerce numbers automatically with `+`, or you can use backtick interpolation:

```zv
count = 3
prnt "Items: " + count
lg `Total items: ${count}`
```
