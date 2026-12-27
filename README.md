<div align="center">

<img src="assets/salivo_logo.png" alt="Salivo Logo" width="140" />

# Salivo

**Write safe native code without the ceremony.**

No garbage collector. No manual `free`. No lifetime annotations. A standard library that already includes a web server, SQL databases, a UI framework and a game engine.

[![Version](https://img.shields.io/badge/version-v1.2.33-blue.svg)](https://github.com/Serion89/Salivo/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS-brightgreen.svg)](#platform-support)
[![License](https://img.shields.io/badge/license-FSL--1.1--ALv2-purple.svg)](LICENSE)

[**Download**](https://github.com/Serion89/Salivo/releases/latest) | [Install in one line](#install) | [First program](#your-first-program) | [Language tour](#language-tour)

</div>

---

Salivo is a compiled, general-purpose programming language for native programs. The current version is 1.2.33. Salivo runs on Windows x64, Linux x64, Linux arm64 and macOS arm64 (Apple Silicon). Intel Macs are not supported. The compiler is self-hosted: it is written in Salivo and compiles itself, and so are the command-line tools. Salivo has its own native backend, Kiln, which builds executables without LLVM. Kiln is opt-in; LLVM is the default backend. Salivo is released under the Functional Source License (FSL-1.1-ALv2). This repository holds the installers; the compiler source is at [github.com/Serion89/salivo-compiler](https://github.com/Serion89/salivo-compiler).

> **Not ready for production yet.** Salivo is young and still has rough edges. Try it, or use it for smaller things.

## What is Salivo?

Salivo is a programming language that compiles to native executables. Values free what they own when they leave scope, so Salivo has no garbage collector and no manual `free`. Errors are values: `Result` and `Option` carry them, and the postfix `?` operator returns an error early. A type that implements `Drop` releases its resource (a file, a socket, a lock) at a known point. The standard library covers web servers, PostgreSQL, MySQL and SQLite clients, a WebAssembly UI framework and a desktop game library. Salivo was created by Sahil Bhatt ([@Serion89](https://github.com/Serion89)).

Distinctive features:

- **Native backend without LLVM.** Kiln builds Windows PE, Linux ELF and macOS Mach-O executables with its own code generator and linker (`--backend kiln`).
- **Capability-enforcing link.** `sf build app.sal --deny net` fails the build if any reachable code can open a network connection, and names the call chain.
- **Certified memory and instruction budgets.** `--budget FILE` embeds a certificate of proven stack and heap budgets; `--sla N` fails the build unless `main` provably runs at most N instructions.
- **Web, databases, UI and games in one standard library.**

## How is Salivo different from Rust, Go and Zig?

- **Rust** checks ownership with a borrow checker and lifetime annotations. Salivo has neither: a value is freed when the scope, struct or collection that owns it ends.
- **Go** frees memory with a garbage collector. Salivo has no garbage collector.
- **Zig** leaves freeing memory to the programmer, through allocators and `defer`. Salivo frees owned values automatically and runs `Drop` at scope exit.
- **All three** need third-party packages for PostgreSQL or MySQL clients, a browser UI framework or a game library. Salivo ships these in its standard library.

---

| | |
| :--- | :--- |
| **~0.3 s** | build of a small program with LLVM (~0.2 s with Kiln) |
| **18-26 KB** | executable size across the [14 benchmark programs](#performance) |
| **0** | packages to download for a web server, a database or a game |

```salivo
pub func main() -> int {
    outln("Hello, Salivo!");
    return 0;
}
```

```
sf run hello.sal
```

---

## Why developers pick Salivo

**Memory safety without the fight.** Values free what they own when they leave scope. No garbage collector pausing your program, no borrow checker to argue with, no manual cleanup. Reading past the end of a list stops with a clear message instead of corrupting memory:

```
panic: Vec::get index 5 out of bounds (length 1)
```

- **Single Structural Holders**: Every allocated object has exactly one owner: a lexical scope, a containing struct, or a collection (`Vec`, `HashMap`). When an element is inserted into a container, ownership transfers directly to that container. When an element is replaced or overwritten, the existing value is immediately and deterministically destroyed.
- **Compiler-Synthesized Semantic Drops**: The compiler performs semantic analysis across all types to determine resource destruction requirements. At scope boundaries and return points, the compiler automatically synthesizes and inserts destructor hooks (`Drop`) for all active owned variables, preventing memory leaks and eliminating manual deallocation calls.
- **Owner vs. View Separation**: Borrowed slices (`StrSlice`, `ByteSlice`) and container lookups act as non-owning views. The compiler's intermediate representation tracks view lifetimes relative to their parent containers, preventing use-after-free conditions without requiring manual lifetime annotations (`<'a>`).
- **SSA Temporary Liveness Analysis**: Intermediate heap values produced during string concatenations, template interpolations, and type conversions are analyzed in the SSA pipeline. Temporaries consumed by read-only operations are reclaimed immediately after execution within the same basic block.
- **Generational Resource Handles**: System resources (such as network sockets, asynchronous tasks, file descriptors, and window contexts) are accessed through generational integer handles (`(generation << 24) | slot`). Accessing a released or recycled handle safely fails with an invalid handle status rather than causing dangling pointer access or memory corruption.
- **Deterministic Reference Counting for Shared State**: For scenarios requiring shared ownership across multiple concurrent execution contexts, `Arc` provides atomic reference counting with compiler-managed retain and release semantics, eliminating tracing garbage collection cycles.

**Safety checks that never get in your way.**
- Live errors as you type from the language server, with no setup.
- `sf check` type-checks a file without generating code.
- `salivolint --deny` turns every warning into a failure: one flag for CI.
- Errors are values: `Result` and `Option`, postfix `?` to pass an error up in one character, and `match` that must cover every case.
- `SALIVO_OVERFLOW_CHECKS=1` makes unchecked integer overflow panic, and checked and saturating arithmetic is built in.
- `spm check-layout` keeps a project's structure honest.

**Cleanup you cannot forget.** Implement `Drop` once and files, sockets, database connections, textures and locks are released at a known point, every time.

**Short builds.** A small program builds in about 0.3 s with LLVM and about 0.2 s with Kiln. Run an unchanged program again and it starts from the run cache without rebuilding.

**Small native executables.** The benchmark programs are 18 to 26 KB each. Code goes through LLVM, and on sorting, floating point and matrix multiply it runs within about 5% of C (see [Performance](#performance)).

**Everything in the box.** HTTP/1.1 and HTTP/2 server, PostgreSQL, MySQL and SQLite, JSON, regex, compression, cryptography, async tasks and channels, a reactive WebAssembly UI framework, and a 2D and 3D game engine with OpenGL, physics, audio and tile maps (desktop and games: Windows only). Nothing to download before you start.

**One language for the whole stack.** `spm new site --template fullstack` gives you a native server and a browser UI, both written in Salivo and served from one origin.

**A compiler written in Salivo.** It builds itself, and the result is verified bit for bit on Windows and Linux, so what you install is what was tested.

**Complete tooling from day one.** `sf` (build, run, check), `spm` (packages, workspaces, tasks), a formatter, a linter, a documentation generator, a language server and a VS Code extension.

---

## What it looks like

```salivo
module main;

><salivo.std.core::{Result, ok, err};
><salivo.std.collections::{Vec, vecNew, push, veclen, get};

pub struct Item { name: string, price: int }

func parsePrice(text: string) -> Result<int, string> {
    if (len(text) == 0) { return err<int, string>("empty price"); }
    return ok<int, string>(text:int);
}

func total(items: Vec<Item>) -> int {
    let mut sum = 0;
    for (let mut i = 0; i < veclen<Item>(items); i = i + 1) {
        sum = sum + get<Item>(items, i).price;
    }
    return sum;
}

func run() -> Result<int, string> {
    let mut cart = vecNew<Item>();
    cart = push<Item>(cart, Item { name: "tea", price: parsePrice("12")? });
    cart = push<Item>(cart, Item { name: "cake", price: parsePrice("30")? });
    return ok<int, string>(total(cart));
}

pub func main() -> int {
    let r = run();
    if (r.is_ok) { outln($"Total: {r.value}"); } else { outln("error: " + r.error); }
    return 0;
}
```

No framework to import, no build file, no `free`. One file, one command: `sf run cart.sal`.

---

## Latest release: 1.2.33

**This release fixes memory faults and wrong results of 1.2.32. Please update.**

- **Memory faults fixed:** a vector, map or struct could be destroyed while the program still used it, for example after `b = a;`, after a second name in a block, or when a field was given to a variable of the same name. Several leaks are closed, too.
- **A `StrSlice` could show a text that was already destroyed.** Such programs work now or are refused with the line.
- **Functions passed as values** (`filterVec`, `countVec`, `spawnwith`, ...) gave wrong results for `bool`, `byte`, `char` and `float`.
- **Mistakes that were built and ran wrong are errors now, with the line:** statements outside a function, a missing comma or bracket, a `match` that leaves out a case, a value of another type for a parameter, a field, a global or a container, `==` on structs (it compared addresses), and a variable read after its block or before it has a value.
- **A program that was wrong without a message may be refused now.** The message says what to change.
- **Conversions:** `x:int`, `x:float` and `x:str` work for numbers, chars, enum values and texts. Some of them crashed.
- **Library:** `regex`, `toml`, `ini`, `base64`, dates and some functions of `math` give correct results in cases where they did not. TOML is read strictly as version 1.0.
- **`salivofmt` and Format Document could delete code.** The formatter is new: it keeps every word and comment.
- **`salivolint`, `salivodoc` and the editor** accept all valid programs.
- **Linux and macOS:** writing to a connection that the other side has closed no longer ends the program without a message.
- **Windows:** `sf` finds its compiler when it is started from `cmd.exe` or from another program.
- **Licensing:** from 1.1.29 the compiler and tools are under FSL-1.1-ALv2 (each release becomes Apache-2.0 two years after it is published) and the standard library compiled into your programs is Apache-2.0. Programs you build with Salivo carry no Salivo license terms. See [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md).

All releases: [github.com/Serion89/Salivo/releases](https://github.com/Serion89/Salivo/releases)

---

## Kiln: our own compiler backend (in development)

Today Salivo hands its final code generation to LLVM. We are building **Kiln**, a code generator and linker written entirely in Salivo, with the goal of making it the default backend once it is finished. LLVM stays fully supported as an option (`--backend llvm`), and you can already try Kiln on your own programs.

**Why build it.** A compiler that owns every step from source to machine code can do things a general-purpose backend cannot: skip LLVM's compile time, and prove facts about the finished executable instead of hoping.

**What Kiln already does:**
- **Own code generator and own linker.** No LLVM code generation and no external linker. Windows x64 (PE), Linux x86-64 and Linux arm64 (ELF) and macOS arm64 (Mach-O), including building Linux executables from Windows.
- **Faster builds for small programs.** Two of our benchmark programs built in 0.19 s and 0.21 s with Kiln, against about 0.3 s with LLVM. On a large program the two are close: in our last side-by-side run the Salivo compiler built itself in 10.5 s with Kiln and 9.6 s with LLVM, with a lower memory peak on Kiln (2.9 GB against 3.7 GB).
- **On par with LLVM on average, not on every program.** Over the 41 programs of our 50-program suite that run long enough to time, Kiln's code takes 0.966x the time of LLVM's (geometric mean, 2026-11-06, 9 runs, pinned to one core). 10 of them are more than 3% slower on Kiln; the worst is 1.22x.
- **Tested against LLVM.** A fuzzer ran 100,000 generated programs through both backends and found no differences, and the compiler self-hosts on Kiln.
- **Build-time capability checks.** Tell the compiler what a program must never do and it proves it, naming the exact call chain if it fails:

```
sf build app.sal --deny net,process
```

```
denied capability 'net': inet_pton (WS2_32.dll),
reached via main -> salivo_aio_tcp_listen -> (static) -> inet_pton
```

`sf build app.sal --caps app.caps` writes the full list of what a program can touch, dependencies and runtime included.

- **Certified budgets.** `--budget FILE` writes the Ledger certificate (proven stack and heap budgets, machine-code safety check) and embeds it in the executable. `--certify` checks Kiln's machine code (frames, jumps, stack bound). `--sla N` fails the build unless Kiln proves `main` runs at most N instructions (instructions in C code are not counted).

**What it will allow.** Faster builds everywhere, and a default toolchain that owns every step from source to executable, with LLVM still there when you want it.

**Try it** (opt-in, Windows x64 is the most complete):

```
SALIVO_BACKEND=kiln sf run hello.sal
```

Kiln is opt-in and not the default. Expect rough edges; the default LLVM backend is the safer choice.

---

## Performance

Measured on 2026-11-09 on a Windows 11 laptop (Ryzen 7 7840HS, 8 cores, 16 threads), with a compiler built before 1.2.31. Every program runs 21 times; the table shows the median of the last 20, timed inside the program around the kernel. All languages run the same algorithm, except where the notes say otherwise, and must print the same result.

Times are in milliseconds, lower is better. **Bold** is the fastest and anything within 3% of it.

| Benchmark | Salivo (LLVM) | Salivo (Kiln) | C (Clang 16) | Rust 1.93 | Zig 0.13 | Go 1.22 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Integer arithmetic, 10M iterations [1] | 1.60 | **0.00** | 1.61 | 3.39 | 1.58 | 6.84 |
| Floating point, 5M doubles | 10.38 | 10.65 | 10.42 | 10.57 | **10.20** | **10.02** |
| Quicksort, 200k integers | **9.66** | **9.87** | **9.86** | 10.00 | 11.21 | 10.04 |
| Matrix multiply, 512x512 | **10.20** | 11.66 | 10.57 | 10.78 | 10.70 | 44.16 |
| Hash table, 500k inserts and lookups | **9.66** | **9.58** | 15.79 | 12.96 | 10.46 | 18.49 |
| String building, 100k items | 0.67 | **0.59** | **0.61** | 0.73 | 0.98 | 1.58 |
| RLE compression, 1 MB | 4.25 | **1.87** | 4.29 | 2.23 | 2.21 | 4.23 |
| Image box blur, 1024x1024 | **0.10** | **0.10** | 0.18 | 0.17 | 0.11 | 5.79 |
| JSON-style byte scan | 0.30 | 0.30 | 0.36 | **0.23** | 0.29 | 0.59 |
| File write and read, 10 MB | 16.76 | 16.71 | **15.27** | 16.54 | 16.79 | 18.69 |
| SHA-256, 50k rounds [2] | 4.83 | 5.29 | 11.17 | 11.41 | **3.14** | 6.89 |
| Memory allocation, 500k cycles [3] | **2.52** | **2.49** | 12.48 | 13.13 | 13.01 | 24.55 |
| Spawn and join 1,000 tasks [4] | **0.17** | **0.18** | 27.57 | 33.32 | 68.84 | 1.67 |
| Channels, 200k messages [5] | 3.77 | 3.81 | - | **2.87** | - | 6.82 |

1. Kiln replaces this loop with a formula at compile time, so 0.00 ms means the loop is gone, not that it ran faster.
2. Compares libraries more than compilers: C and Rust use a portable hand-written version; Go, Zig and Salivo use their own library or runtime, which may use the CPU's SHA instructions.
3. Compares allocators: each language uses its default one.
4. Not the same kind of task. Salivo's are cooperative and run on the calling thread, Go's are goroutines, and C, Rust and Zig start OS threads. This measures the cost of spawning, not parallel speed.
5. C and Zig have no channel in their standard library.

**What this shows.** On sorting, floating point and matrix multiply, Salivo with LLVM is about as fast as C, because both use the same optimizer. The large gaps come from the allocator, the task runtime and the SHA-256 code. Salivo is not the fastest at floating point, SHA-256, channels, byte scanning or file I/O.

**What it does not show.** These are small programs on one machine; real programs mix these costs differently. Differences under about 5% are within run-to-run noise. The first run of a new executable is often slower with Kiln than with LLVM on Windows.

**Executable size:** Salivo 18-26 KB, C 138-151 KB, Rust 154-226 KB, Zig 166-390 KB, Go 1630-1787 KB. This is not a like-for-like comparison: Salivo links the C runtime dynamically, C links it statically, and Go includes its own runtime.

**Run benchmarks yourself:** the compiler repository has a separate set of programs and a runner that compares Kiln, LLVM and C: [salivo-compiler/benchmarks](https://github.com/Serion89/salivo-compiler/tree/main/benchmarks).

---

## Install

**One line** (downloads the latest release and checks its SHA-256 before installing):

```
# Windows (PowerShell)
irm https://raw.githubusercontent.com/Serion89/Salivo/main/get.ps1 | iex

# Linux and macOS (Apple Silicon)
curl -fsSL https://raw.githubusercontent.com/Serion89/Salivo/main/get.sh | sh
```

Or download the installer for your system from the [latest release](https://github.com/Serion89/Salivo/releases/latest).

| System | Installer | How |
| :--- | :--- | :--- |
| **Windows 10/11 x64** | [`salivo-1.2.33-windows-x64-setup.exe`](https://github.com/Serion89/Salivo/releases/download/v1.2.33/salivo-1.2.33-windows-x64-setup.exe) | Double-click. Installs for your user (no admin rights), adds `sf` to PATH, installs the VS Code extension and the `.sal` icon, then tests itself. |
| **Ubuntu / Debian x64** | [`salivo_1.2.33_amd64.deb`](https://github.com/Serion89/Salivo/releases/download/v1.2.33/salivo_1.2.33_amd64.deb) | `sudo apt install ./salivo_1.2.33_amd64.deb` |
| **Fedora / RHEL x64** | [`salivo-1.2.33-1.x86_64.rpm`](https://github.com/Serion89/Salivo/releases/download/v1.2.33/salivo-1.2.33-1.x86_64.rpm) | `sudo dnf install ./salivo-1.2.33-1.x86_64.rpm` |
| **Any Linux x64** | [`salivo-sdk-1.2.33-linux-x64.tar.gz`](https://github.com/Serion89/Salivo/releases/download/v1.2.33/salivo-sdk-1.2.33-linux-x64.tar.gz) | `tar xzf salivo-sdk-1.2.33-linux-x64.tar.gz && sh salivo-sdk-1.2.33-linux-x64/install.sh` (installs into `~/.salivo`) |
| **Ubuntu / Debian arm64** | [`salivo_1.2.33_arm64.deb`](https://github.com/Serion89/Salivo/releases/download/v1.2.33/salivo_1.2.33_arm64.deb) | `sudo apt install ./salivo_1.2.33_arm64.deb` |
| **Fedora / RHEL arm64** | [`salivo-1.2.33-1.aarch64.rpm`](https://github.com/Serion89/Salivo/releases/download/v1.2.33/salivo-1.2.33-1.aarch64.rpm) | `sudo dnf install ./salivo-1.2.33-1.aarch64.rpm` |
| **Any Linux arm64** | [`salivo-sdk-1.2.33-linux-arm64.tar.gz`](https://github.com/Serion89/Salivo/releases/download/v1.2.33/salivo-sdk-1.2.33-linux-arm64.tar.gz) | `tar xzf salivo-sdk-1.2.33-linux-arm64.tar.gz && sh salivo-sdk-1.2.33-linux-arm64/install.sh` (installs into `~/.salivo`) |
| **macOS Apple Silicon** | [`salivo-sdk-1.2.33-macos-arm64.tar.gz`](https://github.com/Serion89/Salivo/releases/download/v1.2.33/salivo-sdk-1.2.33-macos-arm64.tar.gz) | `tar xzf salivo-sdk-1.2.33-macos-arm64.tar.gz && sh salivo-sdk-1.2.33-macos-arm64/install.sh` (installs into `~/.salivo`; needs Xcode command line tools for clang) |

Then open a new terminal and run `sf run hello.sal`.

**Prerequisites.** Salivo links programs with clang.

- **Windows:** setup detects LLVM (clang) and the Visual Studio C++ build tools and offers to install them with `winget`. Windows may show "Windows protected your PC" because the installer is not code-signed yet: click **More info > Run anyway**.
- **Linux:** the `.deb` and `.rpm` pull in clang automatically (lld is recommended for WebAssembly builds). For the tarball, install clang 14 or newer first: `sudo apt install clang lld` or `sudo dnf install clang lld`.

**VS Code / Antigravity:** the Windows setup installs the extension into VS Code, Antigravity IDE and Antigravity (whichever are installed). On Linux, the packages ship it in `/opt/salivo/vscode`: `code --install-extension /opt/salivo/vscode/salivo-1.2.33.vsix` (use `antigravity-ide` or `antigravity` instead of `code` for Antigravity).

**Verify the download:** compare it with `SHA256SUMS.txt` from the release (`sha256sum -c SHA256SUMS.txt`, or `Get-FileHash` on Windows).

---

## Your first program

Save as `hello.sal`:

```salivo
module hello;

><salivo.std.core::{outln};

func main() -> int {
    let name = "  salivo  ";
    let stage = 3;
    outln($"Hello from {name:trim:upper}, stage {stage}!");
    return 0;
}
```

Run it:

```bash
sf run hello.sal
```

```
Hello from SALIVO, stage 3!
```

In VS Code, press **Ctrl+F5** to run; an unchanged program starts from the run cache.

---

## Game Engine & Desktop

Salivo includes native, hardware-accelerated 2D and 3D game engine modules in the standard library (`salivo.std.game`, `salivo.std.desktop`, `salivo.std.audio`, `salivo.std.physics2d`):

```salivo
module main;

><salivo.std.desktop::{rgba, KeyLeft, KeyRight};
><salivo.std.game::{
    gameNew, gameOk, gameFrame, gameDelta, gameBegin, gameEnd, gameShutdown,
    keyHeld, drawSprite
};

pub func main() -> int {
    let g = gameNew("Salivo Game Demo", 640, 480);
    if (!gameOk(g)) { return 1; }

    let mut playerX = 320;

    while (gameFrame(g)) {
        let dt = gameDelta(g);
        let speed = 300 * dt / 1000000;

        if (keyHeld(g, KeyLeft))  { playerX = playerX - speed; }
        if (keyHeld(g, KeyRight)) { playerX = playerX + speed; }

        gameBegin(g, rgba(18, 18, 28, 255));
        drawSprite(g, playerX, 420, 64, 16, 0, rgba(80, 200, 255, 255), 0);
        gameEnd(g);
    }

    gameShutdown(g);
    return 0;
}
```

Build a game into a standalone native executable:
```bash
sf build game.sal
.\build\game.exe
```

---

## Language tour

### Structs and deterministic cleanup (`Drop`)

Implement `Drop` and cleanup code executes deterministically when a value leaves scope:

```salivo
module shapes;

><salivo.std.core::{outln, Drop};

pub struct Connection {
    int id;
}

impl Drop for Connection {
    func drop(self) {
        outln($"closing connection {self.id}");
    }
}

func serve() -> int {
    let conn = Connection { id: 7 };
    outln($"serving on connection {conn.id}");
    return 0; // conn is dropped here
}

func main() -> int {
    serve();
    outln("done");
    return 0;
}
```

### Error handling with Result

Functions that can fail return `Result<T, E>`:

```salivo
module errors;

><salivo.std.core::{outln, Result, ok, err};

func parseAge(age: int) -> Result<int, string> {
    if (age < 0) {
        return err<int, string>("age cannot be negative");
    }
    return ok<int, string>(age);
}

func main() -> int {
    let r = parseAge(25);
    if (r.is_ok) {
        outln($"valid age: {r.value}");
    } else {
        outln($"rejected: {r.error}");
    }
    return 0;
}
```

### Syntax at a glance

| Feature | Example |
| :--- | :--- |
| Import | `><salivo.std.fs::{pathJoin, pathExists};` |
| Bindings | `let name = "x";`, `let mut n = 0;`, `const MAX = 8192;`, `global let PORT = 8080;` |
| Loops | `while (cond) { ... }`, `for (let mut i = 0; i < 10; i = i + 1) { ... }` |
| Interpolation | `$"User: {name:trim:upper}, id {id}"` |
| Modifiers | `:int`, `:float`, `:str`, `:trim`, `:upper`, `:lower`, `:len` |
| Types | `int`, `float`, `bool`, `string`, `Vec<T>`, `HashMap<K, V>`, `Option<T>`, `Result<T, E>` |
| Naming | types in PascalCase; functions and fields in camelCase or snake_case |

---

## Standard library

| Module | Highlights |
| :--- | :--- |
| `salivo.std.core` | `outln`, `out`, `panic`, `assert`, `assertEq`, `Option`, `Result`, `Drop` |
| `salivo.std.desktop` | Win32 native windowing, hardware OpenGL context, VSync, mouse/keyboard events |
| `salivo.std.game` | High-precision game loop, 2D sprites, 3D meshes, GLSL shaders, camera |
| `salivo.std.audio` | Multi-channel sound effects and music playback |
| `salivo.std.physics2d` | 2D rigidbodies, AABB/circle collisions, raycasts, gravity, restitution |
| `salivo.std.tilemap` | Grid tilemap rendering with camera frustum culling |
| `salivo.std.gui` | Immediate-mode UI widgets (buttons, progress bars, panels) |
| `salivo.std.web` | HTTP/1.1 & HTTP/2 server, routing, `serveStatic`, JSON |
| `salivo.std.db` | Database connection pooling, SQLite, MySQL, PostgreSQL |
| `salivo.std.mongo` | MongoDB client (without TLS) |
| `salivo.std.json` / `salivo.std.csv` / `salivo.std.toml` | Read and write JSON and CSV, read TOML 1.0 |
| `salivo.std.regex` / `salivo.std.text` | Regular expressions in linear time, splitting, joining and searching text |
| `salivo.std.sys` | System telemetry, processes, performance counters, hardware facts, text store |
| `salivo.std.ui` | Fine-grained reactive UI signals, effects, templates (WASM browser) |
| `salivo.std.browser` | Browser DOM manipulation and JavaScript FFI |
| `salivo.std.collections` | `Vec`, `HashMap`, `HashSet`, `Deque`, heaps, B-trees |
| `salivo.std.strings` | `String`, slices, `startsWith`, `endsWith`, `padStart`, `pushStr` |
| `salivo.std.runtime` | Async runtime: tasks, channels, timers, cancellation, TCP, UDP, files |
| `salivo.std.fs` / `salivo.std.io` | Files, directories, paths, console I/O |
| `salivo.std.net` | Sockets, addresses, IPv4/IPv6, name resolution |
| `salivo.std.sync` | Mutexes, read-write locks, atomics, channels |
| `salivo.std.time` | Clocks, durations, sleep, formatting |
| `salivo.std.crypto` | SHA-256, SHA-512, BLAKE3, AES, HMAC-SHA256 |
| `salivo.std.mem` | Allocations, raw memory access, `sizeof`, `alignof` |

---

## Tooling

### sf (compiler driver)

```bash
sf run main.sal                     # build and run
sf build main.sal                   # build standalone native executable
sf check main.sal                   # type-check without generating code
sf build -O 3 main.sal              # optimization level 0 to 3 (default 2)
sf build . --target wasm32          # build WebAssembly module
sf build --backend kiln main.sal    # use Kiln instead of LLVM
sf build -g main.sal                # with source lines for debuggers
sf run --trace-ownership main.sal   # show where values are made, moved, copied and destroyed
sf version
```

### spm (package manager)

```bash
spm new my_app                          # create a standard binary package
spm new my_app --lib                    # create a library package
spm new my_app --template fullstack     # create fullstack web app (backend/ + frontend/)
spm new my_app --template web           # create web server
spm new my_app --template game          # create desktop game
spm build                               # build the package or workspace
spm run                                 # build and run its binary
spm run <script>                        # execute a script from salivo.toml [scripts]
spm test                                # run unit and integration tests
```

### Code quality

```bash
salivofmt --write src/     # format in place (--check for CI, --diff to preview)
salivolint src/            # static analysis
salivodoc src/             # generate documentation
```

### VS Code & Antigravity IDE Extension

Installed automatically by the Windows setup (on Linux: `code --install-extension /opt/salivo/vscode/salivo-1.2.33.vsix`):
- Full syntax highlighting for `><`, `Drop`, and standard library APIs.
- Embedded `salivo-lsp` language server for real-time error checking and hovers.
- Instant shortcuts: **Ctrl+F5** warm execution, **Ctrl+Shift+B** build, **Ctrl+Shift+K** check, **Shift+Alt+F** format.
- Snippets for `main`, `func`, `struct`, `impl`, `drop`, `match`, `webrouter`, `sqlite`, and game loops.

---

## How compilation works

`sf` parses and type-checks every program with its own front end, ensuring uniform diagnostics. The self-hosted Stage 3 compiler lowers the program through HIR, MIR and SSA, executes ownership analysis and the optimization pipeline (SCCP constant propagation, GVN value numbering, and LICM loop motion), and emits LLVM IR, which clang compiles and links against the Salivo runtime.

Each program is compiled as a whole: functions are inlined across user code and the runtime, and unused code is eliminated before code generation. That keeps executables small.

---

## Platform support

| Platform | Status |
| :--- | :--- |
| Windows 10/11 x64 | Supported: setup `.exe`, VS Code extension, file icons. |
| Ubuntu 22.04+ / Debian 12+ x64 | Supported: `.deb` package. |
| Fedora 39+ / RHEL 9+ x64 | Supported: `.rpm` package. |
| Other Linux x64 (glibc 2.35+) | Supported: `.tar.gz` with `install.sh`. |
| Web / WebAssembly (wasm32) | Supported via `sf build --target wasm32` with DOM and reactive UI support. |
| Linux arm64 (glibc 2.35+) | Supported: `.deb` and `.rpm` packages and `.tar.gz` with `install.sh`. |
| macOS Apple Silicon | Supported: `.tar.gz` with `install.sh`, LLVM and Kiln backends. Intel Macs: not supported. |

---

## Troubleshooting

- **"sf is not recognized" / "command not found"**: open a new terminal after installing (PATH changes apply to new windows).
- **`.sal` files lost the Salivo icon (Windows)**: run the setup again.
- **PowerShell syntax with a quoted path**: prepend `&`: `& "C:\Users\you\.salivo\bin\sf.exe" run file.sal`.
- **Linker errors**: make sure clang is installed (and on Windows the Visual Studio C++ build tools).
- **Uninstall**: Windows: *Settings > Apps > Salivo > Uninstall*. Ubuntu/Debian: `sudo apt remove salivo`. Fedora: `sudo dnf remove salivo`. Tarball: `sh ~/.salivo/uninstall.sh`.

---

## Repository structure

```
Salivo/
|-- packaging/     WinGet manifest
|-- get.ps1        one-line Windows installer
|-- get.sh         one-line Linux and macOS installer
|-- assets/        logo
|-- README.md
|-- TRADEMARK.md
|-- THIRD_PARTY_NOTICES.txt
`-- LICENSE
```

The installers contain the compiled toolchain, the standard library and prebuilt runtime libraries. The compiler source is published separately (see below).

---

## Compiler source

The compiler and Kiln source is on GitHub: **[github.com/Serion89/salivo-compiler](https://github.com/Serion89/salivo-compiler)**. It is source available under the Functional Source License (FSL-1.1-ALv2): free to read, use, modify and use commercially, except for offering a competing product or hosted service. Each release becomes open source under Apache-2.0 two years after it ships. FSL itself is not an OSI open-source license.

The standard library (`std/`) and the runtime are under Apache-2.0, so programs built with Salivo carry no license terms from it.

---

## Licensing and Usage Policy

- The compiler, Kiln, the tools and the SDK scripts are under the **Functional Source License 1.1 with an Apache 2.0 future license** (FSL-1.1-ALv2, see [LICENSE](LICENSE)). You may use, read, modify and redistribute them for any purpose except building a competing commercial product or service from them. Two years after a release is published, that release becomes Apache-2.0.
- The standard library (`std/`, including `std/runtime/`), which is compiled into your programs, is under **Apache-2.0**.
- **Your software belongs to you.** Programs, games, web services and libraries you write and compile with Salivo carry no Salivo license terms; license and sell them as you like.
- Versions up to 1.0.29 were released under the Business Source License 1.1 and keep those terms.

### Cloud and hosted use

- **Can I deploy web servers, APIs or products I built in Salivo to the cloud?** Yes, on any infrastructure.
- **Can a provider offer the Salivo compiler or toolchain as a hosted service, or resell it as a competing product?** Not under the FSL: that needs a commercial license (for each release, until it becomes Apache-2.0).

### Commercial license and support

A commercial license is available for what the FSL does not allow and for companies that want a warranty, support or indemnity. Open an issue titled "Commercial license" or write through the profile at [github.com/Serion89](https://github.com/Serion89).

### Trademark Notice

"Salivo", the Salivo logo, and the names of its tools are trademarks of the Licensor. Forks and modified builds must use a different name. See [TRADEMARK.md](TRADEMARK.md).

---

## Maintainers

<table>
  <tr>
    <td width="90" align="center" valign="middle">
      <a href="https://github.com/Serion89">
        <img src="https://avatars.githubusercontent.com/u/205588838?v=4" width="80" height="80" style="border-radius: 50%;" alt="Sahil Bhatt" />
      </a>
    </td>
    <td valign="middle">
      <h3>Sahil Bhatt</h3>
      <p>Software Developer &bull; Compiler &amp; Systems Engineer &bull; AI</p>
      <p>
        <a href="https://github.com/Serion89">
          <img src="https://img.shields.io/badge/GitHub-Serion89-181717?style=flat-square&logo=github" alt="GitHub Profile" />
        </a>
        &nbsp;
        <a href="https://github.com/Serion89">
          <img src="https://img.shields.io/github/followers/Serion89?label=Followers&style=flat-square&logo=github&color=24292e" alt="Followers" />
        </a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="90" align="center" valign="middle">
      <a href="https://github.com/Ciel-441">
        <img src="https://avatars.githubusercontent.com/u/327354846?v=4" width="80" height="80" style="border-radius: 50%;" alt="Ciel-441" />
      </a>
    </td>
    <td valign="middle">
      <h3>Ciel-441</h3>
      <p>Core maintainer of Salivo and Kiln &bull; Edge cases, bug finding and triage</p>
      <p>
        <a href="https://github.com/Ciel-441">
          <img src="https://img.shields.io/badge/GitHub-Ciel--441-181717?style=flat-square&logo=github" alt="GitHub Profile" />
        </a>
      </p>
    </td>
  </tr>
</table>

See [MAINTAINERS.md](MAINTAINERS.md).
