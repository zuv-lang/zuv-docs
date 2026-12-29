---
title: Language Tour
description: Comments, control flow, pattern matching, arrays, strings, objects, destructuring, and globals in Zuv.
group: Language
---

# Language Tour

This page walks through everyday Zuv syntax verified directly against the test suite.

## Comments and logging

*Deep dive: [Comments & Logging](/docs/comments-and-logging/).*

```zv
x = 10 // End-of-line comment
y = x + /* inline comment */ 20

prnt "Plain output"
lg "Standard log"
inf "Info log"
wrn "Warning log"
err "Error log"
```

## Conditionals (`if` / `els if` / `els`)

*Deep dive: [Conditions](/docs/conditions/).*

Parentheses around conditions and braces around single-statement bodies are optional:

```zv
if x > 10 {
    prnt "big"
} els if (x == 10) {
    prnt "ten"
} els {
    prnt "small"
}

if x > 5 prnt "single-line if ok"
if x < 0 prnt "negative" els prnt "non-negative"
```

## Loops (`wh`, `fr`, `in`, `of`, `brk`, `cont`)

*Deep dive: [Loops & Iteration](/docs/loops/).*

```zv
// While loop (single-statement braces optional)
count = 0
wh count < 5 {
    count = count + 1
}
wh count < 8 count = count + 1

// C-style for loop with cont & brk
fr i = 0; i < 5; i++ {
    if i == 1 { cont }
    if i == 3 { brk }
    lg i
}

// Iterate values with fr ... of
nums = [10, 20, 30]
fr item of nums {
    lg item
}
fr item, idx of nums {
    lg idx, item
}

// Iterate keys / indices with fr ... in
rec = { name: "Ada", role: "dev" }
fr key in rec {
    lg key
}
fr key, val in rec {
    lg key, val
}
fr idx, el in nums {
    lg idx, el
}
```

## Pattern matching (`sw`)

*Deep dive: [Pattern Matching (sw)](/docs/pattern-matching/).*

Use `sw` as a statement or expression with block or single-expression arms and `_` as the wildcard:

```zv
sw statusCode {
    200 => { inf "Status 200 OK" }
    404 => prnt "Not found"
    _ => { lg "Unknown status" }
}

describeStatus status => sw status {
    200 => "OK"
    _ => "Unknown"
}
```

`sw` also matches strings, booleans, and enum variants (qualified or bare):

```zv
sw s {
    "bye" => prnt "goodbye"
    "hi" => prnt "hello"
    _ => prnt "other"
}

sw status {
    Pending => prnt "bare Pending"
    Status.Active => prnt "qualified Active"
}
```

## Arrays

*Deep dive: [Arrays](/docs/arrays/) · Standard library: [Arrays (`std/arr`)](/docs/std-arr/).*

```zv
empty = []
nums = [10, 20, 30]
nums.push 40
last = nums.pop
lg nums.len
lg nums.cap
lg nums[0]

// Nested arrays
matrix = [[1, 2], [3, 4]]
matrix[1][0] = 99

// Typed arrays
numbers: num[] = [1, 2, 3]
```

## Strings and templates

*Deep dive: [Strings & Templates](/docs/strings/) · Standard library: [Strings (`std/str`)](/docs/std-str/).*

Double quotes, single quotes, and backtick template strings (multiline + `${...}` interpolation) are supported. Adding strings and numbers coerces automatically:

```zv
dog = "fox"
age = 3
msg = "Hello World"
single = 'default'
multi = `Line 1
Line 2`
interp = `Age: ${age + 1} for ${dog}`

lg msg.len
lg msg.contains "World"
lg msg.sub 6, 5
lg msg.slice 0, 5
lg msg.chr 0
lg msg.concat "!"
lg msg.eq "Hello World"
lg msg[0]

lg "Hello " + 2026
lg 5 + " cats"
```

## Objects, `obj`, methods, and `new`

*Deep dive: [Objects & obj Types](/docs/objects/).*

Anonymous objects and shorthand fields:

```zv
pt = { x: 12, y: 34 }
pt.x = 99
shorthand = { name, age }
```

Structured `obj` types support typed fields, inline arrow/static methods, `self`, and external method attachment:

```zv
obj User {
    name: str,
    age: num,
    fullLabel: ::str => { -> self.name },
    create: n, a => { -> User{ name: n, age: a } },
    greet,
    hello: greet
}

// Attach methods externally
User.bumpAge a: num {
    self.age = self.age + a
    -> self
}
User.sayBye = sayBye

// Instantiation forms
u0 = User{ name: "Alice", age: 30 }
u1 = new User{ name: "Alice", age: 28 }
u2 = new User("Bob", 35)
u3 = new User "Charlie", 42
u4 = new User()
u5 = User::create "Ada", 30

lbl = u2.fullLabel // zero-arg method without ()
```

## Destructuring, spread, and rest

*Deep dive: [Destructuring, Spread & Rest](/docs/destructuring-and-spread/).*

```zv
{ name, age } = u
[first, second] = coords
q, r = divmod 10, 3

combined = [1, 2, ...other, 5]
safe = [9, ...nil]
admin = { ...user, role: "admin" }
```

## Global variables and `glb`

*Deep dive: [Global Variables & glb](/docs/globals/).*

Top-level variables are accessible inside functions, and `glb` provides a shared global object:

```zv
counter = 10
incrementCounter { counter = counter + 5 }

glb.appName = "zuv"
glb.count = 42
setFromFunc { glb.fromFunc = 99 }
```
