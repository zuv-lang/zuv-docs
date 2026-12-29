---
title: Modules & C FFI
description: Module imports, capitalization-based exports, extern static/dynamic C FFI, runtime ffi loading, and shared library exports.
group: Ecosystem
---

# Modules & C FFI

Zuv uses Go-style capitalization for module visibility and offers three zero-overhead ways to interoperate with C/C++ libraries.

## Imports and export visibility

```zv
imp arr
imp arr frm "std/arr"
imp AddNumbers frm tests/my_helper
imp AddNumbers, MultiplyNumbers frm tests/my_helper
```

- **Capitalized identifiers** (`AppVersion`, `AddNumbers`, `MultiplyNumbers`) are exported from a module.
- **Lowercase identifiers** (`internalDiff`, `calcLocalSquare`) are private to their module. Importing an unexported symbol emits `E0301`.

## Link-time C FFI (`extern`)

Declare functions from static `.lib` archives or dynamic `.dll`/`.so`/`.dylib` libraries individually or in grouped blocks:

```zv
extern "msvcrt.lib" puts s: str :: num
extern "user32.lib" GetSystemMetrics nIndex: num :: num

extern "kernel32.lib" {
    GetCurrentProcessId :: num
    Sleep ms: num :: void
}

extern "test_math.dll" {
    add a: num, b: num :: num
    multiply a: num, b: num :: num
}

main {
    puts "Hello from C"
    pid = GetCurrentProcessId
    screenWidth = GetSystemMetrics 0
    Sleep 10
    sum = add 10, 25
}
```

## Runtime dynamic FFI (`ffi`)

Load shared libraries at runtime without an import `.lib`:

```zv
k32 = ffi.ld "kernel32.dll"
if k32 != 0 {
    dynPidFn = ffi.sym k32, "GetCurrentProcessId"
    if dynPidFn != 0 {
        dynPid = ffi.call dynPidFn
        prnt dynPid
    }
    ffi.cls k32
}
```

Aliases: `ffi.load` (`ffi.ld`) and `ffi.close` (`ffi.cls`).

## Exporting shared libraries (`pub extern "C"`)

Export C-ABI functions from Zuv and build with `zuv build --cdylib` (or `--lib`):

```zv
pub extern "C" {
    add a: num, b: num :: num {
        -> a + b
    }

    multiply a: num, b: num :: num {
        -> a * b
    }
}

pub extern "C" calculateTax price: num, rate: num :: num {
    -> price * rate
}
```

```bash
zuv build math.zv --cdylib -o math.dll    # Windows (.dll + .lib)
zuv build math.zv --cdylib -o libmath.so  # Linux
zuv build math.zv --cdylib -o libmath.dylib # macOS
```

## FFI type mapping

| Zuv Type | C / LLVM ABI Type |
| :--- | :--- |
| `num` (math/DLL) | `double` |
| `num` (Win32 API) | `i32` (`int`, `DWORD`, `UINT`) |
| `str` | `const char*` (null-terminated UTF-8) |
| `ptr` | `void*` (`HANDLE`, `HWND`) |
| `bool` | `i1` (`bool` / `BOOL`) |
| `i64` / `u64` | `int64_t` / `size_t` |
| `i32` / `u32` | `int32_t` / `int` |
| `i16` / `u16` | `int16_t` / `short` |
| `i8` / `u8` / `byte` | `int8_t` / `char` |
| `void` | `void` |
