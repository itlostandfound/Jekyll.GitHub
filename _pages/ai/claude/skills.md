---
layout: single
title: Skills
permalink: /ai/claude/skills/
---

## Skills

`~/.claude/skills/<name>/SKILL.md` (personal, available everywhere) and `.claude/skills/<name>/SKILL.md` (project, shared and saved in the git repo).

### What It Is

A skill is a folder holding a SKILL.md file (and optionally scripts, templates, and reference docs) that teaches Claude how to do one specific job: write a release note, run my deployment checklist, produce a report in my house style, review a PR my way. Personal skills live in `~/.claude/skills/` and are available everywhere. Project skills live in `.claude/skills/` inside a repo and get shared or saved in the git repo.

### What Makes Skills Special: Progressive Disclosure

This is the reason skills exist, and it ties straight back to the context-window problem with CLAUDE.md. At startup, Claude loads only each skill's name and description, a line or two apiece. The full instructions load only when Claude decides the skill is relevant to what I'm asking (or when I invoke it directly with `/skill-name`). Any supporting files or scripts in the folder load only if the instructions point to them and the task needs them.

So I can have dozens of detailed, multi-page procedures available and pay almost nothing in context until one is actually used. Putting those same procedures in CLAUDE.md would load all of them on every prompt.

### What I Put In A Skill

- Repeatable, multi-step procedures I'd otherwise re-explain: "how write a PRD (interrogate me)" or "how to write a report in the format I like"
- Specialized know-how that matters only sometimes: working with a particular file format, a house writing style, a security review checklist
- Scripts the skill can run, so the deterministic parts are done by code instead of improvised by the model each time
- Templates and examples of what "good" output looks like

### What I Keep Out Of A Skill

- **Always-on rules.** If it applies to everything I do, it belongs in CLAUDE.md. A skill only helps once it's triggered
- **Enforcement.** Like CLAUDE.md, a skill is guidance. Anything that must be guaranteed goes in a hook or permission in settings.json
- **Kitchen-sink skills.** One skill, one job. A skill that tries to do everything gets a vague description and fires at the wrong times, or never

### How I Use Them Well

- **I sweat the description.** It's the only part Claude sees until the skill fires, so it decides whether the skill triggers at all. I say plainly what the skill does and when to use it, including the phrases I'd actually type ("use when asked to write an analysis report")
- I keep SKILL.md focused and move long reference material into separate files in the skill folder that it reads only when needed
- Team workflows go in project skills (committed to the repo); my personal workflows go in `~/.claude/skills`
- I test a new skill by asking for the task in a few different ways and checking that it triggers, then tighten the description if it doesn't
- **I'm careful with skills I download from the internet.** A skill is instructions plus code that Claude will follow and run, so I read it before installing it, the same way I'd read a script before piping it to bash. More often than not I'll read the skill myself and then try to improve it, so that I know what I'm running

### Why It Matters

Skills are how I scale what Claude knows without bloating every conversation. CLAUDE.md is for the handful of things that are always true. Skills are for the large and growing library of "when you're doing X, here's exactly how we do X." Done right, Claude has an expert playbook for dozens of tasks and still starts every session with a lean context window.
