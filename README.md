# windows.c3l — Win32 API bindings for C3

A comprehensive [C3](https://c3-lang.org) language binding for the Windows
Win32 API, organised as a single `.c3i` file that exposes a `windows`
module gated by `@if(env::WIN32)`.

It is the spiritual successor to the C / C++ `windows.h` umbrella header,
restyled for C3's syntax, naming, and module conventions.

---

## What is included

The umbrella covers the most-commonly used surface of Win32 across five
system DLLs:

| DLL        | Coverage                                                  |
| ---------- | --------------------------------------------------------- |
| `kernel32` | file I/O, memory, processes, threads, modules, console, time, pipes, services (subset), environment |
| `user32`   | windows, messages, dialogs/MsgBox, input, hooks, GDI helpers |
| `gdi32`    | device contexts, pens, brushes, fonts, painting, text, bitmaps |
| `advapi32` | registry, services (open/start), tokens, events          |
| `shell32`  | ShellExecute, special folder IDs                          |

Plus the foundational types and constants that the rest of Win32 builds
on top of (`Win32_*` aliases, `RECT`, `POINT`, `MSG`, `WNDCLASSEXW`,
`STARTUPINFO`, `SECURITY_ATTRIBUTES`, `UNICODE_STRING`, …).

---

## Installation

In your C3 project's `project.json`, add this library to your
`dependencies` (local path or git URL), and add the system DLLs you call
into `"linked-libraries"` under the Windows targets. For full coverage:

```jsonc
"linked-libraries": {
    "win32":   ["kernel32", "user32", "gdi32", "shell32", "advapi32"],
    "win32-gnu": ["kernel32", "user32", "gdi32", "shell32", "advapi32"]
}
```

The included `manifest.json` already declares those link libraries so
this is automatic when you depend on `windows@<version>`.

---

## Usage

```c3
import std::io;
import windows;

fn int main(String[] args)
{
    // Both ANSI and Wide externs are exposed.
    // The bare `win_messageBox` macro resolves to the W (UTF-16) variant.
    win_messageBox(null,
                   "Hello, world!",
                   "windows.c3l demo",
                   Win32_MB_OK | Win32_MB_ICONINFORMATION);
    return 0;
}
```

The naming convention follows the official `std::os::win32` bindings:

- All Win32 types are prefixed `Win32_` (`Win32_HWND`, `Win32_DWORD`,
  `Win32_LPCWSTR`, …).
- Functions are lowerCamelCase in C3 (`createWindowExW`,
  `registerClassExW`, `getMessageW`) and use `@cname("Win32Name")` to
  bind back to the PascalCase Windows symbol.
- Wide / UTF-16 (`W`) variants are the preferred form; ANSI (`A`)
  variants are still exposed for source-compat with older Win32 code.

---

## Building / validation

This repo contains a single `.c3i` interface file plus a manifest, so
there's nothing to compile directly. To validate it parses cleanly:

```bash
c3c compile -C --target windows-x64 windows.c3i
```

(`-C` performs a syntax-check only, which is appropriate for an
interface file with no executable body.)

---

## Non-Windows targets

The module is gated by `@if(env::WIN32)`, so the file is a complete
no-op on Linux / macOS / BSD. You can still depend on this library from
a cross-platform project; non-Windows targets simply won't see any of
the declarations.

---

## License

See [LICENSE.md](./LICENSE.md).
