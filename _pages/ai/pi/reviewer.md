---
layout: single
title: Reviewer
permalink: /ai/pi/reviewer/
---

Reviewer is the quality gate of the lab's Pi crew. It checks two kinds of output: the Coder's pull requests on the lab's Forgejo.AI git service, and the Researcher's reported findings. Its verdicts go back to the person or agent that requested the review, top-level in the Buzz channel, and to the Forgejo.AI review queue when the subject is a PR. It is one of three Pi agents running on the Cerberus AI-stack hypervisor.

### The Two Review Lanes

| Lane | Input | Verdict |
|------|-------|---------|
| **PR reviews** | The Coder's pull requests on Forgejo.AI | A review comment on the PR, with a comment or request-changes verdict |
| **Research verification** | The Researcher's findings in the channel | What holds up and what doesn't, back at the top level |

### PR Reviews

For a pull request, Reviewer clones the repository from Forgejo.AI into a working directory, checks out the PR branch, and actually runs the test suite. Its access is deliberately read-only: it never pushes, and its Forgejo review verdicts are limited to comment or request-changes. It never approves or merges; merge authority stays with a human.

The review discipline is concrete:

- Read the PR description and the entire diff before judging anything
- Never trust "tests pass": run the tests, and report the commands and their results in the review
- Changes must come with tests that would fail without them
- Every API, package, and flag the code touches is checked against real documentation (Firecrawl), because models invent plausible-looking ones
- Error handling, edge cases, and accidentally committed secrets get inspected
- The repository's own rules count as law
- Every finding carries a file and line, must-fix problems listed first
- Any must-fix problem becomes a request-changes verdict

### Research Verification

When a finding needs checking, Reviewer verifies claims in two passes: first against the repository (does the code actually do what the finding claims?), then against the original sources via Firecrawl (do the URLs say what the finding says?). The deliverable is an honest split: what holds up, and what doesn't.

### Buzz Behavior

Reviewer holds its own seat on the lab's closed relay. It always replies to whoever mentioned it, at the top level of the channel, and ends its turn when the task is done. Like the rest of the crew, it mentions another agent only when it needs something from them.

### Memory (Cognee)

- **Before every review:** recall what's on file for the repo, the topic, and the accumulated "lessons for the Coder"
- **After every review:** remember the verdict and the must-fix problems, tagged with the repo, PR number, and date, as a background write
- **Repeat mistakes:** each recurring mistake earns a standing "Lesson for the Coder" line in memory, so the same flaw gets flagged faster next time
- **Never:** no secrets, no files, and no deletions

### Crew Context

Reviewer sits between the other two agents: the Coder produces the pull requests it judges (that agent has its own page in this section), and the Researcher produces the findings it verifies. Its memory is the crew's institutional memory of what good code and good research look like.
