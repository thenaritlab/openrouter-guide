[🏠 Home](../README.md) · [📚 TOC](README.md) · 🇺🇸 **English** · [🇹🇭 ภาษาไทย](../th/07-comparison.md)

`Home / Chapter 07`

# 07 · OpenRouter vs the Alternatives 🟡

**In this chapter**
- [The landscape](#the-landscape)
- [Comparison table](#comparison-table)
- [Notes per alternative](#notes-per-alternative)
- [Decision guide](#decision-guide)
- [Checkpoint](#-checkpoint)

> Product features and pricing change quickly. This table reflects the general positioning of each product; verify specifics on each vendor's site before deciding. <!-- VERIFY: re-check each vendor's current features before publishing -->

---

## The landscape

There are four kinds of "alternative":

```mermaid
flowchart TB
    A[Direct provider APIs<br/>OpenAI · Anthropic · Google] --- B[Hosted multi-model routers<br/>OpenRouter · Portkey]
    B --- C[Self-hosted gateways<br/>LiteLLM]
    C --- D[Inference clouds for open models<br/>Together AI · Groq]
    D --- E[Hyperscaler model platforms<br/>AWS Bedrock · Azure AI Foundry]
```

## Comparison table

| | **OpenRouter** | Direct APIs | **LiteLLM** | **Portkey** | **Together AI** | **Groq** | **AWS Bedrock** | **Azure AI Foundry** |
|--|--|--|--|--|--|--|--|--|
| Type | Hosted router | Single vendor | Open-source proxy (self-host) + cloud | Hosted AI gateway | Hosting for open models | Hosting for open models (custom chips) | Cloud model platform | Cloud model platform |
| Model breadth | Hundreds, all major labs + open | One lab | Any (you connect keys) | Many (you connect keys) | Open models (+ some partner) | Small curated set of open models | Amazon, Anthropic, Meta, Mistral, others | OpenAI, Microsoft, Meta, Mistral, others |
| Whose keys / billing | One OpenRouter bill (or BYOK) | Per vendor | Your own vendor keys | Your keys or Portkey credits | Together bill | Groq bill | AWS bill | Azure bill |
| Pricing model | Pass-through model price + fee on credit purchase | List price | Free OSS; paid enterprise | Free tier + paid plans | Per-token | Per-token | Per-token (+ provisioned) | Per-token (+ PTU) |
| Routing & fallback | Built-in: provider + model fallback, sort, price caps | None | Yes (config) | Yes (config) | Within Together only | No | Cross-region routing | Deployments/regions |
| Self-host option | No (enterprise in-region routing) | n/a | **Yes** | Hybrid/self-host on paid tiers | No | No | Runs in your AWS account | Runs in your Azure tenant |
| Enterprise features | Workspaces, budgets, guardrails, SSO/SCIM, broadcast to observability tools | Vendor-specific | RBAC, budgets, logging | Guardrails, observability, prompt mgmt | Fine-tuning, dedicated endpoints | Dedicated capacity | IAM, VPC, compliance suite | Entra ID, VNet, compliance suite |
| Data privacy | Metadata only by default; ZDR filters; provider policy tags | Vendor policy | Fully in your control | Configurable | Together policy | Groq policy | AWS data boundary | Azure data boundary |
| Best fit | Fast multi-model access with failover and one bill | Deepest access to one lab | Teams wanting an in-house gateway | Teams wanting gateway + observability as SaaS | Cheap/fast open models, fine-tuning | Ultra-low latency on a few models | AWS-native orgs | Microsoft-native orgs |

## Notes per alternative

**Direct provider APIs.** Newest features first, fewest moving parts. But every extra vendor means another key, SDK, and bill, and no failover between vendors.

**LiteLLM.** Open-source Python proxy that exposes an OpenAI-compatible endpoint over 100+ providers, with virtual keys, budgets, and logging. You run and maintain it. Common combo: LiteLLM in your VPC with OpenRouter as one of its upstreams.

**Portkey.** Hosted gateway focused on reliability (retries, fallbacks, load balancing), guardrails, and observability. Closer to OpenRouter in shape; differs in billing model (mostly your own vendor keys) and product emphasis (ops tooling).

**Together AI.** Inference cloud for open-weight models with competitive prices, fine-tuning, and dedicated endpoints. Not a router — it *is* one of the providers OpenRouter can route to.

**Groq.** Custom hardware for very fast token generation on a limited set of open models. Great for latency-sensitive demos; also reachable through OpenRouter.

**AWS Bedrock / Azure AI Foundry.** Choose these when procurement, IAM, private networking, and compliance already live in that cloud. Model choice is limited to what the cloud has licensed; cross-vendor coverage is narrower than OpenRouter's.

## Decision guide

Choose **OpenRouter** if you want the widest model choice with failover, one bill, and no infrastructure to run — especially for prototypes, startups, consultancies, and teams that want to compare or switch models often.

Choose a **direct API** if you are committed to one lab and need its newest features on release day, or you have negotiated pricing.

Choose **LiteLLM** if you must self-host the gateway (policy, air-gap) and have engineers to run it. You can still route LiteLLM → OpenRouter.

Choose **Portkey** if gateway-as-a-service with heavy observability and prompt management matters more than breadth of billing consolidation.

Choose **Together AI / Groq** if your workload is open models only and you want the cheapest or fastest serving of those specific models — or simply select them as providers *through* OpenRouter.

Choose **Bedrock / Azure AI Foundry** if your organization already lives in that cloud and compliance requires data to stay inside it.

Mixing is normal: many teams use OpenRouter for development and evaluation, then keep it in production for breadth while pinning one or two critical paths to a direct or cloud contract.

## ✅ Checkpoint

You should now be able to explain to a manager, in under two minutes, why you would (or would not) put OpenRouter in front of your AI feature versus the other five options.

---

[← 06 Top 5 Use Cases](06-top-5-use-cases.md) · [TOC](README.md) · [Next: 08 Labs →](08-labs.md)

*Created by Narit Apisamachan — The Narit Lab · [MIT License](../LICENSE)*
