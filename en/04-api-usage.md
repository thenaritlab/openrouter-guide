[🏠 Home](../README.md) · [📚 TOC](README.md) · 🇺🇸 **English** · [🇹🇭 ภาษาไทย](../th/04-api-usage.md)

`Home / Chapter 04`

# 04 · API Usage 🟡

**In this chapter**
- [Setup used in every example](#setup-used-in-every-example)
- [Chat completions and system prompts](#chat-completions-and-system-prompts)
- [Parameters that matter](#parameters-that-matter)
- [Streaming](#streaming)
- [Tool / function calling](#tool--function-calling)
- [Structured output (JSON Schema)](#structured-output-json-schema)
- [Vision and PDFs](#vision-and-pdfs)
- [Error handling](#error-handling)
- [Checkpoint](#-checkpoint)

---

## Setup used in every example

```python
import os, json
from openai import OpenAI

client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key=os.environ["OPENROUTER_API_KEY"],
)
MODEL = "~anthropic/claude-sonnet-latest"   # swap freely
```

## Chat completions and system prompts

```python
resp = client.chat.completions.create(
    model=MODEL,
    messages=[
        {"role": "system", "content": "You are a concise assistant for a Thai BI consultancy. Answer in the user's language."},
        {"role": "user", "content": "สรุปข้อดีของ Tableau Cloud 3 ข้อ"},
    ],
    max_tokens=300,
)
print(resp.choices[0].message.content)
```

Keep the **system** message for stable instructions (persona, format, language). Put user data in **user** messages. For multi-turn chat, append each `assistant` reply and the next `user` message to the list — the API is stateless.

## Parameters that matter

| Parameter | Typical value | Notes |
|-----------|---------------|-------|
| `max_tokens` | 256–4096 | Output cap. Always set in production. |
| `temperature` | 0–1 | 0 for extraction/classification, 0.7 for writing. Some newer reasoning models ignore or reject it. |
| `top_p` | 0.9–1 | Alternative to temperature; change one, not both. |
| `stop` | `["\n\n"]` | Stop sequences. |
| `seed` | int | Best-effort determinism where supported. |
| `response_format` | see below | JSON output. |
| `tools` / `tool_choice` | see below | Function calling. |
| `usage: {include: true}` | | Return cost with the response. |
| `models` | `[...]` | Model fallback list (OpenRouter-specific). |
| `provider` | `{...}` | Provider routing (OpenRouter-specific). |

OpenRouter-specific fields go in `extra_body` when using the OpenAI SDK:

```python
resp = client.chat.completions.create(
    model=MODEL,
    messages=[{"role": "user", "content": "hi"}],
    extra_body={"usage": {"include": True}, "provider": {"sort": "price"}},
)
```

Not every provider supports every parameter; unsupported ones are silently ignored unless you set `provider.require_parameters: true`.

## Streaming

Set `stream=True`; tokens arrive as server-sent events.

```python
stream = client.chat.completions.create(
    model=MODEL,
    messages=[{"role": "user", "content": "Write a 4-line poem about dashboards."}],
    stream=True,
)
for chunk in stream:
    delta = chunk.choices[0].delta.content if chunk.choices else None
    if delta:
        print(delta, end="", flush=True)
print()
```

Two things to handle in real code:

- Some chunks have an empty `choices` list (metadata / keep-alive); guard for it as above.
- If the provider fails **after** streaming starts, OpenRouter cannot fail over; you receive a chunk with `finish_reason: "error"` and an `error` object. Treat that as a retryable failure on your side.

## Tool / function calling

Tools use the OpenAI format. The model returns a `tool_calls` request; you execute the function and send the result back.

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_sales",
        "description": "Get total sales for a Thai province and month",
        "parameters": {
            "type": "object",
            "properties": {
                "province": {"type": "string"},
                "month": {"type": "string", "description": "YYYY-MM"},
            },
            "required": ["province", "month"],
        },
    },
}]

def get_sales(province, month):
    return {"province": province, "month": month, "total_thb": 1_250_000}  # demo

messages = [{"role": "user", "content": "ยอดขายจังหวัดระยอง เดือน 2026-07 เท่าไหร่"}]
first = client.chat.completions.create(model=MODEL, messages=messages, tools=tools)
msg = first.choices[0].message

if msg.tool_calls:
    messages.append(msg)
    for call in msg.tool_calls:
        args = json.loads(call.function.arguments)
        result = get_sales(**args)
        messages.append({
            "role": "tool",
            "tool_call_id": call.id,
            "content": json.dumps(result),
        })
    final = client.chat.completions.create(model=MODEL, messages=messages, tools=tools)
    print(final.choices[0].message.content)
else:
    print(msg.content)
```

Tips:
- Check the model supports `tools` (model page → supported parameters). OpenRouter also tries to route only to providers known to support tool use.
- For flaky tool-calling on open models, try the `:exacto` variant.
- The Agent SDK (`@openrouter/agent`, TypeScript) runs the tool loop for you; Lab 04 shows the manual loop so you understand it.

## Structured output (JSON Schema)

```python
schema = {
    "type": "object",
    "properties": {
        "customer": {"type": "string"},
        "sentiment": {"type": "string", "enum": ["positive", "neutral", "negative"]},
        "issues": {"type": "array", "items": {"type": "string"}},
    },
    "required": ["customer", "sentiment", "issues"],
    "additionalProperties": False,
}

resp = client.chat.completions.create(
    model="openai/gpt-5-mini",
    messages=[{"role": "user", "content": "Review from Somchai: app crashes on login, but support was quick."}],
    response_format={
        "type": "json_schema",
        "json_schema": {"name": "review", "strict": True, "schema": schema},
    },
    extra_body={"provider": {"require_parameters": True}},
)
data = json.loads(resp.choices[0].message.content)
print(data["sentiment"], data["issues"])
```

- Use `strict: true` and `additionalProperties: false` — enforcement is strongest on providers with a native strict mode.
- `require_parameters: True` prevents routing to an endpoint that would ignore `response_format`.
- For non-streaming requests you can add the **Response Healing** plugin to auto-fix slightly malformed JSON. Always still `try/except` the `json.loads`.

## Vision and PDFs

Images (URL or base64) and PDFs are sent as content parts:

```python
resp = client.chat.completions.create(
    model="google/gemini-3-flash-preview",
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "What KPI does this dashboard screenshot highlight?"},
            {"type": "image_url", "image_url": {"url": "https://example.com/dashboard.png"}},
        ],
    }],
)
```

PDFs use `{"type": "file", "file": {"filename": "report.pdf", "file_data": "data:application/pdf;base64,..."}}` and work with any model — OpenRouter parses the text when the model itself cannot read PDFs. Check the [PDF inputs guide](https://openrouter.ai/docs/guides/overview/multimodal/pdfs) for parsing options and pricing.

## Error handling

HTTP status mirrors `error.code` for request-level failures:

| Code | Meaning | What to do |
|------|---------|-----------|
| 400 | Bad request / context too long | Fix params; shorten prompt; add `models` fallback |
| 401 | Bad or disabled key | Check env var; regenerate key |
| 402 | Insufficient credits | Top up; enable auto top-up |
| 403 | Moderation flag or guardrail block | Inspect `error.metadata` |
| 408 | Timeout | Retry |
| 429 | Rate limited | Wait `Retry-After` seconds, back off |
| 502 | Model/provider down or bad response | Retry; fallbacks usually handle it |
| 503 | No provider matches your routing rules | Loosen `provider` constraints |

Robust wrapper with backoff:

```python
import time
from openai import APIStatusError, APIConnectionError

def ask(messages, model=MODEL, retries=3):
    for attempt in range(retries):
        try:
            return client.chat.completions.create(model=model, messages=messages, max_tokens=500)
        except APIStatusError as e:
            if e.status_code in (429, 502, 503, 408) and attempt < retries - 1:
                wait = int(e.response.headers.get("Retry-After", 2 ** attempt))
                time.sleep(wait); continue
            raise
        except APIConnectionError:
            if attempt < retries - 1:
                time.sleep(2 ** attempt); continue
            raise
```

The `error.metadata.error_type` field (e.g. `rate_limit_exceeded`, `context_length_exceeded`, `payment_required`) is the stable value to switch on programmatically.

## ✅ Checkpoint

You should now be able to:

- Send system + user messages and control output with `max_tokens` and `temperature`.
- Stream a response and handle the mid-stream error chunk.
- Run a complete tool-calling round trip.
- Get schema-validated JSON and guard the parse.
- Map the common HTTP codes to a recovery action.

👉 Labs: [03 Streaming](../labs/lab03-streaming/) · [04 Tool calling](../labs/lab04-tool-calling/) · [05 Structured output](../labs/lab05-structured-output/)

---

[← 03 Core Concepts](03-core-concepts.md) · [TOC](README.md) · [Next: 05 Advanced →](05-advanced.md)

*Created by Narit Apisamachan — The Narit Lab · [MIT License](../LICENSE)*
