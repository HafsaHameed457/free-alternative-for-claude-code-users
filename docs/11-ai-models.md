# AI Models Guide

## Connect and choose

Inside OpenCode:

```text
/connect
```

```text
/models
```

`/connect` adds a provider. `/models` lists the models available to you, so pick from it instead of
guessing an ID.

## Set a default

Model IDs use the `provider/model` format:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-5-5"
}
```

For one run only:

```bash
opencode run --model anthropic/claude-sonnet-5-5 "Explain this function"
```

Agents and commands can set their own model.

## Options

| Option | Cost | Notes |
| :--- | :--- | :--- |
| Your own provider account or API key | Your provider's prices | Widest choice |
| OpenCode Console | Credits, per request | [Details](08-opencode-products.md) |
| OpenCode Go | From $10/month | [Details](08-opencode-products.md) |
| Local models | Your hardware | See below |

## Local models

OpenCode automatically discovers models from Ollama, LM Studio and vLLM at their default local
addresses. Start the server, then run `/models`. Choose a model that supports tool calling.

## Custom endpoints

Add an OpenAI-compatible provider:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "acme": {
      "name": "Acme",
      "env": ["ACME_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "https://llm.acme.example/v1" },
      "models": { "qwen3-coder": { "name": "Qwen 3 Coder" } }
    }
  }
}
```

Then use it as `acme/qwen3-coder`.

## Troubleshooting

| Issue | What to do |
| :--- | :--- |
| Model not listed | Check that its provider is connected |
| Authentication error | Run `/connect` again |
| Rate limits | Wait, or choose another model or plan |
| Poor tool use with a local model | Try a model with better tool calling |

Sources: [Models](https://opencode.ai/docs/models/), [Providers](https://opencode.ai/docs/providers/).

---

## Related Sections

- [OpenCode Products](08-opencode-products.md)
- [Command Reference](00-command-reference.md)
