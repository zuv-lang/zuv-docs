---
title: Operators & Precedence
description: Deep dive into every Zuv operator — arithmetic, exponentiation, compound assignment, logical, bitwise, nullish, optional chaining, spread, borrow, and type operators.
group: Deep Dive
---

# Operators & Precedence

Complete reference of operators and punctuators verified in the Zuv test suite.

## Arithmetic and exponentiation

- `+`, `-`, `*`, `/`, `%`, `**`
- `**` is right-associative: `2 ** 3 ** 2 == 512`
- `+` coerces `str + num` and `num + str`

## Increment and decrement

Both prefix and postfix forms are supported:

```zv
x++
++x
x--
--x
```

## Assignment and compound assignment

`=`, `+=`, `-=`, `*=`, `/=`, `%=`, `**=`, `&=`, `|=`, `^=`

## Comparison

`==`, `!=`, `<`, `<=`, `>`, `>=`

`==` and `!=` are strict across types except `bool` with `0`/`1`.

## Logical

Both symbol and keyword forms are supported:

- Symbol: `&&`, `||`, `!`
- Word: `and`, `or`, `not`

## Bitwise

`&`, `|`, `^`, `~`, `<<`, `>>`, `>>>` (unsigned / logical right shift)

## Conditional, nullish, and optional access

- Ternary: `cond ? a : b` (right-associative)
- Nullish coalescing: `a ?? b` (triggers only on `nil` or `und`, right-associative)
- Optional property access: `obj?.prop?.sub`
- Optional indexing: `arr?.[0]`

## Spread, rest, borrow, and pointer operators

- Spread / rest: `[1, ...other, 5]`, `{ ...user, role: "admin" }`, `sumAll ...nums`
- Borrow: `&val` (immutable), `&let counter` (mutable)
- Dereference: `*ptr` (requires `unsafe { ... }` for raw pointers)

## Type and layout operators

- `typ expr` — runtime type name string (`"num"`, `"str"`, `"bool"`, `"arr"`, `"obj"`, `"nil"`, `"und"`, `"bigint"`, `"sym"`, `"i8"`..`"u128"`, `"f32"`)
- `expr as Type` — explicit cast (`3.7 as i32`, `0 as *byte`)
- `size Type` — byte size (`size byte`, `size i64`, `size ptr`)
- Union (`|`) and intersection (`&`) in `typ` / `type` aliases

## Punctuators

| Token | Role |
| :--- | :--- |
| `:` | Variable/param annotation, parenthesized return type, object field separator, ternary |
| `::` | Parenthesis-free return type, static method call (`User::create`) |
| `->` | Return value / return type in some contexts |
| `=>` | Arrow function body, `sw` match arm |
| `?` | Optional parameter (`type?: str`), ternary |
| `#` | Macro parameter AST stringification (`#name`) |
| `@` | Attributes and decorators (`@inline`, `@st`, `@LogClass`) |
| `< >` | Generic parameters and type arguments (`identity<T>`) |
| `_` | Wildcard arm in `sw` |
