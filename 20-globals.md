---
title: Global Variables & glb
description: Deep dive into top-level module globals, reading/mutating globals from functions, and the shared glb object.
group: Deep Dive
---

# Global Variables & `glb`

Zuv supports top-level variables accessible from functions as well as the built-in `glb` namespace object for dynamic global state.

## Top-level variables

Top-level variables declared outside `main` can be read and mutated from functions:

```zv
counter = 10

incrementCounter {
    counter = counter + 5
}

main {
    incrementCounter
    lg counter // 15
}
```

## ALL-CAPS constants at module scope

Remember that ALL-CAPS names without `let` are immutable constants (interior mutation of arrays/objects is still permitted):

```zv
APP_PORT = 8080
let MUTABLE_LIMIT = 100
MUTABLE_LIMIT = 200
```

## Shared `glb` object

Attach and mutate global properties on `glb` from anywhere, including inside functions:

```zv
glb.appName = "zuv"
glb.count = 42

setFromFunc {
    glb.fromFunc = 99
}

main {
    setFromFunc
    lg glb.appName
    lg glb.count
    lg glb.fromFunc
}
```

See also: [Syntax & Scoping](/docs/syntax/).
