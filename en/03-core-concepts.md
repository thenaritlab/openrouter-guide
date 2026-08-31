[🏠 Home](../README.md) · [📚 TOC](README.md) · 🇺🇸 **English** · [🇹🇭 ภาษาไทย](../th/03-core-concepts.md)

`Home / Chapter 03`

# 03 · Core Concepts 🟢

**In this chapter**
- [Model slugs](#model-slugs)
- [Variants and routers](#variants-and-routers)
- [The model catalog](#the-model-catalog)
- [Context window and tokens](#context-window-and-tokens)
- [Providers and endpoints](#providers-and-endpoints)
- [Fallbacks (two kinds)](#fallbacks-two-kinds)
- [Rate limits](#rate-limits)
- [Privacy and data policies](#privacy-and-data-policies)
- [Useful headers](#useful-headers)
- [Checkpoint](#-checkpoint)

---

## Model slugs

Every model has a slug in the form **`author/model-name`**:

```
anthropic/claude-sonnet-4.5
openai/gpt-5-mini
google/gemini-3-flash-preview
deepseek/deepseek-v3.2
meta-llama/llama-3.3-70b-instruct
```

The **author** is the lab that made the model, not the company hosting it. A Llama model may be served by several hosting providers — the slug stays the same; routing decides who serves it.

Copy slugs from a model's page on [openrouter.ai/models](https://openrouter.ai/models) or list them programmatically:

```bash
curl https://openrouter.ai/api/v1/models | jq '.data[].id' | head -20
```

## Variants and routers

Suffixes and special slugs change *how* a request is routed:

| Slug / suffix | Meaning |
|---------------|---------|
| `model:free` | Use the free endpoint of that model (low daily limits). Only exists for some models. |
| `model:nitro` | Sort providers by throughput (fastest first). Works on any model. |
| `model:floor` | Sort providers by price (cheapest first). Works on any model. |
| `model:exacto` | Quality-first sorting tuned for tool-calling reliability. |
| `model:thinking` | Enable extended reasoning where supported. |
| `~author/family-latest` | **Latest alias** — always resolves to the newest model in a family, e.g. `~openai/gpt-latest`, `~anthropic/claude-sonnet-latest`. |
| `openrouter/auto` | **Auto Router** — OpenRouter picks a suitable model for the prompt. |
| `openrouter/free` | **Free Models Router** — automatically picks an available free model. |

> ⚠️ `:online` (web search suffix) is deprecated; use the `openrouter:web_search` server tool instead (Chapter 05).

## The model catalog

Each model page shows what you need before choosing it:

- **Context length** — max tokens (input + output) per request.
- **Pricing** — per million prompt tokens and per million completion tokens; some models also charge per request, per image, or for reasoning tokens.
- **Supported parameters** — e.g. `tools`, `response_format`, `structured_outputs`. If a model lacks `tools`, function calling will not work on it.
- **Providers** — every endpoint hosting the model, with its own price, latency, throughput, and data policy.

The same data is available at `GET /api/v1/models` for programmatic filtering (Lab 02 uses it).

## Context window and tokens

- A **token** is roughly ¾ of an English word; Thai text typically uses more tokens per character than English, so budget accordingly.
- **Context window** = system prompt + conversation history + your new message + the model's answer. Exceeding it causes a `context_length_exceeded` error (or a fallback, if configured).
- `max_tokens` caps only the **output**. Set it explicitly in production so a runaway answer cannot drain credits.

## Providers and endpoints

```mermaid
flowchart TB
    M[Model slug<br/>meta-llama/llama-3.3-70b-instruct] --> E1[Endpoint: Provider A<br/>fp8, $, fast]
    M --> E2[Endpoint: Provider B<br/>bf16, $$, medium]
    M --> E3[Endpoint: Provider C<br/>fp8, $, slow]
    E1 & E2 & E3 --> R{Router picks<br/>by price + uptime}
```

Default routing: skip providers with outages in the last 30 seconds, then pick among the cheapest weighted by inverse square of price, keeping the rest as fallbacks. You can override this with the `provider` object (Chapter 05).

For closed models (GPT, Claude, Gemini) there are usually only one or two endpoints (the lab itself, sometimes also Azure / Bedrock / Vertex).

## Fallbacks (two kinds)

| Kind | Parameter | What it does |
|------|-----------|--------------|
| **Provider fallback** | on by default (`provider.allow_fallbacks`) | Same model, different hosting provider |
| **Model fallback** | `models: ["primary", "backup", ...]` | Different model if the first one errors |

Model fallbacks trigger on rate limits, downtime, context-length errors, and moderation refusals. The response's `model` field tells you which one answered, and you are billed for that one.

## Rate limits

- **Free models:** a daily request cap per account; higher once you have purchased a minimum amount of credits. See the [FAQ](https://openrouter.ai/docs/faq#how-are-rate-limits-calculated) for current numbers.
- **Paid models:** limits scale with your credit balance and the provider's own limits; details in the [limits reference](https://openrouter.ai/docs/api_reference/limits).
- On `429` or `503`, OpenRouter may send a `Retry-After` header. Honor it.

## Privacy and data policies

- OpenRouter logs request **metadata** (timestamps, model, token counts). Prompts and completions are **not** stored by default; there is an opt-in logging setting.
- Each **provider** has its own retention/training policy, shown as a Data Policy tag on model pages.
- Account-wide controls in [Settings → Privacy](https://openrouter.ai/settings/privacy): block providers that train on data, enforce Zero Data Retention (ZDR) per model group, allow/ignore specific providers.
- Per request: `provider.data_collection: "deny"` or `provider.zdr: true`.

## Useful headers

| Header | Purpose |
|--------|---------|
| `Authorization: Bearer <key>` | Required |
| `HTTP-Referer` | Optional — your app URL, for OpenRouter's public app rankings |
| `X-OpenRouter-Title` | Optional — your app name, for rankings (older docs call it `X-Title`) |
| `X-OpenRouter-Metadata: enabled` | Opt in to routing metadata on responses (which endpoints were tried, why) |

## ✅ Checkpoint

You should now be able to:

- Read a slug and say who made the model and what `:nitro` / `:floor` / `~…-latest` do.
- Explain the difference between provider fallback and model fallback.
- Find a model's context length, supported parameters, and data policy.
- Restrict a request to providers that do not retain data.

---

[← 02 Getting Started](02-getting-started.md) · [TOC](README.md) · [Next: 04 API Usage →](04-api-usage.md)

*Created by Narit Apisamachan — The Narit Lab · [MIT License](../LICENSE)*
