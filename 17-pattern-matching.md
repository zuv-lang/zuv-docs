---
title: Pattern Matching (sw)
description: Deep dive into Zuv's sw pattern matching — statement and expression forms, primitives, strings, booleans, enums, and wildcard arms.
group: Deep Dive
---

# Pattern Matching (`sw`)

`sw` matches a value against literal or enum variant arms using `=>` and the wildcard `_`. It works as both a statement and an expression.

## Block and single-expression arms

```zv
sayThree msg {
    prnt msg
}

n = 2
sw n {
    1 => {
        prnt "num One"
    }
    2 => {
        prnt "num Two ok"
    }
    _ => {
        prnt "num Default"
    }
}

// Single-expression arms (braces optional)
k = 3
sw k {
    1 => prnt "One"
    2 => prnt "Two"
    3 => sayThree "expr Three ok"
    _ => prnt "Default"
}
```

## Strings and booleans

```zv
s = "hi"
sw s {
    "bye" => prnt "goodbye"
    "hi" => prnt "hello"
    _ => prnt "other"
}

b = true
sw b {
    false => prnt "no"
    true => prnt "yes"
    _ => prnt "default"
}
```

## Enum matching (bare or qualified)

```zv
enum Status {
    Pending,
    Active,
    Archived
}

t = Status.Active
sw t {
    Pending => prnt "bare Pending"
    Status.Active => prnt "qualified Active"
    _ => prnt "other"
}
```

## Expression form (inside arrow functions)

```zv
describeStatus status => sw status {
    200 => "OK"
    404 => "Not Found"
    _ => "Unknown"
}
```

See also: [Conditions](/docs/conditions/).
