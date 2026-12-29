---
title: IPC & mmap (ipc)
description: Reference for Zuv's IPC primitives — named mutexes, semaphores, events, shared memory, file mmap/munmap, and named pipes.
group: Standard Library
---

# IPC & `mmap` (`ipc`)

Import with `imp ipc frm "ipc"` (and `imp net frm "net"` for named pipes).

## Named mutex

```zv
imp ipc frm "ipc"

mtx = ipc.mutex "zuv_ipc_mtx_test"
lockOk = ipc.lock mtx
tryOk = ipc.tryLock mtx
unOk = ipc.unlock mtx
ipc.close mtx
```

## Named semaphore

```zv
sem = ipc.sem "zuv_ipc_sem_test", 1, 2
sWaitOk = ipc.semWait sem, 100
sPostOk = ipc.semPost sem, 1
sTryOk = ipc.semTryWait sem
ipc.close sem
```

## Named event

```zv
evt = ipc.event "zuv_ipc_evt_test", 1, 0
eSetOk = ipc.eventSet evt
eWaitOk = ipc.eventWait evt, 100
eResetOk = ipc.eventReset evt
ipc.close evt
```

## Shared memory (`ipc.shm`)

```zv
shm = ipc.shm "zuv_ipc_shm_test", 4096
bytesWritten = ipc.write shm, 0, "Hello Shared Memory!"
readStr = ipc.readStr shm, 0

shmOpened = ipc.openShm "zuv_ipc_shm_test", 4096
flushRes = ipc.flush shm, 4096
unmapRes = ipc.unmap shm
```

## File memory mapping (`mmap` / `munmap`)

```zv
fmap = mmap "tests/mmap_sample.txt", 35
fContent = ipc.readStr fmap, 0
unmapFileRes = munmap fmap
```

## Named pipes

```zv
imp net frm "net"

pipeServer = net.listen "pipe", pipeName
pipeClient = net.conn "pipe", pipeName
acceptedClient = net.accept pipeServer
sentBytes = net.send pipeClient, "ping from pipe client"
receivedMsg = net.recv pipeServer, 1024
net.close pipeClient
net.close pipeServer
```
