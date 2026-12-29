---
title: File System (fs)
description: Reference for Zuv's std/fs module — files, stat, directories, temp files, symlinks, watchers, FDs, streams, vectored I/O, and async I/O.
group: Standard Library
---

# File System (`std/fs`)

Import with `imp fs`.

## High-level file operations

| Function | Example | Description |
| :--- | :--- | :--- |
| `wF` | `wF path, text` | Write string to file |
| `appF` | `appF path, text` | Append string to file |
| `rF` | `rF path` | Read file contents |
| `fE` | `fE path` | Check whether path exists |
| `cpF` | `cpF src, dst` | Copy file |
| `mvF` | `mvF old, new` | Move / rename file |
| `rmF` / `fs.rm` | `rmF path` | Delete file or directory |
| `realP` | `realP path` | Resolve canonical absolute path |
| `acc` | `acc path, 4` | Access check (mode bitmask) |
| `truncF` | `truncF path, 5` | Truncate file to byte length |
| `utime` | `utime path, atime, mtime` | Update access/modification timestamps |
| `chmod` | `chmod path, 511` | Update file permissions |

## File metadata (`stat`)

```zv
imp fs

st = stat "test_fs_unit.txt"
// st.size, st.isFile, st.isDirectory, st.mode, st.ino, st.dev
// st.mtimeMs, st.ctimeMs, st.birthtimeMs
// st.mtime, st.ctime, st.birthtime
```

## Directories, temp files, symlinks & watcher

```zv
imp fs

mkD "my_dir"
tmp_path = mkTmp
symL "target.txt", "link.txt"
sym_target = rLink "link.txt"
entries = opnDir "."
lg entries.len
wtch "my_dir"
```

## Low-level file descriptors, streams & vectored I/O

```zv
imp fs

// _O_RDWR | _O_CREAT = 2 | 256 = 258
fd = opn "fd_test.txt", 258
bytes_written = wAt fd, "Direct Descriptor I/O", 0
read_chunk = rAt fd, 6, 0
cls fd

strm_content = rStrm "test_fs_unit.txt"
wStrm "test_fs_unit.txt", strm_content

wVec fd, ["hello", "world"]
rVec fd, 2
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
