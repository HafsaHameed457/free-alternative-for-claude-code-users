# OpenCode Command Reference

Checked against `opencode --help` for **OpenCode v2.6.7**. Run `opencode <command> --help` to see
the options your version supports.

---

## Start OpenCode

```bash
opencode [directory]
```

| Flag | Meaning |
| :--- | :--- |
| `--continue`, `-c` | Continue the last session |
| `--session`, `-s <id>` | Continue a session, or create it with this ID |
| `--prompt`, `-p <text>` | Prompt to use |
| `--auto` | Approve every permission that is not explicitly denied |
| `--standalone` | Use a private server instead of the background service |
| `--server <url>` | Connect to a server URL |
| `--version`, `-v` | Show the version |
| `--help`, `-h` | Show help |

---

## One-off prompts: `opencode run`

```bash
opencode run "Explain the structure of this project"
```

```bash
opencode run --continue "Now add tests for it"
```

```bash
opencode run --model anthropic/claude-sonnet-5-5 --format json "List the public functions"
```

| Flag | Meaning |
| :--- | :--- |
| `--model`, `-m <provider/model#variant>` | Model to use |
| `--agent <name>` | Agent to use |
| `--file`, `-f <path>` | Attach a file |
| `--continue`, `-c` / `--session`, `-s <id>` | Continue a session |
| `--fork` | Fork the session before continuing |
| `--worktree`, `-w [name]` | Start in a new git worktree |
| `--format default\|json` | Output format |
| `--title <text>` | Session title |
| `--auto` | Approve every permission that is not explicitly denied |

---

## Other commands

| Command | Purpose |
| :--- | :--- |
| `opencode mini` | Minimal interactive interface |
| `opencode auth list\|login\|logout\|switch` | Manage provider connections |
| `opencode models` | List available models |
| `opencode mcp add\|list\|auth\|logout` | Manage MCP servers |
| `opencode plugin add\|list\|check\|update\|remove` | Manage plugins |
| `opencode session list\|delete\|export\|import` | Manage sessions |
| `opencode stats` | Usage statistics |
| `opencode service start\|restart\|status\|stop` | Manage the background service |
| `opencode reload` | Reload configuration |
| `opencode debug agents\|config\|paths` | Troubleshooting information |
| `opencode serve` | Start the API and web server |
| `opencode pair` | Print a one-time link to connect a browser or app |
| `opencode upgrade [version]` | Upgrade OpenCode |
| `opencode uninstall --dry-run` | Preview an uninstall |

---

## Inside OpenCode

| Slash command | Action |
| :--- | :--- |
| `/connect` | Connect a provider |
| `/models` | Choose a model |
| `/agents` | Choose an agent |
| `/new` | New session |
| `/sessions` | Switch session |
| `/undo`, `/redo` | Revert or restore the last message and its work |
| `/editor` | Write the prompt in your editor |
| `/btw <question>` | Side question that stays out of the conversation |
| `/mcps` | Manage MCP connections |

| Key | Action |
| :--- | :--- |
| `Ctrl+P` | Command palette |
| `Shift+Tab` | Cycle agents |
| `Shift+Enter` or `Ctrl+J` | New line |
| `!` at the start of an empty prompt | Shell mode |
| `@` | Attach a file |

---

## Tools are not commands

`read`, `edit`, `write`, `grep`, `glob` and `shell` are tools the agent uses. There is no
`opencode read` or `opencode edit` command. Ask in plain language:

```bash
opencode run "Read src/config.js and explain the retry settings"
```

See [Core Concepts](03-core-concepts.md).

---

## Configuration

Files: `~/.config/opencode/opencode.json` (global), and `opencode.json` or
`.opencode/opencode.json` in a project. `.jsonc` also works.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-5-5",
  "default_agent": "build",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "read", "resource": "*.env", "effect": "deny" },
    { "action": "read", "resource": "*.env.*", "effect": "deny" }
  ],
  "instructions": ["CONTRIBUTING.md"],
  "watcher": { "ignore": ["dist/**"] }
}
```

| Key | Purpose |
| :--- | :--- |
| `model` | Default model as `provider/model` |
| `default_agent` | Agent used by default |
| `agents` | Define or change agents |
| `commands` | Define slash commands |
| `permissions` | Ordered allow, ask and deny rules |
| `mcp` | MCP servers, under `mcp.servers` |
| `providers` | Provider settings |
| `plugins` | Plugins to load |
| `instructions` | Extra instruction files |

The [config docs](https://opencode.ai/docs/config/) list every key.

---

## Custom agents and commands

`.opencode/agents/reviewer.md`:

```markdown
---
description: Reviews code without changing it
mode: subagent
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
---

Review for correctness and missing tests.
```

`.opencode/commands/test.md`, run with `/test`:

```markdown
---
description: Run tests and explain failures
---

Run the project's tests and explain any failures. $ARGUMENTS
```

---

## Related Sections

- [Getting Started](02-getting-started.md)
- [MCP Servers](10-mcp-servers.md)
- [Plugins Guide](09-plugins-guide.md)
