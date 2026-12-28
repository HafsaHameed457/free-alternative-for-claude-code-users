# 02-getting-started.md

## Prerequisites

*   **Node.js and npm**, to install with npm. Other install methods are listed in the
    [official docs](https://opencode.ai/docs/).
*   **A supported CPU.** On x64 it needs SSE4.2 and POPCNT.
*   **Access to a model**: a provider account or API key, or a local model.

## Installation

If you have OpenCode 1 (`opencode-ai`) installed, remove it first:

```bash
npm uninstall -g opencode-ai
```

Install OpenCode 2:

```bash
npm install -g @opencode/cli
```

The package runs a post-install script that fetches the binary for your platform. It can take a few
minutes.

Check the installation:

```bash
opencode --version
```

If the command is not found, make sure your npm global bin directory is on your `PATH`.

## Your First Session

1.  Go to a project and start OpenCode:

    ```bash
    cd path/to/your/project
    opencode
    ```

2.  Connect a provider:

    ```text
    /connect
    ```

3.  Choose a model:

    ```text
    /models
    ```

4.  Ask a question:

    ```text
    What does this project do, and how do I run its tests?
    ```

5.  Create project instructions. Add an `AGENTS.md` file at the project root with your build
    commands and conventions. OpenCode reads it in every session.

## Useful keys

| Action | Key or command |
| :--- | :--- |
| New line in the prompt | `Shift+Enter` or `Ctrl+J` |
| Attach a file | type `@` and pick it |
| Run a shell command yourself | type `!` at the start of an empty prompt |
| List slash commands | type `/` |
| Command palette | `Ctrl+P` |

## One-off prompts

```bash
opencode run "List the npm scripts in this project and explain each one"
```

Next: [Core Concepts](03-core-concepts.md).

Sources: [Intro](https://opencode.ai/docs/), [Instructions](https://opencode.ai/docs/instructions/).
