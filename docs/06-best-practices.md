# Best Practices

Techniques for prompting, staying safe and debugging.

---

## Effective Prompting

### Be specific about context

**Good:**
"Fix the bug in the login function in @src/auth/login.js. It returns undefined when the password is
empty."

**Less effective:**
"Fix the login bug."

Include file paths, expected and actual behavior, and error messages.

### Plan large changes first

Use the `plan` agent (`/agents`), agree on the plan, then switch to `build`.

### State your preferences

"Use functional components with hooks, and follow our 2-space indentation."

### Define success

"The function returns a new sorted array and handles an empty input. Add a test for both."

---

## Put lasting rules in AGENTS.md

Don't repeat preferences in every prompt. Add them to `AGENTS.md` at the project root:

```markdown
# Project instructions

- Run `npm test` after changing source files.
- This is a TypeScript React project. Use strict mode.
- Do not edit generated files.
```

To load other files too, use `instructions`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["CONTRIBUTING.md", "docs/guidelines/*.md"]
}
```

---

## Stay Safe

*   Commit before a large task.
*   Ask before commands and outside access, because the defaults allow them:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "external_directory", "resource": "*", "effect": "ask" }
  ]
}
```

*   Don't use `--auto` on a repository you don't trust. It approves everything that is not denied.
*   Read custom commands from others before running them. Their shell blocks run outside the
    permission rules.

---

## Debugging a Session

*   Ask for evidence: "Run the tests and show me the output."
*   Ask what changed: "Show me the diff of your changes."
*   Use `/undo` to back out the last message and its work, then rephrase.
*   Start a `/new` session when you change tasks.

## Ignoring noisy files

To stop OpenCode from watching build output for file changes:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "watcher": { "ignore": ["dist/**", "coverage/**"] }
}
```

---

## Common Pitfalls

| Pitfall | Solution |
| :--- | :--- |
| Vague prompts | Name files, errors and expected results |
| Assuming commands need approval | Add permission rules |
| One long session for unrelated tasks | Use `/new` |
| Too many MCP servers | Add only those you use, because their tools take up context |

---

## Related Sections

- [Command Reference](00-command-reference.md)
- [Common Workflows](04-common-workflows.md)
- [MCP Servers](10-mcp-servers.md)
- [Plugins Guide](09-plugins-guide.md)
