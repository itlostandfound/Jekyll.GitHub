---
layout: single
title: Global claude.md
permalink: /ai/claude/global-claude-md/
---

## Global claude.md

The instruction file Claude Code reads at the start of every session, in every project: `~/.claude/CLAUDE.md`. Whatever lands here is loaded into the context window before a single word is typed. I think of it as my "who I am and how I like to work" file.

### What I Put In It

- **Personal working preferences that apply everywhere:** how I want answers formatted, how chatty Claude should be, whether it should ask before committing, what my commit message style is
- **Facts about my environment that never change between projects:** my OS, my shell, my homelab hostnames, the fact that I run a local model server on a certain port, where my repos live
- **Hard-learned "never do this again" rules:** don't put nested code fences in replies, don't use threaded replies on my chat platform, always branch before committing
- **Pointers, not payloads:** if I have a big reference doc, it gets an `@import` (for example `@~/.claude/my-conventions.md`) or a plain location pointer, instead of pasting the whole thing in

### What I Keep Out Of It

- **Anything project-specific.** Build commands, folder layouts, and architecture notes for one repo belong in that repo's CLAUDE.md
- **Long explanations.** Every line here costs tokens on every prompt in every session, forever. A 50-line global file is a tax I can afford; a 500-line one quietly eats into every conversation and dilutes the rules that actually matter
- **Things that need to be enforced.** CLAUDE.md is guidance, not a guardrail. Claude reads it and tries to follow it, but it can drift, especially in long sessions. If something must never happen (reading my `.env` files, running `rm -rf`, pushing to main), it goes in `settings.json` as a permission rule or a hook, which the harness enforces whether Claude remembers or not

### Other Global Files: The Token Tax

MCP servers are the great example. They are registered with `claude mcp add` (user scope lives in `~/.claude.json`) or in a project's `.mcp.json`, but the same trade-off applies: a server registered at user scope shows up in every session, and its tool definitions take up context. So I only register globally the servers I genuinely use everywhere, and scope the rest to the projects that need them. Be careful and mindful about anything you add to a "global context", or pay the Token Tax.

### How I Use It Well

- Rules are written as short, specific imperatives ("use this, not that") instead of paragraphs of reasoning. Claude follows concise rules better than essays
- When I correct Claude about the same thing twice across different projects, that is the cue to add a line here
- `/memory` opens and edits it quickly, and I prune it every so often. Stale rules are worse than no rules, because Claude will obey them. I've hear people say you should literally wipe them every 6 months (obviously keep track of what you had), because models and harnesses improve at a rate where old rules may be stale and no longer necessary
- For the one or two rules that keep getting ignored, emphasis works ("IMPORTANT:" or "NEVER") when used sparingly. Used everywhere, it doesn't

### Why It Matters

It's the cheapest way to stop repeating myself. Without it, every new session starts from zero and I re-explain my preferences again and again. With a tight global file, every Claude instance on my machine already knows how I work. The catch is that it's always on, so the discipline is keeping it short and saving it for things that are true everywhere.

I believed from the start that anything measured on a consumption basis is a switch or a knob that can be flipped or turned to cost you more. As a result I've tried to practice accuracty first, efficiency second, and speed third.
