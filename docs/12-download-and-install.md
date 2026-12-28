# Download and Install

## What is OpenCode?

OpenCode is an open source coding agent. It comes as a terminal app (CLI), a desktop app and a web
interface. You can use it with models from many providers.

- Website: [opencode.ai](https://opencode.ai)
- Source code: [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode)
- Official docs: [opencode.ai/docs](https://opencode.ai/docs/)

## Which one do I need?

| You want | Get |
| :--- | :--- |
| To work in a terminal, as with Claude Code | The CLI |
| A graphical app | OpenCode Desktop |
| A browser | Install the CLI, then run `opencode pair` |

## CLI

| Method | Command |
| :--- | :--- |
| npm (Windows, macOS, Linux) | `npm install -g @opencode/cli` |
| Install script (macOS, Linux) | `curl -fsSL https://opencode.ai/v2/install \| bash` |
| Homebrew | `brew install anomalyco/tap/opencode-v2` |
| Bun | `bun install -g --trust @opencode/cli` |
| pnpm | `pnpm add -g --allow-build=@opencode/cli @opencode/cli` |
| Arch (AUR) | `paru -S opencode-beta` |

Standalone CLI downloads:

| System | Download |
| :--- | :--- |
| Windows | [x64](https://opencode.ai/update/api/latest/cli/opencode/opencode-windows-x64.zip), [ARM64](https://opencode.ai/update/api/latest/cli/opencode/opencode-windows-arm64.zip) |
| macOS | [Apple silicon](https://opencode.ai/update/api/latest/cli/opencode/opencode-darwin-arm64.zip), [Intel](https://opencode.ai/update/api/latest/cli/opencode/opencode-darwin-x64.zip) |
| Linux | [x64](https://opencode.ai/update/api/latest/cli/opencode/opencode-linux-x64.tar.gz), [ARM64](https://opencode.ai/update/api/latest/cli/opencode/opencode-linux-arm64.tar.gz) |

## OpenCode Desktop

| System | Download |
| :--- | :--- |
| Windows | [x64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-win-x64.exe), [ARM64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-win-arm64.exe) |
| macOS | [Apple silicon](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-mac-arm64.dmg), [Intel](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-mac-x64.dmg) |
| Linux (.deb) | [x64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-amd64.deb), [ARM64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-arm64.deb) |
| Linux (.rpm) | [x64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-x86_64.rpm), [ARM64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-aarch64.rpm) |
| Linux (AppImage) | [x64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-x86_64.AppImage), [ARM64](https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-linux-arm64.AppImage) |

## Requirements

OpenCode runs on macOS, Linux and Windows, on ARM64 and x64. On x64 the CPU needs SSE4.2 and
POPCNT, and Intel Macs also need AVX.

Next: [Getting Started](02-getting-started.md).
