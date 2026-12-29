---
title: OS Signals (os/signal)
description: Reference for Zuv's os/signal module — callbacks, signal.raise, channel-based signal.notify, ignore, and reset.
group: Standard Library
---

# OS Signals (`os/signal`)

Import with `imp signal frm "os/signal"`.

## Handlers, raising & channel notifications

```zv
imp signal frm "os/signal"

handleInt sig { caughtInt = 1 }
signal.on "INT", handleInt
signal.on "HUP", () => { caughtHup = 1 }
signal.on 21, () => { caughtBreak = 1 }

signal.raise "INT"
signal.raise 21

// Allocate a new channel automatically
sigChan = signal.notify "TERM"
receivedSig = chan.rcv sigChan

// Or pass an existing channel
myChan = chan.create 10
signal.notify myChan, "USR1"
usrSig = chan.rcv myChan

// Ignore or reset signals
signal.ignore "QUIT"
signal.reset "USR2"
```

See also: [Concurrency & Async](/docs/concurrency/) for `chan`.
