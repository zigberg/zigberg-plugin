# ZigBerg

Native Zig and ZON language support for JetBrains IDEs (`2026.2+`), with zero third-party plugin dependencies.

This repository hosts public documentation, issue tracking, and user feedback for ZigBerg.

> [!NOTE]
> **Public Preview**: ZigBerg is free during Public Preview. Commercial licensing is planned for General Availability (GA), with advance notice and early-adopter discounts for preview contributors.

## Highlights

- **Native LSP & Editing**: Powered by the IntelliJ Platform `2026.2+` LSP API and [ZLS](https://github.com/getzig/zls) for completions, navigation, find usages, semantic highlighting, inlay hints, and build-on-save diagnostics, alongside lightweight offline lexing, folding, structure view, documentation rendering, and `zig fmt`.
- **Toolchain & Dependencies**: Auto-discovers `zig`, `zls`, and optional `rig` toolchains with version compatibility checks, and indexes Zig `std` and `build.zig.zon` dependencies as External Libraries.
- **Build, Run & Test**: `build.zig` Tool Window, `zig run` / `zig test` / `zig build` configurations, `pub fn main` and `test "..."` gutter actions, structured Test Runner (Zig 0.14–0.16+), and clickable stack traces.
- **Native Debugging (Optional)**: LLDB/GDB integration in IDEs with Native Debugging Support, featuring Zig value renderers for slices, optionals, unions, and error unions.

## Requirements

- JetBrains IDE `2026.2+` (CLion, IntelliJ IDEA, RustRover, GoLand, etc.)
- Local `zig` and `zls` binaries (on `PATH` or set in **Settings | Languages & Frameworks | Zig**)

## Installation

1. Open **Settings / Preferences | Plugins | Marketplace** in your JetBrains IDE.
2. Search for **ZigBerg** (`com.highcora.zigberg`) and click **Install**.
3. Open a Zig project and verify your toolchain under **Settings | Languages & Frameworks | Zig**.

## Feedback & Support

- **Bugs**: [Report a bug](https://github.com/zigberg/zigberg-plugin/issues/new?template=bug_report.yml)
- **Features**: [Request a feature](https://github.com/zigberg/zigberg-plugin/issues/new?template=feature_request.yml)
- **Email**: [hizigberg@gmail.com](mailto:hizigberg@gmail.com)

## Legal

- [End User License Agreement (EULA)](./EULA.md)
- [Privacy Policy](./PRIVACY.md)

Copyright © 2026 ZigBerg. All rights reserved.
