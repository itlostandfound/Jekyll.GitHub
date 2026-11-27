---
layout: single
title: settings.json
permalink: /ai/claude/settings-json/
---

## settings.json

`~/.claude/settings.json` (user), `.claude/settings.json` (project), `.claude/settings.local.json` (personal overrides). Three files, one job: configuring the harness around Claude.

### What It Is

If CLAUDE.md is what I tell Claude, settings.json is how I configure the harness around Claude. That difference is the most important thing to understand about these files. CLAUDE.md is text that goes into the model's context, and the model chooses to follow it. settings.json is read by Claude Code itself and enforced by the program. Claude can't forget it, talk itself out of it, or drift away from it in a long session. And because it isn't sent to the model as prompt text, it costs no context.

### It Comes In Layers

- `~/.claude/settings.json`: my user-wide settings, applied to every project
- `.claude/settings.json`: project settings, committed to git and shared with the team
- `.claude/settings.local.json`: my personal overrides for this project, kept out of git
- Managed or enterprise settings (if an org deploys them) sit above everything and can't be overridden

The more specific scope wins when two scopes set the same thing (managed > command line > local > project > user). List-style settings like permission rules are combined across scopes rather than replaced.

### What I Put In It

- **Permissions:** allow, ask, and deny rules for tools. For example, I allow `Bash(git status)` and `Bash(npm run test:*)` so I'm not clicking approve fifty times a day, and I deny `Read(./.env)` and `Read(./secrets/**)` so Claude can't read my secrets even by accident. **Deny always beats allow.**
- **Hooks:** shell commands that run automatically on events, like before a tool runs (PreToolUse), after a file edit (PostToolUse), or when Claude finishes (Stop). This is where "every time Claude edits a file, run the formatter" or "block any command that touches production" goes. A hook runs every time, guaranteed. A CLAUDE.md line asking for the same thing doesn't.
- **Environment variables:** the `env` block that every session should have
- **Defaults:** model, status line, output style, and which plugins are enabled
- **MCP approvals:** which project MCP servers from `.mcp.json` are approved to run

### What I Keep Out Of It

- **Overly broad allow rules.** `Bash(*)` is convenient right up until it isn't. I allow specific, read-only, or low-risk commands and let everything else prompt me. See the [Auto-Mode](/ai/claude/auto-mode/) page for a better explination of how I like to use it.

### How I Try To Use It Well

- **My rule of thumb:** if breaking a rule would cost me data, money, or a weekend, it goes in settings.json as a deny rule or a hook, not in CLAUDE.md as a polite request
- My personal conveniences go in `settings.local.json`
- I try to continually improve, but I still forget to use things like `/permissions` and `/hooks` to better control Claude's behavior. It's about iterations: the more I do it, the more knobs and switches I learn and start to flip and turn. Right now this generally happens to "stop doing this and start doing that"

### Why It Matters

This is the file that turns Claude Code from "an AI I hope behaves" into "an AI that can only behave within the limits I set." It cuts down on approval fatigue (which makes me safer, since I'm not rubber-stamping prompts), it automates the boring discipline with hooks, and it does all of that without spending a single token of context.
