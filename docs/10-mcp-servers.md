# MCP Servers Guide

MCP (Model Context Protocol) servers connect OpenCode to external services and tools.

> An MCP server can read what you send it and, if local, runs code on your machine. Add only servers
> you trust. Their tools also take up model context.

---

## Add a Server

From your project:

```bash
opencode mcp add context7 --url https://mcp.context7.com/mcp
```

```bash
opencode mcp add everything -- npx -y @modelcontextprotocol/server-everything
```

Add `--global` to make a server available in every project. Check the connection:

```bash
opencode mcp list
```

Inside OpenCode, `/mcps` shows servers and handles sign-in.

---

## Configure in opencode.json

Servers go under `mcp.servers`. A `local` server is a command; a `remote` server is a URL.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "everything": {
        "type": "local",
        "command": ["npx", "-y", "@modelcontextprotocol/server-everything"],
        "environment": { "LOG_LEVEL": "info" }
      },
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp"
      }
    }
  }
}
```

Use `{env:NAME}` for secrets. To keep a server configured but off, add `"disabled": true`. To remove
one, delete its entry.

---

## Examples

### Context7: library documentation

Configured above. An API key is optional and goes in a `CONTEXT7_API_KEY` header.

### Sentry: errors and issues

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "sentry": { "type": "remote", "url": "https://mcp.sentry.dev/mcp" }
    }
  }
}
```

```bash
opencode mcp auth sentry
```

### GitHub: repositories, issues and pull requests

GitHub's [official server](https://github.com/github/github-mcp-server), with a personal access
token in the `GITHUB_TOKEN` environment variable:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "github": {
        "type": "remote",
        "url": "https://api.githubcopilot.com/mcp/",
        "oauth": false,
        "headers": { "Authorization": "Bearer {env:GITHUB_TOKEN}" }
      }
    }
  }
}
```

### Browser automation and debugging

[Playwright MCP](https://github.com/microsoft/playwright-mcp) and
[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "playwright": { "type": "local", "command": ["npx", "-y", "@playwright/mcp"] },
      "chrome-devtools": { "type": "local", "command": ["npx", "-y", "chrome-devtools-mcp"] }
    }
  }
}
```

### MongoDB

[MongoDB's server](https://github.com/mongodb-js/mongodb-mcp-server):

```bash
opencode mcp add mongodb -- npx -y mongodb-mcp-server
```

See its README for connection settings.

---

## Troubleshooting

| Issue | What to do |
| :--- | :--- |
| Server not starting | Run its command yourself and read the error |
| Authentication errors | Check the environment variable, or run `opencode mcp auth <name>` |
| Tools are missing | Run `opencode mcp list` and check `/mcps` |
| Slow start | Raise `mcp.timeout.startup` (milliseconds) |

The background service doesn't inherit variables from every terminal. If `{env:NAME}` is empty, see
`opencode service set env`.

Source: [MCP servers](https://opencode.ai/docs/mcp-servers/).

---

## Related Sections

- [Command Reference](00-command-reference.md)
- [Plugins Guide](09-plugins-guide.md)
- [Best Practices](06-best-practices.md)
