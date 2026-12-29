---
title: Error Handling & Meta
description: Exceptions with try/cth/fin/thr, panic, debug backtraces, attributes, decorators, and macros in Zuv.
group: Language
---

# Error Handling & Meta

Zuv combines structured exceptions and panic backtraces with attributes, decorators, and compile-time macros.

## Exceptions (`try` / `cth` / `fin` / `thr`)

```zv
try {
    thr "boom"
} cth ex {
    caught = 1
    prnt ex
} fin {
    cleaned = 1
}
```

Use `try` / `cth` around `awt` to handle rejected promises:

```zv
try {
    x = awt prom4
    lg x
} cth e {
    lg e
}
```

## Panics and stack diagnostics

`panic` aborts the process (exit code `101`) with a diagnostic backtrace, and `exit` terminates with an explicit status code:

```zv
panic "fatal error in failTask"
exit 0
```

Inspect runtime stack traces using `debug`:

```zv
bt = debug.backtrace()
lg bt.len
debug.dumpStack()
```

## Attributes (`@...`)

Attributes annotate functions and `obj` declarations:

```zv
@inline
fastAdd a, b {
    -> a + b
}

@inline(always)
fastMul a, b {
    -> a * b
}

@noinline
slowCalc x {
    -> x * 2
}

@test
@inline
multiAttrFunc a {
    -> a + 100
}

@derive(Debug, Clone)
obj Point { x: num, y: num }

@custom(42, "metadata")
obj Config { mode: str }
```

## Decorators

Decorators work on `obj` types (1 param), methods (2 params: `method, meta`), factories, and free functions:

```zv
// Class / obj decorator (1 param)
LogClass cls {
    cls.email = "default@example.com"
}

@LogClass
obj User {
    name: str
}

// Method decorator (2 params)
Log method, meta {
    -> ...args => {
        lg `Calling ${meta.name}`
        -> method ...args
    }
}

// Decorator factory
Route endpoint {
    -> (m, ctxObj) => {
        lg `${ctxObj.name} -> ${endpoint}`
        -> m
    }
}

// Free-function decorator
@Deprecated
oldHelper x {
    -> x * 2
}
```

## Macros (`macro` and `#param`)

Macros expand inline and support `#param` stringification of argument ASTs:

```zv
macro logVal name {
    prnt ("Value of " + #name + ": " + (toStr name))
}

macro minVal a, b {
    a < b ? a : b
}

m = minVal(50, 30)
m2 = minVal 15, 25
```
