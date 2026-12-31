# Free Alternative for Claude Code Users: OpenCode Guide

A guide to OpenCode for new users and for people moving from Claude Code.

**Tested with OpenCode v2.6.7** (npm package `@opencode/cli`).

> **OpenCode 1 and OpenCode 2 are different packages.** This guide covers OpenCode 2. The older
> OpenCode 1 is published as `opencode-ai` and has its own [documentation](https://opencode.ai/v1/docs/).
> Both use the `opencode` command, so remove OpenCode 1 before you install OpenCode 2.
> See [Migrate from V1](https://opencode.ai/docs/migrate-v1/).

This is a community project. It is not affiliated with OpenCode or Anthropic.

## Quick Start

1. **Install OpenCode:**

    ```bash
    npm install -g @opencode/cli
    ```

2. **Start it in your project:**

    ```bash
    cd path/to/your/project
    opencode
    ```

3. **Connect a model provider.** Inside OpenCode, run `/connect`, then `/models`.

4. **Ask in plain language:**

    ```text
    Explain how authentication works in this project
    ```

For a single prompt without the interactive interface, use `opencode run`:

```bash
opencode run "Explain this repository"
```

## Table of Contents

*   [Command Reference](docs/00-command-reference.md) - CLI commands, slash commands and config
*   [Introduction to OpenCode](docs/01-introduction-to-opencode.md)
*   [Getting Started](docs/02-getting-started.md)
*   [Core Concepts](docs/03-core-concepts.md)
*   [Common Workflows](docs/04-common-workflows.md)
*   [Claude to OpenCode Migration](docs/05-claude-to-opencode-migration.md)
*   [Best Practices](docs/06-best-practices.md)
*   [FAQ and Troubleshooting](docs/07-faq-and-troubleshooting.md)
*   [OpenCode Products: Console, Go, Enterprise](docs/08-opencode-products.md)
*   [Plugins Guide](docs/09-plugins-guide.md) - Extend OpenCode
*   [MCP Servers Guide](docs/10-mcp-servers.md) - Connect to external services
*   [AI Models Guide](docs/11-ai-models.md) - Choose a model
*   [Download and Install](docs/12-download-and-install.md) - CLI and Desktop download links
*   [OpenChamber](docs/13-openchamber.md) - A graphical workspace built on OpenCode
*   [Free and Stealth Models](docs/14-free-and-stealth-models.md)

## License

[MIT](LICENSE)
