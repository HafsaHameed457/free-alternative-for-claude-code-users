# Claude Code to OpenCode Migration

A practical guide to moving a Claude Code setup to OpenCode 2.

Both are agents that work on your real files and run real commands, and you talk to both in plain
language. The difference you will notice most is in the files that configure them.

## Where everything goes

| Claude Code | OpenCode | Moves automatically? |
| :--- | :--- | :--- |
| `CLAUDE.md` | `AGENTS.md` | Read as a fallback |
| `~/.claude/CLAUDE.md` | `~/.config/opencode/AGENTS.md` | Read as a fallback |
| `.claude/skills/` | `.opencode/skills/` | Read where it is |
| `.claude/agents/` | `.opencode/agents/` | No |
| `~/.claude/agents/` | `~/.config/opencode/agents/` | No |
| `.claude/commands/` | `.opencode/commands/` | No |
| `~/.claude/commands/` | `~/.config/opencode/commands/` | No |
| `.claude/settings.json` | `opencode.json` | No |
| `~/.claude/settings.json` | `~/.config/opencode/opencode.json` | No |
| `.mcp.json` | `mcp.servers` in `opencode.json` | No |

## Daily commands

| Claude Code | OpenCode |
| :--- | :--- |
| `claude` | `opencode` |
| `claude "query"` | `opencode --prompt "query"` |
| `claude -p "query"` | `opencode run "query"` |
| `claude -c` | `opencode -c` |
| `claude -r <session>` | `opencode -s <session-id>` |
| `claude update` | `opencode upgrade` |
| `/clear` | `/new` |
| `/resume` | `/sessions` |
| `/model` | `/models` |
| `/mcp` | `/mcps` |
| `/login` | `/connect` |
| `/rewind` | `/undo` and `/redo` |

These are the closest equivalents, not exact copies.

## Instructions: CLAUDE.md

In any directory without an `AGENTS.md`, OpenCode reads `CLAUDE.md`. You can start without changing
anything. When a directory has both, `AGENTS.md` wins.

The OpenCode docs don't say that it expands Claude Code's `@path/to/file` imports. If your
`CLAUDE.md` uses them, list those files in `instructions`:

**Before** (`CLAUDE.md`):

```markdown
Follow @docs/style-guide.md.

- Run `npm test` before committing.
```

**After** (`AGENTS.md`):

```markdown
- Run `npm test` before committing.
```

**After** (`opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["docs/style-guide.md"]
}
```

The OpenCode docs don't list `.claude/CLAUDE.md`, `CLAUDE.local.md` or `.claude/rules/` as files
it reads. If you use them, move the content into `AGENTS.md` or add the files to `instructions`.

## Skills

OpenCode reads `.claude/skills/` and `~/.claude/skills/` directly. Move them to `.opencode/skills/`
only if you want to stop keeping a `.claude` folder.

## Subagents: .claude/agents

Move the file and change its frontmatter. The body stays the same.

**Before** (`.claude/agents/code-reviewer.md`):

```markdown
---
name: code-reviewer
description: Reviews code for quality and security
tools: Read, Glob, Grep
model: sonnet
---

Review the code and report problems in order of severity.
```

**After** (`.opencode/agents/code-reviewer.md`):

```markdown
---
description: Reviews code for quality and security
mode: subagent
model: anthropic/claude-sonnet-5-5
permissions:
  - action: "*"
    resource: "*"
    effect: deny
  - action: read
    resource: "*"
    effect: allow
  - action: glob
    resource: "*"
    effect: allow
  - action: grep
    resource: "*"
    effect: allow
  - action: read
    resource: "*.env"
    effect: deny
  - action: read
    resource: "*.env.*"
    effect: deny
---

Review the code and report problems in order of severity.
```

What changed:

*   The file name is the agent ID, so `name` is not needed.
*   `mode: subagent` is required. A new agent is a primary agent by default.
*   `tools` becomes `permissions`. Deny everything first, then allow what the agent needs. An
    agent's rules come after your global ones, so `read` on `*` would reopen `.env` files. The last two
    rules close them again, including files like `.env.local` and `.env.production`.
*   `model` is written as `provider/model`, not a short alias such as `sonnet`.

## Commands: .claude/commands

Move the file to `.opencode/commands/`. The body is the prompt in both tools.

**Before** (`.claude/commands/fix-issue.md`):

```markdown
---
description: Fix a GitHub issue
argument-hint: [issue-number]
allowed-tools: Bash(gh issue view:*)
---

Fix issue #$ARGUMENTS and add a test.
```

**After** (`.opencode/commands/fix-issue.md`):

```markdown
---
description: Fix a GitHub issue
---

Fix issue #$ARGUMENTS and add a test.
```

Run it with `/fix-issue 42`.

*   OpenCode's command fields are `description`, `agent`, `model` and `subagent`. Express
    `allowed-tools` as permission rules instead.
*   Positional arguments are numbered differently. The first one is `$0` in Claude Code and `$1` in
    OpenCode, so shift each number up by one. `$ARGUMENTS` works the same in both.
*   OpenCode does not expand `@path` references inside a stored command. Ask the agent to read the
    file instead.

## Permissions: settings.json

**Before** (`.claude/settings.json`):

```json
{
  "model": "claude-sonnet-5-5",
  "permissions": {
    "allow": ["Bash(npm run lint)", "Bash(npm run test *)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./.env)"]
  }
}
```

**After** (`opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-5-5",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "npm run lint", "effect": "allow" },
    { "action": "shell", "resource": "npm run test *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "ask" },
    { "action": "read", "resource": "*.env", "effect": "deny" },
    { "action": "read", "resource": "*.env.*", "effect": "deny" }
  ]
}
```

*   `Bash` becomes `shell`, and `Edit` or `Write` become `edit`.
*   **Order matters.** The last matching rule wins. Don't copy the three lists in any order.
*   **The defaults differ.** OpenCode allows most actions unless a rule says otherwise. The first
    rule above restores "ask before running commands".
*   OpenCode also allows access outside the project by default. Add
    `{ "action": "external_directory", "resource": "*", "effect": "ask" }` to be asked.

Hooks have no direct equivalent in `opencode.json`. OpenCode plugins can
[run code around tool calls](https://opencode.ai/docs/build/plugins/), so port hooks as plugins.

## Hooks become plugins

Suppose a Claude Code hook formats your code after every edit.

**Before** (`.claude/settings.json`):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "npm run format" }]
      }
    ]
  }
}
```

**After** (`.opencode/plugins/format/index.ts`):

```ts
import { execSync } from "node:child_process"
import { Plugin } from "@opencode/plugin"

