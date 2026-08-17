---
title: Language Tour
description: Control flow, collections, objects, and the fluent dot methods that make Zuv terse.
group: Language
---

# Language Tour

## Control flow

```zuv
main {
    mut i = 0

    wh i < 5 {
        lg i
        i = i + 1
        if i == 3 { cont }
        if i > 4 { brk }
    }

    fr n in [1, 2, 3] {
        lg n
    }
}
```

- `wh` — while loop
- `fr` — for loop
- `brk` / `cont` — break and continue
- `if` / `else` — conditionals, no parentheses around the condition

## Arrays

```zuv
main {
    mut items = [10, 20]
    items.push 30
    last = items.pop
    lg items.len
}
```

## Strings

```zuv
main {
    msg = "Hello World"

    if msg.contains "World" {
        lg msg.len
        lg msg.substr 0, 5
    }
}
```

## Objects

```zuv
obj Point {
    x
    y
}

main {
    p = Point 3, 4
    lg p.x
}
```

## Imports

One line, many modules. Import selected symbols with `frm`.

```zuv
imp str, arr, time, fs
imp handleBuild, handleCheck frm cli
```

## Keyword reference

| Keyword | Meaning |
| :-- | :-- |
| `prnt` / `lg` | print a string / log a value |
| `mut` | mutable binding |
| `ret` / `->` | return |
| `obj` | object type declaration |
| `wh` / `fr` | while / for |
| `brk` / `cont` | break / continue |
| `imp` / `frm` | import / import-from |
| `asc` / `awt` | async / await |
| `wrk` / `spn` / `jn` | worker task / spawn / join |
