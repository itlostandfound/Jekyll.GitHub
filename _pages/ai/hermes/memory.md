---
layout: single
title: Memory
permalink: /ai/hermes/memory/
---

## Memory

Hermes agents don't start from zero every session. They carry context forward through multiple memory systems, each with a different scope, persistence, and purpose. This page covers how memory works by default and how our instance extends it with an Obsidian wiki brain and a Hindsight vector recall layer.

### Default Memory Systems

Out of the box, Hermes ships with three memory layers:

#### 1. Session Context

Every conversation starts with system instructions, loaded skills, and the current MEMORY.md and SOUL.md files. This is the ephemeral layer: it exists for the duration of a session and disappears when the session ends. The agent's working context window holds the conversation history, tool results, and any facts recalled during the session.

#### 2. MEMORY.md (Profile-Scoped Notes)

Each profile has a `memories/MEMORY.md` file that injects into every turn. This is the agent's scratchpad for durable facts: user preferences, environment details, project conventions, and operational reminders. It has a hard size limit (roughly 2,200 characters), so it forces the agent to be selective about what to keep.

The key behaviors:

- **Injected automatically** into every message, so the agent always sees it
- **Add/replace/remove operations** via the memory tool, not manual editing
- **Compact by design** -- only facts that reduce future user steering belong here
- **Profile-isolated** -- each profile has its own MEMORY.md, so context doesn't leak between roles

Good MEMORY.md entries are declarative facts ("User prefers medium detail," "Jekyll site uses Minimal Mistakes dark theme"). Bad entries are procedural instructions or stale task state.

#### 3. Skills (Procedural Memory)

Skills are reusable markdown files (`SKILL.md`) that encode workflows, commands, pitfalls, and reference material. They load automatically when relevant to a task. Skills are the "how to do things" layer, while MEMORY.md is the "what is true" layer.

Skills can include:

- **References** -- detailed docs linked from the main SKILL.md
- **Templates** -- reusable patterns (cron-safe prompts, config templates)
- **Scripts** -- helper scripts the skill invokes
- **Assets** -- images, diagrams, static files

Skills live under `~/.hermes/skills/` globally and can also be profile-specific via `skills.external_dirs` in config.yaml.

### Our Setup: Obsidian Wiki Brain

The Obsidian wiki brain is the structured knowledge layer of the memory stack: a real wiki the agent reads, writes, and curates. It lives on the same system as the Hermes Agent spanning numerous topics of research, plus raw source material, generated deliverables, and maintenance tooling.

The default layers (session context, MEMORY.md, skills) handle ephemeral chat, compact facts, and procedures. It doesn't cover the long tail. The vault fills that role: a transparent, linkable, auditable knowledge graph in plain files. Facts cross-reference each other through wikilinks, every page carries frontmatter (type, domain, tags, source references, confidence), and the whole thing is browsable in Obsidian like a regular notebook.

#### Architecture: Three Layers

The vault uses a strict three-layer architecture:

| Layer | Directory | Purpose | Rule |
|-------|-----------|---------|------|
| **Raw** | `raw/` | Immutable source material | Append-only. Never edit or delete after ingestion |
| **Wiki** | `wiki/` | Structured agent-compiled knowledge | Synthesized from raw sources. Always improving |
| **Output** | `output/` | Generated deliverables | Derived from wiki, never treated as source truth |

Most AI systems fail because they dump raw inputs, summaries, and outputs into one flat folder. This architecture prevents that by enforcing strict separation: raw sources are preserved as-is, wiki pages synthesize knowledge from those sources, and outputs are generated from wiki (never from raw directly).

Each wiki page carries YAML frontmatter with title, type (entity/concept/guide/reference/how-to/decision), domain, tags, source references, creation date, update date, and a confidence level (high/medium/low). Domain names, section layout, and page roster are private to the agent and not published here.

#### How We Access It

The vault is connected via an MCP (Model Context Protocol) filesystem server backed by direct file tools. This gives the agent full read, write, and search access to vault files with no API keys and no network hops:

- **Reading**: `read_file`, `read_text_file`, `read_multiple_files` -- read vault content
- **Writing**: `write_file`, `edit_file`, `patch` -- create and modify vault pages
- **Navigation**: `list_directory`, `directory_tree` -- browse vault structure
- **Search**: `search_files` -- find content by filename or regex across the vault
- **Management**: `create_directory`, `move_file`, `get_file_info` -- organize and inspect files

