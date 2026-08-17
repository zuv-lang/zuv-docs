---
title: Memory Safety
description: Zuv's static borrow checker gives Rust-grade ownership rules with zero GC overhead.
group: Language
---

# Memory Safety

Zuv has no garbage collector and no runtime ownership bookkeeping. Instead, the compiler runs a
**static borrow checker** (`src/checker.zv`) before code generation.

## Borrows

```zuv
readOnly &data {
    lg data.len
}

mutate &mut data {
    data.push 42
}

main {
    mut items = [1, 2, 3]
    readOnly &items
    mutate &mut items
    lg items.len
}
```

## Rules

- A value has exactly one owner.
- Any number of shared borrows (`&`) may exist at once.
- A mutable borrow (`&mut`) is exclusive — no other borrow may be live at the same time.
- A borrow may never outlive the value it points at.

Violations are compile-time errors reported by the checker, so there is no runtime cost and no
class of use-after-free or data-race bugs to debug later.

## Why it matters

| Approach | Runtime cost | Safety |
| :-- | :-- | :-- |
| Garbage collection | pauses, allocation overhead | safe |
| Manual `malloc`/`free` | none | unsafe |
| **Zuv borrow checker** | **none** | **safe** |
