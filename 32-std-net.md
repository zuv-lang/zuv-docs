---
title: Networking (net, dns, http)
description: Reference for Zuv's std/net module — TCP/UDP sockets, server/client I/O, DNS lookups, and HTTP request/response helpers.
group: Standard Library
---

# Networking (`std/net`)

Import with `imp net, dns, http, ws frm "std/net"` (or `imp net frm "net"`).

## TCP & UDP sockets (`net`)

```zv
imp net, dns, http, ws frm "std/net"

tcp = net.tcpSock()
udp = net.udpSock()
net.setTimeout tcp, 500
net.setNonBlocking tcp, 1

srv = net.tcpSrv 58921
cli = net.tcpCli "127.0.0.1", 58921
sent = net.send cli, "PING"
conn = net.accept srv
rcvd = net.recv conn, 16
net.close conn
```

For named pipes (`net.listen "pipe"`, `net.conn "pipe"`), see [IPC & `mmap`](/docs/std-ipc/).

## DNS (`dns`)

```zv
ip = dns.lookup "localhost"
host = dns.reverseLookup "127.0.0.1"
```

## HTTP helpers (`http`)

```zv
res = http.fmtRes 200, "application/json", "{\"status\":\"ok\"}"
req = http.parseReq rawReq
// Fields: req.method, req.path, req.body, req.version
```
