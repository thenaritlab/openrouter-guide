[🏠 Home](../README.md) · [📚 TOC](README.md) · 🇺🇸 **English** · [🇹🇭 ภาษาไทย](../th/08-labs.md)

`Home / Chapter 08`

# 08 · Labs — Learn by Doing 🟢→🔴

Eight hands-on labs, each in its own folder under [`labs/`](../labs/) with runnable code, a README, and expected output.

## Prerequisites

- An OpenRouter account with a few dollars of credits (free models work for Labs 01–03).
- `OPENROUTER_API_KEY` set in your environment or in a `.env` file (each lab ships a `.env.example`).
- **Python 3.10+** (`pip install -r requirements.txt` in each lab) — Labs 07 and 08 also offer Node.js 18+ variants.
- curl (Lab 01) and a terminal.

## How to run a lab

```bash
cd labs/lab01-first-call
cp .env.example .env          # paste your key into .env
pip install -r requirements.txt
python main.py
```

Each lab README follows the same structure: **Goal → Prerequisites → Steps → Code → Expected output → Common mistakes → Challenge.**

## The labs

| # | Lab | Level | You will build | Chapters |
|---|-----|-------|----------------|----------|
| 01 | [First API call](../labs/lab01-first-call/) | 🟢 | curl + Python call, read model/usage | 02 |
| 02 | [Switch models with one line](../labs/lab02-switch-models/) | 🟢 | Same prompt on 3 models, side-by-side output and tokens | 03 |
| 03 | [Streaming](../labs/lab03-streaming/) | 🟢 | Token-by-token printing with mid-stream error handling | 04 |
| 04 | [Tool calling](../labs/lab04-tool-calling/) | 🟡 | Full tool round-trip with a fake sales lookup | 04 |
| 05 | [Structured output](../labs/lab05-structured-output/) | 🟡 | JSON Schema extraction + validation | 04 |
| 06 | [Fallback & provider routing](../labs/lab06-fallback-routing/) | 🟡 | Force a failure, watch `models` fallback kick in; try `provider` options | 05 |
| 07 | [Multi-model chat app](../labs/lab07-multi-model-chat/) | 🔴 | Local web chat with a model picker behind a thin backend | 05, 06 |
| 08 | [Cost dashboard](../labs/lab08-cost-dashboard/) | 🔴 | Log every call's tokens/cost to SQLite and summarize by model | 05, 06 |

## Suggested order

Do 01 → 02 → 03 in one sitting (≈45 min). Then 04 → 05 → 06 (≈90 min). Finish with 07 and 08 as a small project (≈2–3 h).

## Safety rails for labs

- Create a **dedicated API key** for labs with a small credit limit.
- Every lab sets `max_tokens`.
- Delete the key when you are done.

---

[← 07 Comparison](07-comparison.md) · [TOC](README.md) · [Next: 09 FAQ & Troubleshooting →](09-faq-troubleshooting.md)

*Created by Narit Apisamachan — The Narit Lab · [MIT License](../LICENSE)*
