---
title: Loops & Iteration
description: Deep dive into wh loops, C-style fr loops, fr...of value iteration, fr...in key/index iteration, brk, and cont.
group: Deep Dive
---

# Loops & Iteration

Zuv uses `wh` for conditional loops and `fr` for C-style, value (`of`), and key/index (`in`) iteration.

## `wh` (while) loops

```zv
count = 0
wh count < 5 {
    count = count + 1
}

// Single-statement body without braces
wh count < 8 count = count + 1
```

## C-style `fr` loops with `brk` and `cont`

```zv
fr i = 0; i < 5; i++ {
    if i == 1 { cont }
    if i == 3 { brk }
    lg i
}
```

## Value iteration (`fr ... of`)

Use `of` to iterate array values (optionally capturing the index as the second binding):

```zv
nums = [10, 20, 30]

fr item of nums {
    lg item
}

fr item, idx of nums {
    lg idx, item
}
```

## Key and index iteration (`fr ... in`)

Use `in` to iterate object keys or array indices (optionally capturing the value as the second binding):

```zv
rec = { name: "Ada", role: "dev" }

fr key in rec {
    lg key
}

fr key, val in rec {
    lg key, val
}

nums = [10, 20, 30]
fr idx, el in nums {
    lg idx, el
}
```

## Rest-parameter loops

```zv
sumAll ...nums {
    total = 0
    fr n of nums {
        total = total + n
    }
    -> total
}
```
