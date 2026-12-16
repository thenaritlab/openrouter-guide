[🏠 Home](../README.md) · [📚 TOC](README.md) · 🇺🇸 **English** · [🇹🇭 ภาษาไทย](../th/02-getting-started.md)

`Home / Chapter 02`

# 02 · Getting Started 🟢

**In this chapter**
- [Step 1 — Create an account](#step-1--create-an-account)
- [Step 2 — Add credits](#step-2--add-credits)
- [Step 3 — Create an API key](#step-3--create-an-api-key)
- [Step 4 — Your first request (curl)](#step-4--your-first-request-curl)
- [Step 5 — The same request in Python](#step-5--the-same-request-in-python)
- [Step 6 — The same request in Node.js](#step-6--the-same-request-in-nodejs)
- [Reading the response](#reading-the-response)
- [Checking usage and cost](#checking-usage-and-cost)
- [Checkpoint](#-checkpoint)

---

## Step 1 — Create an account

Go to [openrouter.ai](https://openrouter.ai) and sign up (email, Google, GitHub, or MetaMask are offered). New accounts get a small free allowance for testing, and you can use `:free` models without paying anything (with daily request limits).

## Step 2 — Add credits

Open **Settings → Credits** ([openrouter.ai/settings/credits](https://openrouter.ai/settings/credits)) and buy credits. Credits are USD deposits used for inference. Notes:

- A processing fee is added at purchase (see the pricing page for the current rate).
- You can turn on **auto top-up** so you never hit a 402 in production.
- Buying even a small amount of credits raises the daily limit on free models significantly.

For a one-time top-up with USDT on TRON, [ROZO](https://checkout.rozo.ai/blog/pay-openrouter-with-usdt-trc20) is a third-party option. Check the network, total cost and credit amount before paying. Confirm the balance in OpenRouter. You do not need to share your API key.

## Step 3 — Create an API key

Go to **Settings → API Keys** ([openrouter.ai/settings/keys](https://openrouter.ai/settings/keys)) → **Create Key**.

- Give it a name (e.g. `dev-laptop`, `prod-chatbot`).
- Optionally set a **credit limit** on the key — do this for anything you deploy.
- Copy the key now; it is shown once. It looks like `sk-or-v1-…`.

Store it as an environment variable, never in code:

```bash
# macOS / Linux
export OPENROUTER_API_KEY="sk-or-v1-..."

# Windows PowerShell
$env:OPENROUTER_API_KEY="sk-or-v1-..."
```

## Step 4 — Your first request (curl)

```bash
curl https://openrouter.ai/api/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -d '{
    "model": "~openai/gpt-latest",
    "messages": [
      { "role": "user", "content": "Explain OpenRouter in one sentence." }
    ]
  }'
```

Two things to notice:

- The endpoint and body are exactly the OpenAI Chat Completions format.
- `~openai/gpt-latest` is a **latest alias** that always resolves to the newest OpenAI flagship. You can put any model slug from [openrouter.ai/models](https://openrouter.ai/models) here, e.g. `anthropic/claude-sonnet-4.5`, `google/gemini-3-flash-preview`, or `deepseek/deepseek-v3.2`.

## Step 5 — The same request in Python

Because OpenRouter is OpenAI-compatible, the official `openai` package works by changing `base_url`:

```bash
pip install openai python-dotenv
```

```python
# first_call.py
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key=os.environ["OPENROUTER_API_KEY"],
)

completion = client.chat.completions.create(
    model="~openai/gpt-latest",
    messages=[{"role": "user", "content": "Explain OpenRouter in one sentence."}],
    extra_headers={
        # Optional: lets your app appear in OpenRouter's public rankings
        "HTTP-Referer": "https://github.com/thenaritlab/openrouter-guide",
        "X-OpenRouter-Title": "OpenRouter Guide Lab",
    },
)

print(completion.choices[0].message.content)
print("model used:", completion.model)
print("tokens:", completion.usage)
```

OpenRouter also ships its own Python SDK (`pip install openrouter`) with `client.chat.send(...)`. Both work; this guide uses the OpenAI SDK because most tutorials and frameworks already speak it.

## Step 6 — The same request in Node.js

```bash
npm init -y && npm install openai
```

```javascript
// first_call.mjs
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://openrouter.ai/api/v1",
  apiKey: process.env.OPENROUTER_API_KEY,
  defaultHeaders: {
    "HTTP-Referer": "https://github.com/thenaritlab/openrouter-guide",
    "X-OpenRouter-Title": "OpenRouter Guide Lab",
  },
});

const completion = await client.chat.completions.create({
  model: "~openai/gpt-latest",
  messages: [{ role: "user", content: "Explain OpenRouter in one sentence." }],
});

console.log(completion.choices[0].message.content);
console.log("model used:", completion.model);
```

Run with `node first_call.mjs`.

## Reading the response

A trimmed response looks like this:

```json
{
  "id": "gen-1234567890",
  "model": "openai/gpt-5.5",
  "provider": "OpenAI",
  "choices": [
    {
      "message": { "role": "assistant", "content": "OpenRouter is ..." },
      "finish_reason": "stop"
    }
  ],
  "usage": { "prompt_tokens": 14, "completion_tokens": 32, "total_tokens": 46 }
}
```

| Field | Why it matters |
|-------|---------------|
| `model` | The model that **actually** answered (important when using aliases or fallbacks) |
| `provider` | Which hosting provider served it |
| `choices[0].message.content` | The answer |
| `finish_reason` | `stop` = normal, `length` = hit `max_tokens`, `error` = provider error mid-generation |
| `usage` | Token counts — multiply by the model's price to get cost |

## Checking usage and cost

- **Activity page:** [openrouter.ai/activity](https://openrouter.ai/activity) shows every request with model, provider, tokens, and cost. Filter by API key to see what each app spends.
- **In the response:** add `"usage": {"include": true}` to the request body to get cost details returned inline (used in Lab 08).
- **Credits API:** `GET https://openrouter.ai/api/v1/credits` returns total purchased and used (requires a management key — see Chapter 05).

## ✅ Checkpoint

You should now be able to:

- Create an account, buy credits, and create a key with a spending limit.
- Make a successful request from curl, Python, and Node.js.
- Point to where the answer, the actual model, and the token counts live in the response.
- Find your spend for a given key on the Activity page.

👉 Do it for real: [Lab 01 — First API call](../labs/lab01-first-call/)

---

[← 01 What is OpenRouter](01-what-is-openrouter.md) · [TOC](README.md) · [Next: 03 Core Concepts →](03-core-concepts.md)

*Created by Narit Apisamachan — The Narit Lab · [MIT License](../LICENSE)*
