---
title: Standard Library
description: Complete verified reference for str, arr, fs, os, time, math, debug, net/dns/http, ipc/mmap, term/pty, and os/signal.
group: Ecosystem
---

# Standard Library

API reference verified directly against the `tests/` suite.

## Strings (`imp str`)

- Properties / methods: `.len`, `.contains sub`, `.sub start, len`, `.slice start, end`, `.chr idx`, `.concat other`, `.eq other`
- Bracket indexing: `greeting[0]`

## Arrays (`imp arr`)

- Properties / methods: `.len`, `.cap`, `.push val`, `.pop` (also `len arr`, `cap arr`)
- Bracket indexing: `numbers[0]`, `people[0].name`

## File System (`imp fs`)

```zv
wF test_file, "Hello Zuv FS!"
exists = fE test_file
appF test_file, " Appended."
content = rF test_file
cpF test_file, copy_file
mvF copy_file, renamed_file
abs_path = realP test_file
can_read = acc test_file, 4
truncF test_file, 5
utime test_file, 1700000000, 1700000000
chmod test_file, 511
rmF test_file // or fs.rm test_file

st = stat test_file
// st.size, st.isFile, st.isDirectory, st.mode, st.ino, st.dev,
// st.mtimeMs, st.ctimeMs, st.birthtimeMs, st.mtime, st.ctime, st.birthtime

mkD test_dir
tmp_path = mkTmp
symL test_file, symlink_file
sym_target = rLink symlink_file
entries = opnDir "."
wtch test_dir
```

Low-level descriptors, streams, vectored I/O, and async I/O:

```zv
fd = opn fd_file, 258
wAt fd, "Direct Descriptor I/O", 0
chunk = rAt fd, 6, 0
cls fd

strm_content = rStrm test_file
wStrm test_file, strm_content
wVec fd, ["hello", "world"]
rVec fd, 2

bytes = awt fs.wFAsync(testPath, testData)
data = awt fs.rFAsync(testPath)
```

## OS & Shell (`imp os`)

- Args & cwd: `args`, `os.args`, `os.cwd` / `cwd`
- Environment: `setenv "NAME", "value"`, `os.env "NAME"`
- System info: `os.typ`, `os.rel`, `os.arch`, `plt`, `os.totMem`, `os.freMem`, `os.cpus`, `os.par`, `os.host`, `os.uInfo`, `os.home`, `os.tmpDir`, `os.endian`, `os.eol`, `os.devNull`, `os.uptm`, `os.getPri`
- Shell command: `code = sh("command")`

## Time (`imp time` or `imp time frm "time"`)

- Epoch ms: `nw` / `time.now`
- Epoch seconds: `unx` / `time.unix`
- Monotonic ns: `mono` / `time.mono`
- Sleep ms: `sl 25` / `time.sleep 25`

## Math (`mth.*` or bare)

- Functions: `abs`, `ceil`, `floor`, `round`, `trunc`, `sqrt`, `pow`, `max`, `min`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`, `log`, `exp`, `mth.rand`
- Constants: `PI` (`mth.PI`, `Math.PI`), `E` (`mth.E`), `mth.SQRT2`

## Debug (`debug`)

```zv
bt = debug.backtrace()
debug.dumpStack()
```

## Networking, DNS & HTTP (`imp net, dns, http, ws frm "std/net"`)

```zv
tcp = net.tcpSock()
udp = net.udpSock()
net.setTimeout tcp, 500
net.setNonBlocking tcp, 1

srv = net.tcpSrv 58921
cli = net.tcpCli "127.0.0.1", 58921
net.send cli, "PING"
conn = net.accept srv
rcvd = net.recv conn, 16
net.close conn

ip = dns.lookup "localhost"
host = dns.reverseLookup "127.0.0.1"

res = http.fmtRes 200, "application/json", "{\"status\":\"ok\"}"
req = http.parseReq rawReq // req.method, req.path, req.body, req.version
```

## IPC, Shared Memory, `mmap` & Named Pipes (`imp ipc frm "ipc"`, `imp net frm "net"`)

```zv
mtx = ipc.mutex "my_mtx"
ipc.lock mtx
ipc.tryLock mtx
ipc.unlock mtx
ipc.close mtx

sem = ipc.sem "my_sem", 1, 2
ipc.semWait sem, 100
ipc.semPost sem, 1
ipc.semTryWait sem
ipc.close sem

evt = ipc.event "my_evt", 1, 0
ipc.eventSet evt
ipc.eventWait evt, 100
ipc.eventReset evt
ipc.close evt

shm = ipc.shm "my_shm", 4096
ipc.write shm, 0, "Hello Shared Memory!"
readStr = ipc.readStr shm, 0
opened = ipc.openShm "my_shm", 4096
ipc.flush shm, 4096
ipc.unmap shm

fmap = mmap "tests/mmap_sample.txt", 35
fContent = ipc.readStr fmap, 0
munmap fmap

pipeServer = net.listen "pipe", pipeName
pipeClient = net.conn "pipe", pipeName
accepted = net.accept pipeServer
net.send pipeClient, "ping"
msg = net.recv pipeServer, 1024
net.close pipeClient
net.close pipeServer
```

## Terminal & PTY (`imp term frm "term"`, `imp pty frm "pty"`)

```zv
// Terminal
term.isRaw()
term.makeRaw()
term.restore()
term.width()
term.height()
term.size()
term.hasKey()
term.readKey(0)
term.color "green", "SUCCESS"
term.bold "BOLD_TEXT"
term.red "RED"
term.green "GREEN"
term.yellow "YELLOW"
term.blue "BLUE"
term.cyan "CYAN"
term.reset()

// PTY
p = pty.open 80, 24
pty.resize p, 100, 30
pty.close p

sp = pty.spawn "cmd.exe /c echo pty_spawn_ok", 80, 24
out = pty.read sp, 4096
pty.close sp
```

## OS Signals (`imp signal frm "os/signal"`)

```zv
handleInt sig { caughtInt = 1 }
signal.on "INT", handleInt
signal.on "HUP", () => { caughtHup = 1 }
signal.on 21, () => { caughtBreak = 1 }

signal.raise "INT"
sigChan = signal.notify "TERM"
receivedSig = chan.rcv sigChan

myChan = chan.create 10
signal.notify myChan, "USR1"
usrSig = chan.rcv myChan

signal.ignore "QUIT"
signal.reset "USR2"
```
