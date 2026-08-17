---
title: Concurrency & Async
description: Native OS threads with wrk/spn/jn and coroutines with asc/awt.
group: Language
---

# Concurrency & Async

## Threads

Define a background task with `wrk`, start it with `spn`, and wait for it with `jn`.

```zuv
wrk workerTask {
    lg "Background thread running..."
}

main {
    h = spn workerTask
    jn h
    prnt "Thread finished!"
}
```

`spn` creates a real OS thread — there is no green-thread scheduler in between.

## Async coroutines

```zuv
asc fetchValue {
    -> 42
}

main {
    v = awt fetchValue
    lg v
}
```

## Combining both

```zuv
imp time

wrk crunch {
    lg "crunching"
}

main {
    mut handles = []
    handles.push spn crunch
    handles.push spn crunch

    fr h in handles {
        jn h
    }

    prnt "all workers joined"
}
```

Borrow rules still apply across threads: a value moved into a worker cannot be mutably borrowed
elsewhere while that worker is live.
