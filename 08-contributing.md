---
title: Contributing
description: How to propose changes to the Zuv language and compiler.
group: Community
---

# Contributing

Contributions are welcome from developers worldwide. Please read the
[Contributing Guide](https://github.com/zuv-lang/zuv/blob/main/CONTRIBUTING.md) and the
[Code of Conduct](https://github.com/zuv-lang/zuv/blob/main/CODE_OF_CONDUCT.md) first.

## Workflow

```bash
# 1. Fork https://github.com/zuv-lang/zuv, then
git checkout -b feature/my-new-feature
git commit -m "feat: describe your change"
git push origin feature/my-new-feature
# open a Pull Request
```

## Good first areas

- **Standard library** — new fluent dot methods on strings and arrays.
- **Diagnostics** — clearer borrow-checker error messages in `checker.zv`.
- **Codegen** — LLVM optimization passes and target coverage in `codegen.zv`.
- **Tooling** — the [VS Code extension and LSP](https://github.com/zuv-lang/zuv-tools).

## Links

- [Changelog](https://github.com/zuv-lang/zuv/blob/main/CHANGELOG.md)
- [Issues](https://github.com/zuv-lang/zuv/issues)
- License: MIT
