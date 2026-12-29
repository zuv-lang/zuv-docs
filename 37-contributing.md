---
title: Contributing
description: How to test, verify, and contribute changes to the Zuv compiler and documentation.
group: Community
---

# Contributing

Contributions to Zuv, its documentation, and editor tooling are welcome.

## Workflow

1. Fork and clone [zuv-lang/zuv](https://github.com/zuv-lang/zuv) or [zuv-lang/zuv-docs](https://github.com/zuv-lang/zuv-docs).
2. Make focused changes with tests in `tests/*.test.zv`.
3. Verify your changes with:

```bash
zuv checkall
zuv test
zuv verify
```

4. Open a pull request explaining the behavior change and linking relevant test output.

## Good first areas

- Adding missing `*.test.zv` coverage and negative diagnostic tests (`E0101`–`E0308`)
- Expanding docs examples in `zuv-lang/zuv-docs`
- Standard library ergonomics (`str`, `arr`, `fs`, `os`, `net`, `ipc`, `term`, `pty`)
- Formatter (`zuv fmt`), project scaffolding (`zuv init`), and LSP tooling

## Links

- **Compiler & Language:** [github.com/zuv-lang/zuv](https://github.com/zuv-lang/zuv)
- **Documentation Source:** [github.com/zuv-lang/zuv-docs](https://github.com/zuv-lang/zuv-docs)
- **Website:** [zuv-lang.github.io](https://zuv-lang.github.io/)
- **Tools & VS Code Extension:** [github.com/zuv-lang/zuv-tools](https://github.com/zuv-lang/zuv-tools)
