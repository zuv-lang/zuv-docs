---
title: Installation
description: Download zuv-windows-x64.zip from GitHub Releases, extract zuv.exe and lld-link.exe, and add Zuv to your PATH on Windows.
group: Getting Started
---

# Installation

Download the prebuilt release archive from [GitHub Releases](https://github.com/zuv-lang/zuv/releases).

## 1. Download and extract

Download **`zuv-windows-x64.zip`** from **[github.com/zuv-lang/zuv/releases](https://github.com/zuv-lang/zuv/releases)**.

The archive contains two files:

- `zuv.exe` — the Zuv compiler and CLI
- `lld-link.exe` — the LLVM linker used to emit native executables and shared libraries

You can run both files directly from the extracted folder (`.\zuv.exe run main.zv`), **or** install them into the default location so `zuv` works from any terminal:

```text
C:\Users\<username>\zuv\bin\
├── zuv.exe
└── lld-link.exe
```

*(Replace `<username>` with your Windows username, or use `%USERPROFILE%\zuv\bin`.)*

## 2. Add `zuv\bin` to your `PATH`

### Option A: PowerShell (recommended)

Create the folder (if it does not exist), copy both extracted files there, and add it persistently to your User `PATH`:

```powershell
# Create the install directory
New-Item -ItemType Directory -Force -Path "$HOME\zuv\bin"

# Copy zuv.exe and lld-link.exe from the extracted zip folder
Copy-Item .\zuv.exe, .\lld-link.exe "$HOME\zuv\bin" -Force

# Add to User PATH persistently (avoids duplicate entries)
$bin = "$HOME\zuv\bin"
$current = [Environment]::GetEnvironmentVariable("Path", "User")
if (($current -split ';') -notcontains $bin) {
    [Environment]::SetEnvironmentVariable("Path", "$current;$bin", "User")
}
```

### Option B: Windows Settings GUI

1. Press `Win + R`, type `sysdm.cpl`, and press **Enter**.
2. Open the **Advanced** tab and click **Environment Variables...**.
3. Under **User variables**, select `Path` and click **Edit...**.
4. Click **New** and add `C:\Users\<username>\zuv\bin`.
5. Click **OK** to save and restart your terminal.

## 3. Verify installation

Open a new PowerShell or Command Prompt window and run:

```powershell
zuv --help
```

## CLI commands

| Command | Usage | Description | Status |
| :--- | :--- | :--- | :--- |
| `build` | `zuv build [file.zv]` | Compile into a native executable or shared library | Implemented |
| `run` | `zuv run [file.zv]` | Compile and execute immediately (`zuv file.zv` shortcut) | Implemented |
| `check` | `zuv check [file.zv]` | Fast syntax, type, and borrow check without linking | Implemented |
| `checkall` | `zuv checkall` | Batch-check all test files | Implemented |
| `test` | `zuv test [filter]` | Run automated `*.test.zv` test suites | Implemented |
| `verify` | `zuv verify` | Run the 19-stage self-hosting verification suite | Implemented |
| `fmt` | `zuv fmt [file.zv]` | Auto-format indentation | Stub |
| `init` | `zuv init [name]` | Scaffold `zuv.yml` and starter `src/main.zv` | Stub |
| `lsp` | `zuv lsp` | Language Server Protocol over `stdin`/`stdout` | Stub |

## `zuv build` flags

| Flag | Description |
| :--- | :--- |
| `-o, --output <file>` | Output filename (defaults to `output.exe` or `output.dll`) |
| `--release, -r, -O3` | Enable `-O3` release optimizations |
| `--cdylib, --lib` | Emit a shared dynamic library (`.dll` / `.so` / `.dylib`) with C exports |
| `--emit-llvm, -S` | Emit textual LLVM IR (`output.ll`) |
| `--target <target>` | Cross-compile an object file (e.g. `linux-x64`, `linux-arm64`, `macos-arm64`) |

## Editor support

Install the [Zuv VS Code Extension](https://marketplace.visualstudio.com/items?itemName=zuv-lang.vscode-zuv) from the Visual Studio Marketplace for `.zv` syntax highlighting.

Want to compile the self-hosting compiler yourself? See [Build from Source](/docs/build-from-source/).
