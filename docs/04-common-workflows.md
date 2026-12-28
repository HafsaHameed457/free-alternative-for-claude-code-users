# 04-common-workflows.md

Start OpenCode in your project with `opencode`, then type requests like the ones below. Replace the
file names with your own.

## 1. Understanding a Codebase

```text
Give me a tour of this project: the entry points, the main folders and how to run it
```

```text
List the functions in @src/auth.js and explain what each one does
```

## 2. Making Small Code Changes

```text
In config.py, fix the comment "This is a important configuration file"
```

## 3. Refactoring Code

```text
Rename getUserData to fetchUserProfile across the project. List the files you will change before
editing them, then run the tests.
```

## 4. Debugging

```text
Run pytest tests/, explain the first failure and propose a fix before changing anything
```

```text
Look at the last errors in app.log and find the code that produces them
```

## 5. Implementing Features

Plan first. Run `/agents`, pick `plan`, and ask:

```text
Plan a ContactForm component for this React app, including styling and tests
```

Then switch to `build` and ask it to carry out the plan.

## 6. Testing and Verification

```text
Find the test and lint scripts in package.json, run them and fix what fails
```

## 7. Version Control

```text
Show me what changed, then commit it with a conventional commit message
```

To run a Git command yourself without leaving OpenCode, type `!` in an empty prompt:

```text
!git status
```

## 8. Scripting with `opencode run`

`opencode run` sends one prompt and prints the answer, which suits scripts and CI jobs:

```bash
opencode run "Summarize the changes in the last five commits"
```

Attach a specific model:

```bash
opencode run --model anthropic/claude-sonnet-5-5 "Review README.md for unclear instructions"
```

## Reusing a prompt

Save a prompt you use often as `.opencode/commands/review.md`:

```markdown
---
description: Review the current changes
---

Review the current changes for bugs and missing tests. $ARGUMENTS
```

Run it in OpenCode with `/review`. See [Commands](https://opencode.ai/docs/commands/).
