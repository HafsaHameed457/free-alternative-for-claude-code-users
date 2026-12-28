# 03-core-concepts.md

## Agents and tools

An **agent** combines a system prompt, a model preference and permissions. A **tool** is something
the agent can do. You ask for an outcome, and OpenCode chooses the tools.

| Tool | What it does |
| :--- | :--- |
| `read` | Reads a file or lists a directory |
| `glob` | Finds files by pattern |
| `grep` | Searches file contents with regular expressions |
| `edit` | Replaces text in a file |
| `write` | Creates or replaces a file |
| `patch` | Applies changes to several files (offered to supported GPT models) |
| `shell` | Runs a command |
| `webfetch` | Fetches a URL |
| `websearch` | Searches the web |

These are not terminal commands. You can name one when you want a specific approach:

```text
Use grep to find every reference to DEFAULT_TIMEOUT, then read the matching files
```

See [Tools](https://opencode.ai/docs/tools/).

## Built-in agents

| Agent | Kind | Purpose |
| :--- | :--- | :--- |
| `build` | primary | Default coding agent |
| `plan` | primary | Explores and plans without editing project files |
| `general` | subagent | Research and multi-step work |
| `explore` | subagent | Reads and searches without editing |

Switch primary agents with `/agents`. A primary agent can start subagents, and you can ask for one:

```text
Use the explore subagent to map how requests are authenticated
```

## Sessions and context

Each session is a separate conversation with its own history.

| Action | Command |
| :--- | :--- |
| Start a new session | `/new` |
| Return to an earlier one | `/sessions` |
| Revert the last message and its work | `/undo` |
| Restore it | `/redo` |

## Project instructions

OpenCode reads `AGENTS.md` files from your project, plus the global
`~/.config/opencode/AGENTS.md`. In a directory without `AGENTS.md`, it reads `CLAUDE.md`.

## Permissions

Each rule has an `action`, a `resource` and an `effect` (`allow`, `ask` or `deny`). The last
matching rule wins, so put broad rules first.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "deny" }
  ]
}
```

Shell rules are a guard against mistakes, not a sandbox: `shell` runs with your user account's
access. See [Permissions](https://opencode.ai/docs/permissions/).
