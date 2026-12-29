---
title: Time (time)
description: Reference for Zuv's std/time module — epoch ms (nw/time.now), epoch sec (unx/time.unix), monotonic ns (mono), and sleep.
group: Standard Library
---

# Time (`std/time`)

Import with `imp time` (or `imp time frm "time"`).

## Clocks & sleep

| Short form | Property / Call | Unit |
| :--- | :--- | :--- |
| `nw` | `time.now` | Unix epoch milliseconds |
| `unx` | `time.unix` | POSIX epoch seconds |
| `mono` | `time.mono` | High-resolution monotonic nanoseconds |
| `sl ms` | `time.sleep ms` | Sleep duration in milliseconds |

## Example

```zv
imp time

start_ms = nw
now_prop = time.now

epoch_sec = unx
unix_prop = time.unix

mono_start = mono
mono_prop = time.mono

sl 25
mono_end = mono
end_ms = nw

elapsed_mono = mono_end - mono_start
elapsed_ms = end_ms - start_ms

time.sleep 10
```
