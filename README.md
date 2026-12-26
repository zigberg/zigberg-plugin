# ZigBerg

[![JetBrains Marketplace](https://img.shields.io/jetbrains/plugin/v/37761-zigberg.svg?label=JetBrains%20Marketplace)](https://plugins.jetbrains.com/plugin/37761-zigberg)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/37761-zigberg.svg)](https://plugins.jetbrains.com/plugin/37761-zigberg)
[![IDE Compatibility](https://img.shields.io/badge/JetBrains%20IDE-2026.2%2B-000000?logo=jetbrains)](https://plugins.jetbrains.com/plugin/37761-zigberg)

**First-class Zig and ZON support for JetBrains IDEs (`2026.2+`) — native LSP with zero extra plugins, structured `zig test` UI, `build.zig` integration, and Zig-aware LLDB/GDB debugging.**

This repository hosts public documentation, issue tracking, and community feedback for ZigBerg.

> [!NOTE]
> **Public Preview & Early-Adopter Program**  
> ZigBerg is **free while in Public Preview**. A commercial license (with a 30-day free trial) is planned for General Availability — we will give ample advance notice before any transition.  
> **Early feedback contributors** who test ZigBerg on real Zig projects and share bug reports, edge cases, or workflow suggestions will receive an **early-adopter discount** when the stable release launches.

---

## Why ZigBerg?

- **Zero Extra Plugins (No LSP4IJ)**: Built directly on the open-source JetBrains `2026.2+` native LSP Client API and [getzig/zls](https://github.com/getzig/zls) — install one plugin and start coding.
- **Debugging That Understands Zig**: Inspect Zig slices, optionals, tagged unions, error unions, `std.ArrayList`, `std.MultiArrayList`, and `std.HashMap` / `std.ArrayHashMap` cleanly in CLion — and evaluate Zig expressions (`p.*`, `p.*.field`, `opt.?`, `and`/`or`) directly in LLDB/GDB watches.
- **Native JetBrains Workflow**: Run `pub fn main` and `test "..."` from editor gutters, browse and run `build.zig` steps from a dedicated tool window, view structured test results, and jump straight to compiler or panic locations.
- **Instant Editing, Even Offline**: Fast JFlex-backed syntax highlighting, folding, smart indent/dedent, brace/quote pairing, and `zig fmt` work smoothly even before ZLS finishes initializing.

---

## Features

### Editing & Native LSP
- Powered by JetBrains `2026.2+` native LSP integration with [ZLS](https://github.com/getzig/zls): code completion, go-to-declaration, find usages, semantic highlighting, inlay hints, hover documentation, build-on-save diagnostics, crash recovery, and status bar controls.
- Full `.zig` and `.zon` file types, offline syntax highlighting, customizable color settings, code folding, extend selection, structure view with Zig-specific symbol icons, and `zig fmt` formatting.

### Native Debugging (CLion & Compatible IDEs)
- Optional LLDB/GDB integration via JetBrains Native Debugging Support (gracefully disabled in IDEs without native debugging).
- **Custom Zig Value Renderers**:
  - Byte slices (`[]u8` / `[]const u8`), generic slices (`[]T`), and C-string pointers (with uninitialized stack memory safety guards)
  - Optionals (`?T`), tagged unions, and error unions (`E!T`)
  - Standard library containers: `std.ArrayList`, `std.MultiArrayList`, `std.HashMap`, and `std.ArrayHashMap`
- **Zig Expression Translation**: Write Zig postfix and boolean syntax (`p.*`, `p.*.field`, `opt.?`, `@"escaped"`, `and`, `or`) directly in debugger watches and evaluation dialogs.

### Build, Run & Test
- **`build.zig` Tool Window**: Lists available build steps (`zig build -l`) for one-click run and debug.
- **Gutter Runners & Run Configurations**: Run or debug `pub fn main`, individual `test "..."` blocks, and `zig run` / `zig test` / `zig build` targets directly from the editor.
- **Structured Test Runner UI**: Native pass/fail/duration test tree with versioned runners for **Zig 0.14 – 0.16+** and clickable failure/panic source links.
- **Project Wizard**: Create new Zig projects with `zig init` directly from the IDE.

### Toolchains & Libraries
- Auto-detects `zig`, `zls`, and optional `rig` across `PATH` and common version/package managers (mise, zvm, zigup, asdf, Homebrew, Nix, Scoop, WinGet, and more) with version compatibility checks.
- Automatically mounts the Zig standard library (`std`) and local `build.zig.zon` dependencies under **External Libraries** for read-only navigation and inspection.

---

## Requirements

- **JetBrains IDE `2026.2` – `2026.3`** (CLion, IntelliJ IDEA, RustRover, GoLand, etc.)
  - *Native LLDB/GDB debugging requires an IDE with JetBrains Native Debugging Support, such as CLion.*
- **Local `zig` and `zls` installation** (auto-detected on startup, or configured under **Settings | Languages & Frameworks | Zig**).

---

## Installation

1. **[Install ZigBerg from JetBrains Marketplace](https://plugins.jetbrains.com/plugin/37761-zigberg)**
2. Or inside your JetBrains IDE: open **Settings / Preferences | Plugins | Marketplace**, search for **ZigBerg**, and click **Install**.

> [!TIP]
> Avoid keeping other Zig language plugins enabled at the same time to prevent `.zig`/`.zon` file-type or LSP conflicts.

---

## Feedback, Bug Reports & Early-Adopter Access

Tried ZigBerg on a real Zig project? Your real-world edge cases directly shape the roadmap — and qualify you for an **early-adopter discount** at GA:

- **Report a Bug**: [Open a bug report](https://github.com/zigberg/zigberg-plugin/issues/new?template=bug_report.yml)
- **Request a Feature**: [Open a feature request](https://github.com/zigberg/zigberg-plugin/issues/new?template=feature_request.yml)
- **Direct Contact**: [hizigberg@gmail.com](mailto:hizigberg@gmail.com)
- **Stay Updated**: **Watch** this repository (Releases / Issues) to get notified about preview updates and the GA transition schedule.

---

## Legal

- [End User License Agreement (EULA)](./EULA.md)
- [Privacy Policy](./PRIVACY.md)

Copyright © 2026 ZigBerg. All rights reserved.
