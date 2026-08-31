[🏠 Home](../README.md) · [📚 TOC](README.md) · 🇺🇸 **English** · [🇹🇭 ภาษาไทย](../th/05-advanced.md)

`Home / Chapter 05`

# 05 · Advanced 🔴

**In this chapter**
- [Routing strategies](#routing-strategies)
- [Cost optimization](#cost-optimization)
- [Caching](#caching)
- [Observability and logging](#observability-and-logging)
- [Framework integrations](#framework-integrations)
- [AI coding tools](#ai-coding-tools)
- [Proxy and gateway patterns](#proxy-and-gateway-patterns)
- [Security: keys, limits, guardrails](#security-keys-limits-guardrails)
- [Checkpoint](#-checkpoint)

---

## Routing strategies

Everything below goes in the request body (`extra_body` with the OpenAI SDK).

### 1. Model fallback chain

```json
{
  "models": ["anthropic/claude-sonnet-4.5", "openai/gpt-5-mini", "google/gemini-3-flash-preview"],
  "messages": [...]
}
```
Tried in order; you pay for whichever answered (`response.model`).

### 2. Auto Router

```json
{ "model": "openrouter/auto", "messages": [...] }
```
OpenRouter classifies the prompt and picks a model. Good for prototypes and mixed workloads; less predictable for cost, so log `response.model`.

### 3. Provider preferences

```json
{
  "model": "meta-llama/llama-3.3-70b-instruct",
  "provider": {
    "order": ["together", "deepinfra"],
    "allow_fallbacks": true,
    "sort": "throughput",
    "require_parameters": true,
    "data_collection": "deny",
    "zdr": true,
    "quantizations": ["fp8", "bf16"],
    "max_price": { "prompt": 1, "completion": 2 }
  }
}
```

| Field | Use when |
|-------|----------|
| `order` / `only` / `ignore` | You trust or distrust specific hosts |
| `sort: "price" \| "throughput" \| "latency"` | You have one priority (disables load balancing) |
| `require_parameters` | You rely on `tools` / `response_format` |
| `data_collection: "deny"`, `zdr` | Compliance |
| `quantizations` | Quality-sensitive open-model workloads |
| `max_price` | Hard cost ceiling per million tokens (request fails if none qualify) |
| `preferred_min_throughput` / `preferred_max_latency` | Soft SLOs, e.g. `{"p90": 50}` tokens/s |

### 4. Cross-model performance routing

```json
{
  "models": ["anthropic/claude-sonnet-4.5", "openai/gpt-5-mini", "google/gemini-3-flash-preview"],
  "provider": { "sort": { "by": "price", "partition": "none" },
                "preferred_min_throughput": { "p90": 50 } }
}
```
`partition: "none"` sorts endpoints across **all** listed models, so you get the cheapest endpoint that meets the throughput bar regardless of which model it belongs to.

### 5. Shortcuts

`model:nitro` (fast), `model:floor` (cheap), `model:exacto` (reliable tools), `~family-latest` (auto-upgrade).

## Cost optimization

1. **Tier your traffic.** Classify requests (simple / complex) and send simple ones to a small model (`openai/gpt-5-mini`, `google/gemini-3-flash-preview`, DeepSeek). Lab 08 measures the difference.
2. **Cap output** with `max_tokens`; cap keys with credit limits.
3. **Set `max_price`** on batch jobs so a provider price change cannot surprise you.
4. **Use `:floor`** for non-latency-sensitive work.
5. **Ask for cost inline**: `"usage": {"include": true}` returns `usage.cost`; write it to your own log (Lab 08).
6. **Prompt caching** for long, repeated system prompts (below).
7. **Free models** for dev/test only — rate limits make them unfit for production.
8. **Workspace budgets** (Settings → Workspaces) enforce daily/weekly/monthly ceilings automatically.

## Caching

Two different features:

| | Prompt caching | Response caching |
|--|----------------|------------------|
| What is cached | The **prefix** of your prompt (e.g. a long system prompt) on the provider side | The **entire response** for an identical request |
| Saves | Input tokens on repeat calls | The whole call |
| How | Automatic for some providers (OpenAI, DeepSeek…); Anthropic/Gemini need `cache_control` breakpoints in the message | Enable per request / per key — see the [Response Caching guide](https://openrouter.ai/docs/guides/features/response-caching) |
| Use for | Chatbots with big instructions, RAG with static context | FAQs, deterministic extraction, demos |

Anthropic-style breakpoint example:

```json
{ "role": "system",
  "content": [{ "type": "text", "text": "<very long instructions>",
                "cache_control": { "type": "ephemeral" } }] }
```

Check the [prompt caching guide](https://openrouter.ai/docs/guides/best-practices/prompt-caching) for per-provider rules; cache reads/writes are priced differently from normal tokens.

## Observability and logging

- **Activity page** — per-request history, filter by key/model/provider.
- **Generation endpoint** — `GET /api/v1/generation?id=<gen-id>` returns exact token counts and cost for one request (use the `id` from the response).
- **Router metadata** — send `X-OpenRouter-Metadata: enabled` to receive which endpoints were candidates, which was selected, fallback attempts.
- **Broadcast** — push traces to Langfuse, LangSmith, Datadog, Grafana, ClickHouse, BigQuery, S3, a webhook, and others from Settings, no code changes.
- **Input/output logging** — opt-in private storage of prompts and completions for debugging.
- **`debug.echo_upstream_body`** — see the exact body OpenRouter sent to the provider (streaming only, dev only).

## Framework integrations

Because the API is OpenAI-compatible, almost anything works by setting `base_url`:

```python
# LangChain
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(base_url="https://openrouter.ai/api/v1",
                 api_key=os.environ["OPENROUTER_API_KEY"],
                 model="anthropic/claude-sonnet-4.5")
```

```typescript
// Vercel AI SDK
import { createOpenRouter } from '@openrouter/ai-sdk-provider';
import { streamText } from 'ai';
const openrouter = createOpenRouter({ apiKey: process.env.OPENROUTER_API_KEY });
const result = streamText({ model: openrouter('openai/gpt-5-mini'), prompt: 'Hello' });
```

Official guides exist for LangChain, Vercel AI SDK, PydanticAI, Mastra, LiveKit, Zapier, Effect, TanStack AI and more — see [Frameworks overview](https://openrouter.ai/docs/guides/community/frameworks-and-integrations-overview).

**Anthropic-format clients** can also point at `https://openrouter.ai/api` and call `/v1/messages`; OpenRouter accepts the Messages API shape (with a `fallbacks` parameter).

## AI coding tools

OpenRouter publishes cookbook pages for **Claude Code, Claude Desktop, Cursor, Codex CLI, OpenCode, Hermes Agent, Junie**, and others. Typical pattern: set the tool's base URL to OpenRouter and its API key to yours, then choose any model slug.

Also useful while *building*: the hosted **OpenRouter MCP server** (`https://mcp.openrouter.ai/mcp`) gives your coding assistant live model lists, prices, and your credit balance so it does not hallucinate outdated model names.

## Proxy and gateway patterns

```mermaid
flowchart LR
    U[Browser / mobile] -->|your auth| G[Your backend gateway]
    G -->|OPENROUTER_API_KEY<br/>+ per-user tag| OR[OpenRouter]
    OR --> M[Models]
    G --> L[(Your logs / cost DB)]
```

- **Never ship your OpenRouter key to a browser or app.** Put a thin backend in front (Lab 07 does this with a local server).
- Add a **`user` field** to requests to tag per-end-user usage for your own analytics.
- For end users who should pay for their own usage, use **OAuth PKCE** so each user connects their own OpenRouter account.
- If you need a self-hosted gateway with its own policies, tools like LiteLLM can still sit in front of OpenRouter (Chapter 07).

## Security: keys, limits, guardrails

| Control | Where |
|---------|-------|
| Per-key credit limit | Settings → API Keys → key → limit |
| Key rotation | Delete + recreate; or automate with the Management API / Infisical |
| Management API keys | Separate key type for creating/listing keys, reading credits, analytics — never use it in app code |
| Workspaces + budgets | Isolate projects/teams; hard spending caps with automatic enforcement |
| Guardrails | Org-level rules: model allow-lists, spend caps, prompt-injection detection, secret/PII detection |
| Privacy settings | Block training providers, enforce ZDR by model group |
| Data residency | Enterprise in-region (EU/US) routing |

Minimum production checklist: key in a secret manager ✔ credit limit on the key ✔ `max_tokens` set ✔ fallback list ✔ cost logged per request ✔ budget alert enabled ✔.

## ✅ Checkpoint

You should now be able to:

- Build a request that falls back across models and prefers cheap-but-fast endpoints.
- Explain the difference between prompt caching and response caching and when each pays off.
- Get exact per-request cost and push traces to an observability tool.
- Wire OpenRouter into LangChain / Vercel AI SDK / a coding assistant.
- List the controls that stop a leaked key from becoming an expensive incident.

👉 Labs: [06 Fallback & routing](../labs/lab06-fallback-routing/) · [07 Multi-model chat app](../labs/lab07-multi-model-chat/) · [08 Cost dashboard](../labs/lab08-cost-dashboard/)

---

[← 04 API Usage](04-api-usage.md) · [TOC](README.md) · [Next: 06 Top 5 Use Cases →](06-top-5-use-cases.md)

*Created by Narit Apisamachan — The Narit Lab · [MIT License](../LICENSE)*
