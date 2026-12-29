---
title: Overview
description: Index of every Zuv standard library module with links to dedicated reference pages.
group: Standard Library
---

# Standard Library Overview

Browse the dedicated reference page for each standard library module and systems subsystem:

| Module | Import | Description |
| :--- | :--- | :--- |
| [`str`](/docs/std-str/) | `imp str` | String methods (`.len`, `.contains`, `.sub`, `.slice`, `.chr`, `.concat`, `.eq`), indexing, and templates |
| [`arr`](/docs/std-arr/) | `imp arr` | Dynamic arrays (`.len`, `.cap`, `.push`, `.pop`), nesting, object arrays, and indexing |
| [`fs`](/docs/std-fs/) | `imp fs` | Files, `stat`, directories, temp files, symlinks, watchers, FDs, streams, vectored & async I/O |
| [`os`](/docs/std-os/) | `imp os` | Process `args`, `cwd`, env vars, host/CPU/RAM info, platform constants, and `sh` |
| [`time`](/docs/std-time/) | `imp time` | Epoch ms/sec (`nw`, `unx`), monotonic ns (`mono`), and sleep (`sl`) |
| [`math`](/docs/std-math/) | built-in / `mth` | Rounding, roots, powers, trig, logs, `mth.rand`, and constants (`PI`, `E`, `SQRT2`) |
| [`debug`](/docs/std-debug/) | built-in | Stack backtraces (`debug.backtrace`, `debug.dumpStack`), `panic`, and `exit` |
| [`net` / `dns` / `http`](/docs/std-net/) | `imp net, dns, http, ws frm "std/net"` | TCP/UDP sockets, server/client I/O, DNS lookups, and HTTP helpers |
| [`ipc` & `mmap`](/docs/std-ipc/) | `imp ipc frm "ipc"` | Named mutexes, semaphores, events, shared memory, `mmap`/`munmap`, and named pipes |
| [`term` & `pty`](/docs/std-term-pty/) | `imp term frm "term"`, `imp pty frm "pty"` | Raw terminal mode, sizes, key input, ANSI colors, and pseudo-terminals |
| [`os/signal`](/docs/std-signal/) | `imp signal frm "os/signal"` | Signal handlers, `signal.raise`, channel notifications, `ignore`, and `reset` |

For concurrency primitives (`Prm`, `mtx`, `chan`, `atmc`, `thrd`), see [Concurrency & Async](/docs/concurrency/). For `extern`, `ffi`, and `pub extern "C"`, see [Modules & C FFI](/docs/modules-and-ffi/).
