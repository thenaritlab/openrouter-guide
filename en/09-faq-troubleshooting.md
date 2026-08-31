[🏠 Home](../README.md) · [📚 TOC](README.md) · 🇺🇸 **English** · [🇹🇭 ภาษาไทย](../th/09-faq-troubleshooting.md)

`Home / Chapter 09`

# 09 · FAQ & Troubleshooting 🟢

**In this chapter**
- [Errors](#errors)
- [Cost surprises](#cost-surprises)
- [Latency](#latency)
- [Privacy and region](#privacy-and-region)
- [Everything else](#everything-else)

---

## Errors

**401 Unauthorized — "No auth credentials found" / invalid key**
The header is missing or the key is wrong/disabled. Check `echo $OPENROUTER_API_KEY`, make sure the header is `Authorization: Bearer sk-or-v1-...`, and that the key was not deleted in Settings → API Keys.

**402 Payment Required — insufficient credits**
Your balance (or the key's own credit limit) is exhausted. Top up in Settings → Credits, raise the key limit, or enable auto top-up. Free models still need a positive-or-zero balance; a negative balance blocks them too.

**403 Forbidden**
Either a moderation flag (see `error.metadata.reasons` and `flagged_input`) or a guardrail rule your org configured (model allow-list, prompt-injection detection). Adjust the prompt or the guardrail.

**404 / "No endpoints found" / model not found**
The slug is wrong or the model was removed; or your privacy settings / `provider.only` exclude every provider. Copy the slug from the model page and check Settings → Privacy.

**429 Too Many Requests**
Rate limited (free model daily cap, or provider limit). Read the `Retry-After` header, back off, and consider paid models or a `models` fallback list.

**502 Bad Gateway**
The provider returned an invalid/empty response. Usually transient; fallbacks normally absorb it. If persistent, try another provider via `provider.ignore` or another model.

**503 Service Unavailable — no provider meets routing requirements**
Your `provider` constraints (e.g. `only`, `zdr`, `max_price`, `quantizations`) filtered out everything. Loosen one constraint at a time.

**400 context_length_exceeded**
Prompt + `max_tokens` exceed the model's window. Trim history, lower `max_tokens`, or use a longer-context model; adding a `models` fallback with a bigger window also works.

**Streaming stops with `finish_reason: "error"`**
Mid-stream provider failure; OpenRouter cannot fail over once bytes were sent. Retry the request on your side.

**Tool calls come back empty / model ignores tools**
Model or provider does not support `tools`. Check supported parameters; add `provider.require_parameters: true`; try `:exacto`.

**JSON output is malformed**
Provider does not enforce `json_schema` strictly. Set `strict: true`, `require_parameters: true`, and enable Response Healing; always validate.

## Cost surprises

- **Bill higher than expected?** Check the Activity page filtered by key. Common causes: no `max_tokens`, long chat histories re-sent every turn, reasoning tokens on thinking models, image/PDF processing charges.
- **Which model actually answered?** Read `response.model` — with `openrouter/auto`, `~…-latest`, or `models` fallbacks it may not be the one you named.
- **Fee vs price.** Model prices are pass-through; the fee is applied when you buy credits. Refunds for unused credits are possible only within a short window after purchase — see the FAQ.
- **Do credits expire?** Terms allow expiry after one year — spend them.

## Latency

- **Slow first token.** Cold-start on a rarely used model, or the cheapest provider is slow. Try `model:nitro`, `provider.sort: "latency"`, or `preferred_max_latency`.
- **Occasional very slow responses.** Set `preferred_max_latency: {"p90": 3}` so consistently slow endpoints are deprioritized.
- **Compare providers.** Each model page shows latency and throughput per provider.

## Privacy and region

- **Are my prompts stored?** Not by OpenRouter unless you opt in. Providers vary — see Data Policy tags; enforce with `data_collection: "deny"` or `zdr: true`.
- **Can I keep data in one region?** In-region EU/US routing is an enterprise feature; otherwise pick providers/regions explicitly with `provider.only` (e.g. a specific Vertex region slug).
- **Can I use my own vendor accounts?** Yes — BYOK in Settings; a monthly allowance is fee-free, after which a small percentage fee applies.

## Everything else

- **Is there a free tier?** Yes: `:free` models and `openrouter/free`, with daily request caps.
- **Which SDK should I use?** Anything OpenAI-compatible works; OpenRouter also has official TS/Python/Go SDKs and an Agent SDK.
- **Where do I get help?** OpenRouter Discord (#help) for technical questions; support@openrouter.ai for billing.
- **Where are the official docs?** [openrouter.ai/docs](https://openrouter.ai/docs) — the full index is at `/docs/llms.txt`.

---

[← 08 Labs](08-labs.md) · [TOC](README.md) · [🏠 Home](../README.md)

*Created by Narit Apisamachan — The Narit Lab · [MIT License](../LICENSE)*
