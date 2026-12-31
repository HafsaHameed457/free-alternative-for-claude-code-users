# Free and Stealth Models

## Can I use OpenCode for free?

The software is free and open source. For models you have three free routes:

1. **Free models from OpenCode.** Some work without signing in. Run `/models` to see what is offered.
2. **Local models** through Ollama, LM Studio or vLLM. See [AI Models](11-ai-models.md).
3. **A free tier from another provider**, if the one you use has it.

Free models are limited-time offers. The list changes often.

## What is a stealth model?

A stealth model is offered under a code name without saying who made it. It is usually free for a
while so that feedback can be collected. The OpenCode docs call the models below stealth models,
though they don't define the term.

| Stealth model | What happens to your data during the free period |
| :--- | :--- |
| Big Pickle | May be used to improve the model |
| Tidepool Alpha Free | Retained and used to improve the model |
| Iceman Free | Retained and used to improve the model |

## Other free models listed in December 2026

DeepSeek V4.1 Flash 1214 Free, MiMo-V2.6-Flash Free, Nemotron 3.5 Lightning Free, Nemotron 3.5
Super VL Free, Muse Ember 1.1 Free (some regions only), Flint 1.1 Free, Hy4.1 flash Free and Jev 1.13 Free.

Jev 1.13 Free is a decision model, not a chat model: it answers typed questions with values and
probabilities instead of writing text.

Their terms differ. For example, the NVIDIA Nemotron free endpoints are for trial use only, and you
must not send them personal or confidential data.

> **Don't use a free or stealth model on private or work code** until you have read its terms.

## Hide free models

```bash
opencode service set env OPENCODE_DISABLE_FREE_MODELS 1
```

Current list and terms: [Console models](https://opencode.ai/docs/console/models/).
