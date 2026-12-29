---
title: Concurrency & Async
description: Multi-threaded async/await, single-threaded event loop (@st/ascST), promises, OS threads, mutexes, channels, and atomics.
group: Language
---

# Concurrency & Async

Zuv provides both high-level async/await with first-class promises and low-level OS concurrency primitives.

## Async/await (`asc`, `awt`)

Async functions run on a multi-threaded work-stealing pool by default and support block or arrow bodies:

```zv
asc fetchStatus {
    status = 200
    -> status
}

res = awt fetchStatus

asc handleInMultiThreaded3 =>
    res = awt prom1
    lg res
    -> true
```

## Single-threaded event loop (`@st` / `ascST`)

Opt into the single-threaded event loop with either `@st` or `ascST`:

```zv
@st
asc handleInSingleThreaded {
    res = awt prom1
    lg res
}
handleInSingleThreaded

ascST handleInSingleThreaded2 {
    res = awt prom1
    lg res
}
handleInSingleThreaded2
```

## Promises (`new Prm`) and combinators

```zv
prom1 = new Prm res, rej => {
    res 250
}

prom2 = new Prm res, rej =>
    res 250

prom3 = new Prm res, rej =>
    x = 250
    res 250

prom4 = new Prm resp, rej => {
    rej false
}

// Handle rejection
try {
    x = awt prom4
} cth e {
    lg e
}

// Combinators
both = awt Prm.all [prom1, prom2, prom3]
winner = awt Prm.race [prom1, prom2, prom3]
settled = awt Prm.allSettled [prom1, prom2, prom3]
```

## Async file I/O

```zv
imp fs

prmWrite = fs.wFAsync(testPath, testData)
bytesWritten = awt prmWrite

prmRead = fs.rFAsync(testPath)
readData = awt prmRead

fs.rm testPath
```

## OS threads (`imp thrd`, `wrk`, `spn`, `jn`)

```zv
imp thrd

wrk workerTask {
    lg "Worker Thread Started!"
    -> 0
}

hThread = spn workerTask
jn hThread

myPid = thrd.pid()   // or pid()
myPPid = thrd.ppid() // or ppid()
```

## Mutexes (`mtx`)

```zv
m = mtx.create()
mtx.lck(m)
mtx.unlck(m)

// Method syntax
m.lck()
m.unlck()
m.destroy()
```

## Channels (`chan`)

```zv
ch = chan.create(8)
chan.snd(ch, 100)
ch.snd(200)

r1 = chan.rcv(ch)
r2 = ch.rcv()
ch.cls()
```

## Hardware atomics (`atmc`)

```zv
buf = [0, 0, 0, 0]
atmc.store(buf, 10)
v0 = atmc.load(buf)
old1 = atmc.add(buf, 5)
old2 = atmc.sub(buf, 3)

casFail = atmc.cas(buf, 999, 50) // 0 on failure
casSucc = atmc.cas(buf, 12, 50)  // 1 on success
```
