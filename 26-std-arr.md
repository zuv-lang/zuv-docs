---
title: Arrays (arr)
description: Reference for Zuv's std/arr module — .len, .cap, .push, .pop, indexing, nested arrays, and object arrays.
group: Standard Library
---

# Arrays (`std/arr`)

Import with `imp arr` (or `imp arr frm "std/arr"`).

## Methods & properties

| Member | Example | Description |
| :--- | :--- | :--- |
| `[i]` | `numbers[0]` | Bounds-checked element read/write |
| `.len` / `len` | `numbers.len` | Element count |
| `.cap` / `cap` | `numbers.cap` | Allocated capacity |
| `.push` | `numbers.push 40` | Append element (geometric growth) |
| `.pop` | `numbers.pop` | Remove and return last element |

## Full example

```zv
imp arr

numbers = [10, 20, 30]
i0 = numbers[0]
l1 = numbers.len

numbers.push 40
numbers.push 50
p1 = numbers.pop
p2 = numbers.pop

// Text arrays
text_items = ["kind", "val", "line"]
lg text_items[0], text_items.len

// Object arrays
people = [
    { name: "Alice", age: 30 },
    { name: "Bob", age: 25 }
]
lg people[0].name
lg people[0].age

// Nested & typed arrays
empty = []
matrix = [[1, 2], [3, 4]]
matrix[1][0] = 99
typed: num[] = [1, 2, 3]
```

See also: [Loops & Iteration](/docs/loops/) for `fr ... of` and `fr ... in`, and [Memory Safety](/docs/memory-safety/) for bounds checks.
