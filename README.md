
<div  align="center">

  

# ⚡ BlackWire Windows

  

### Silent link. Full control.

  

<p  align="center">

<a  href="https://fastapi.tiangolo.com/"><img  src="https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&amp;logo=fastapi&amp;logoColor=white"  alt="Backend — FastAPI"  /></a>

<a  href="https://react.dev/"><img  src="https://img.shields.io/badge/Frontend-React_19-61DAFB?style=for-the-badge&amp;logo=react&amp;logoColor=black"  alt="Frontend — React 19"  /></a>

<a  href="https://go.dev/"><img  src="https://img.shields.io/badge/Agent-Go-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white"  alt="Agent — Go"  /></a>

<a  href="https://www.docker.com/"><img  src="https://img.shields.io/badge/Deploy-Docker-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white"  alt="Deploy — Docker"  /></a>

</p>

<p  align="center">

<a  href="https://www.postgresql.org/"><img  src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white"  alt="Database — PostgreSQL"  /></a>

</p>

  

**Web dashboard + powerful backend + Go agent for Windows**

  

</div>

  

## ✨ Overview

  

**BlackWire Windows** is a full-stack platform for remote management of multiple **Windows endpoints**.

A modular Go agent runs on each host and stays connected over WebSocket — you control shells, desktops, discovery, files, and network tools from a single web dashboard.

  

<div  align="center">

<img  src="images/dashboard.png"  alt="BlackWire Windows dashboard">

</div>

  

> 🔒 **Note:** This is commercial software. A valid license is required to use it.

  

---

  

## 🚀 Features

  

<table>

<tr>

<td  width="50%"  valign="top">

  

<h3>📊 Dashboard &amp; management</h3>

<ul>

<li>Live online / offline device status</li>

<li>Tags, groups, search, and fleet map</li>

<li>Real-time updates via WebSocket</li>

<li>Active window and host telemetry</li>

<li><strong>Build Center</strong> — EXE, SCR, DLL, CPL, PS1 from the panel</li>

<li>Dashboard users, quotas, API keys, audit log</li>

</ul>

  

</td>

<td  width="50%"  valign="top">

  

<h3>🖥️ Remote control</h3>

<ul>

<li>Live desktop stream and remote input</li>

<li><strong>HVNC</strong> — hidden virtual desktop</li>

<li>Interactive PowerShell shell (ConPTY)</li>

<li>File manager — drives, upload, download</li>

<li>Webcam and microphone capture</li>

<li>Clipboard monitoring (optional)</li>

</ul>

  

</td>

</tr>

<tr>

<td  width="50%"  valign="top">

  

<h3>🔍 Inventory &amp; data</h3>

<ul>

<li><strong>Discovery</strong> — apps, network, Wi‑Fi, browsers, processes, services, security products, credentials, RDP, SAM/LSA, and more</li>

<li>Device timeline and command queue</li>

<li><strong>Local Search</strong> — NTFS MFT index in agent RAM</li>

<li>Python automation tasks and assignments</li>

<li>Toggleable compile-time agent modules</li>

</ul>

  

</td>

<td  width="50%"  valign="top">

  

<h3>⚙️ System &amp; security</h3>

<ul>

<li>JWT authentication, 2FA, scoped dashboard features</li>

<li>mTLS agent enrollment and certificate pinning</li>

<li>Anti-VM / anti-sandbox / anti-tamper build options</li>

<li><strong>Remote Browser</strong> + <strong>SOCKS</strong> via agent <code>onsite_relay</code></li>

<li>Enrollment rotate / revoke and build lifecycle</li>

<li>In-dashboard documentation at <code>/docs</code></li>

</ul>

  

</td>

</tr>

</table>

  

---

  

## 🛠️ Tech Stack

  

<table>

<thead>

<tr><th>Layer</th><th>Technologies</th></tr>

</thead>

<tbody>

<tr><td><strong>Frontend</strong></td><td>React 19 · Vite · TypeScript · Tailwind CSS · React Router</td></tr>

