# FAQ and Troubleshooting

---

## Frequently Asked Questions

**Is OpenCode free?**
OpenCode is open source. Model usage may cost money, depending on the provider you connect. See
[Products](08-opencode-products.md).

**How do I install it?**

```bash
npm install -g @opencode/cli
```

Other methods are listed in the [official docs](https://opencode.ai/docs/).

**How do I check the version?**

```bash
opencode --version
```

**Where is the config file?**
Global: `~/.config/opencode/opencode.json`. Project: `opencode.json` at the project root or inside
`.opencode/`. JSONC (`.jsonc`) also works.

**How do I add an API key?**
Run `/connect` in OpenCode. To read a key from an environment variable in config:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "anthropic": {
      "settings": { "apiKey": "{env:ANTHROPIC_API_KEY}" }
    }
  }
}
```

Don't commit API keys to a repository.

**How do I change the model?**
Run `/models`, or set a default in the `provider/model` format:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-5-5"
}
```

**How do I add MCP servers?**
See the [MCP Servers Guide](10-mcp-servers.md).

---

## Troubleshooting

OpenCode runs a background service that owns sessions, plugins and permissions. Check it first.

```bash
opencode service status
```

```bash
opencode service restart
```

### Logs

Logs are written to `~/.local/share/opencode/log/opencode.log`. To list OpenCode's folders:

```bash
opencode debug paths
```

### Common problems

| Problem | What to do |
| :--- | :--- |
| `opencode` not found | Add your npm global bin directory to `PATH` |
| `opencode` still runs version 1 | Run `npm uninstall -g opencode-ai`, then install `@opencode/cli` |
| `Illegal instruction` or `SIGILL` | Your CPU lacks required instructions. See the system requirements |
| Model not available | Check `/connect`, then pick from `/models` |
| Config change has no effect | Check for warnings in the log, then restart the service |
| MCP server not working | Run `opencode mcp list` and `/mcps` |
| Plugin from version 1 fails | Version 1 plugins don't run in version 2 |

---

## Getting Help

- [Docs](https://opencode.ai/docs/)
- [Troubleshooting](https://opencode.ai/docs/troubleshooting/)
- [Discord](https://opencode.ai/discord)
- [GitHub Issues](https://github.com/anomalyco/opencode/issues)

When you report a problem, include the output of `opencode --version` and
`opencode service status`. Remove API keys and file contents from any logs you share.

---

## Related Sections

- [Command Reference](00-command-reference.md)
- [Getting Started](02-getting-started.md)
- [AI Models Guide](11-ai-models.md)
- [MCP Servers Guide](10-mcp-servers.md)
