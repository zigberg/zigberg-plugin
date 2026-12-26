# ZigBerg

[![JetBrains Marketplace](https://img.shields.io/jetbrains/plugin/v/37761-zigberg.svg?label=JetBrains%20Marketplace)](https://plugins.jetbrains.com/plugin/37761-zigberg)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/37761-zigberg.svg)](https://plugins.jetbrains.com/plugin/37761-zigberg)

**ZigBerg** adds Zig and ZON language support to JetBrains IDEs (`2026.2+`) using the built-in IntelliJ LSP client and [ZLS](https://github.com/getzig/zls) — no extra LSP plugins needed.

This repository hosts public documentation, issue tracking, and user feedback for ZigBerg.

> [!NOTE]
> **Public Preview**: ZigBerg is free while in public preview. A paid license is planned for the stable release — we'll give plenty of notice beforehand, and early feedback contributors will get an early-adopter discount.

## Highlights

- **Editing & LSP**: Completions, navigation, find usages, semantic highlighting, inlay hints, build-on-save diagnostics, structure view, and `zig fmt`.
- **Toolchains & Libraries**: Auto-detects `zig`, `zls`, and optional `rig` with version checks, and indexes `std` and `build.zig.zon` dependencies.
- **Build & Test**: `build.zig` tool window, gutter run/test actions, structured Test Runner UI (Zig 0.14–0.16+), and clickable compiler errors.
- **Native Debugging**: Optional LLDB/GDB support in compatible IDEs (such as CLion), with Zig value renderers for slices, optionals, unions, and error unions.

## Requirements

- JetBrains IDE `2026.2` – `2026.3` (IntelliJ IDEA, CLion, RustRover, GoLand, etc.)
- Local `zig` and `zls` installation (auto-detected from `PATH` and common version managers, or configured in **Settings | Languages & Frameworks | Zig**)

## Installation

- **[Install ZigBerg from JetBrains Marketplace](https://plugins.jetbrains.com/plugin/37761-zigberg)**
- Or inside your JetBrains IDE: open **Settings / Preferences | Plugins | Marketplace**, search for **ZigBerg**, and click **Install**.

> Avoid running other Zig language plugins at the same time to prevent file-type or LSP conflicts.

## Feedback & Support

Tried it on a real Zig project? Bug reports, edge cases, and rough edges are always welcome:

- **Bugs**: [Report a bug](https://github.com/zigberg/zigberg-plugin/issues/new?template=bug_report.yml)
- **Features**: [Request a feature](https://github.com/zigberg/zigberg-plugin/issues/new?template=feature_request.yml)
- **Email**: [hizigberg@gmail.com](mailto:hizigberg@gmail.com)

## Legal

- [End User License Agreement (EULA)](./EULA.md)
- [Privacy Policy](./PRIVACY.md)

Copyright © 2026 ZigBerg. All rights reserved.
