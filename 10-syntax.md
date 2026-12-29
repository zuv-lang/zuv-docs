---
title: Syntax & Scoping
description: Deep dive into parenthesis-free vs parenthesized syntax, comments, mutability, UPPER_CASE constants, let, shadowing, globals, and exports.
group: Deep Dive
---

# Syntax & Scoping

Zuv removes unnecessary syntactic noise while keeping lexical scoping, constant bindings, and module visibility explicit and compiler-enforced.

## Parenthesis-free and parenthesized forms

Parentheses are optional on function declarations, calls, `if` conditions, and `wh` loops:

```zv
// Parenthesis-free (use :: for return type)
addPF a: num, b: num :: num { -> a + b }
sayFree :: void { lg "hello" }

// Parenthesized (use : for return type)
add(a: num, b: num): num { -> a + b }
sayHello(): void { lg "hello" }

// Both call forms work
prnt "Hello"
prnt("Hello")
r1 = addPF 3, 4
r2 = add(10, 20)
sayFree
```

## Comments

```zv
x = 10 // Single-line end-of-line comment
y = x + /* inline block comment */ 20
```

## Bindings, mutability, and `UPPER_CASE` constants

- **Direct assignment** (`count = 0`) creates a **mutable** variable.
- **ALL-CAPS identifiers** (`ABC = 10`, `MAX_BUFFER = 64`) are **immutable bindings** (`E0203` on reassignment).
- **Interior mutability**: if an ALL-CAPS binding holds an array or object, its elements and properties can still be mutated.
- **Explicit `let`**: prefixing an ALL-CAPS name with `let` makes the binding mutable (`let MUTABLE_BLOCK = 30`). `let` is also valid on normal identifiers.
- **Uninitialized declarations**: default to `nil`.

```zv
count = 0
count = count + 10

ABC = 10
ARRAY = [1]
ARRAY.push 3
OBJECT = { a: 111 }
OBJECT.a = 222

let MUTABLE_BLOCK = 30
MUTABLE_BLOCK = 40

uninit
vNum: num
// uninit == nil
```

## Block scoping and shadowing

Assigning to an existing name in the same block mutates it; child blocks `{ ... }` can introduce local bindings:

```zv
x = 10
if x == 10 {
    x = 20
}

testScope {
    LOCAL_CONST = 50
    let LOCAL_MUT = 60
    LOCAL_MUT = 70
}
```

## Top-level globals and `glb`

Top-level variables are readable and writable from functions, and `glb` exposes a global namespace object:

```zv
counter = 10
incrementCounter { counter = counter + 5 }

glb.appName = "zuv"
glb.count = 42
setFromFunc { glb.fromFunc = 99 }
```

## Capitalization-based export visibility

Module exports follow Go-style naming:

- **Exported**: identifiers starting with an uppercase letter (`AppVersion`, `AddNumbers`, `MultiplyNumbers`).
- **Private**: identifiers starting with a lowercase letter (`internalDiff`, `calcLocalSquare`). Attempting to import a private symbol fails with `E0301`.
