---
layout: single
title: Lab Equipment
permalink: /homelab/equipment/
---

<div class="resume-hero">
  <p class="resume-tagline">What's in my Lab?</p>
  <p class="resume-summary">The proving ground. Self-hosted infrastructure, automation, and services that I run because I'd rather build it than buy it (well, I build on it after I buy it)...and because breaking things at home teaches you things that production never will.</p>
  <p class="resume-summary">Most of what you see here runs in a 37U Sysrack across the room in my office.  So it's never cold in my office in the Summer or Winter.  It's also only running with I need it.  With ever rising energy costs in Texas, I try to be mindful (hence so many Mini-Machines that still pack a punch).</p>
</div>

<div class="resume-section">
  <table class="job-table">
    <thead>
      <tr>
        <th>Machine Name</th>
        <th>Make</th>
        <th>Hardware</th>
        <th>Purpose</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Basilisk</td>
        <td>MINISFORUM EliteMini HX90<br />AMD Ryzen 9 5900HX</td>
        <td>8 Core 16 Threads<br />64GB DDR4 RAM<br />1 x 500 GB m.2NVMe<br />1 x 1 TB SSD</td>
        <td>ProxMox Hypervisor<br />- DevSecOps Training Server</td>
      </tr>
      <tr>
        <td>Manticore</td>
        <td>MINISFORUM EliteMini HX90<br />AMD Ryzen 9 5900HX</td>
        <td>8 Core 16 Threads<br />64GB DDR4 RAM<br />1 x 500 GB m.2NVMe<br />2 x 500 GB SSD</td>
        <td>ProxMox Hypervisor<br />- Pending Re-deployment</td>
      </tr>
      <tr>
        <td>Cerberus</td>
        <td>MINISFORUM EliteMini HX90<br />AMD Ryzen 9 5900HX</td>
        <td>8 Core 16 Threads<br />64GB DDR4 RAM<br />1x 2 TB m.2NVMe<br />2 x Samsung 2TB SSD</td>
        <td>ProxMox Hypervisor<br />- AI Stack Control Center<br />- Buzz Server (Agent Communication)<br />- Isolated Claude Development<br />- Firecrawl<br />- SearXNG<br />- Hermes AI Agent<br />- Claude Agent<br />- Pi AI Harness Agents<br />- Deepseek Harness AI Agents (Future)<br />- NVIDIA NeMo Switchyard</td>
      </tr>
      <tr>
        <td>TheDodo</td>
        <td>MINISFORUM EliteMini HX90<br />AMD Ryzen 9 5900HX</td>
        <td>8 Core 16 Threads<br />64GB DDR4 RAM<br />1 x 1 TB m.2NVMe<br />2 x Samsung 2TB SSD</td>
        <td>ProxMox Hypervisor<br />- 4 x F5 BIG-IP VE Lab Boxes<br />- 3 x Test Node LXC Containers</td>
      </tr>
      <tr>
        <td>Medusa</td>
        <td>MINISFORUM N5 Pro · AI NAS</td>
        <td>- 5-Bay NAS<br />- 96GB DDR5 ECC RAM</td>
        <td>ProxMox Hypervisor<br />- TrueNAS<br />- ProxMox Backup Server<br />- Other Services</td>
      </tr>
      <tr>
        <td>Olympus</td>
        <td>45Drives HL15 · 15-bay</td>
        <td>SuperMicro H11SSL-i Version 2.0<br />EPYC 7301 - 16 Core / 32 Thread Processor<br />256GB DDR4 RAM</td>
        <td>ProxMox Hypervisor<br />- TrueNAS<br />- Forgejo Git Repository (Legacy)<br />- Forgejo AI Git Repository<br />- ProxMox Backup Server<br />- Other Services</td>
      </tr>
      <tr>
        <td>Kenny</td>
        <td>Supermicro 2U Server Chassis</td>
        <td>SuperMicro H11SSL-i Version 2.0<br />EPYC 7551 - 32 Core / 64 Thread Processor<br />256GB DDR4 RAM</td>
        <td>I'm going to kill Kenny<br />- Will be recomissioned when I get another HL15</td>
      </tr>
      <tr>
        <td>MacMiniM4LLM</td>
        <td>Apple Mac Mini M4 Pro</td>
        <td>64GB Unified Memory</td>
        <td>Dedicated LLM Inference Box<br />- LM Studio (Retired)<br />- Ollama (Retired)<br />- Llama.cpp (tuned LLM Host)</td>
      </tr>
      <tr>
        <td>Minotaur</td>
        <td>Asus Ascent GX10</td>
        <td>128GB Unified Memory · AI Workstation</td>
        <td>Dedicated LLM Appliance (GB10 GPU)<br />- Llama.cpp — Flash-Next (Capable Tier Model Host)<br />- Capable Tier Backend for Switchyard Router<br />- 262K Context Window across the Ladder</td>
      </tr>
      <tr>
        <td>Zimaboard 1</td>
        <td>ZimaBoard 832</td>
        <td>N3450 Processor - 4 Cores<br />8GB RAM<br />32GB eMMC 5.1<br />500GB SSD</td>
        <td>ProxMox Hypervisor<br />- Technitium - Primary DNS Server<br />- Technitium - Query Database</td>
      </tr>
      <tr>
        <td>Zimaboard 2</td>
        <td>ZimaBoard 832</td>
        <td>N3450 Processor - 4 Cores<br />8GB RAM<br />32GB eMMC 5.1<br />500GB SSD</td>
        <td>ProxMox Hypervisor<br />- Technitium - Secondary DNS Server</td>
      </tr>
      <tr>
        <td>Mercury</td>
        <td>Zimaboard 2 1664</td>
        <td>Intel N150 - 4 Cores<br />16GB LPDDR5 RAM<br />32GB EMMC<br />2TB Samsung SSD</td>
        <td>Monitoring Server<br />- Traefik<br />- Grafana<br />- Prometheus<br />- Telegraf<br />- Uptime-Kuma<br />- InfluxDB2</td>
      </tr>
      <tr>
        <td>The Crypt</td>
        <td>Synology DS918+</td>
        <td>4-bay NAS<br />Intel Celeron J3455 Quad-Core Processor<br /> 2 x 1TB M.2 NVMe SSD Cache</td>
        <td>Storage</td>
      </tr> 
      <tr>
        <td>Slipstream</td>
        <td>Synology DS220+</td>
        <td>2-bay NAS<br />Intel Celeron J4025 Dual-Core Processor</td>
        <td>Storage</td>
      </tr> 
      <tr>
        <td>TheAuthor</td>
        <td>Synology DS218j</td>
        <td>2-bay NAS<br />1.3 GHz dual-core processor<br />512 MB of RAM</td>
        <td>Storage</td>
      </tr> 
    </tbody>
  </table>
</div>