---
layout: post
title: "Under Construction..."
date: 2026-09-27 17:00:00 -0500
categories: [homelab, infrastructure, self-hosted]
image: /assets/images/posts/Under.Construction.jpg
excerpt: "Rebuilding from the ground up, slowly, the right way, squeezing every bit of what I've learned from every Homelab success and failure into a new and more efficient system..."
---

## "Under Construction..." That's an understatement...

From late July until now I have been rebuilding the new "Core" Server in my Lab (Olympus) in a [45 Drives HL15](https://45homelab.com/products/hl15/) and taking my time in doing it.

I literally spent more time documenting than doing until it was done. I'll spare you the details of things like a BMC Workaround to get the Chassis Fans meant for a Consumer Grade Motherboard to work properly with an Enterprise Motherboard or configuring the TrueNAS Virtual Machine down to tying the NUMA Cores to the Memory slots for peak performance.

Once completed all services were individually optimized and moved from ProxMox LXC Containers to Virtual Machines and ProxMox Backups configured between hosts so that no backups were configured on a host that it ran on.

This enabled the shutdown of 2 x Synology NAS's and 3 x Mini-PC's and made room for the reason for this post. My AI Stack.

## New VLAN

A new Blast Radius Dedicated and heavily firewalled VLAN was created for nothing but AI. All AI Machines live on it and nothing else.

## New AI Host Machine (Cerberus - MINISFORUM EliteMini HX90)

This is my AI Agent and Agent Services host machine for my AI Stack. Low power, but highly capable.

- **AI Control Center**: Traefik Reverse Proxy for all things and services that are AI in their own Sub-Domain. In addition to individual Virtual Machine and OS Firewall Rules, this Traefik instance has even more restrictions stacked on top of it for access.
- **NVIDIA NeMo Switchyard**: Open-source Model Router
- **Buzz Server**: Open-source collaboration platform from Block where humans and AI agents work together in shared channels as peers (think Slack, that's what it was based on).
- **Firecrawl with Firecrawl-MCP**: Optimized instance with integrated SearXNG Search Engine for AI Agent Research.
- **Dedicated Claude Virtual Machine**: Eviction from my Workstation is still in-progress. I do not like Agents running on my Workstation (Thinking "Get off my lawn...")
- **Dedicated Hermes Agent Virtual Machine**: He was running on my Mac Mini M4 Pro, but his Obsidian Brain was on an External SSD and for a good bit of time the Mac OS kept locking him out of the mounted SSD. He was the first thing I migrated to stop that nonsense.
- **Pi AI Agent Harness Virtual Machine**: There are other AI Harnesses out there and I plan on testing the most popular ones. These are minimalist AI Harnesses specifically tooled for their intended purpose. All connected to the Buzz Server (Pi-Coder, Pi-Researcher, and Pi-Reviewer).
- **Deepseek AI Harness Virtual Machine (Still Pending)**: I've heard interesting things about this Harness and I plan on testing it.

I've separated things out for "Blast Radius Containment". Each is individually backed up and every service is continually documented.

## My "Finally out of the Box" Asus Ascent GX10

I could kick myself for letting this thing sit on the floor for over two months in the box. I am however glad I got it before the memory market went to trash...

I'm sure I'll blog about all of the experiences I've had playing with each of these in other posts, but I really wanted to explain why I haven't been blogging...I've been doing. Couple that with the fact that I only get a limited amount of time to do these things (which is mostly the weekends after working all day), I've been BUSY!

I sincerely consider all the time well spent and an investment in myself and my future. Stay tuned!
