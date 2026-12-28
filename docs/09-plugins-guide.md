# OpenCode Plugins Guide

Plugins add tools, hooks, integrations, commands and agents to OpenCode.

> **Plugins written for OpenCode 1 don't run in OpenCode 2.** Before installing one, check that its
> author says it supports version 2. This guide doesn't recommend specific third-party plugins.

> A plugin is code that runs on your machine. Install only plugins you trust.

---

## Manage Plugins

```bash
opencode plugin add <package>
```

```bash
opencode plugin list
```

```bash
opencode plugin check
```

```bash
opencode plugin update
```

```bash
opencode plugin remove <package>
```

`<package>` can be an npm name (optionally with a version) or a Git reference such as
`github:owner/repo`.

---

## Configure in opencode.json

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "opencode-acme-plugin@1.2.0",
    { "package": "./plugins/local", "options": { "enabled": true } }
  ]
}
```

`opencode-acme-plugin` is a placeholder name. Local plugin paths must be directories and are
resolved from the config file.

OpenCode also loads `.ts` and `.js` files from `.opencode/plugins/` and
`~/.config/opencode/plugins/`.

---

## Troubleshooting

| Issue | What to do |
| :--- | :--- |
| Plugin not loading | Run `opencode plugin list`, then check the log |
| Change not picked up | Run `opencode service restart` |
| Conflict between plugins | Disable them one at a time by adding `-<plugin id>` to `plugins` |

To write your own, see [Build plugins](https://opencode.ai/docs/build/plugins/).

Source: [Plugins](https://opencode.ai/docs/plugins/).

---

## Related Sections

- [Command Reference](00-command-reference.md)
- [MCP Servers](10-mcp-servers.md)
- [AI Models](11-ai-models.md)
