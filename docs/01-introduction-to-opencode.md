# 01-introduction-to-opencode.md

## What is OpenCode?

OpenCode is an open source coding agent. It is available as a terminal interface, a desktop app and
a web app. You describe what you want, and the agent reads your project, edits files and runs
commands to do it.

## How it works

You talk to an **agent**. The agent uses **tools** such as `read`, `edit`, `grep` and `shell` to do
the work. You don't type these tool names as terminal commands. Start OpenCode and ask:

```bash
opencode
```

```text
Find where request timeouts are configured and change the default to 30 seconds
```

A background service on your machine owns your sessions, configuration and tool execution. The
terminal interface connects to it and starts it when needed.

## Staying in control

Permission rules decide whether an action is allowed, denied or needs your approval.

**The defaults are permissive.** Most actions run without asking, including shell commands and
access to files outside your project. If you want to approve commands first, add this to
`opencode.json` in your project:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "external_directory", "resource": "*", "effect": "ask" }
  ]
}
```

You can also use the built-in `plan` agent to explore and plan without editing project files.

Use version control. In the interface, `/undo` reverts your last message and the work that followed
it.

Sources: [Intro](https://opencode.ai/docs/), [Tools](https://opencode.ai/docs/tools/),
[Permissions](https://opencode.ai/docs/permissions/), [Agents](https://opencode.ai/docs/agents/).
