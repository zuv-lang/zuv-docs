---
title: Debug (debug)
description: Reference for Zuv's std/debug runtime stack unwinding — debug.backtrace(), debug.dumpStack(), panic, and exit.
group: Standard Library
---

# Debug (`std/debug`)

Built-in runtime stack unwinding and abort utilities.

## Functions

- `debug.backtrace()` — captures the active call stack frames (array with `.len`).
- `debug.dumpStack()` — prints the formatted stack trace.
- `panic "message"` — aborts execution with exit code `101`.
- `exit code` — exits the process with the given status code.

## Example

```zv
inner_worker {
    bt = debug.backtrace()
    if bt.len > 0 {
        prnt "backtrace captured successfully"
    }
    debug.dumpStack()
    -> 42
}

outer_caller {
    -> inner_worker()
}

ans = outer_caller()
```

```zv
panic "fatal error in failTask"
```

See also: [Error Handling & Meta](/docs/error-handling-and-meta/).
