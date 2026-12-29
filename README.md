<div align="center">

# VIBZO

### Cloud-Native, Event-Driven Real-Time Messaging & WebRTC Collaboration Platform

[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![NestJS](https://img.shields.io/badge/NestJS-12_%2B_Fastify-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?style=for-the-badge&logo=socket.io&logoColor=white)](https://socket.io/)
[![MongoDB](https://img.shields.io/badge/MongoDB-8.0_Replica_Set-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-8.10-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-4.3-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![LiveKit](https://img.shields.io/badge/WebRTC-LiveKit_SFU-5C2D91?style=for-the-badge)](https://livekit.io/)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Prometheus-F5A800?style=for-the-badge&logo=opentelemetry&logoColor=black)](https://opentelemetry.io/)
[![Playwright](https://img.shields.io/badge/E2E-Playwright_%2B_Axe-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)](https://playwright.dev/)

<p align="center">
  <a href="#why-vibzo">Why Vibzo</a> •
  <a href="#system-architecture">Architecture</a> •
  <a href="#key-features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#testing--verification">Testing</a> •
  <a href="#security-model">Security</a> •
  <a href="#documentation--runbooks">Runbooks</a>
</p>

</div>

---

> **Vibzo** is a distributed, full-stack web messaging and calling platform engineered with explicit correctness, zero-loss delivery guarantees, and cloud-native observability. Built as a strict TypeScript monorepo, it decouples HTTP command ingress (`api`), stateful WebSocket fanout (`gateway`), asynchronous background workers (`worker`), and an offline-first browser client (`web`) across **MongoDB replica sets**, **RabbitMQ**, **Redis Pub/Sub**, **Garage S3**, **ClamAV**, and **LiveKit SFU**.

---

## Why Vibzo?

Most chat applications treat WebSockets as a database or ignore dual-write failures, offline reconciliation, and malicious file uploads. **Vibzo** is architected around real-world distributed systems invariants:

| Distributed Guarantee | How Vibzo Solves It |
| :--- | :--- |
| **Zero Dual-Write Loss** | Messages, conversation events, and outbox records commit atomically inside **MongoDB Replica Set ACID transactions** before the API acknowledges the write. |
| **Reliable Async Delivery** | A leased **Outbox Relay** publishes events to **RabbitMQ** using persistent messages, publisher confirms, manual consumer `ACK`s, bounded prefetch, and **Dead-Letter Queues (DLQ)** with replay tooling. |
| **Self-Healing Real-Time Sync** | **Redis Pub/Sub** (`@socket.io/redis-adapter`) serves as a fast, ephemeral broadcast layer. Any dropped socket frames are repaired automatically via **watermark-ordered REST replay** and a 256-event live buffer. |
| **Offline-First & Multi-Tab** | The React client persists pending mutations and cursors in **IndexedDB** (`idb`), supports optimistic UI sends, restores drafts across reloads, and coordinates state across browser tabs. |
| **Zero-Trust Authorization** | A Socket.IO room name is never proof of access. Sessions and memberships are re-verified authoritatively (every 30s and on protected commands) and **fail closed** on critical dependency errors. |
| **Quarantine-First Media** | Uploaded attachments and avatars land in an isolated S3 **quarantine bucket**, pass **ClamAV** malware scanning and a capability-dropped (`cap_drop: ALL`) image re-encoder, and are served via **60-second presigned URLs**. |

---

## Key Features

<table>
<tr>
<td width="50%" valign="top">

### Real-Time & Offline Messaging
- **Direct & Group Conversations:** 1:1 DMs, group creation, invitations, role management, membership removal, and explicit history visibility intervals.
- **Rich Message Controls:** Text, replies, edit history, delete-for-me / delete-for-everyone dialogs, emoji reactions, and a **3,953-entry Unicode emoji picker**.
- **Presence & Receipts:** Typing indicators, approximate presence (30s TTL / 10s heartbeat), unread counters, and automatic visible-chat read ticks.
- **Workspace Productivity:** Private chat pins/archive, authorized shared message pins, keyboard/pointer-resizable sidebar, and light/dark themes.

</td>
<td width="50%" valign="top">

### WebRTC Calling & Media
- **1:1 & Group Audio/Video:** Powered by **LiveKit SFU** with ringing, accept/decline/cancel/timeout, mute/camera toggles, device selection, and call history.
- **Screen Sharing & Call Dock:** Native screen sharing, full-screen or minimized floating call dock, participant moderation (remove/rejoin), and signed LiveKit webhooks.
- **Strict TURN Relay:** Configured for ICE/TCP (`7881`) and TURN UDP (`3478`) media relay fallback on restrictive networks.
- **Private Avatars & Files:** Isolated ClamAV + sandboxed image transformation pipeline for avatars and attachments (JPEG, PNG, WebP, PDF, UTF-8 text).

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Auth, Privacy & Moderation
- **Hardened Authentication:** Argon2 password hashing, `HttpOnly`/`SameSite` session cookies (`__Host-` prefix in prod), CSRF protection, and active session revocation.
- **One-Use Email Flows:** Encrypted verification and password-reset tokens delivered via worker; URL token fragments are stripped immediately into memory.
- **Safety & Governance:** User blocking, abuse reporting, protected moderation workflows, and account deletion with configurable retention jobs.

</td>
<td width="50%" valign="top">

### Cloud-Native Operations
- **CNCF Observability:** **OpenTelemetry Collector**, **Prometheus** (`/metrics`), **Alertmanager** alert rules, and **Pino** structured logs with secret redaction.
- **Health & Graceful Draining:** Standardized `/health/live` and `/health/ready` probes with dependency-aware readiness and graceful shutdown draining.
- **Disaster Recovery:** Encrypted backup, policy capture, fenced-namespace restore (`pnpm ops:recovery`), and overlapping-binary rolling upgrade drills.

</td>
</tr>
</table>

---

## System Architecture

### 1. High-Level Distributed Topology

```mermaid
flowchart LR
  B["Untrusted Browser<br/>React 19 • IndexedDB • TanStack Query"] -->|HTTPS REST / Commands| A["API Service<br/>NestJS + Fastify :3000"]
  B -->|WSS / Socket.IO| G["Gateway Service<br/>Socket.IO + Redis Adapter :3001"]

  A -->|Authorized Commands| D["Shared Domain<br/>@chat/domain"]
  G -->|Entitlement Checks| D

  D -->|ACID Transaction:<br/>Message + Event + Outbox| M[("MongoDB 8.0<br/>Replica Set rs0")]
  M -->|Outbox Lease & Reclaim| W["Worker Service<br/>Relay & Jobs :3002"]

  W -->|Persistent Publish +<br/>Publisher Confirms / DLQ| Q[("RabbitMQ 4.3")]
  Q -->|Fanout Consumer +<br/>Manual ACK| R[("Redis 8.10<br/>Pub/Sub • Presence • Rate Limits")]
  R -->|Ephemeral Hints| G

  B -->|Watermark Replay on Reconnect| A
```

### 2. Guaranteed Message Send & Recovery Flow

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser (IndexedDB)
  participant A as API / Gateway
  participant M as MongoDB (rs0)
  participant W as Worker Relay
  participant Q as RabbitMQ
  participant R as Redis Pub/Sub

  B->>B: Persist clientMessageId + payload locally (optimistic UI)
  B->>A: Send message command (cookie auth + command ID)
  A->>M: Transaction: entitlement guard + dedup + sequence + message + event + outbox
  M-->>A: Commit OK (majority + journal)
  A-->>B: Authoritative ACK (server sequence & timestamp)

  W->>M: Poll & lease uncommitted outbox record
  W->>Q: Publish persistent event (wait for broker confirm)
  Q-->>W: Publisher Confirm
  W->>M: Mark outbox published

  Q->>W: Deliver to fanout consumer (bounded prefetch)
  W->>R: Publish room fanout hint
  W-->>Q: Manual ACK
  R-->>A: Broadcast to connected Gateway sockets
  A-->>B: Live event delivery (deduped via clientMessageId)

  Note over B,A: If socket drops, Browser replays missed events from last watermark via REST
```

### 3. Zero-Trust Media Quarantine & WebRTC Path

```mermaid
flowchart LR
  subgraph MediaPipeline ["Zero-Trust Attachment & Avatar Pipeline"]
    direction LR
    B1["Browser"] -->|1. Presigned PUT| QBucket[("Garage S3<br/>chat-quarantine")]
    W1["Worker"] -->|2. Stream Scan| Clam["ClamAV 1.5<br/>(Isolated Network)"]
    W1 -->|3. Re-encode Image| Proxy["Sandboxed Image Proxy<br/>cap_drop: ALL • read_only"]
    Proxy -->|4. Clean Artifact| ABucket[("Garage S3<br/>chat-approved")]
    B1 -->|5. 60s Presigned GET| ABucket
  end

  subgraph CallingPipeline ["WebRTC / LiveKit Calling Path"]
    direction LR
    B2["Browser<br/>(LiveKit Client)"] -->|Scoped Room JWT| API["API / CallService"]
    B2 -->|WSS Signaling +<br/>UDP / ICE TCP / TURN| LK["LiveKit SFU & TURN"]
    LK -->|Signed Webhooks| API
  end
```

---

## Monorepo & Domain Structure

```text
.
├── apps/
│   ├── api/                 # NestJS + Fastify HTTP transport (auth, conversations, messages, sync, attachments, avatars, calls, safety)
│   ├── gateway/             # Socket.IO gateway, origin/session guards, distributed connection quotas, Redis adapter
│   ├── worker/              # Outbox relay, RabbitMQ fanout/notification/media consumers, retention & cleanup jobs
│   └── web/                 # React 19 + Vite UI, IndexedDB offline store, replay reducer, LiveKit call dock, service worker
├── packages/
│   ├── contracts/           # Browser-safe strict Zod DTOs, sequence codecs, versioned commands/events/errors
│   ├── domain/              # Core business logic, ACID repositories, migrations (001–011), auth, messaging, calls, safety
│   ├── config/              # Server-only validated env loader, product/rate limits, production safety assertions
│   └── observability/       # Pino log redaction, correlation IDs, Prometheus metrics, OpenTelemetry tracing bootstrap
├── infra/
│   ├── compose/             # Pinned Docker Compose stack (sha256 digests) with scanner, media & telemetry profiles
│   ├── processor/           # Hardened Dockerfile & proxy for isolated image decoding/transformation
│   └── telemetry/           # OpenTelemetry Collector, Prometheus scrape/rules, Alertmanager configs
├── scripts/                 # Infra CLI, DB migrations, dev seeding, DLQ replay, recovery, upgrade & load runners
├── tests/                   # Unit, HTTP, real-service integration, failure drills, Playwright E2E, axe a11y & load tests
└── docs/                    # Architecture ADRs, phase verification evidence, and operational runbooks
```

---

## Tech Stack

| Category | Stack & Versions |
| :--- | :--- |
| **Frontend** | React `19.3.0`, Vite `8.3.4`, TypeScript `6.0.3`, Tailwind CSS `4.3.3`, React Router `7.18.4`, TanStack Query `5.104.2`, IndexedDB (`idb` `8.0.4`), `socket.io-client` `4.8.4`, `livekit-client` `2.23.0` |
| **Backend** | Node.js (`^22.22.0 \|\| ^24.0.0`), NestJS `12.1.3`, Fastify `5.12.5`, Socket.IO `4.8.4`, `@socket.io/redis-adapter` `8.3.0`, Zod `4.6.7`, Argon2 `0.45.1`, Nodemailer `10.1.0`, `web-push` `3.6.7` |
| **Data & Broker** | MongoDB `8.0.32` (official Node driver `7.7.0`, replica set `rs0`), Redis `8.10.2`, RabbitMQ `4.3.6` (`amqplib` `2.2.0`) |
| **Media & Security** | LiveKit Server `1.13.9` (`livekit-server-sdk` `2.19.1`), Garage S3 `v2.4.1` (`@aws-sdk/client-s3` `3.1150.0`), ClamAV `1.5.4`, Mailpit `1.31.5` |
| **Observability** | OpenTelemetry Collector `0.163.1`, Prometheus `3.15.0`, Alertmanager `0.34.1`, Pino structured logger |
| **Testing & Tooling** | Vitest `5.0.4`, Playwright `1.64.0`, `@axe-core/playwright` `4.14.0`, ESLint `10.12.0`, `tsx` `4.23.15`, `pnpm` `12.11.2` |

---

## Configured Product & Safety Limits

All limits are enforced at runtime via `packages/config` (representing initial product/safety boundaries, not maximum infrastructure capacity):

| Domain | Enforced Limit |
| :--- | :--- |
| **Messaging** | `4,000` Unicode code points/message • `50` members/group • `64 KiB` max socket payload |
| **Attachments** | `8` files/message • `25 MiB`/file • `1 GiB` storage quota/account • JPEG, PNG, WebP, PDF, UTF-8 text only |
| **Sessions & Sockets** | `10` concurrent sessions/account • `4` WebSocket connections/session • `30s` authoritative session recheck |
| **Sync & Replay** | `50` history items/page (hard max `100`) • `256` live buffer events • `15–30s` jittered reconciliation |
| **Voice & Video Calls** | `12` participants/call • `120` minutes max call duration • `2 min` room token TTL |
| **Auth & Storage TTLs** | `7 days` session • `30 min` one-use email link • `15 min` upload URL • `60s` signed download URL |

---

## Getting Started

### Prerequisites

- **Node.js:** `^22.22.0` or `^24.0.0` (CI targets `24.21.0`)
- **Docker Desktop / Engine:** Linux container mode (`>= 4 CPUs`, `>= 8 GiB RAM`, `>= 10 GiB` free disk recommended)
- **Package Manager:** `pnpm@12.11.2`

### 1. Bootstrap, Build & Start Infrastructure

<details open>
<summary><strong>Windows (PowerShell)</strong></summary>

```powershell
# 1. Install workspace-local pnpm
npm.cmd install --prefix .cache/pnpm-cli --cache .cache/npm --no-audit --no-fund --save-exact pnpm@12.11.2
$env:Path = (Join-Path (Get-Location) '.cache/pnpm-cli/node_modules/.bin') + ';' + $env:Path

# 2. Install frozen dependencies & build workspace packages
pnpm.cmd install --frozen-lockfile --state-dir .cache/pnpm-state
pnpm.cmd build

# 3. Validate Compose config, start baseline services (Mongo rs0, Redis, RabbitMQ, Garage, Mailpit) & migrate DB
pnpm.cmd infra:config
pnpm.cmd infra:up
pnpm.cmd db:migrate
```

</details>

<details>
<summary><strong>Linux / macOS</strong></summary>

```bash
# 1. Install workspace-local pnpm
npm install --prefix .cache/pnpm-cli --cache .cache/npm --no-audit --no-fund pnpm@12.11.2
export PATH="$PWD/.cache/pnpm-cli/node_modules/.bin:$PATH"

# 2. Install frozen dependencies & build workspace packages
pnpm install --frozen-lockfile --state-dir .cache/pnpm-state
pnpm build

# 3. Validate Compose config, start baseline services & migrate DB
pnpm infra:config
pnpm infra:up
pnpm db:migrate
```

</details>

### 2. Enable Optional Infrastructure Profiles

```bash
pnpm infra:scanner     # Starts ClamAV + hardened image processor & proxy (required for uploads/avatars)
pnpm infra:media       # Starts LiveKit SFU + TURN server (required for voice/video calling)
pnpm infra:telemetry   # Starts OTel Collector, Prometheus & Alertmanager
```

### 3. Run Vibzo Locally

```bash
# Optional: copy .env.example to .env (pnpm dev uses validated dev defaults automatically)
cp .env.example .env

# Start web, api, gateway, and worker concurrently
pnpm dev
```

*(Optional)* Seed two local development accounts (`alice_dev@example.test` and `bob_dev@example.test`):

```bash
SEED_PASSWORD="YourLocalPassword123!" pnpm seed:development
```

Open **Mailpit** at `http://127.0.0.1:8025` to click the verification email links, then sign in at `http://localhost:5173`.

---

## Service Ports & Endpoints

| Service | Local Address | Purpose / Health Endpoint |
| :--- | :--- | :--- |
| **Vibzo Web UI** | `http://localhost:5173` | React + Vite dev server (proxies `/api`, `/health`, `/socket.io`) |
| **API Server** | `http://127.0.0.1:3000` | REST API • `/health/live` • `/health/ready` • `/metrics` |
| **Socket.IO Gateway** | `http://127.0.0.1:3001` | WebSocket transport & Redis fanout |
| **Background Worker** | `http://127.0.0.1:3002` | Outbox relay, RabbitMQ consumers, retention & media jobs |
| **Mailpit UI** | `http://127.0.0.1:8025` | Local SMTP inbox (`1025`) for verification & password-reset links |
| **RabbitMQ Management** | `http://127.0.0.1:15672` | Inspect durable queues, exchanges & DLQs (`5672` AMQP) |
| **Garage S3 API** | `http://127.0.0.1:3900` | Private `chat-quarantine` and `chat-approved` buckets |
| **LiveKit SFU / TURN** | `127.0.0.1:7880` / `3478` | WebRTC media & TURN relay (enable via `CALLS_ENABLED=true`) |
| **ClamAV / Image Proxy** | `127.0.0.1:3310` / `3003` | Malware scanning & isolated image re-encoding |
| **Prometheus / Alertmanager** | `127.0.0.1:9090` / `9093` | Metrics & alert rules (`4318` OTLP HTTP ingestion) |

---

## Testing & Verification

Vibzo includes unit, HTTP contract, real-service integration, fault-injection, Playwright E2E, accessibility (`axe-core`), recovery, and load tests.

<details>
<summary><strong>Click to expand the full test & verification command suite</strong></summary>

```bash
# Static Analysis, Unit & HTTP Contract Tests
pnpm typecheck
pnpm lint
pnpm test
pnpm test:foundation:http

# Real-Service Integration Tests (MongoDB, Redis, RabbitMQ, Garage, ClamAV, LiveKit)
pnpm test:integration:foundation
pnpm test:integration:auth
pnpm test:integration:conversations
pnpm test:integration:messaging
pnpm test:integration:sync
pnpm test:integration:attachments
pnpm test:integration:avatars
pnpm test:integration:safety
pnpm test:integration:calls
pnpm test:integration:operations

# Failure, Recovery & Rolling Upgrade Drills
pnpm test:failure:outbox
pnpm test:failure:gateway
pnpm test:failure:dependencies
pnpm test:restore
pnpm test:upgrade

# Browser E2E & Accessibility (install Chromium first: pnpm exec playwright install chromium)
pnpm test:e2e
pnpm test:a11y
pnpm test:e2e:journey

# Bounded Load Testing
pnpm test:load:chat
pnpm test:load:media
pnpm test:load:combined
```

</details>

---

## Security Model

| Threat Vector | Implemented Mitigation |
| :--- | :--- |
| **Credential Theft / Brute Force** | Argon2id password hashing, per-route rate limiting, and anti-enumeration `202` responses on registration. |
| **Session Hijacking / CSRF** | `HttpOnly`, `SameSite`, and `__Host-` prefixed cookies in production, origin guards on REST/WSS, and explicit CSRF validation. |
| **Token Leakage in Referrers/Logs** | One-use email verification/reset tokens are delivered in URL fragments and stripped immediately into memory; Pino redacts all sensitive headers/secrets. |
| **Malicious File Uploads** | S3 quarantine isolation, ClamAV virus scanning, strict MIME/byte validation (SVG/HTML/archives blocked), and re-encoding inside a `cap_drop: ALL`, `read_only` container. |
| **Unauthorized Room/Media Access** | Room names are never trusted; every subscription, command, and 60s presigned download URL requires authoritative membership and block-state verification. |
| **Insecure Prod Misconfiguration** | `packages/config` programmatically refuses to boot in `NODE_ENV=production` with default secrets, plaintext cookies, or scanner bypasses. |

> **Note on Encryption:** HTTPS/WSS and WebRTC DTLS-SRTP provide strong transport encryption. Application-level End-to-End Encryption (E2EE) is intentionally excluded from the initial release.

---

## Local Development vs. Production Topology

| Component | Local Development (`compose.yaml`) | Production Architecture |
| :--- | :--- | :--- |
| **App Tier** | Single instance of `api`, `gateway`, `worker`, `web` | `>= 2` stateless instances per role behind a same-origin TLS edge |
| **MongoDB** | Single-node replica set (`rs0`) on loopback | `3`-node voting replica set across failure zones |
| **RabbitMQ** | Single-node durable queues | `>= 3`-node replicated quorum queues |
| **Redis** | Single-node with `noeviction` | Protected Redis HA cluster |
| **Object Store** | Single-node Garage S3 | Redundant multi-node S3-compatible private store |
| **Calling** | Local LiveKit SFU + loopback TURN | Separately budgeted LiveKit cluster + public TURN/TLS on `443` |

---

## Documentation & Runbooks

| Document | Scope |
| :--- | :--- |
| [Implementation Plan](implementation_plan.md) | Complete architecture, schemas, invariants, contracts, and phase gates |
| [Security Architecture](docs/architecture/security.md) | Trust boundaries, threat model, and container isolation |
| [Dependency Versions](docs/architecture/versions.md) | Pinned container digests and package version rationale |
| [Auth Runbook](docs/runbooks/auth.md) | Registration, one-use tokens, cookie policy, rate limits & secret rotation |
| [Conversations Runbook](docs/runbooks/conversations.md) | Invitations, history visibility intervals, roles, and block enforcement |
| [Messaging Runbook](docs/runbooks/messaging.md) | Outbox acceptance, retries, RabbitMQ topology & DLQ replay |
| [Synchronization Runbook](docs/runbooks/synchronization.md) | Live/offline recovery, watermark replay, and bounded queues |
| [Attachments & Avatars](docs/runbooks/attachments.md) | Quarantine buckets, ClamAV scanning, image proxy & [avatar policy](docs/runbooks/avatars.md) |
| [Calling Runbook](docs/runbooks/calls.md) | LiveKit SFU setup, TURN relay configuration, and call state machine |
| [Safety & Moderation](docs/runbooks/safety.md) | Reporting, blocking, retention jobs, and account deletion |
| [Operations & Recovery](docs/runbooks/operations.md) | Telemetry, alerting, [encrypted backup/restore](docs/runbooks/recovery.md), and [rolling upgrades](docs/runbooks/upgrade.md) |
| [Accessibility & Load](docs/runbooks/accessibility.md) | Axe-core audits, keyboard navigation, and [load test methodology](docs/runbooks/load.md) |

---

<div align="center">

**Vibzo** — Engineered with TypeScript, React 19, NestJS, Socket.IO, MongoDB, Redis, RabbitMQ & LiveKit.

</div>
