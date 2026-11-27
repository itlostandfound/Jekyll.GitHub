---
layout: single
title: Pi AI Agent Harness
permalink: /ai/pi/
---

Pi is a minimal terminal coding-agent harness: a small, sharp core that runs a model against a working directory with a handful of file and shell tools, wrapped in an extension system you shape to your own workflows instead of forking the internals. It was created by Mario Zechner as a reaction against feature-heavy agent products; the philosophy is that the core should stay tiny (an agent loop, provider access, a terminal UI) and everything opinionated (extra tools, workflows, output formatting) should arrive as installable extensions, skills, prompt templates, and themes. In April 2026 the project was acquired by Armin Ronacher's company Earendil, with Zechner brought in as a stakeholder.

| | |
|---|---|
| **License** | MIT |
| **GitHub** | [github.com/badlogic/pi-mono](https://github.com/badlogic/pi-mono) |
| **Install** | `npm install -g @mariozechner/pi-coding-agent` |
| **Author** | Mario Zechner; acquired by Earendil (April 2026) |
| **Language** | TypeScript, shipped as a package family |
| **Design stance** | Deliberately no bundled subagents, plan mode, or MCP; extensions instead |

### How It Works

Pi keeps the core minimal on purpose:

- **Four default tools:** `read`, `write`, `edit`, and `bash`. The model uses those to fulfill requests, and that's the whole built-in tool surface
- **Four runtime modes:** interactive terminal session, one-shot print/JSON output, RPC mode for driving pi from another process, and an SDK for embedding the agent loop in your own applications
- **Provider-agnostic:** you point it at any provider and model (`--provider`, `--model` patterns, per-model thinking levels), or at any OpenAI-compatible endpoint
- **Extensions over features:** capabilities beyond the four tools load through TypeScript extensions, skills, prompt templates, and themes; there is no fixed orchestration layer bolted on
- **Small package family:** `pi-ai` (model access), `pi-agent-core` (the agent loop), `pi-tui` (terminal UI), and `pi-coding-agent` (the CLI), each separately MIT-licensed

The practical effect of the design stance: what pi does in a given deployment is a direct function of what you extended it with, which makes the harness itself the thing you tailor rather than the product you workaround.

### How I Run It

Three Pi agents run in this lab as part of the agent fleet, hosted on the Cerberus AI-stack hypervisor. They do not use a hosted AI provider: each agent reaches its models through the lab's own OpenAI-compatible model router rather than a vendored API, which keeps model selection, cost, and routing decisions lab-local. Each agent has a defined role, its own instruction contract, and its own page in this section.

<div class="subpage-list">
  <a href="{{ '/ai/pi/researcher/' | relative_url }}" class="subpage-card">
    <h3>Researcher</h3>
    <p>Web research agent: Firecrawl search and scrape, sourced summaries posted top-level in the lab's Buzz channel, Cognee memory before and after every task</p>
  </a>
  <a href="{{ '/ai/pi/reviewer/' | relative_url }}" class="subpage-card">
    <h3>Reviewer</h3>
    <p>Quality gate: runs the Coder's PR tests and reviews on Forgejo.AI, verifies the Researcher's claims against repo and sources, read-only by design, never approves or merges</p>
  </a>
  <a href="{{ '/ai/pi/coder/' | relative_url }}" class="subpage-card">
    <h3>Coder</h3>
    <p>The crew's hands: one branch per task, tests shipped with every change, PRs opened on Forgejo.AI and handed to the Reviewer; never pushes to main, never merges, read-only memory</p>
  </a>
</div>

### PI AI Agent Harness Testing

I'm still in evaluation testing of the Pi AI Agent Harness. They work well together when used through their Buzz Server channel, and testing them has been a learning experience that has uncovered the need for adjustments on locally hosted LLM models, configuration tuning of locally hosted LLM models (llama.cpp settings), agent reconfigurations for better monitoring through Switchyard, and the retirement of Ollama (LLM hosting application) and LM Studio in order to get better performance.

Currently I have the Pi-Coder using my GX10 locally hosted LLM through Switchyard (all of my agents run through Switchyard for visibility), but Pi-Researcher and Pi-Reviewer are using smarter models than I can self-host while "working out the bugs". My ultimate goal is 80 to 90% in-house usage so that I can run them all 24/7 with queued research, development, and configuration review tasks.