<tr><td><strong>Backend</strong></td><td>FastAPI · Pydantic · SQLAlchemy · Uvicorn · Playwright</td></tr>

<tr><td><strong>Agent</strong></td><td>Go · Gorilla WebSocket · native capture / HVNC (build tags)</td></tr>

<tr><td><strong>Database</strong></td><td>PostgreSQL</td></tr>

<tr><td><strong>Real-time</strong></td><td>WebSocket (<code>/api/ws/dashboard</code> · <code>/api/ws/device</code>)</td></tr>

<tr><td><strong>Protocol</strong></td><td><a  href="protocol/agent_commands.json"><code>protocol/agent_commands.json</code></a></td></tr>

<tr><td><strong>Deploy</strong></td><td>Docker Compose</td></tr>

</tbody>

</table>

  

---

  

## 🏗️ Architecture

  

```mermaid

flowchart TB

  

subgraph CLIENT["CLIENT & ACCESS"]

SPA["Web Dashboard<br/>React 19 · Vite · TypeScript<br/>Tailwind · xterm · device workspace"]

NGX["Edge / frontend container<br/>SPA · /api · /ws reverse proxy"]

LAND["Static landing<br/>/landing/"]

TGBOT["Telegram operator bot<br/>optional alerts"]

AUTH["Access & authentication<br/>JWT · 2FA · scoped API keys<br/>dashboard user RBAC"]

end

  

subgraph CORE["CONTROL PLANE · FastAPI"]

HTTP["HTTP API<br/>devices · discovery · builds<br/>automation · fleet · settings"]

WSD["Dashboard WebSocket<br/>/api/ws/dashboard"]

WSA["Agent WebSocket<br/>/api/ws/device"]

WSRB["Remote browser viewer<br/>/api/ws/remote-browser/{session_id}"]

SOCKW["SOCKS WSS tunnel<br/>/api/devices/{id}/socks-ws"]

DISP["Command dispatch<br/>requestId · queue · waiters"]

BUS["Event fan-out<br/>dashboard subscriptions"]

ENROLL["Agent enrollment<br/>build token · mTLS material"]

TASKS["Task runner<br/>Python SDK hooks"]

TL["Timeline recorder"]

end

  

subgraph DOMAINS["API DOMAINS"]

D1["Auth & access<br/>auth · security · accounts<br/>dashboard-users"]

D2["Fleet & device core<br/>devices · tags · groups<br/>command queue · capabilities<br/>timeline · now-playing"]

D3["Screen & HVNC<br/>live desktop · hidden desktop<br/>session control"]

D4["Media<br/>webcam · microphone"]

D5["Discovery & clipboard<br/>discovery/* inventory<br/>clipboard monitoring"]

D6["Files & search<br/>files · local_search MFT"]

D7["Network tools<br/>remote_browser · socks_proxy<br/>onsite_relay orchestration"]

D8["Automation<br/>tasks · assignments · runs"]

D9["Build & artifacts<br/>agent builds · rotate/revoke<br/>agent update packages"]

D10["Platform<br/>settings · telegram-bot<br/>health · fleet policies"]

end

  

subgraph INFRA["INFRASTRUCTURE"]

PG[("PostgreSQL<br/>SQLAlchemy models")]

PW["Playwright Chromium<br/>CDP screencast"]

SECRETS["Runtime secrets<br/>JWT · fleet CA · .env"]

end

  

subgraph BUILD["BUILD PIPELINE"]

GOBUILD["Go agent builder<br/>Docker worker · build tags<br/>EXE · SCR · DLL · CPL · PS1"]

ART["Artifact manager<br/>build history · download<br/>enrollment lifecycle"]

end

  

subgraph FLEET["WINDOWS FLEET · GO AGENT"]

AG["Windows agent<br/>Gorilla WebSocket<br/>modular blackwire_* tags"]

SHELL["Shell & commands<br/>ConPTY PowerShell<br/>Win7 pipe fallback"]

CONTROL["Desktop control<br/>screen stream · HVNC<br/>input injection"]

RELAY["onsite_relay TCP<br/>target LAN egress"]

MODULES["Optional modules<br/>discovery · files<br/>webcam · audio<br/>clipboard · local_search"]

end

  

SPA --> NGX

LAND --> NGX

  

NGX -->|"HTTPS /api/*"| HTTP

NGX <-->|"WSS"| WSD

NGX <-->|"WSS"| WSRB

NGX <-->|"WSS"| SOCKW

  

TGBOT --> HTTP

AUTH --> HTTP

  

HTTP --> DOMAINS

  

WSD --> BUS

WSA --> DISP

DISP --> WSA

WSA --> BUS

ENROLL --> WSA

  

TASKS --> DISP

DISP --> TL

BUS --> TL

  

D7 --> PW

RELAY <-->|"tunneled TCP"| PW

  

DOMAINS --> PG

TL --> PG

HTTP --> SECRETS

  

WSA <-->|"Persistent WSS · heartbeat · commands · events · results"| AG

  

ENROLL -.->|"per-build credentials"| AG

  

AG --> SHELL

AG --> CONTROL

AG --> RELAY

AG --> MODULES

  

SPA -.->|"build request"| GOBUILD

GOBUILD --> ART

ART -.->|"distribute binary"| AG

  

classDef client fill:#61DAFB22,stroke:#61DAFB

classDef core fill:#00968822,stroke:#009688

classDef data fill:#4169E122,stroke:#4169E1

classDef fleet fill:#00ADD822,stroke:#00ADD8

classDef build fill:#FF980022,stroke:#FF9800

  

class SPA,NGX,LAND,TGBOT,AUTH client

class HTTP,WSD,WSA,WSRB,SOCKW,DISP,BUS,ENROLL,TASKS,TL,D1,D2,D3,D4,D5,D6,D7,D8,D9,D10 core

class PG,PW,SECRETS data

class AG,SHELL,CONTROL,RELAY,MODULES fleet

class GOBUILD,ART build

```

  

