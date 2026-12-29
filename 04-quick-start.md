---
title: Quick Start
description: Write, run, and understand variables, constants, functions, and control flow in Zuv.
group: Getting Started
---

# Quick Start

Write a `.zv` file and run it directly with `zuv run`.

## Hello, Zuv

```zv
main {
    prnt "Hello, Zuv!"
    lg "Standard log output"
    inf "System status operational"
    wrn "Resource usage is high"
    err "Unhandled exception occurred"
}
```

Parentheses are optional on calls, so both `prnt "hi"` and `prnt("hi")` work.

## Variables, constants, and `let`

Direct assignment declares a variable that is **mutable by default**:

```zv
count = 0
count = count + 10

greeting = "Hello"
greeting = greeting + " World"
```

Identifiers written in **ALL-CAPS (`UPPER_CASE`)** are **immutable constants** by default (arrays and objects still allow interior mutation):

```zv
ABC = 10
ABC_ABA1 = 20

ARRAY = [1]
ARRAY.push 3

OBJECT = { a: 111 }
OBJECT.a = 222
```

Use `let` when you explicitly want an ALL-CAPS binding to be mutable (it is also valid on normal identifiers):

```zv
let MUTABLE_BLOCK = 30
MUTABLE_BLOCK = 40

let status = Status.Active
```

Uninitialized variables default to `nil`:

```zv
value
vNum: num
if value == nil {
    prnt "value is nil"
}
```

## Functions

Zuv supports both parenthesis-free declarations (using `::` for return types) and parenthesized declarations (using `:` for return types):

```zv
addPF a: num, b: num :: num {
    -> a + b
}

add(a: num, b: num): num {
    -> a + b
}

double n => n * 2

main {
    prnt addPF 3, 4
    prnt add(10, 20)
    prnt double 21
}
```

## Control flow at a glance

```zv
score = 88

if score >= 90 {
    prnt "A"
} els if score >= 80 {
    prnt "B"
} els {
    prnt "C"
}

sw score {
    100 => prnt "Perfect"
    _ => prnt "Keep going"
}
```

## Next steps

- Explore the [Language Tour](/docs/language-tour/) for loops, objects, destructuring, and modern operators.
- Check [Types & Operators](/docs/types-and-operators/) for primitives, aliases, enums, and precedence.
- Check [Functions & Generics](/docs/functions-and-generics/) for arrows, rest parameters, and generic functions.
