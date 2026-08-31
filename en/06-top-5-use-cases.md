[🏠 Home](../README.md) · [📚 TOC](README.md) · 🇺🇸 **English** · [🇹🇭 ภาษาไทย](../th/06-top-5-use-cases.md)

`Home / Chapter 06`

# 06 · Top 5 Real-Work Use Cases 🟡

Each use case follows the same template: **Business problem → Why OpenRouter → Architecture → Steps → Code → Expected result → Cost estimate.**

Cost estimates are expressed as *token volumes*, not dollars — multiply by the current prices on the model page. All code uses the setup from Chapter 04.

**In this chapter**
1. [Customer-support chatbot with automatic failover](#1-customer-support-chatbot-with-automatic-failover)
2. [Document summarization / RAG pipeline](#2-document-summarization--rag-pipeline)
3. [Cost-optimized batch processing with model tiers](#3-cost-optimized-batch-processing-with-model-tiers)
4. [Internal AI assistant for a team](#4-internal-ai-assistant-for-a-team)
5. [Evaluating models before you commit](#5-evaluating-models-before-you-commit)

---

## 1. Customer-support chatbot with automatic failover

**Business problem.** A retail company's LINE/web chatbot answers order and stock questions 24/7. Any provider outage or rate limit means lost sales and angry customers.

**Why OpenRouter.** One integration gives model fallback (`models`), provider fallback (default), and a `Retry-After` header when you are truly rate-limited — without writing your own multi-vendor client.

```mermaid
flowchart LR
    C[Customer<br/>LINE / web] --> B[Bot backend]
    B --> OR[OpenRouter<br/>models: Claude → GPT-mini → Gemini]
    OR --> P[(Order DB via tool call)]
    B --> Log[(Conversation + cost log)]
```

**Steps**
1. Write a system prompt with tone, language rules, and what the bot must never do.
2. Expose order lookup as a **tool** (Chapter 04).
3. Set a fallback chain: strong model first, cheaper/faster ones behind it.
4. Set `max_tokens`, log `response.model` and `usage`.
5. Alert if the fallback rate goes above, say, 5%.

**Code**

```python
def support_reply(history, user_msg):
    messages = [SYSTEM] + history + [{"role": "user", "content": user_msg}]
    resp = client.chat.completions.create(
        model="anthropic/claude-sonnet-4.5",
        messages=messages,
        tools=ORDER_TOOLS,
        max_tokens=400,
        extra_body={
            "models": ["anthropic/claude-sonnet-4.5", "openai/gpt-5-mini", "google/gemini-3-flash-preview"],
            "provider": {"data_collection": "deny"},
            "usage": {"include": True},
        },
    )
    log(resp.model, resp.usage)          # which model answered + cost
    return resp                           # handle tool_calls as in Chapter 04
```

**Expected result.** Normal traffic is served by the primary model; during an outage the log shows `openai/gpt-5-mini` for a few minutes and customers notice nothing.

**Cost estimate.** ~600 input + 150 output tokens per turn. At 10,000 turns/day: ~6M input + 1.5M output tokens/day. Look up the two prices for your primary model and multiply.

---

## 2. Document summarization / RAG pipeline

**Business problem.** A consulting team needs answers grounded in hundreds of internal PDFs (proposals, SOWs, meeting notes). Copy-pasting into a chat window does not scale and leaks data.

**Why OpenRouter.** Embeddings, rerank, and chat models through one key; per-request `zdr: true` for documents that must not be retained; the same code can switch the answer model when a better/cheaper one appears.

```mermaid
flowchart TB
    subgraph Ingest
    D[PDFs] --> X[Extract text + chunk] --> E[Embeddings API] --> V[(Vector DB)]
    end
    subgraph Query
    Q[Question] --> E2[Embed question] --> V --> R[Top-k chunks] --> RR[Rerank API] --> LLM[Chat model] --> A[Grounded answer + citations]
    end
```

**Steps**
1. Chunk documents (~500 tokens, 10% overlap) and embed via `POST /api/v1/embeddings`.
2. Store vectors (pgvector, Qdrant, SQLite-vec…).
3. At query time embed the question, fetch top 20, rerank to top 5 via `POST /api/v1/rerank`.
4. Build a prompt with the chunks and ask for an answer **with chunk IDs as citations**.
5. Return "not found in documents" when confidence is low.

**Code (query step)**

```python
def answer(question, chunks):
    context = "\n\n".join(f"[{c['id']}] {c['text']}" for c in chunks)
    resp = client.chat.completions.create(
        model="~anthropic/claude-sonnet-latest",
        messages=[
            {"role": "system", "content": "Answer only from the context. Cite chunk ids like [12]. If the answer is not in the context, say so."},
            {"role": "user", "content": f"Context:\n{context}\n\nQuestion: {question}"},
        ],
        max_tokens=600,
        extra_body={"provider": {"zdr": True}},
    )
    return resp.choices[0].message.content
```

See OpenRouter's [RAG cookbook](https://openrouter.ai/docs/cookbook/evaluate-and-optimize/rag.md) for the embeddings and rerank calls.

**Expected result.** Answers quote specific documents; hallucinations drop because the model is told to refuse when context is missing.

**Cost estimate.** Ingest is one-time (embedding tokens ≈ total document tokens). Per query: ~3,000 input (5 chunks + question) + 400 output tokens.

---

## 3. Cost-optimized batch processing with model tiers

**Business problem.** Nightly job classifies 50,000 support tickets and extracts fields. Using a frontier model for all of them is 10–30× more expensive than necessary.

**Why OpenRouter.** Switch models per record with one string; `:floor` and `max_price` cap spend; structured output guarantees parseable JSON; `usage.include` gives exact cost per record.

```mermaid
flowchart LR
    T[Tickets] --> R{Router rule<br/>length / keywords}
    R -->|simple 80%| S[Small model :floor]
    R -->|complex 20%| L[Large model]
    S & L --> J[JSON Schema output] --> DB[(Warehouse)]
    S & L --> $[(Cost per record)]
```

**Steps**
1. Define one JSON schema for the extraction.
2. Write a cheap heuristic (ticket length, presence of legal/refund keywords) to choose the tier.
3. Run with `response_format` + `require_parameters`.
4. Log `usage.cost` per record; sample 2% of "simple" records through the large model to check quality drift.

**Code**

```python
def tier(ticket):
    return "large" if len(ticket) > 1500 or "refund" in ticket.lower() else "small"

MODELS = {"small": "google/gemini-3-flash-preview:floor", "large": "anthropic/claude-sonnet-4.5"}

def extract(ticket):
    resp = client.chat.completions.create(
        model=MODELS[tier(ticket)],
        messages=[{"role": "user", "content": ticket}],
        response_format={"type": "json_schema", "json_schema": {"name": "ticket", "strict": True, "schema": TICKET_SCHEMA}},
        max_tokens=300,
        extra_body={"provider": {"require_parameters": True, "max_price": {"prompt": 2, "completion": 8}},
                    "usage": {"include": True}},
    )
    return json.loads(resp.choices[0].message.content), resp.usage
```

**Expected result.** Same output schema for every record; total cost dominated by the 20% complex tier.

**Cost estimate.** 50,000 × ~700 input + 120 output tokens. With 80% on a small model, blended cost is typically a small fraction of the all-frontier run — verify with your own `usage.cost` totals after a 1,000-ticket dry run.

---

## 4. Internal AI assistant for a team

**Business problem.** A 20-person team wants a shared ChatGPT-style assistant with company instructions, but management wants per-person cost visibility, no training on company data, and the ability to switch models without retraining staff.

**Why OpenRouter.** One key with a credit limit (or one key per user), `data_collection: "deny"`, a model picker in the UI backed by the same code, and the Activity page for cost by key.

```mermaid
flowchart LR
    U[Staff browser] --> W[Internal web app<br/>login + model picker]
    W -->|key per user or 'user' field| OR[OpenRouter]
    OR --> M1[Claude] & M2[GPT] & M3[Gemini] & M4[DeepSeek]
    W --> S[(Chat history + spend by user)]
```

**Steps**
1. Build a minimal chat UI (Lab 07 gives you a starting point).
2. Store system instructions centrally; let users pick from an allow-list of 4–5 models.
3. Send `"user": "<employee-id>"` with each request; or issue one OpenRouter key per user with a monthly limit.
4. Set account privacy to block training providers; enable a workspace budget.
5. Review the Activity page monthly; retire models nobody uses.

**Code (key idea)**

```python
resp = client.chat.completions.create(
    model=user_selected_model,           # from allow-list
    messages=messages,
    max_tokens=1000,
    extra_body={"user": employee_id, "provider": {"data_collection": "deny"}},
)
```

**Expected result.** Staff get a fast assistant; finance gets a per-person cost report; IT can add a new model by appending one slug to the allow-list.

**Cost estimate.** ~1,200 input (history) + 300 output tokens per message; 20 people × 30 messages/day ≈ 720k input + 180k output tokens/day.

---

## 5. Evaluating models before you commit

**Business problem.** You are choosing a model for a production feature (e.g. Thai-language dashboard commentary). Vendor benchmarks do not reflect your data.

**Why OpenRouter.** Run the identical prompt set across 5–10 models by looping over slugs; compare quality, latency, and exact cost in one afternoon with one key. Fallback lists later reuse the winners.

```mermaid
flowchart LR
    P[Prompt set + gold answers] --> L[Loop over model slugs]
    L --> OR[OpenRouter]
    OR --> O[Outputs + latency + cost]
    O --> J[Judge model scores 1–5]
    J --> T[Leaderboard CSV]
```

**Steps**
1. Collect 50–100 real prompts and, where possible, reference answers.
2. Pick candidate slugs (mix frontier + mid-tier + open).
3. For each model × prompt: record output, wall-clock time, `usage`.
4. Score with rubric — human for a sample, a strong "judge" model for the rest.
5. Plot quality vs cost; choose the knee of the curve.

**Code**

```python
import time, csv
CANDIDATES = ["anthropic/claude-sonnet-4.5", "openai/gpt-5-mini",
              "google/gemini-3-flash-preview", "deepseek/deepseek-v3.2",
              "meta-llama/llama-3.3-70b-instruct"]

with open("eval.csv", "w", newline="") as f:
    w = csv.writer(f); w.writerow(["model", "prompt_id", "latency_s", "prompt_tokens", "completion_tokens", "cost", "output"])
    for m in CANDIDATES:
        for pid, prompt in PROMPTS.items():
            t0 = time.time()
            r = client.chat.completions.create(model=m, messages=[{"role": "user", "content": prompt}],
                                               max_tokens=400, extra_body={"usage": {"include": True}})
            u = r.usage
            w.writerow([r.model, pid, round(time.time()-t0, 2), u.prompt_tokens, u.completion_tokens,
                        getattr(u, "cost", ""), r.choices[0].message.content])
```

**Expected result.** A CSV you can pivot in Tableau/Excel: quality score vs cost per 1,000 requests vs p90 latency per model.

**Cost estimate.** 5 models × 100 prompts × ~600 tokens ≈ 300k tokens total — usually a few dollars for the whole evaluation.

---

## ✅ Checkpoint

You should now be able to pick the pattern that matches your situation (resilience, grounding, cost tiering, shared assistant, or model selection) and explain which OpenRouter features carry it.

---

[← 05 Advanced](05-advanced.md) · [TOC](README.md) · [Next: 07 Comparison →](07-comparison.md)

*Created by Narit Apisamachan — The Narit Lab · [MIT License](../LICENSE)*
