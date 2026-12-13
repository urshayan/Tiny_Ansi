<div align="center">

```
\__   __/\__   __/( (    /||\     /|  (  ___  )( (    /|(  ____ \\__   __/
   ) (      ) (   |  \  ( |( \   / )  | (   ) ||  \  ( || (    \/   ) (   
   | |      | |   |   \ | | \ (_) /   | (___) ||   \ | || (_____    | |   
   | |      | |   | (\ \) |  \   /    |  ___  || (\ \) |(_____  )   | |   
   | |      | |   | | \   |   ) (     | (   ) || | \   |      ) |   | |   
   | |   ___) (___| )  \  |   | |     | )   ( || )  \  |/\____) |___) (___
   )_(   \_______/|/    )_)   \_/     |/     \||/    )_)\_______)\_______/
         
```

# Tiny_ANSI

**A lightweight, STB-style single-header C/C++ library for colorful, styled terminal output.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Language: C](https://img.shields.io/badge/Language-C%2FC%2B%2B-blue.svg)]()
[![Style: Header-Only](https://img.shields.io/badge/Style-Header--Only-green.svg)]()
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey.svg)]()

> Drop in one `.h` file. Get colors, log levels, effects, backgrounds, canvas rendering, and ASCII art — zero dependencies.



<img src="assets/1.jpg" alt="Tiny_ANSI Terminal Showcase" width="88%">

</div>

---

## Visual Showcase

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/2.jpg" alt="Terminal Showcase 2" width="100%">
    </td>
    <td align="center" width="33%">
      <img src="assets/3.jpg" alt="Terminal Showcase 3" width="100%">
    </td>
    <td align="center" width="33%">
      <img src="assets/4.jpg" alt="Terminal Showcase 4" width="100%">
    </td>
  </tr>
</table>

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
  - [Initialization](#initialization)
  - [Colored Printing](#colored-printing)
  - [Text Effects](#text-effects)
  - [Style Printing (Combined)](#style-printing-combined)
  - [Logging](#logging)
  - [Color Control (Stream-style)](#color-control-stream-style)
  - [Fatal Error Handler](#fatal-error-handler)
  - [ASCII Art Renderer](#ascii-art-renderer)
  - [Canvas & Graphics](#canvas--graphics)
  - [Cursor Control](#cursor-control)
  - [Macros](#macros)
- [Enums Reference](#enums-reference)
- [Real-World Use Cases](#real-world-use-cases)
- [Build Instructions](#build-instructions)
- [Platform Notes](#platform-notes)
- [Roadmap](#roadmap)
- [License](#license)

---

## Overview

**Tiny_ANSI** is a single-file, header-only C/C++ library that brings ANSI terminal styling to your project with zero friction. Inspired by the [STB library](https://github.com/nothings/stb) philosophy — copy one file, define one macro, you're done.

It goes beyond simple `printf` wrappers: it includes a **structured logging system**, **terminal canvas for pixel drawing**, **Bresenham line and circle algorithms**, **ASCII art file rendering**, and a **full reset/effect/background color system**.

---

## Features

| Category | What's Included |
|---|---|
| **Colors** | 8 foreground colors + 8 background colors + reset |
| **Effects** | Bold, Dim, Underline, Blink, Reverse |
| **Logging** | INFO, WARN, ERROR, DEBUG with timestamps |
| **Fatal Handler** | Colored fatal assert with file + line, then `exit()` |
| **Canvas** | Retained-mode pixel canvas with `█` block characters |
| **Shapes** | Bresenham line drawing, Midpoint circle drawing |
| **ASCII Art** | Render `.txt` art files with optional color/effect overlay |
| **Cursor** | Move cursor to arbitrary terminal position |
| **Windows** | Automatic ANSI enable via `SetConsoleMode` |
| **Zero deps** | Only standard C headers (`stdio.h`, `stdlib.h`, `time.h`) |
| **C/C++** | Compatible with both; wrapped in `extern "C"` |

---

## Architecture

```
tinyansi.h
│
├── PUBLIC DECLARATIONS (always compiled)
│   ├── Enums:        tansi_color, tansi_bg, tansi_effects, tansi_level
│   ├── Lookup tables: tansi_map[], tansi_bg_map[], tansi_effect_map[]  (static)
│   ├── Struct:       tansi_canvas { width, height, *buffer }
│   ├── Function prototypes (all tansi_* functions)
│   └── Macros:       RESET, TANSI_ASSERT(cond, msg)
│
└── IMPLEMENTATION (compiled once, when TINY_ANSI_IMPLEMENTATION is defined)
    │
    ├── [Printing]
    │   ├── tansi_print / tansi_println / tansi_printf
    │   ├── tansi_eprint / tansi_eprintln / tansi_eprintf
    │   └── tansi_styleprint / tansi_styleprintln
    │
    ├── [Logging]
    │   └── tansi_log  →  timestamp + level label + message body
    │
    ├── [Control]
    │   ├── tansi_init            (Windows ANSI enable)
    │   ├── tansi_enablecolor / tansi_disablecolor
    │   ├── tansi_enable_bgcolor / tansi_disable_bgcolor
    │   └── tansi_move_cursor
    │
    ├── [Fatal]
    │   └── tansi_fatal  →  stderr + bold red + file:line + exit()
    │
    ├── [ASCII Art]
    │   ├── tansi_render_file       (raw, no color)
    │   └── tansi_render_style      (with fg + bg + effect)
    │
    └── [Canvas / Graphics]
        ├── tansi_canvas_create / tansi_canvas_destroy
        ├── tansi_canvas_clear / tansi_canvas_present
        ├── tansi_draw_pixel
        ├── tansi_draw_line         (Bresenham)
        ├── tansi_draw_circle       (Midpoint algorithm)
        ├── tansi_graphics_begin / tansi_graphics_end (not implemented yet)
        └── tansi_get_terminal_size (ioctl on Unix)
```

**Single-definition rule:** The implementation block is compiled exactly once in the translation unit where you define `TINY_ANSI_IMPLEMENTATION`. All other files just `#include "tinyansi.h"` normally.

---

## Getting Started

### 1. Download

```bash
# Direct download
wget https://raw.githubusercontent.com/urshayan/Tiny_Ansi/main/tinyansi.h

# Or clone the repo
git clone https://github.com/urshayan/Tiny_Ansi.git
```

### 2. Include in your project

In **exactly one** `.c` or `.cpp` file, define the implementation macro before including:

```c
// main.c  (or any ONE translation unit)
#define TINY_ANSI_IMPLEMENTATION
#include "tinyansi.h"
```

In any other files that just need the types/prototypes:

```c
// other_file.c
#include "tinyansi.h"   // no macro needed
```

### 3. First program

```c
#define TINY_ANSI_IMPLEMENTATION
#include "tinyansi.h"

int main(void) {
    tansi_init();  // enables ANSI on Windows; no-op on Linux/macOS

    tansi_println("Hello, Tiny_ANSI!", TANSI_GREEN);
    tansi_log(TANSI_INFO,  "Server started on port %d", 8080);
    tansi_log(TANSI_WARN,  "Memory usage at %d%%", 87);
    tansi_log(TANSI_ERROR, "Connection refused: %s", "127.0.0.1:5432");
    tansi_log(TANSI_DEBUG, "Packet size: %zu bytes", sizeof(int) * 4);

    tansi_styleprint("[ READY ]", TANSI_WHITE, TANSI_BG_GREEN, TANSI_EFFECT_BOLD);
    tansi_println("", TANSI_RESET);

    return 0;
}
```

### 4. Compile

```bash
# GCC / Clang
gcc main.c -o demo
./demo

# C++ with g++
g++ main.cpp -o demo
./demo

# Windows (MSVC)
cl main.c /Fe:demo.exe
demo.exe
```

No extra flags, no `-l` link, no CMake required.

---

## API Reference

### Initialization

| Function | Signature | Description |
|---|---|---|
| `tansi_init` | `void tansi_init(void)` | Enables ANSI escape processing on Windows via `SetConsoleMode`. Call once at the top of `main()`. No-op on Linux/macOS. |

---

### Colored Printing

| Function | Signature | Description |
|---|---|---|
| `tansi_print` | `void tansi_print(const char* msg, tansi_color color)` | Print `msg` in `color`. No newline. Asserts `msg` is non-empty. |
| `tansi_println` | `void tansi_println(const char* msg, tansi_color color)` | Same as `tansi_print` but appends `\n`. |
| `tansi_printf` | `void tansi_printf(tansi_color color, const char* fmt, ...)` | `printf`-style formatted print in `color`. No newline. |

```c
tansi_print("loading...", TANSI_CYAN);
tansi_println("Done!", TANSI_GREEN);
tansi_printf(TANSI_YELLOW, "Score: %d / %d\n", score, max_score);
```

---

### Text Effects

| Function | Signature | Description |
|---|---|---|
| `tansi_eprint` | `void tansi_eprint(const char* msg, tansi_effects effect)` | Print `msg` with an effect (bold, underline, etc). No newline. |
| `tansi_eprintln` | `void tansi_eprintln(const char* msg, tansi_effects effect)` | Same but appends `\n`. |
| `tansi_eprintf` | `void tansi_eprintf(tansi_effects effect, const char* fmt, ...)` | Formatted print with an effect. |

```c
tansi_eprint("IMPORTANT", TANSI_EFFECT_BOLD);
tansi_eprintln("deprecated function called", TANSI_EFFECT_DIM);
tansi_eprintf(TANSI_EFFECT_UNDERLINE, "Section %d: %s\n", 3, "Memory");
```

---

### Style Printing (Combined)

Combines foreground color, background color, and effect in a single call.

| Function | Signature | Description |
|---|---|---|
| `tansi_styleprint` | `void tansi_styleprint(const char* msg, tansi_color fg, tansi_bg bg, tansi_effects effect)` | Print with full style. No newline. |
| `tansi_styleprintln` | `void tansi_styleprintln(const char* msg, tansi_color fg, tansi_bg bg, tansi_effects effect)` | Same but appends `\n`. |

```c
tansi_styleprintln(" ERROR ", TANSI_WHITE, TANSI_BG_RED,   TANSI_EFFECT_BOLD);
tansi_styleprintln(" PASS  ", TANSI_WHITE, TANSI_BG_GREEN, TANSI_EFFECT_BOLD);
tansi_styleprintln(" SKIP  ", TANSI_WHITE, TANSI_BG_YELLOW, TANSI_EFFECT_DIM);
```

---

### Logging

Structured log output with an HH:MM:SS timestamp, colored level label, and formatted message body.

| Function | Signature | Description |
|---|---|---|
| `tansi_log` | `void tansi_log(tansi_level level, const char* fmt, ...)` | Emit a log line with timestamp + colored level prefix. |

Level colors:

| Level | Color | Example output |
|---|---|---|
| `TANSI_INFO` | Green | `[14:03:22] [INFO] Server started` |
| `TANSI_WARN` | Yellow | `[14:03:22] [WARN] Memory high` |
| `TANSI_ERROR` | Red | `[14:03:22] [ERROR] File not found` |
| `TANSI_DEBUG` | Cyan | `[14:03:22] [DEBUG] x=42, y=17` |

```c
tansi_log(TANSI_INFO,  "Listening on port %d", 8080);
tansi_log(TANSI_WARN,  "Retry attempt %d of %d", attempt, max_retries);
tansi_log(TANSI_ERROR, "Failed to open: %s", filepath);
tansi_log(TANSI_DEBUG, "Buffer: %p, size: %zu", buf, len);
```

---

### Color Control (Stream-style)

For wrapping multi-line blocks in a color without per-call overhead.

| Function | Signature | Description |
|---|---|---|
| `tansi_enablecolor` | `void tansi_enablecolor(tansi_color color)` | Emit the color escape. All subsequent `printf` calls use this color. |
| `tansi_disablecolor` | `void tansi_disablecolor(void)` | Reset foreground color to default. |
| `tansi_enable_bgcolor` | `void tansi_enable_bgcolor(tansi_bg bg)` | Emit the background color escape. |
| `tansi_disable_bgcolor` | `void tansi_disable_bgcolor(void)` | Reset background color to default. |

```c
tansi_enablecolor(TANSI_CYAN);
printf("Line one\n");
printf("Line two\n");
tansi_disablecolor();
```

---

### Fatal Error Handler

| Function | Signature | Description |
|---|---|---|
| `tansi_fatal` | `void tansi_fatal(const char* tag, const char* msg, const char* file, int line)` | Print a bold-red fatal error to `stderr` with file + line, then call `exit(EXIT_FAILURE)`. |

Use the `TANSI_ASSERT` macro to pair it with a condition:

```c
// Macro usage (recommended):
TANSI_ASSERT(ptr != NULL, "Null pointer passed to init()");

// Direct usage:
if (!config_loaded) {
    tansi_fatal("STARTUP", "Could not load config.json", __FILE__, __LINE__);
}
```

---

### ASCII Art Renderer

| Function | Signature | Description |
|---|---|---|
| `tansi_render_file` | `void tansi_render_file(const char* filepath)` | Print a plain `.txt` file to stdout as-is (for ASCII art banners). |
| `tansi_render_style` | `void tansi_render_style(const char* filepath, tansi_color fg, tansi_bg bg, tansi_effects effect)` | Same, but with color + effect applied to every line. |

```c
// Raw banner print
tansi_render_file("banner.txt");

// Styled banner (green bold on default bg)
tansi_render_style("banner.txt", TANSI_GREEN, TANSI_BG_DEFAULT, TANSI_EFFECT_BOLD);
```

---

### Canvas & Graphics

A retained-mode terminal canvas: write pixels to a buffer, then present the whole frame at once.

| Function | Signature | Description |
|---|---|---|
| `tansi_canvas_create` | `tansi_canvas* tansi_canvas_create(int width, int height)` | Allocate a canvas, clamped to terminal size. Returns `NULL` on failure. |
| `tansi_canvas_destroy` | `void tansi_canvas_destroy(tansi_canvas* c)` | Free canvas memory. |
| `tansi_canvas_clear` | `void tansi_canvas_clear(tansi_canvas* c, tansi_color color)` | Fill entire canvas with one color. |
| `tansi_canvas_present` | `void tansi_canvas_present(const tansi_canvas* c)` | Flush the canvas buffer to the terminal using cursor positioning. |
| `tansi_draw_pixel` | `void tansi_draw_pixel(tansi_canvas* c, int x, int y, tansi_color color)` | Set pixel at (x, y). Clamps to canvas bounds. |
| `tansi_draw_line` | `void tansi_draw_line(tansi_canvas* c, int x0, int y0, int x1, int y1, tansi_color color)` | Bresenham line from (x0,y0) to (x1,y1). |
| `tansi_draw_circle` | `void tansi_draw_circle(tansi_canvas* c, int xc, int yc, int r, tansi_color color)` | Midpoint circle at center (xc, yc) with radius r. |
| `tansi_graphics_begin` | `void tansi_graphics_begin(void)` | Clear screen and hide cursor. Call before your render loop. |
| `tansi_graphics_end` | `void tansi_graphics_end(void)` | Show cursor and reset colors. Call on exit. |
| `tansi_get_terminal_size` | `void tansi_get_terminal_size(int* out_w, int* out_h)` | Query terminal width/height via `ioctl`. Falls back to 80×24. |

```c
tansi_graphics_begin();

tansi_canvas* c = tansi_canvas_create(60, 30);
tansi_canvas_clear(c, TANSI_RESET);

tansi_draw_line(c, 0, 0, 59, 29, TANSI_GREEN);
tansi_draw_circle(c, 30, 15, 10, TANSI_RED);

tansi_canvas_present(c);

tansi_canvas_destroy(c);
tansi_graphics_end();
```

---

### Cursor Control

| Function | Signature | Description |
|---|---|---|
| `tansi_move_cursor` | `void tansi_move_cursor(int row, int col)` | Move terminal cursor to (row, col). 1-based. Uses `\033[row;colH`. |

```c
tansi_move_cursor(1, 1);   // top-left
printf("Status: OK");
tansi_move_cursor(24, 1);  // bottom row
```

---

### Macros

| Macro | Usage | Description |
|---|---|---|
| `RESET` | `printf("text" RESET)` | Raw `\033[0m` string literal for inline use. |
| `TANSI_ASSERT(cond, msg)` | `TANSI_ASSERT(x > 0, "must be positive")` | If `cond` is false, calls `tansi_fatal("ASSERT", msg, __FILE__, __LINE__)`. |

---

## Enums Reference

### `tansi_color` — Foreground Colors

| Enum Value | Terminal Color |
|---|---|
| `TANSI_RESET` | Default (reset foreground) |
| `TANSI_RED` | Red |
| `TANSI_GREEN` | Green |
| `TANSI_YELLOW` | Yellow |
| `TANSI_BLUE` | Blue |
| `TANSI_MAGENTA` | Magenta |
| `TANSI_CYAN` | Cyan |
| `TANSI_WHITE` | White |

### `tansi_bg` — Background Colors

| Enum Value | Terminal Color |
|---|---|
| `TANSI_BG_DEFAULT` | Default background |
| `TANSI_BG_RED` | Red background |
| `TANSI_BG_GREEN` | Green background |
| `TANSI_BG_YELLOW` | Yellow background |
| `TANSI_BG_BLUE` | Blue background |
| `TANSI_BG_MAGENTA` | Magenta background |
| `TANSI_BG_CYAN` | Cyan background |
| `TANSI_BG_WHITE` | White background |

### `tansi_effects` — Text Effects

| Enum Value | Effect |
|---|---|
| `TANSI_EFFECT_RESET` | Reset all effects |
| `TANSI_EFFECT_BOLD` | Bold / bright |
| `TANSI_EFFECT_DIM` | Dim / faint |
| `TANSI_EFFECT_UNDERLINE` | Underline |
| `TANSI_EFFECT_BLINK` | Blink (terminal-dependent) |
| `TANSI_EFFECT_REVERSE` | Reverse fg/bg |

### `tansi_level` — Log Levels

| Enum Value | Level |
|---|---|
| `TANSI_INFO` | Informational |
| `TANSI_WARN` | Warning |
| `TANSI_ERROR` | Error |
| `TANSI_DEBUG` | Debug |

---

## Real-World Use Cases

**CLI build tools** — show PASS/FAIL test results, compilation errors, and progress with meaningful colors instead of wall-of-text output.

**Game dev debug HUD** — use `tansi_canvas` to render a live FPS counter, entity count, and memory usage in a corner of the terminal during development of terminal-based games or simulations.

**Embedded / RTOS logging** — the logger has zero heap allocation (just `va_list` + `printf`), making it viable for serial console output on constrained systems.

**CI/CD scripts in C** — format GitHub Actions log output with `::error::` style colored lines, making pipeline failures instantly visible.

**Config file parser feedback** — use `tansi_log(TANSI_ERROR, ...)` + `tansi_fatal(...)` to give users clear, colored feedback when config parsing fails, with exact file + line.

**ASCII art splash screens** — use `tansi_render_style("logo.txt", TANSI_GREEN, ...)` for stylized startup banners in CLI applications.

---

## Build Instructions

### GCC / Clang (Linux / macOS)

```bash
gcc   main.c -o demo -lm
clang main.c -o demo -lm
```

### G++ / Clang++ (C++ project)

```bash
g++   main.cpp -o demo
clang++ main.cpp -o demo
```

### Windows (MSVC)

```bat
cl main.c /Fe:demo.exe
```

Make sure to call `tansi_init()` on Windows before any print calls.

### CMake integration

```cmake
cmake_minimum_required(VERSION 3.10)
project(MyApp C)

add_executable(myapp main.c)
target_include_directories(myapp PRIVATE path/to/tinyansi)
```

No `target_link_libraries` needed — it's header-only.

### Meson integration

```ini
project('myapp', 'c')
executable('myapp', 'main.c',
  include_directories: include_directories('path/to/tinyansi'))
```

---

## Platform Notes

| Platform | Color Support | Canvas / ioctl | Notes |
|---|---|---|---|
| Linux | ✅ Full | ✅ | Works out of the box |
| macOS | ✅ Full | ✅ | Works out of the box |
| Windows 10+ | ✅ via `tansi_init()` | ⚠️ (no ioctl) | Call `tansi_init()` first; canvas falls back to 80×24 |
| Windows (older) | ⚠️ Partial | ❌ | May need Windows Terminal or ConEmu |
| WSL | ✅ Full | ✅ | Treated as Linux |

**Note:** `TANSI_EFFECT_BLINK` support varies by terminal emulator. Most modern terminals support it; some (notably VS Code's integrated terminal) suppress it.

---

## Roadmap

- [ ] 256-color and true-color (RGB) support
- [ ] `TANSI_NO_COLOR` env var support (community standard)
- [ ] Log level filtering (`tansi_set_log_level`)
- [ ] Dual output logging (stderr + file simultaneously)
- [ ] Named tag support in logging (`[PHYSICS]`, `[NET]`, etc.)
- [ ] `tansi_progress_bar(int percent, tansi_color color)`
- [ ] Bright color variants (`TANSI_BRIGHT_RED`, etc.)
- [ ] `tansi_draw_rect` for the canvas
- [ ] Windows `GetConsoleScreenBufferInfo` for terminal size

---

## License

MIT License — free to use, modify, and distribute in personal and commercial projects.

See [LICENSE](./LICENSE) for the full text.

---

<div align="center">

Made with ☕ and ANSI escape codes.

**[⭐ Star the repo](https://github.com/urshayan/Tiny_Ansi)** if Tiny_ANSI saved you time!

</div>
