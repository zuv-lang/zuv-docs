---
title: Quick Start
description: Write, build, and run your first Zuv program in a couple of minutes.
group: Getting Started
---

# Quick Start

## Hello, Zuv

Create `main.zv`:

```zuv
main {
    prnt "Hello, Zuv!"
}
```

Every program starts at `main`. There are no parentheses around the call to `prnt` and no semicolons.

## Values and mutability

Bindings are immutable by default; opt into mutation with `mut`.

```zuv
main {
    name = "world"
    mut count = 0
    count = count + 1

    prnt "hello"
    lg count
}
```

## Functions

A function is a name, its parameters, and a block. `->` returns.

```zuv
add a, b {
    -> a + b
}

calculateTotal price, tax, discount {
    -> price + tax - discount
}

main {
    total = calculateTotal 100, 15, 5
    lg total
    lg add 2, 3
}
```

## Traditional vs. Zuv

```zuv
// Traditional (C/JS style)
function calculateTotal(price, tax, discount) {
    return (price + tax) - discount;
}
let total = calculateTotal(100, 15, 5);

// Zuv
calculateTotal price, tax, discount {
    -> price + tax - discount
}
total = calculateTotal 100, 15, 5
```

Continue with the [Language Tour](/docs/language-tour).
