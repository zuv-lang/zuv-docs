---
title: OS & Shell (os)
description: Reference for Zuv's std/os module — CLI args, working directory, env vars, CPU/RAM/host info, platform constants, and sh.
group: Standard Library
---

# OS & Shell (`std/os`)

Import with `imp os`.

## Arguments, working directory & environment

```zv
imp os

// Process arguments
lg args.len
lg os.args.len
lg args[0] // executable path
lg args[1] // source script path

// Working directory
cur1 = os.cwd
cur2 = cwd

// Environment variables
setenv "ZUV_TEST_ENV_VAR", "ZuvRocks2026"
val = os.env "ZUV_TEST_ENV_VAR"
```

## System info & platform constants

| Property / Function | Description |
| :--- | :--- |
| `os.typ`, `os.rel`, `os.arch`, `plt` | OS type, release, architecture, and target triple |
| `os.totMem`, `os.freMem` | Total and free physical RAM (bytes) |
| `os.cpus`, `os.par` | CPU core count and thread parallelism |
| `os.host`, `os.uInfo` | System hostname and current username |
| `os.home`, `os.tmpDir` | User home and system temp directories |
| `os.endian`, `os.eol`, `os.devNull` | Endianness, line ending string, and null device path |
| `os.uptm`, `os.getPri` | System uptime (seconds) and process scheduling priority |

## Running shell commands (`sh`)

```zv
code = sh("\"" + args[0] + "\" child")
```
