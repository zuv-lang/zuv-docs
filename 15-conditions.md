---
title: Conditions & Pattern Matching
description: Deep dive into if/els if/els, single-line conditionals, strict equality, ternary, nullish coalescing, optional chaining, and sw matching.
group: Deep Dive
---

# Conditions & Pattern Matching

Zuv provides concise branching with `if` / `els if` / `els`, expression-oriented ternary and nullish operators, optional chaining, and `sw` pattern matching.

## `if` / `els if` / `els`

Parentheses around conditions and braces around single-statement branches are optional:

```zv
if x > 10 {
    prnt "high"
} els if (grade >= 80) {
    prnt "B"
} els {
    prnt "other"
}

if checkVal > 10 prnt "single-line if ok"
if checkVal < 0 prnt "neg" els prnt "non-neg"
```

## Strict equality (`==`, `!=`)

`==` and `!=` are strict across types, except `bool` compares equal to `0` / `1` (`true == 1`, `false == 0`).

`nil` and `und` are distinct (`und != nil`), and both evaluate as falsy.

## Ternary (`? :`)

Right-associative conditional expression:

```zv
v = false ? 1 : true ? 2 : 3 // 2
tier = score >= 90 ? "gold" : "standard"
```

## Nullish coalescing (`??`)

Right-associative fallback triggered **only** by `nil` or `und`:

```zv
a = nil ?? 42
b = und ?? 7
f = nil ?? nil ?? 3
```

## Optional chaining (`?.`, `?.[ ]`)

Safely navigate nullable objects and arrays without crashing — returns `nil` when the receiver is `nil` / `und` or out of bounds:

```zv
id = user?.profile?.id
first = list?.[0]
```

## Pattern matching (`sw`)

`sw` works as both a statement and an expression, supporting numbers, strings, booleans, enum variants (qualified or bare), block or expression arms, and the `_` wildcard:

```zv
sw statusCode {
    200 => { inf "Status 200 OK" }
    404 => prnt "Not found"
    _ => { lg "Unknown status" }
}

s = "hi"
sw s {
    "bye" => { prnt "goodbye" }
    "hi" => { prnt "hello" }
    _ => { prnt "default" }
}

sw t {
    Pending => { prnt "bare Pending" }
    Status.Active => { prnt "qualified Active" }
}

describeStatus status => sw status {
    200 => "OK"
    _ => "Unknown"
}
```