export default Plugin.define({
  id: "format-after-edit",
  async setup(ctx) {
    await ctx.tool.hook("execute.after", (event) => {
      if (event.status !== "completed") return
      if (!["edit", "write", "patch"].includes(event.tool)) return
      execSync("npm run format", { cwd: ctx.location.directory })
    })
  },
})
```

This assumes your project has a `format` script. Check that it loaded with
`opencode plugin list`. See [Plugin hooks](https://opencode.ai/docs/build/plugins/server/).

## MCP servers

**Before** (`.mcp.json`):

```json
{
  "mcpServers": {
    "context7": {
      "type": "http",
      "url": "https://mcp.context7.com/mcp"
    },
    "everything": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-everything"],
      "env": { "LOG_LEVEL": "info" }
    }
  }
}
```

**After** (`opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp"
      },
      "everything": {
        "type": "local",
        "command": ["npx", "-y", "@modelcontextprotocol/server-everything"],
        "environment": { "LOG_LEVEL": "info" }
      }
    }
  }
}
```

*   `http` becomes `remote`, and a command-based server becomes `local`.
*   `command` and `args` merge into one `command` array.
*   `env` becomes `environment`.
*   Variables are written `{env:NAME}`, not `${NAME}`.

You can also add servers from the terminal:

```bash
opencode mcp add context7 --url https://mcp.context7.com/mcp
```

## Checklist

1.  Install OpenCode and run `/connect`.
2.  Start it in your project and ask it to summarize the instructions it loaded.
3.  Move agents and commands. Check agents with `opencode debug agents` and commands by typing `/`.
4.  Add permission rules **before** giving it real work.
5.  Add MCP servers and check them with `opencode mcp list`.

## Sources

*   OpenCode: [Instructions](https://opencode.ai/docs/instructions/),
    [Agents](https://opencode.ai/docs/agents/), [Commands](https://opencode.ai/docs/commands/),
    [Permissions](https://opencode.ai/docs/permissions/),
    [MCP servers](https://opencode.ai/docs/mcp-servers/), [Skills](https://opencode.ai/docs/skills/)
*   Claude Code: [Memory](https://code.claude.com/docs/en/memory),
    [Subagents](https://code.claude.com/docs/en/sub-agents),
    [Skills and commands](https://code.claude.com/docs/en/skills),
    [Settings](https://code.claude.com/docs/en/settings),
    [MCP](https://code.claude.com/docs/en/mcp)
