---
title: Terminal & PTY (term, pty)
description: Reference for Zuv's term and pty modules — raw mode, terminal size, key input, ANSI styling, and pseudo-terminals.
group: Standard Library
---

# Terminal & PTY (`term`, `pty`)

Import with `imp term frm "term"` and `imp pty frm "pty"`.

## Terminal (`term`)

```zv
imp term frm "term"

// Raw mode
term.isRaw()
term.makeRaw()
term.restore()

// Dimensions
w = term.width()
h = term.height()
sz = term.size()

// Non-blocking key input
if term.hasKey() {
    k = term.readKey(0)
}

// ANSI colors and styling
prnt term.color "green", "SUCCESS"
prnt term.bold "BOLD_TEXT"
prnt term.red "RED_TEXT"
prnt term.green "GREEN_TEXT"
prnt term.yellow "YELLOW_TEXT"
prnt term.blue "BLUE_TEXT"
prnt term.cyan "CYAN_TEXT"
term.reset()
```

## Pseudo-terminal (`pty`)

```zv
imp pty frm "pty"

p = pty.open 80, 24
pty.resize p, 100, 30
pty.close p

sp = pty.spawn "cmd.exe /c echo pty_spawn_ok", 80, 24
out = pty.read sp, 4096
pty.close sp
```
