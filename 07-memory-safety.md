---
title: Memory Safety
description: Compile-time ownership, borrowing with & and &let, bounds checking, unsafe blocks, and raw memory intrinsics.
group: Language
---

# Memory Safety

Zuv pairs compile-time ownership and borrow checking with zero garbage collection, while providing explicit `unsafe` blocks for low-level systems work.

## Borrowing (`&` and `&let`)

Use `&` for an immutable borrow and `&let` for a mutable borrow:

```zv
val = 10
counter = 50
counter = counter + 10

refVal = &val       // immutable borrow
refMut = &let counter // mutable borrow

*refMut = 80
lg counter // 80
```

Attempting to mutate through an immutable borrow or mutate a binding while it is borrowed triggers a compile-time diagnostic (`E0203` / `E0204`).

## Bounds checking & array safety

Array indexing is bounds-checked at runtime, and growth uses geometric capacity expansion. Arrays expose `.len` and `.cap` (also available via `len arr` and `cap arr`).

## `unsafe` blocks and raw memory

Raw pointer dereferences and manual allocation must appear inside an `unsafe { ... }` block (otherwise `E0205` is emitted):

```zv
unsafe {
    ptr = malloc 64 as *byte
    *ptr = 42
    val = *ptr
    free ptr
}

unsafe {
    p1 = mem.alloc 16
    mem.set p1, 65, 10
    p1_expanded = mem.realloc p1, 64
    p2 = mem.alloc 64
    mem.cp p2, p1_expanded, 10
    mem.free p1_expanded
    mem.free p2
}

unsafe {
    p0 = &arr[0]
    mem.cp &dst[0], &src[0], 32
}

size_byte = size byte
size_ptr = size ptr
```

## Related compiler error codes

- `E0201` — Duplicate declaration in scope
- `E0202` — Undefined identifier, or use/borrow of a moved value
- `E0203` — Cannot mutate immutable binding, constant, or immutable borrow
- `E0204` — Borrow conflict or lifetime escape violation
- `E0205` — Raw pointer dereference or memory intrinsic outside `unsafe { ... }`
