---
layout: single
title: Local claude.md
permalink: /ai/claude/local-claude-md/
---

## Local claude.md

`./CLAUDE.md` (or `./.claude/CLAUDE.md`), `./CLAUDE.local.md`, and subfolder `CLAUDE.md` files. The project-level layer that sits on top of the global file.

### What It Is

The project CLAUDE.md sits at the root of a repo and gets loaded whenever I launch Claude Code inside that project. It sits on top of my global file: global covers who I am, local covers what this project is and how it works. I usually start one by running `/init`, which has Claude scan the codebase and write a first draft. The default generally works best, but I'll work with Claude to optimize it for the project.

### There Are Actually A Few Flavors

- `./CLAUDE.md` (or `./.claude/CLAUDE.md`): research says this is the "team file", but I'd call it the "Project file for Claude". I commit it to git so that anyone working on the repo/project, human or agent, gets the same instructions
- `./CLAUDE.local.md`: my personal notes for this project that shouldn't be shared (my local URLs, my test credentials location, my scratch preferences). I keep it out of git. Most of the time I never use it because I am a "one man band", but if ever I do collaborate on team projects, this is how I'd do it
- **Subfolder CLAUDE.md files** (for example `./frontend/CLAUDE.md`): these load only when Claude starts working with files in that folder. This is an interesting trick for big repos, because frontend rules don't cost context while Claude is working on the backend

### What I Put In It

- The commands Claude would otherwise have to guess: how to build, test, lint, run a single test, and start the dev server
- The layout of the project and where things live: "API routes are in src/routes, shared types in packages/types"
- Project conventions and gotchas: "We use X for validation" or "Never edit files in /examples."
- Workflow expectations: "Run the test suite before saying a task is done," "Open PRs against develop, not main."
- `@imports` for deeper docs (for example `@docs/architecture.md`), so the detail is there when needed without turning the main file into a novel

### What I Keep Out Of It

- Anything Claude can figure out in two seconds by reading the code. I don't need to explain that a React project uses React
- Personal preferences that belong in my global file
- Secrets, ever. This file usually gets committed
- Long-form docs pasted inline. Same token tax as the global file, just scoped to one project

### How I Use It Well

- **I treat it like code.** It goes through review, it gets updated when the project changes, and stale instructions get deleted. An outdated build command in CLAUDE.md is worse than none, because Claude will confidently run the wrong thing
- When Claude makes the same project-specific mistake twice, I add a one-line rule. Over time the file becomes a record of every trap in the repo

### Why It Matters

This is where most of the efficiency win lives. Project knowledge in the project file means it loads only when I'm actually working in that project, instead of paying for it in every session everywhere. It also makes Claude's behavior consistent across sessions on a project: anyone who clones the repo gets an agent that already knows what was done to make the process easier and the landmines that were encountered.
