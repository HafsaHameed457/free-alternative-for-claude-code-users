# OpenCode Products: Console, Go and Enterprise

The coding agent is open source. These are optional services around it. Prices were checked in
December 2026 and can change, so confirm them on the linked pages.

## At a glance

| Name | What it is | How you pay |
| :--- | :--- | :--- |
| **OpenCode** | The coding agent (CLI, desktop, web) | Free |
| **OpenCode Console** (called Zen in OpenCode 1) | Models tested by the OpenCode team | Credits, per request |
| **OpenCode Go** | Subscription for open coding models | Monthly or longer terms |
| **Enterprise** | Controls for organizations | See the Enterprise docs |

You don't need any of the paid services. You can bring your own provider account or API key, or use
a local model. See [AI Models](11-ai-models.md).

---

## OpenCode Console

You add credits and are charged per request. Each credit purchase carries a processing fee of
4.6% + $0.31.

1.  Sign in to the [Console](https://opencode.ai/console) and add credits.
2.  In OpenCode, run `/connect` and select **OpenCode**.
3.  Run `/models` and pick a model.

Model list and prices: [Console models](https://opencode.ai/docs/console/models/).

---

## OpenCode Go

Go is a subscription that gives you popular open coding models with included usage.

| Plan | 1 month | 3 months | 6 months | 12 months |
| :--- | :--- | :--- | :--- | :--- |
| Go | $10 | $28.50 | $55.50 | $108 |
| Go Plus (higher limits) | $40 | $114 | $222 | $432 |
| Go Teams | $20 per member | monthly only | | |

### Usage limits

- **5-hour limit:** 20% of your monthly allowance.
- **Weekly limit:** 50% of your monthly allowance.
- **Monthly allowance:** resets each month of your billing cycle.

How far the allowance goes depends on the model. If you reach a limit, you can switch to a free
model.

### Set it up

1.  Sign in to the [Console](https://opencode.ai/console) and open **Go subscription**.
2.  In OpenCode, run `/connect` and select **OpenCode**.
3.  Run `/models`.

Training and data retention terms differ by model. Paid endpoints that train on your requests are
blocked unless you allow them in your workspace settings.

Details: [Go docs](https://opencode.ai/docs/console/go/).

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

- [Free and Stealth Models](14-free-and-stealth-models.md)
- [AI Models Guide](11-ai-models.md)
- [FAQ](07-faq-and-troubleshooting.md)
