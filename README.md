
<div  align="center">

  

# ⚡ BlackWire Windows

  

### Silent link. Full control.

  

[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

[![React](https://img.shields.io/badge/Frontend-React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)

[![Go](https://img.shields.io/badge/Agent-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev/)

[![Docker](https://img.shields.io/badge/Deploy-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

  

**Web dashboard + FastAPI control plane + modular Go agent for Windows fleets**

  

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

  

### 📊 Dashboard & management

- Live online / offline device status

- Tags, groups, search, and fleet map

- Real-time updates via WebSocket

- Active window and host telemetry

-  **Build Center** — EXE, SCR, DLL, CPL, PS1 from the panel

- Dashboard users, quotas, API keys, audit log

  

</td>

<td  width="50%"  valign="top">

  

### 🖥️ Remote control

- Live desktop stream and remote input

-  **HVNC** — hidden virtual desktop

- Interactive PowerShell shell (ConPTY)

- File manager — drives, upload, download

- Webcam and microphone capture

- Clipboard monitoring (optional)

  

</td>

</tr>

<tr>

<td  width="50%"  valign="top">

  

### 🔍 Inventory & data

-  **Discovery** — apps, network, Wi‑Fi, browsers, processes, services, security products, credentials, RDP, SAM/LSA, and more

- Device timeline and command queue

-  **Local Search** — NTFS MFT index in agent RAM

- Python automation tasks and assignments

- Toggleable compile-time agent modules

  

</td>

<td  width="50%"  valign="top">

  

### ⚙️ System & security

- JWT authentication, 2FA, scoped dashboard features

- mTLS agent enrollment and certificate pinning

- Anti-VM / anti-sandbox / anti-tamper build options

-  **Remote Browser** + **SOCKS** via agent `onsite_relay`

- Enrollment rotate / revoke and build lifecycle

- In-dashboard documentation at `/docs`

  

</td>

</tr>

</table>

  

---

  

## 🛠️ Tech Stack

  

| Layer | Technologies |

|:--|:--|

| **Frontend** | React 19 · Vite · TypeScript · Tailwind CSS · React Router |

| **Backend** | FastAPI · Pydantic · SQLAlchemy · Uvicorn · Playwright |

| **Agent** | Go · Gorilla WebSocket · native capture / HVNC (build tags) |

| **Database** | PostgreSQL |

| **Real-time** | WebSocket (`/api/ws/dashboard` · `/api/ws/device`) |

| **Protocol** | [`protocol/agent_commands.json`](protocol/agent_commands.json) |

| **Deploy** | Docker Compose |

  

---

  

## 🏗️ Architecture

  

```mermaid

flowchart TB

  

subgraph CLIENT["CLIENT & ACCESS"]

SPA["Web Dashboard

React 19 · Vite · TypeScript

Tailwind · xterm · device workspace"]

  

NGX["Edge / frontend container

SPA · /api · /ws reverse proxy"]

  

LAND["Static landing

/landing/"]

  

TGBOT["Telegram operator bot

optional alerts"]

  

AUTH["Access & authentication

JWT · 2FA · scoped API keys

dashboard user RBAC"]

end

  

subgraph CORE["CONTROL PLANE · FastAPI"]

  

HTTP["HTTP API

devices · discovery · builds

automation · fleet · settings"]

  

WSD["Dashboard WebSocket

/api/ws/dashboard"]

  

WSA["Agent WebSocket

/api/ws/device"]

  

WSRB["Remote browser viewer

/api/ws/remote-browser/{session_id}"]

  

SOCKW["SOCKS WSS tunnel

/api/devices/{id}/socks-ws"]

  

DISP["Command dispatch

requestId · queue · waiters"]

  

BUS["Event fan-out

dashboard subscriptions"]

  

ENROLL["Agent enrollment

build token · mTLS material"]

  

TASKS["Task runner

Python SDK hooks"]

  

TL["Timeline recorder"]

end

  

subgraph DOMAINS["API DOMAINS"]

  

D1["Auth & access

auth · security · accounts

dashboard-users"]

  

D2["Fleet & device core

devices · tags · groups

command queue · capabilities

timeline · now-playing"]

  

D3["Screen & HVNC

live desktop · hidden desktop

session control"]

  

D4["Media

webcam · microphone"]

  

D5["Discovery & clipboard

discovery/* inventory

clipboard monitoring"]

  

D6["Files & search

files · local_search MFT"]

  

D7["Network tools

remote_browser · socks_proxy

onsite_relay orchestration"]

  

D8["Automation

tasks · assignments · runs

integrate webhooks"]

  

D9["Build & artifacts

agent builds · rotate/revoke

agent update packages"]

  

D10["Platform

settings · telegram-bot

health · fleet policies"]

end

  

subgraph INFRA["INFRASTRUCTURE"]

  

PG[("PostgreSQL

SQLAlchemy models")]

  

PW["Playwright Chromium

CDP screencast"]

  

SECRETS["Runtime secrets

JWT · fleet CA · .env"]

end

  

subgraph BUILD["BUILD PIPELINE"]

  

GOBUILD["Go agent builder

Docker worker · build tags

EXE · SCR · DLL · CPL · PS1"]

  

ART["Artifact manager

build history · download

enrollment lifecycle"]

end

  

subgraph FLEET["WINDOWS FLEET · GO AGENT"]

  

AG["Windows agent

Gorilla WebSocket

modular blackwire_* tags"]

  

SHELL["Shell & commands

ConPTY PowerShell

Win7 pipe fallback"]

  

CONTROL["Desktop control

screen stream · HVNC

input injection"]

  

RELAY["onsite_relay TCP

target LAN egress"]

  

MODULES["Optional modules

discovery · files

webcam · audio

clipboard · local_search"]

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

  

WSA <-->|"Persistent WSS

heartbeat · commands

events · results"| AG

  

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

  

## 📸 Preview

  

<div  align="center">

<img  src="images/devices.png"  alt="Device list">

<img  src="images/device-detail.png"  alt="Device workspace">

</div>

  

> Add PNG captures under [`images/`](images/) before publishing (see [`images/README.md`](images/README.md)).

  

## ▶️ Demo video

  

- [Watch demo on YouTube](https://www.youtube.com/watch?v=nHeBlX6TOXM)

- Local marketing page: run `python scripts/generate_landing.py`, then open `/landing/` on your frontend URL.

  

## 📦 Deploy (Docker)

  

1. Copy [`.env.example`](.env.example) to `.env` and set strong secrets.

2.  `docker compose up --build`

3. Open `http://localhost:3000` (agents should use **`ws://<host>:3000/api/ws/device`**, not internal `:8000`).

  

---

  

## 🔨 Build Center

  

Configure the agent and build a customized binary for deployment — directly from the dashboard, no local Go toolchain required for operators.

  

Open **Build** in the sidebar after signing in.

  

### Connection & identity

  

| Option | Description |

|:--|:--|

| **Fleet WebSocket URL** | Control-plane address the agent dials (e.g. `wss://your-host/api/ws/device`). Set **Settings → General → Default fleet WebSocket URL** for new builds |

| **Output file name** | Base name for artifacts (`.exe`, `.scr`, `.dll`, `.cpl`, `.ps1`) |

| **Display / description** | Optional metadata for build history |

| **Modules** | Compile-time feature set (shell is always included) |

  

### Output formats

  

| Format | Description |

|:--|:--|

| **`.exe`** | Standard portable agent |

| **`.scr`** | Screensaver entry points (`/s`, `/c`, `/p`) |

| **`.ps1`** | Launcher script; decodes agent to ephemeral `%TEMP%` at run time |

| **`.dll`** | `rundll32` export, **attach** to a host process, **proxy** forwarder ZIP, or Control Panel **`.cpl`** |

  

### Compile-time modules

  

| Module | Purpose |

|:--|:--|

| **shell**  *(required)* | Remote PowerShell and one-shot commands |

| **discovery** | Host inventory (programs, network, security, credentials, …) |

| **files** | Remote file manager |

| **screen** | Live desktop stream |

| **hvnc** | Hidden virtual desktop *(disabled in Windows 7 compat builds)* |

| **webcam** / **audio** | Camera and microphone |

| **remote_browser** / **socks_proxy** | Shared TCP relay for on-target network egress |

| **local_search** | NTFS MFT name/path search (elevated agent) |

| **clipboard_monitoring** | Clipboard access and optional change logging |

  

### Stealth & hardening

  

| Option | Description |

|:--|:--|

| **Hide console** | Run without a visible console window |

| **Anti-VM / anti-sandbox** | Optional environmental exits at startup |

| **Anti-tamper** | Debugger / analysis tooling checks |

| **Require certificate pinning** | Refuse connect without fleet trust material |

| **Windows 7 compatibility** | Go 1.20.14 toolchain, pipe-based shell, HVNC stripped |

  

### Security & lifecycle

  

| Option | Description |

|:--|:--|

| **mTLS enrollment** | Per-build client certificates registered on first connect |

| **Rotate enrollment token** | Invalidates leaked installers without rotating fleet CA |

| **Revoke enrollment** | Disconnects and blocks hosts tied to a build row |

| **Authenticode** | Sign production binaries on the build host when configured |

  

### Build & download

  

1. Click **Build** — the server queues a Go compile in the background

2. Wait for status: **queued → building → ready**

3. Download EXE, SCR, DLL, CPL, or PS1 from build history

4. Track config fingerprint, quotas, and enrollment state per row

  

Once the agent runs on an authorized host, it connects over WebSocket and shows as **Online** in the dashboard.

  

Full reference: sign in and open **Documentation → Build** (`/docs/build`).

  

---

  

## 🔐 License

  

This software is **proprietary**. Use, distribution, or modification without a valid license is not permitted.

  

<div  align="center">

  

### 📩 Get a License

  

Contact us on Telegram:

  

[![Telegram](https://img.shields.io/badge/Telegram-@amajax-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/amajax)

  

</div>

  

---

  

## ⚠️ Legal & ethical disclaimer

  

🚨 This tool is developed strictly for educational and **authorized security testing** purposes only.

  

🔬 It is intended to help cybersecurity professionals, researchers, and enthusiasts understand post-exploitation, red teaming, and detection techniques in lab or controlled environments.

  

❌ Do **not** use this tool on any system or network without explicit permission. Unauthorized use may be illegal and unethical.

  

🛡 The author takes no responsibility for any misuse or damage caused by this project.

  

---

  

> Always hack responsibly. 💻🔐
