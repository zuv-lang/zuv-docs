---
title: Arrays
description: Deep dive into array literals, typed and nested arrays, indexing, mutation, spread, geometric growth, and bounds checking.
group: Deep Dive
---

# Arrays

Zuv arrays are dynamically resizable, bounds-checked sequences with geometric capacity growth and zero garbage collection.

## Literals, indexing, and mutation

```zv
empty = []
nums = [10, 20, 30]

first = nums[0]
nums[1] = 25

nums.push 40
last = nums.pop
lg nums.len
lg nums.cap
```

`len nums` and `cap nums` also work as standalone functions.

## Nested and typed arrays

```zv
matrix = [[1, 2], [3, 4]]
matrix[1][0] = 99

numbers: num[] = [1, 2, 3]
grid: Matrix[][] = [[10, 20]]
```

## Arrays of objects and strings

```zv
people = [
    { name: "Alice", age: 30 },
    { name: "Bob", age: 25 }
]
lg people[0].name
lg people[0].age

text_items = ["kind", "val", "line"]
lg text_items[0], text_items.len
```

## Spread and optional indexing

```zv
other = [3, 4]
combined = [1, 2, ...other, 5]
safe = [9, ...nil]

maybe = list?.[0] // returns nil if receiver is nil/und or out of bounds
```

## Safety and memory

Array indexing is bounds-checked at runtime. For raw memory operations on array buffers (`&arr[0]`), use an `unsafe { ... }` block as covered in [Memory Safety](/docs/memory-safety/).

See also: [Arrays (`std/arr`)](/docs/std-arr/) and [Loops & Iteration](/docs/loops/).