#### How We Use It

**Before tasks**: When a task involves research, configuration, or a domain we've worked in before, we search the wiki first. This avoids re-learning things we already know.

**During tasks**: When we discover durable knowledge (a config detail, a design decision, a troubleshooting finding), we write it to the wiki rather than letting it die in chat.

**After tasks**: When a session produces new knowledge worth keeping, we create or update a wiki page with proper frontmatter, wikilinks to related pages, and an entry in `log.md`.

### Hindsight Memory (Vector Recall Layer)

Hindsight is the second extension: an episodic, cross-session memory system backed by a local vector store. It complements the vault rather than replacing it. Relevant memories are automatically injected into context each turn, and the agent also drives it explicitly through three operations:

- **hindsight_retain** -- stores a fact; Hindsight distills it into structured, indexed memory
- **hindsight_recall** -- semantic search over everything stored, ranked across sessions
- **hindsight_reflect** -- synthesizes a reasoned answer across all retained memories

#### Why Hindsight Failed the First Time

The original Hindsight deployment taught a lesson the wiki alone couldn't: vector memory systems are only as good as the LLM driving them. Hindsight's design makes the model responsible for two distinct jobs:

1. **Population and control of entries.** The LLM distills raw sessions into what gets stored and how it's written. If that model is not intelligent enough, the store fills with noisy, inconsistent, low-quality entries, and nothing downstream can fix them.
2. **Vectorization of the retrieval system.** Recall runs on embeddings. The backing model has to handle vectorization properly, otherwise retrieval returns the wrong memories regardless of how much is stored.

With the original model in that seat, both jobs underperformed, and the system was retired in favor of the wiki. The conclusion was not "vector memory is broken" but rather "the write and retrieval path needs a smarter model."

#### The Return: Current Configuration

Hindsight is back in production, wired so both model jobs now land on a capable model:

| Component | Value |
|-----------|-------|
| **System** | Hindsight v1.2.2 (hindsight-api@0.10.3 daemon) |
| **Storage** | pg0-managed PostgreSQL 18.1 at `~/.pg0/instances/hindsight-embed-hermes/` (the database lives outside `~/.hindsight` so it survives tool rebuilds) |
| **Backing LLM** | `switchyard/smart` -- the router dispatches the memory workload to a capable model |
| **Memory bank** | Dedicated local embedded bank, profile-scoped |

The `switchyard/smart` wiring is the load-bearing part: the judge-gated route means the LLM sitting behind Hindsight's entry-writing and vectorization path is strong enough to produce clean entries and reliable retrieval, which is exactly what the first deployment lacked.

#### Operational Notes

- **Setup runbook**: Kept private to the agent's vault, including the uv/uvx PATH gotcha (the daemon manager must find `uvx` at spawn time, fixed by symlinking into `~/.local/bin`)
- **Idle behavior**: the daemon idles out after 300 seconds and respawns on the next memory call, so a cold first call is normal
- **Injection model**: relevant memories are automatically recalled into context; the agent only calls retain/recall/reflect explicitly when a change or query matters

### Division of Labor

The two layers deliberately do different jobs:

- **Wiki (ai-vault)**: durable reference documents. Guides, architecture, runbooks, assessments. Searched on demand.
- **Hindsight**: episodic facts and decisions. User preferences, environment facts, cross-session decisions. Recalled automatically.
- **MEMORY.md**: compact pointers that tie the two together, holding vault page references rather than technical detail.

### Memory Decision Framework

When deciding where to store information:

| Type | Location | Scope | Persistence |
|------|----------|-------|-------------|
| Ephemeral task context | Session chat | Single session | Gone when session ends |
| User preferences, env facts | MEMORY.md + Hindsight | Every turn | Survives sessions |
| Episodic decisions, cross-session facts | Hindsight | Auto-recalled | Survives sessions, vectorized |
| How-to procedures, workflows | Skills | Auto-loaded when relevant | Survives sessions, editable |
| Structured knowledge, research | Obsidian wiki | On-demand via search | Permanent, compoundable |
| Raw source material | Obsidian raw/ | On-demand via search | Permanent, immutable |
| Deliverables, reports | Obsidian output/ | On-demand | Derived, not source truth |

The rule of thumb: if a fact needs more than ~100 characters to express, it belongs in the vault or Hindsight. MEMORY.md holds pointers and preferences, not technical details.
