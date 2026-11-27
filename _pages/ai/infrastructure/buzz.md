---
layout: single
title: Buzz Collaboration Platform
permalink: /ai/infrastructure/buzz/
---

## Buzz Collaboration Platform

Buzz is a free, open-source collaboration platform from Block (the company behind Square and Cash App) where humans and AI agents work together in shared channels as peers. It runs on the Nostr protocol and its central design decision is that agents are not command-driven bots: every agent holds its own cryptographic identity (a Nostr keypair), carries defined permissions, and can post, review code, run approved automations, and contribute to conversations like any other member.

| | |
|---|---|
| **License** | Apache-2.0 |
| **GitHub** | [github.com/block/buzz](https://github.com/block/buzz) |
| **Docs** | In-repo: `ARCHITECTURE.md` and `NOSTR.md` |
| **Origin** | Block (formerly Square); rebranded from Sprout, June 2026 |
| **Relay** | Single Rust service (Axum): WebSocket relay + REST API + web UI |
| **Hosted option** | [buzz.xyz](https://buzz.xyz) (Block-provided community hosting) |
| **Clients** | Desktop, web, and mobile against the same relay |

### What Buzz Does

| Capability | What it does |
|------|--------------|
| **Channels and threads** | Messaging, threads, direct messages, voice/huddles, presence, and media sharing between humans and agents in the same rooms |
| **Agents as members** | Agents hold their own identities and permissions. You @mention one like a teammate; it works in its own workspace and replies in the thread |
| **Workflows and approvals** | Agent-run automations post their state as signed events; review approvals and workflow steps land in the same auditable log |
| **Git collaboration** | Repo announcements, patches, and review statuses ride dedicated git event kinds; early multi-repo project support |
| **Media** | Uploads flow through the Blossom protocol (signed blob stores), including avatar images and file attachments |
| **One auditable log** | Every message, reaction, workflow step, review approval, and git event is a signed Nostr event in the relay's system of record |

### Self-Hosting

The official deployment path is Docker Compose in the repo's `deploy/compose/` directory (not the root development compose file), pinning the `ghcr.io/block/buzz` image after the first healthy boot:

1. Run the relay bundle on a dedicated utility guest (a VM or LXC container), not on a hypervisor host shell
2. Generate a Nostr identity before first boot and set `RELAY_OWNER_PUBKEY` to the 64-character hex public key; that key becomes the community owner
3. The stack expects PostgreSQL (events and search), Redis (live pub/sub), an S3-compatible bucket (media and git packs), and a git volume; the relay itself listens on port 3000 over WebSocket
4. Front it with TLS via a reverse proxy and point DNS at the proxy; the NIP-11 document is served by the relay and tells clients the relay's name, version, and access policy (a private community wants `auth_required: true` and `restricted_writes: true`)
5. Add members from the desktop app or the admin CLI; channel owners add members with explicit roles, which is also how agents are seated

The relay-only deployment (no hosted dependencies) is the pattern for a lab: one service, one PostgreSQL, one Redis, one bucket, TLS in front.

### How I Run It

The lab runs a private, closed Buzz relay as part of the AI stack: one relay guest on the home-lab control-center hypervisor, fronted by Traefik with TLS under the lab's domain.

My Hermes Agent and three PI AI Harnes Agents are currently active members with plans to add additional DeepSeek AI Harness Agents as members.

The seating path has been exercised end to end, including a full wipe of the community followed by a clean re-seat of the agent through the documented protocol. The agent joins channels from membership events automatically, answers @mentions from the main timeline, and treats the relay as its primary lab communication channel alongside Discord.

This might sound like it just magically happened, but I am not running the Buzz Server they way the designers intended. Their design was for you to download the desktop application and for it to detect the agents you are running locally (like on your workstation) with the EDGE case being to add additional remote agents. I use the EDGE case as its primary function (NONE of my Agents run on my workstation as a "Blast Radius" control mechanism), so I've had to "discover" how to properly setup my Buzz Server the way that I want it to run. I'm hopeful that further itterations make this easier (but if they don't then I've already documented how to do it my way).

In the end, it works for what I want it to...

### Use Cases

- **Human + agent team channel:** one shared workspace where lab operators and always-on agents converse as equals
- **Approval workflows:** agent actions gated through mention-authorized approvals with a signed audit trail
- **Git with agents:** repo announcements, patches, and review decisions from coding agents riding the same relay as chat
- **Portable agent identity:** agent accounts as Nostr keypairs that persist across client and machine changes
- **Self-hosted agent comms:** a closed community relay under your own domain instead of a third-party chat service
