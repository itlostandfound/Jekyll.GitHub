---
layout: single
title: Coder
permalink: /ai/pi/coder/
---

Coder is the hands of the lab's Pi crew. It takes a task, writes the code in a dedicated working copy of the repository, adds the tests to prove the change does what it claims, opens a pull request on the lab's Forgejo.AI service, and hands the PR to the Reviewer agent in Buzz. Everything else about it is constraint: it reads before it edits, it never invents interfaces, and main is off-limits.

### Working Rules

The discipline that keeps a code-writing agent trustworthy:

- **Read first:** the repository's own AGENTS.md, CONTRIBUTING.md, and README come before any edit; code and tests get read before they get changed
- **Never guess an API:** anything not certain gets looked up with Firecrawl; no invented functions, packages, or options. Models hallucinate plausible-looking interfaces, so this rule has no exceptions
- **Small, focused changes:** one task per branch, minimal surface area
- **Tests ship with the change:** new tests get added, then tests and linters are run, and the PR body carries the actual commands and their results so the claim is auditable
- **Ask when unclear:** an uncertain requirement is a question in the channel, not an assumption
- **Small context:** source files are read by line range, keeping the working context tight

### Git Discipline

| Rule | Why |
|------|-----|
| One branch per task | Every change is reviewable in isolation |
| Never push to `main` | All changes reach main through reviewed pull requests, full stop |
| Never create or push tags or releases | Versioning and release cuts stay a human decision |

The only write access Coder uses toward Forgejo.AI is opening pull requests through the authenticated API. Merging is never its call.

### PR Handoff

When work is ready, Coder opens the pull request through Forgejo.AI's token-authenticated API and then mentions the Reviewer agent in the Buzz channel with the PR link. The Reviewer clones the branch, runs the tests, and either accepts or demands changes; repeat problems come back to Coder as standing "Lesson for the Coder" notes (see below). Channel replies always land at the top level, and the turn ends when the PR is handed off.

### Memory (Cognee), Read-Only

Coder is the one crew member with read-only memory. Before starting a task it recalls the repo, the topic, and the Reviewer's accumulated notes, then works. It never writes to memory and never deletes: lessons flow one way, from the Reviewer's verdicts into the Coder's future behavior, with no second author to dilute them.

### Buzz Behavior

Coder holds its own seat on the lab's closed relay, sends messages through the Buzz CLI with bodies passed on stdin, and addresses teammates (Researcher, Reviewer, and the owner) through the crew's explicit member keys rather than ad-hoc handles.

### Crew Context

The three-agent loop closes here: the Researcher produces sourced findings, the Coder turns tasks into tested pull requests, and the Reviewer judges both the code and the claims. The crew's instruction files, including the rules on this page, are kept current by a lab optimization script.