---

  

## ▶️ Demo video

  

- [Watch demo on YouTube](https://www.youtube.com/watch?v=m0VARcAat7I)

- Local marketing page: run `python scripts/generate_landing.py`, then open `/landing/` on your frontend URL.

  

## 📦 Deploy (Docker)

  

1. Copy [`.env.example`](.env.example) to `.env` and set strong secrets.

2.  `docker compose up --build`

3. Open `http://localhost:3000` (agents should use **`ws://<host>:3000/api/ws/device`**, not internal `:8000`).

  

---

  

## 🔨 Build Center

  

Operators compile customized agents from the dashboard (**Build** in the sidebar): output formats (`.exe`, `.scr`, `.dll`, `.cpl`), modules, stealth options, and enrollment lifecycle. No local Go toolchain is required on operator workstations.

  

Full reference: sign in to the dashboard and open **Documentation → Build Center** (`/docs/build`).

  

---

  

## 🔐 License

  

This software is **proprietary**. Use, distribution, or modification without a valid license is not permitted.

  

<div  align="center">

  

### 📩 Get a License

  

Contact us on Telegram:

  

<p  align="center">

<a  href="https://t.me/amajax"><img  src="https://img.shields.io/badge/Telegram-@amajax-26A5E4?style=for-the-badge&amp;logo=telegram&amp;logoColor=white"  alt="Telegram"  /></a>

</p>

  

</div>

  

---

  

## ⚠️ Legal & ethical disclaimer

  

🚨 This tool is developed strictly for educational and **authorized security testing** purposes only.

  

🔬 It is intended to help cybersecurity professionals, researchers, and enthusiasts understand post-exploitation, red teaming, and detection techniques in lab or controlled environments.

  

❌ Do **not** use this tool on any system or network without explicit permission. Unauthorized use may be illegal and unethical.

  

🛡 The author takes no responsibility for any misuse or damage caused by this project.

  

---

  

> Always hack responsibly. 💻🔐
