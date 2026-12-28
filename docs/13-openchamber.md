# OpenChamber

## What it is

[OpenChamber](https://github.com/openchamber/openchamber) is an open source (MIT) graphical
workspace for coding agents, built on OpenCode. A small independent team makes it. **It is not
affiliated with the OpenCode team.**

## What it adds

- Desktop, web, VS Code, iOS and Android access to the same sessions
- The same task run on several models, so you can compare the results (Multi-run)
- Session Goals that keep an agent working until it finishes, gets blocked or hits your limit
- Guided walkthroughs of large diffs
- Sessions started from GitHub issues and pull requests
- Scheduled tasks and remote access

It can also connect your local Claude Code CLI through
[Claude Agent](https://docs.openchamber.dev/integrations/#claude-code).

## Download

| Platform | How |
| :--- | :--- |
| Desktop (Windows, macOS, Linux) | [Latest release](https://github.com/openchamber/openchamber/releases/latest) |
| Windows (winget) | `winget install OpenChamber.OpenChamber` |
| macOS (Homebrew) | `brew install --cask openchamber` |
| VS Code | [Marketplace](https://marketplace.visualstudio.com/items?itemName=fedaykindev.openchamber) |
| iOS (beta) | [TestFlight](https://testflight.apple.com/join/5ek6GU1E) |
| Android | `.apk` from the [Canary release](https://github.com/openchamber/openchamber/releases/tag/canary) |

The desktop and web apps include OpenCode, so you don't install it separately. The VS Code extension
needs the OpenCode CLI installed.

## OpenChamber or OpenCode Desktop?

Start with OpenCode itself. Try OpenChamber if you want to compare models side by side, review
changes with more help, or check on work from your phone.

> Remote access lets other devices control an agent that can run commands on your computer. Use a
> strong password, and don't expose it on networks you don't trust.

Source: [OpenChamber README](https://github.com/openchamber/openchamber#readme), read in December
2026. This guide has not tested OpenChamber.
