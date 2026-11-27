---
layout: single
title: NVIDIA NeMo Switchyard
permalink: /ai/infrastructure/switchyard/
---

## NVIDIA NeMo Switchyard

Switchyard is NVIDIA's open-source model router from the NeMo ecosystem. Instead of pointing an agent at a single model, you point it at the router: Switchyard examines every request and the agent's recent activity, then decides whether the efficient model handles it or the work escalates to a more capable one. The whole point is a system of models: frontier quality when the task earns it, small-model cost and latency when it doesn't.

Adoption is deliberately provider-neutral. You keep your own model clients and credentials; Switchyard supplies the routing decision. The edge stays compatible with the OpenAI, Anthropic, and Responses APIs, so agents don't change how they call models.

| | |
|---|---|
| **License** | Apache-2.0 |
| **GitHub** | [github.com/NVIDIA-NeMo/Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) (about 3.7k stars) |
| **Docs** | [nvidia-nemo.github.io/Switchyard](https://nvidia-nemo.github.io/Switchyard/) |
| **Origin** | NVIDIA developer blog walkthrough, August 2026 |

### Why Model Routing Exists

No single model wins everywhere. NVIDIA's own benchmark walkthrough makes the case with Terminal-Bench Hard results: different task groups have different best models, and the "best overall" model wastes money on groups where a cheaper specialist matches or beats it. Two published results quantify the payoff:

- LangChain benchmarked the escalation router (Nemotron 3.5 Lightning plus Claude Opus 4.8) and cut cost by 74% on multi-turn agent tasks versus the frontier-only baseline, while holding task success
- Cognition's Devin Desktop reached near-frontier coding performance at 28% lower cost using staged routing

Switchyard's README adds the honest caveat: a cheaper model call does not guarantee a cheaper completed task. Failed escalations and retries can flip the math, so the project ships a tuning loop for evaluating the full agent plus router against your single-model baseline.

### Architecture

Configuration is TOML with three layers:

| Layer | What it holds |
|-------|---------------|
| `llm_clients` | How to reach each provider: API format, base URL, credentials |
| `targets` | One upstream model ID plus the client that calls it, under a semantic name |
| `routes` | One client-visible model ID plus the algorithm that picks between targets |

This separation is the design's whole trick: routing logic is independent of providers, so you can swap a model, move a deployment, or change providers without touching the agent. Targets have semantic names, routes expose plain model IDs, and the client can't tell the difference between routed and direct traffic.

Its streaming API hands model calls and decision calls back to the host application, so your harness keeps owning transport and credentials. Routing state persists across an agent session when a policy needs it (session affinity, tool-activity history) and stays stateless when it doesn't.

### Routing Algorithms

Start with Auto; add control only when you need it.

| Choice | How it chooses | Config key |
|--------|----------------|------------|
| **Auto** | Current default: Execution (stage routing), efficient-first, confidence threshold 0.5, no judge call | `type = "auto"` |
| **Task** | A judge model classifies whether the efficient model can handle the task | `type = "llm_classifier"`, `mode = "capability"` |
| **Execution** | Reads recent tool activity and outcome signals as the agent runs | `type = "stage_router"` |
| **Composite** | Combines Task and Execution: the classifier sets a default tier when execution signals are uncertain | `type = "composite"` |

These are tuning-free routers. The project also ships tunable prefill routers that learn from workload data, extracting features from the model's residual stream to predict which model will succeed at the query.

### Deployment Options

| Path | Notes |
|------|-------|
| **Embed `libsy`** | Rust SDK or Python bindings inside your own gateway or agent harness; you own clients and service |
| **Agent Router** | Open-source, self-hosted, OpenAI-compatible, runs on Envoy |
| **NeMo Relay plugin** | Native plugin, requires Relay >= 0.10.1 |
| **LiteLLM plugin** | Experimental, checkout-only; Stage and Random routing, no classifier/escalation |
| **OpenRouter hosted** | Hosted route: set `model` to `nvidia/switchyard` |
| **Reference server** | The `switchyard-server` crate; built for demos and local evaluation, not production |

### Observability

Routing without visibility is guesswork, so Switchyard records a lot by default:

- `/v1/models` lists the active routes as regular model IDs
- `/v1/stats` reports per-target calls, errors, token counts, latency percentiles, and the tokens burned by judge calls, cacheable through its reset endpoint or zeroed on restart
- The server logs the selected model and decision rationale per request, and writes `switchyard-condition.json` at startup plus `switchyard-stats.json` at shutdown
- Traffic logs (routing flywheel) capture which route and target served each call

### How I Run It

This lab runs Switchyard as the model router for everything local. It lives in a Rocky 10 LXC on the home network, pinned to v0.3.0 ahead of the v0.4.0 release, serving an OpenAI-compatible API on port 4000. The active configuration centers on one `llm_classifier` route (`switchyard/smart`): a small local judge client runs once per session to classify the conversation, routine work stays on efficient local models, heavy reasoning lands on a local GB10-resident large model, and expert/frontier tiers escalate to cloud models on demand. Separate passthrough routes pin specific models where agents need them, including a direct route to the Mac Mini's Llama.cpp endpoint.

Consumers include the Hermes agent (chat and tool work through the router) and the Hindsight memory extraction pipeline (its backing LLM points at the router rather than a specific model). A live stats snapshot taken while writing this page showed the router serving every tier with zero recorded errors, with the two local targets carrying the everyday traffic and cloud models carrying the expert tier.

Two operational lessons worth passing on: each judge route needs its own client entry (the validator refuses to share one model between a judge and an answer tier), and consumers should pin their context length explicitly instead of trusting what the router advertises. Config changes go through a dry-run before a restart.

### Use Cases

- **Cost control:** Route routine agent traffic to efficient models and escalate only the hard steps
- **Quality targeting:** Send specific task types (coding, math, classification) to the models that win those groups
- **Gateway centralization:** One OpenAI-compatible endpoint in front of every model, local and cloud, with per-target usage stats
- **Benchmarks and evals:** Compare routing configurations against fixed baselines without changing the agent
