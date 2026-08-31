[🏠 Home](../README.md) · [📚 TOC](README.md) · 🇺🇸 **English** · [🇹🇭 ภาษาไทย](../th/01-what-is-openrouter.md)

`Home / Chapter 01`

# 01 · What is OpenRouter? 🟢

**In this chapter**
- [The problem OpenRouter solves](#the-problem-openrouter-solves)
- [Where it came from](#where-it-came-from)
- [How it works](#how-it-works)
- [How pricing works](#how-pricing-works)
- [Who it is for](#who-it-is-for)
- [When NOT to use it](#when-not-to-use-it)
- [Checkpoint](#-checkpoint)

---

## The problem OpenRouter solves

Every AI lab ships its own API: OpenAI has one format, Anthropic another, Google a third, and the open-source world (Llama, DeepSeek, Qwen, Mistral…) is served by dozens of hosting providers, each with its own keys, billing, and quirks.

If you want to **use more than one model**, you end up with:

| Pain | What it looks like in practice |
|------|-------------------------------|
| Many API keys | One per lab/provider, each with its own dashboard and invoice |
| Many SDK formats | Rewriting request/response handling for each vendor |
| No failover | When one provider is down or rate-limits you, your app is down |
| Hard to compare | Trying a new model means new integration work first |
| Cost blind spots | Spend is split across several bills — no single view |

**OpenRouter** is a single API endpoint that sits in front of hundreds of models from all major labs and hosting providers. You get **one API key, one bill, one request format** (OpenAI-compatible), and the router handles picking a provider, failing over, and tracking cost.

```mermaid
flowchart LR
    A[Your app] -->|one key, one format| B[OpenRouter API<br/>openrouter.ai/api/v1]
    B --> C[OpenAI]
    B --> D[Anthropic]
    B --> E[Google]
    B --> F[Meta / DeepSeek / Qwen<br/>via hosting providers]
    B --> G[...hundreds more]
```

## Where it came from

OpenRouter started in 2023 as a way to make the fast-growing set of language models available through one interface, with a focus on price transparency and uptime. It has grown into a widely used routing layer: the site's own front page reports hundreds of thousands of apps and millions of users. <!-- VERIFY: exact founding date / founder names before publishing -->

Two ideas drive the product:

1. **Pass-through pricing.** OpenRouter states it does not mark up model prices — you pay the provider's listed price per token. It makes money by charging a fee when you purchase credits.
2. **Pooled uptime.** Because a model may be served by several providers, the router can move your request when one is slow, down, or rate-limited.

## How it works

1. You send a standard **Chat Completions** request to `https://openrouter.ai/api/v1/chat/completions` with a model slug such as `anthropic/claude-sonnet-4.5` or `deepseek/deepseek-v3.2`.
2. OpenRouter looks at every **provider endpoint** that hosts that model, drops any with recent outages, and (by default) load-balances toward the cheapest ones.
3. If the chosen endpoint fails, it retries on the next one — transparently.
4. The response comes back in the same OpenAI-compatible format, plus a `model` field telling you which model actually answered and usage information for cost tracking.

```mermaid
sequenceDiagram
    participant App
    participant OR as OpenRouter
    participant P1 as Provider A (cheapest)
    participant P2 as Provider B
    App->>OR: POST /chat/completions {model, messages}
    OR->>P1: forward request
    P1-->>OR: 503 / timeout
    OR->>P2: retry on fallback provider
    P2-->>OR: completion
    OR-->>App: OpenAI-format response + usage
```

## How pricing works

- **Credits.** You pre-pay in USD credits. Each request deducts (tokens × the model's per-token price).
- **No markup on inference.** Per OpenRouter's FAQ, model prices are the provider's own prices.
- **Fee on top-up.** A percentage fee (with a small minimum) is charged when you buy credits by card; the FAQ lists the current rate. Always check the [pricing page](https://openrouter.ai/pricing) — fees change.
- **Free models.** Models tagged `:free` cost nothing but have low daily request limits, which increase once you have purchased a minimum amount of credits.
- **BYOK.** You can plug in your *own* provider keys ("Bring Your Own Key"); a monthly allowance is free, after which a small percentage fee applies.

> 💡 Prices change often. This guide never quotes a per-token price — check the model's page on [openrouter.ai/models](https://openrouter.ai/models) instead.

## Who it is for

| You are… | Why OpenRouter fits |
|----------|--------------------|
| A developer prototyping | Try any model by changing one string; no new signups |
| A startup shipping an AI feature | Built-in failover and cost tracking without building it yourself |
| A data/BI consultant (e.g. building AI-on-dashboards demos) | Switch between Claude, GPT, Gemini for the same prompt to compare quality/cost |
| A team with compliance needs | Per-request filters for data retention (ZDR) and provider allow-lists |
| Someone using AI coding tools | Cursor, Claude Code, OpenCode and others can point at OpenRouter |

## When NOT to use it

Be honest with yourself before adopting any middle layer:

- **You only ever use one provider** and need its very newest beta features on day one. Direct APIs get new parameters first; OpenRouter passes many through, but not always instantly.
- **Strict data-residency contracts** that name a specific vendor and region. OpenRouter offers in-region routing for enterprise customers, but if your legal team requires a direct contract with, say, Azure, go direct.
- **Latency is everything** at the millisecond level. The proxy hop is small, but it is not zero.
- **You already have negotiated volume discounts** with a provider. OpenRouter passes through *list* prices, so BYOK or going direct may be cheaper.

## ✅ Checkpoint

You should now be able to:

- Explain in one sentence what OpenRouter is ("one API key and one request format for hundreds of models, with routing and failover").
- Describe how a request travels from your app to a model and back.
- Explain how you are billed (credits, pass-through model price, fee on top-up).
- List two situations where going direct to a provider is the better choice.

---

[← TOC](README.md) · [Next: 02 Getting Started →](02-getting-started.md)

*Created by Narit Apisamachan — The Narit Lab · [MIT License](../LICENSE)*
