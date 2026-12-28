# OpenCode Products: Console, Go and Enterprise

The coding agent is open source. These are optional services around it. Prices were checked in
December 2026 and can change, so confirm them on the linked pages.

---

## Bring your own provider

Connect a provider account or API key, or use a local model. You pay your provider, if anything.
See [AI Models](11-ai-models.md).

---

## OpenCode Console

The Console (previously called Zen in this guide) offers models tested by the OpenCode team. You add
credits and are charged per request. Each credit purchase carries a processing fee of 4.6% + $0.31.

1.  Sign in to the [Console](https://opencode.ai/console) and add credits.
2.  In OpenCode, run `/connect` and select **OpenCode**.
3.  Run `/models` and pick a model.

See the [Console docs](https://opencode.ai/docs/console/) for the model list and prices.

---

## Go

A subscription that gives access to open coding models.

| Plan | Price |
| :--- | :--- |
| Go | $10/month |
| Go Plus | $40/month |
| Go Teams | $20/member/month |

Each plan has 5-hour, weekly and monthly usage limits, and limits differ by model. Training and data
retention terms also differ by model. Paid endpoints that train on your requests are blocked unless
you allow them in your workspace settings. Read the model's terms before using it with private code.

Set it up in the Console under **Go subscription**, then run `/connect` and `/models`.

See the [Go docs](https://opencode.ai/docs/console/go/).

---

## Enterprise

Organizations can restrict what OpenCode may use by putting **policies** in managed configuration
that users and projects cannot override.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "policies": [{ "action": "integration.use", "resource": "opencode", "effect": "deny" }]
}
```

This example blocks the signed-out free tier. See
[Enterprise](https://opencode.ai/docs/enterprise/).

---

## Related Sections

- [AI Models Guide](11-ai-models.md)
- [FAQ](07-faq-and-troubleshooting.md)
