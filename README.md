# Pemilos Backend

E-voting system backend for SMKN 8 Semarang school elections.

> **Post-event reading order:** The election cycle has ended. Read the [Evaluation & Post-Mortem](#evaluation--post-mortem) first — it covers what worked, what broke, and what must change before the next Pemilos.

---

## Table of Contents

- [Evaluation & Post-Mortem](#evaluation--post-mortem)
  - [Executive Summary](#executive-summary)
  - [What Was Evaluated](#what-was-evaluated)
  - [The Main Problem Was Not the App](#the-main-problem-was-not-the-app)
  - [The App Could Not Be Defended](#the-app-could-not-be-defended)
  - [Reference Design: Rotating Voting-Room Code](#reference-design-rotating-voting-room-code)
  - [Recommendations](#recommendations)
  - [Incident Response Playbook](#incident-response-playbook)
  - [What Went Well](#what-went-well)
  - [Assessment at a Glance](#assessment-at-a-glance)
  - [Exit Criteria for the Next Cycle](#exit-criteria-for-the-next-cycle)

1. [Overview](#overview)
2. [Architecture](#architecture)
   - [System Architecture](#system-architecture)
   - [Docker Multi-Layer Composition](#docker-multi-layer-composition-pattern)
   - [Service Topology](#service-topology)
   - [Application Flow](#application-flow-complete-voting-cycle)
3. [Tech Stack](#tech-stack)
   - [Core Framework](#core-framework)
   - [Database & Caching](#database--caching)
   - [Real-time & External Services](#real-time--external-services)
   - [Security](#security)
   - [Logging & Monitoring](#logging--monitoring)
   - [Development Tools](#development-tools)
4. [Project Structure](#project-structure)
   - [Directory Overview](#directory-overview)
   - [Key Directories Explained](#key-directories-explained)
5. [Prerequisites](#prerequisites)
6. [Getting Started](#getting-started)
   - [Environment Setup](#environment-setup)
   - [First Run](#first-run)
7. [Development](#development)
   - [Starting Development Environment](#starting-development-environment)
   - [Running Without Docker](#running-without-docker)
8. [Production Deployment](#production-deployment)
   - [Pre-Production Checklist](#pre-production-checklist)
   - [Deploying to Production](#deploying-to-production)
   - [Production Considerations](#production-considerations)
9. [Monitoring & Observability](#monitoring--observability)
   - [Prometheus Metrics](#prometheus-metrics)
   - [Grafana Dashboards](#grafana-dashboards)
   - [Loki Log Aggregation](#loki-log-aggregation)
   - [Service Health Checks](#service-health-checks)
10. [API Documentation](#api-documentation)
    - [Authentication](#authentication)
    - [Voters (Admin)](#voters-admin)
    - [Candidates](#candidates)
    - [Voting](#voting)
    - [Settings (Admin)](#settings-admin)
    - [Users (Admin)](#users-admin)
11. [Documentation & References](#documentation--references)
12. [Security Considerations](#security-considerations)
    - [Security Features Implemented](#security-features-implemented)
    - [Critical Security Notes](#critical-security-notes)
    - [Breaking Changes](#breaking-changes)
13. [Troubleshooting](#troubleshooting)
    - [Common Issues](#common-issues)
    - [Health Check Commands](#health-check-commands)
14. [Makefile Commands Reference](#makefile-commands-reference)
    - [Development Commands](#development-commands)
    - [Production Commands](#production-commands)
    - [General Commands](#general-commands)
    - [Flag Examples](#flag-examples)
15. [Changelog](#changelog)

---

## Evaluation & Post-Mortem

> **Status:** Retrospective written after the election closed. This section is opinionated by design: it records what worked, what failed, and what must change before the next Pemilos. It is not an API reference.

### Executive Summary

- **The voting engine worked; the election operation did not.** The core path — JWT auth, one-vote-per-user enforcement, Redlock, and the compound unique index — did its job. The dominant risk was the operating model around the app.
- **The main failure was coordination between OSIS and the Dev Team.** Decision rights, incident command, requirements handover, change freezes, and access ownership were not explicit. That made the system hard to run and impossible to defend with confidence when something went wrong.
- **The app lacks containment and evidence tools.** There is no account suspension, no session revocation, no IP allow/deny policy, no per-endpoint rate limit on voting, and no operator-facing audit view. When an incident happens, the Dev Team can see metrics but cannot quickly stop a specific actor or prove exactly what happened.
- **A rotating voting-room code is the right next security layer.** A comparable school combines username + token with a code that changes every minute and is displayed only in the voting room. That does not make the system unhackable, but it changes the economics of automated voting after a token leak: a script alone is no longer enough.
- **Priorities before the next cycle:** agree on an operating model, ship emergency controls, add the rotating room code, and rebuild the audit trail so it can support an election dispute without exposing ballot choices.

### What Was Evaluated

This review looked at:

- authentication and authorization (`backend/src/services/auth.service.ts`, `backend/src/utils/jwt.util.ts`, `backend/src/middlewares/`)
- the vote submission path (`backend/src/controllers/voter.controller.ts`, `backend/src/services/voter.service.ts`, `backend/src/models/vote.model.ts`)
- admin operations (users, candidates, vote reset, global voting toggle)
- rate limiting, audit logging, and monitoring
- the deployment and operational model described in this README

It is a qualitative engineering and operations review, not a formal penetration test. No production incident data is stored in this repository, so the findings are based on the code and on how the event was actually run.

### The Main Problem Was Not the App

The app was treated as the deliverable. In practice, an election is a **socio-technical system**: software, room procedure, people, and decisions. The software was delivered; the operating model around it was not.

The recurring pattern looked like this:

| Coordination area | What was missing | Consequence |
|---|---|---|
| **Decision ownership** | No agreed answer to “who can approve a change during voting?” | Fixes were requested ad hoc; the Dev Team had to guess whether a request was official. |
| **Requirements handover** | Operational needs (banning, IP control, room verification) surfaced late or only after an incident. | The app could not meet expectations it was never given. |
| **Single point of contact** | Multiple people could ask for changes, but no one owned the priority list. | Conflicting instructions and last-minute scope changes. |
| **Incident command** | No named incident commander or escalation path for OSIS ↔ Dev Team. | During a problem, everyone asked the Dev Team at once; no one could authorize a decisive action. |
| **Change management** | No change freeze, staging check, or sign-off before election day. | The most dangerous time to modify a voting system became the most likely time to modify it. |
| **Operator readiness** | OSIS was not trained on the admin flows, failure modes, or fallback procedure. | Routine operations depended on a developer being available. |
| **Access ownership** | Admin accounts, tokens, and infrastructure credentials were not formally handed over or rotated. | Actions were harder to attribute; a leaked credential had a long blast radius. |
| **Evidence ownership** | No agreement on what logs to preserve, for how long, or who could access them. | The Dev Team could not defend the system convincingly after a dispute. |

This is the root cause of the next finding. Adding more endpoints would not have fixed it. The Dev Team was being asked to operate an election without an agreed mandate, an escalation path, or the controls to act during an incident.

Division of responsibility should be explicit: **OSIS** owns election policy, voter eligibility, room procedure, and disciplinary decisions; the **Dev Team** owns the technical controls, uptime, audit integrity, and incident tooling; **both** own incident command, change approval, rehearsal, and the post-event review.

A practical minimum for the next cycle:

- **One decision log** — a single channel or document where every election-related request and approval is recorded. Verbal requests do not count.
- **One requirements intake** — a short template covering the need, deadline, impact, rollback plan, and who approved it.
- **One incident bridge** — a named channel and commander per voting shift, with the authority to pause a room or the election.
- **One change freeze** — no production changes after a published cutoff unless the incident commander and OSIS liaison both approve.
- **One handover checklist** — admin accounts, credentials, runbook, fallback procedure, contact list, and evidence-retention rules, signed by both sides.

### The App Could Not Be Defended

“Defending the app” has two halves:

1. **Containment** — can the team stop a specific account, network, or session within minutes?
2. **Proof** — can the team reconstruct what happened and show that the result is trustworthy?

The backend is reasonably good at preventing accidental double voting. It is weak at both containment and proof.

| Capability | Current state | Why it matters |
|---|---|---|
| **Account suspension / ban** | None. `User` has no `status`/ban field; only `role` and `isVoted` influence access. Admins can delete a user, but deletion is destructive and not a suspension workflow. | A suspicious account cannot be frozen while evidence is preserved. Deleting it destroys context and does not solve the underlying incident. |
| **Session / token revocation** | None. JWTs are stateless; there is no `jti` denylist, token version, or force-logout. `authMiddleware` and `adminMiddleware` trust the JWT payload without re-checking the user in MongoDB. | A stolen admin token stays valid for up to 24 hours, even if the admin is deleted or demoted. A stolen voter token stays valid for its 5-minute window. |
| **IP and network control** | One global Redis sliding-window limiter: 100 requests/minute per IP, fail-open on Redis errors. No allowlist, denylist, per-user limit, or stricter vote-endpoint limit. | A distributed script can rotate IPs. Conversely, a whole school NAT can be throttled by one bad actor. There is no way to say “only the voting-room network may submit ballots.” |
| **Vote-specific rate limiting** | `POST /api/v1/vote` uses only the global limiter. `rateLimitMiddleware` is imported in the route file but not applied. | Credential stuffing and repeated vote attempts are limited only by the broad global quota. |
| **Physical-presence check** | None. Username + token is sufficient from anywhere. | A leaked or shared token can be used from outside the school, at any time, by a script. |
| **Operator audit trail** | Audit events are written to rotating files (7-day retention). Most calls omit the IP address even though the interface allows it; there is no user-agent or session field at all. There is no admin-facing search or export. | The team can see that something happened, but not quickly answer “from where, with which session, and what did this actor touch?” |
| **Ballot secrecy in logs** | `voterSaveVote` writes `"${user.name} voted ${osis.name} - ${mpk.name}"` to the persistent file log. | A voter-to-choice record now exists outside the ballot store. That is a privacy problem and a coercion risk; it also makes the log itself sensitive evidence. |
| **Credential storage** | Voter tokens/passwords are stored in plain text, as documented in [Critical Security Notes](#critical-security-notes). | Any database read exposes every credential. If tokens leak, there is no hashing layer to slow down or contain the damage. |
| **Emergency scope** | The only emergency control is the global `isVotingAllowed` toggle. | The team can stop the entire election, but cannot pause one contest, one room, one class, or one suspicious cohort. A single global switch is too blunt and too disruptive. |
| **Admin action controls** | Vote reset is a single admin action with no reason field, no second approver, and no post-close lock. | A compromised or malicious admin can alter turnout with little friction. Audit logging helps after the fact but does not prevent the action. |

Two smaller integrity details are worth fixing while the vote path is open:

- **Vote insert and `isVoted` update are not in one MongoDB transaction.** Redlock and the compound unique index prevent most double-vote scenarios, but a partial failure can leave votes recorded while the user still appears eligible. The next cycle should wrap both writes in a transaction.
- **Vote reset is also non-atomic** (`isVoted` reset and `Vote.deleteMany` are separate operations). A failure between them creates an inconsistent state that is hard to explain during a dispute.

#### What held up well

To be fair to the implementation, several controls are solid and should be kept:

- JWT signatures with an explicit `HS256` whitelist, issuer validation, and a 32-character minimum key check.
- Short-lived voter tokens (5 minutes), which limits the exposure window.
- Redlock plus the compound unique index on `(user, label)`, backed by application-level duplicate checks.
- Helmet, CORS allowlisting, Redis ACL support, CSV injection checks, upload type/extension/size validation, and audit log rotation.
- A real monitoring stack (Prometheus, Grafana, Loki) and a three-layer Docker Compose deployment model.

The problem is not that the engineering is poor. The problem is that the engineering stopped at “the vote endpoint is correct” and did not continue to “the election can be operated and defended under pressure.”

### Reference Design: Rotating Voting-Room Code

A comparable school uses a stronger model:

1. The voter authenticates with **username + personal token**.
2. Before the ballot is accepted, the voter must enter a **code that changes every minute**.
3. That code is displayed **only inside the physical voting room**, by the admin/supervisor.
4. The server accepts the code only for the current (or immediately previous) time window.

The important idea is not “add another password.” It is **binding the digital ballot to physical presence and to a short time window**.

#### How it changes the attack economics

| Attack scenario | With username + token only | With a rotating room code |
|---|---|---|
| A list of voter tokens leaks | A script can vote from anywhere, as fast as the rate limit allows. | The attacker still needs a live code from the room. The tokens alone are not enough. |
| A token is shared with a friend | The friend votes from home. | The friend still needs the current code, which is only visible in the room. |
| Automated voting script | Limited mainly by IP rate limiting. | The script must obtain and submit a rotating code for each voting window. Automation becomes much harder and much more visible. |
| Code is photographed and sent outside | Not applicable. | Possible. A single shared code can be relayed to many people within its 60-second lifetime. |
| Insider collusion | Possible with token sharing. | Still possible, but now requires real-time coordination and leaves a narrower, more auditable window. |

This is a **cost-raiser, not a silver bullet**. It does not stop a determined group from relaying the current code. It does make casual token leaking, bulk scripts, and “vote from home” attacks much less useful. That is exactly the gap this election exposed.

#### What it does not solve

Be explicit about the limits before promising it to OSIS:

- **Code relay / collusion.** A student inside the room can send the code to people outside. Short TTL, room-network restrictions, supervision, and per-user attempt limits reduce this but do not eliminate it.
- **Compromised admin or display.** Whoever controls the display can read the code. Admin account security becomes even more important.
- **Real-time phishing.** An attacker who tricks a voter into submitting both credentials and the current code in real time can still succeed.
- **Availability.** A dead projector, clock skew, or network partition can block legitimate voters. A fallback procedure is mandatory.
- **Accessibility and friction.** Entering a code adds a step and can slow down queues. It must be tested with real users, not assumed.

#### Implementation sketch for this repository

| Piece | Proposal |
|---|---|
| **Code generation** | Store a per-room code in Redis, e.g. `voting:room:{electionId}:{roomId}:code`, rotating every 60 seconds with a 90-second TTL for display continuity. Validate against the current code (optionally allow one grace step for clock skew). Use `crypto.randomInt` for a 6–8 character alphanumeric code, or RFC 6238 TOTP if offline verification is needed. |
| **Code display** | Add an admin-only endpoint such as `GET /api/v1/admin/rooms/:roomId/code` returning `{ code, expiresAt, secondsRemaining }`. The room console shows the code in large type with a countdown. Never expose the code through a public endpoint or Pusher. |
| **Vote submission** | Add `roomCode` to `POST /api/v1/vote`. Validate it inside the existing `voterSaveVote` critical section, before the vote insert. |
| **Binding** | Bind the code to `electionId + roomId`, not globally. Use a separate secret per room so a leak in one room does not compromise every room. |
| **Attempt limits** | Keep a Redis counter per `(user, room)` — for example, 5 failed code attempts in 5 minutes triggers a cooldown and an alert. Do not let code guessing become the new brute-force path. |
| **Audit** | Log code issuance, rotation, and validation outcome with room, timestamp, IP, and user/session ID. Never log the code itself and never log the candidate choice. |
| **Fallback** | Pre-agree a procedure: sealed printed codes per time slot, or a two-person supervisor override with full audit. The fallback must be written down before election day, not invented during an outage. |

A minimal flow:

```text
Admin room console ── GET /admin/rooms/A/code ──► API
API ── generate/rotate every 60s ──► Redis
Projector / room screen ◄── current code + countdown ── Admin console

Voter ── POST /vote { osis, mpk, roomCode } ──► API
API ── validate JWT + room code + room + time window + duplicate ──► Vote
```

Decisions that must be made **with OSIS**, not by the Dev Team alone:

- Is the code shared by everyone in the room, or unique per voter? Shared is simpler; per-voter is stronger but slower to operate.
- One voting room or several? If several, each room needs its own code and its own network policy.
- What is the exact fallback when the display or network fails?
- Who is allowed to see or rotate the code?
- What happens after repeated wrong codes — cooldown, supervisor assistance, or temporary suspension?

### Recommendations

Ordered by what most improves the next election’s ability to survive an incident.

| Priority | Recommendation | Why it matters | Owner |
|---|---|---|---|
| **P0** | **Write and sign an operating agreement / RACI** covering decision rights, a single OSIS liaison, a named incident commander, escalation contacts, change freeze, and sign-off. | This is the root fix. Without it, every technical control is still operated by improvisation. | OSIS + Dev Team |
| **P0** | **Add account suspension and session revocation.** Add a `status` field (`active` or `suspended`) to `User`, a suspend/unsuspend admin endpoint, and a `tokenVersion` or Redis denylist checked by auth middleware. | The team must be able to stop one account immediately without deleting evidence, and invalidate a stolen admin token before it expires. | Dev Team |
| **P0** | **Add network controls:** voting-room IP/CIDR allowlist, abusive-IP denylist, per-user limits, and stricter limits on `/auth/login` and `/vote`. Make the vote-specific limiter fail closed or use a local fallback. | IP-only global limiting is too coarse and fail-open. This is the “limit IP” capability the event lacked. | Dev Team |
| **P0** | **Implement the rotating room code** with an admin display endpoint, attempt limits, and a written fallback. | Highest-leverage defense against leaked-token automation and remote voting. | Dev Team + OSIS |
| **P0** | **Rebuild the audit trail:** include actor, IP, user agent, session/JTI, action, resource, result, and timestamp; remove ballot choices from logs; add an admin-readable search/export view and a retention policy covering the dispute window. | The current logs are developer logs, not election evidence. The team cannot defend what it cannot reconstruct. | Dev Team + OSIS |
| **P0** | **Hash credentials** with Argon2id or bcrypt and rotate all tokens/passwords after the event. | Plain-text storage turns any database leak into an immediate, complete credential leak. Temporary election credentials are still credentials. | Dev Team |
| **P0** | **Run a full dress rehearsal** on the real network and devices, including load, failure, and fallback drills; train OSIS operators; publish a one-page runbook. | Most election-day surprises are operational, not algorithmic. Rehearsal is cheaper than an incident. | OSIS + Dev Team |
| **P1** | Require a reason and a second admin approval for vote resets; disable resets after voting closes. | Reduces the damage a compromised or malicious admin can do. | Dev Team + OSIS |
| **P1** | Add anomaly alerts: login-failure spikes, vote velocity spikes, high code-failure rates, and IP concentration. | Detection is part of defense. Metrics exist; election-specific alerts do not. | Dev Team |
| **P1** | Allow one active session per voter and consider optional device binding. | Makes token sharing less convenient and easier to spot. | Dev Team |
| **P1** | Separate ballot secrecy from identity at the application level; at minimum, stop writing voter + choice to application logs. | A defensible election must protect the voter, not only the count. | Dev Team + OSIS |
| **P2** | Evaluate per-voter rotating codes or challenge-response for high-stakes elections. | Stronger than a shared room code, but operationally heavier. | OSIS + Dev Team |
| **P2** | Commission an external security review and publish a post-election audit summary signed by OSIS and the Dev Team. | Independent review and a public accounting close the loop. | OSIS |

### Incident Response Playbook

The Dev Team needs a pre-agreed sequence, not improvisation. The table below shows what the team should be able to do; the “current” column is the uncomfortable part.

| Scenario | Current response | Required response |
|---|---|---|
| **Leaked token list / mass credential stuffing** | Watch metrics, tighten the global limiter, or toggle voting off. | Enable room-only mode, block non-room CIDRs, suspend affected accounts, revoke sessions, preserve logs, notify OSIS, and publish a short status update. |
| **One account used from many locations** | Investigate logs after the fact; possibly delete the user. | Suspend the account, revoke its sessions, preserve evidence, and let a pre-agreed reviewer decide on a re-vote. |
| **Admin token compromised** | Rotate `JWT_KEY` and restart everything (logs out all users), or wait for the 24-hour expiry. | Revoke only admin sessions via `tokenVersion`/denylist, audit all admin actions, rotate the secret, and hand control to OSIS. |
| **Scripted voting from distributed IPs** | Rely on the per-IP global limiter. | Enforce the room allowlist and rotating code, tighten per-user limits, block abusive CIDRs, and alert on anomalous velocity. |
| **Projector / code display / network failure** | No dedicated procedure. | Switch to sealed fallback codes, pause the affected room, announce the delay, and log every override. |
| **Suspected result manipulation** | Freeze writes with the global toggle and inspect files. | Enter a formal freeze, snapshot the database and logs, require two-person review, and produce an audit summary that can be shown to OSIS and the school. |

The pattern is consistent: **the app can count, but it cannot yet contain or explain.** That is the gap the next cycle must close.

### What Went Well

- **Core vote integrity:** JWT-backed identity, Redlock, application-level duplicate checks, and the compound unique index held the “one voter, one ballot per contest” rule.
- **Deployment and monitoring:** containerization, Prometheus/Grafana/Loki, health checks, Redis ACL, and log rotation gave the project a real operational backbone.
- **Real-time experience:** Pusher-based updates made results feel live without exposing vote data in the socket payload.
- **Documentation depth:** the codebase is unusually well commented; the next step is operator documentation, not more developer comments.
- **The team shipped a working election system under time pressure.** The critique here is about the next level of maturity, not about whether the project was worthwhile.

### Assessment at a Glance

Internal, qualitative assessment — not a formal audit.

| Dimension | Rating | Note |
|---|---|---|
| Core ballot integrity | **Strong** | The duplicate-vote defenses are well designed for a single-event system. |
| Credential security | **Weak** | Plain-text storage, no revocation, and long-lived admin tokens. |
| Abuse containment | **Weak** | No ban, no IP policy, no session kill switch, no vote-specific limit. |
| Operational visibility | **Mixed** | Good technical metrics; no election-operations console or evidence workflow. |
| Incident defensibility | **Weak** | Logs lack context and contain ballot choices; no exportable audit trail. |
| Operator readiness | **Weak** | No signed operating model, runbook, training, or rehearsal. |
| Developer documentation | **Strong** | Extensive comments and API documentation. |
| Operator documentation | **Weak** | README explains how to build the system, not how to run an election with it. |

### Exit Criteria for the Next Cycle

Do not consider the next Pemilos “ready” until all of these are true:

- [ ] A signed OSIS ↔ Dev Team operating agreement exists, with a named incident commander and escalation contacts.
- [ ] Suspend/unsuspend, session revocation, and IP allow/deny controls are implemented and tested.
- [ ] The rotating room code is implemented, piloted, and covered by a written fallback procedure.
- [ ] The audit trail captures IP, user agent, session, action, and result — without ballot choices — and can be exported for a dispute.
- [ ] Credentials are hashed and all event credentials are rotated after the election.
- [ ] Per-endpoint rate limits and anomaly alerts are active for login and voting.
- [ ] A full dress rehearsal has been run on the real network and devices.
- [ ] OSIS operators have been trained and can run the election without a developer at the keyboard.
- [ ] A post-event review is scheduled, with findings assigned to owners and dates.

### Bottom Line

The backend is a credible **voting engine**. It is not yet a fully **defensible election platform**.

The biggest lesson is not “add more features.” It is that an election needs an explicit contract between the people who own the process and the people who own the software: who decides, who operates, who responds, and what evidence is preserved. The rotating voting-room code is the strongest technical addition to make next, because it directly attacks the “leaked token becomes automated votes” scenario. But it will only work if OSIS and the Dev Team agree on the room procedure, the fallback, and the rules for using it before the first voter walks in.

---

## 1. Overview

Pemilos Backend is an electronic voting system designed specifically for school student council elections. The system provides secure, transparent, and real-time voting capabilities for OSIS (Organisasi Siswa Intra Sekolah) and MPK (Majelis Permusyawaratan Kelas) categories, enabling schools to conduct digital elections.

The backend implements multiple security layers to ensure election integrity. JWT-based authentication validates voter identity through NIS (Nomor Induk Siswa) credentials for students, while Redis-based rate limiting prevents brute force attacks. The core anti-double-voting mechanism uses Redlock, a distributed lock implementation that prevents race conditions at the database level, combined with MongoDB constraints and application-level checks for defense in depth.

Real-time results are delivered via Pusher WebSocket, allowing voters and administrators to see live vote counts as ballots are cast. Comprehensive monitoring with Prometheus metrics collection, Grafana dashboards, and Loki log aggregation ensures system observability in production environments. The application is containerized with Docker and orchestrated using a three-layer Docker Compose pattern that separates development and production configurations while maintaining DRY principles.

Target users include everyone who participate in elections, and administrators who manage voter registration, candidate information, and election settings. The system is built with Node.js 20+ and TypeScript, leveraging Express.js for the REST API, Mongoose for MongoDB object-document mapping, and IORedis for Redis client operations.

---

## 2. Architecture

### 2.1 System Architecture

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        Browser[Browser]
    end

    subgraph Backend["API Layer"]
        API[Express API<br/>:5000]
        Auth[JWT Auth]
        RateLimit[Rate Limiter]
    end

    subgraph Data["Data Layer"]
        MongoDB[(MongoDB<br/>:27017)]
        Redis[(Redis<br/>:6379)]
        Pusher[Pusher<br/>WebSocket]
    end

    subgraph Monitoring["Monitoring Stack"]
        Prometheus[Prometheus<br/>:9090]
        Grafana[Grafana<br/>:3000]
        Loki[Loki<br/>:3100]
        Promtail[Promtail]
        NodeExp[Node Exporter<br/>:9100]
        MongoExp[MongoDB Exporter<br/>:9216]
    end

    Client -->|HTTPS| API
    API -->|Query/Update| MongoDB
    API -->|Rate Limit| Redis
    API -->|Real-time Events| Pusher
    API -->|Metrics| Prometheus
    NodeExp -->|System Metrics| Prometheus
    MongoExp -->|DB Metrics| Prometheus
    API -->|Application Logs| Promtail
    Promtail -->|Log Shipping| Loki
    Prometheus -->|Data Source| Grafana
    Loki -->|Data Source| Grafana
```

### 2.2 Docker Multi-Layer Composition Pattern

The project uses a three-layer Docker Compose architecture that follows the DRY (Don't Repeat Yourself) principle:

**Base Layer** (`docker-compose.yml`): Contains shared service definitions including images, ports, networks, and volume configurations. This file defines the complete service stack and should not contain secrets.

**Development Override** (`docker-compose.dev.yml`): Adds development-specific configurations including hot-reload volume mounts, exposed debug ports, and development environment variables. Applied during local development.

**Production Override** (`docker-compose.prod.yml`): Applies production hardening including resource limits, restart policies, production environment variables, and named volumes for persistent data (logs, uploads).

**Why this pattern:**

- **DRY Principle**: Shared configuration lives in base, environment-specific in overrides
- **Security**: No secrets in base layer, injected at runtime via environment files
- **Maintainability**: Change image version once in base, applies to all environments

**Command pattern:**
```bash
# Development
docker compose --env-file .env.dev -f docker-compose.yml -f docker-compose.dev.yml up

# Production
docker compose --env-file .env.prod -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### 2.3 Service Topology

| Service | Image | Internal Port | External Port | Purpose |
|---------|-------|---------------|---------------|---------|
| API | - | 5000 | 5000/8000 | REST API |
| MongoDB | bitnami/mongodb | 27017 | 27017 | Voter/Candidate/Vote data |
| Redis | redis:7-alpine | 6379 | 6379 | Rate limiting + Redlock |
| Prometheus | prom/prometheus | 9090 | 9090 | Metrics collection |
| Grafana | grafana/grafana-oss | 3000 | 3000 | Visualization dashboards |
| Loki | grafana/loki:3.4.1 | 3100 | 3100 | Log aggregation |
| Promtail | grafana/promtail:3.4.1 | - | - | Log shipper |
| Node Exporter | prom/node-exporter | 9100 | 9100 | System metrics |
| MongoDB Exporter | percona/mongodb_exporter:0.40.0 | 9216 | 9216 | MongoDB metrics |

**Network**: All services communicate on `pemilos_network` (bridge driver)

### 2.4 Application Flow (Complete Voting Cycle)

```mermaid
sequenceDiagram
    participant Admin
    participant Voter
    participant API
    participant Redis
    participant MongoDB
    participant Pusher

    Note over Admin,Voter: ADMIN SETUP PHASE

    Admin->>API: POST /api/v1/auth/login
    API->>Redis: Validate credentials
    API->>MongoDB: Fetch user
    API-->>Admin: JWT issued (long-lived)

    Admin->>API: POST /api/v1/admin/voter (CSV upload)
    API->>MongoDB: Batch insert voters

    Admin->>API: POST /api/v1/admin/candidate
    API->>MongoDB: Create candidates (OSIS/MPK)

    Admin->>API: POST /api/v1/admin/setting
    API->>Redis: Set "isVotingAllowed" = true

    Note over Admin,Voter: VOTER FLOW

    Voter->>API: POST /api/v1/auth/login (NIS + password)
    API->>MongoDB: Validate credentials
    API-->>Voter: JWT issued (5min expiry)

    Voter->>API: GET /api/v1/candidate
    API->>MongoDB: Fetch candidates by label
    API-->>Voter: Candidate list (OSIS/MPK)

    Voter->>API: POST /api/v1/vote (candidate IDs)
    API->>API: authMiddleware validates JWT
    API->>API: validateDTO checks ObjectID format

    API->>Redis: Redlock.acquire (30s timeout)
    Redis-->>API: Lock acquired

    API->>Redis: Check "isVotingAllowed" flag
    API->>MongoDB: Check User.isVoted flag
    API->>MongoDB: Query Vote collection (duplicate check)

    API->>MongoDB: Insert Vote (OSIS)
    API->>MongoDB: Insert Vote (MPK)
    API->>MongoDB: Update User.isVoted = true

    API->>Pusher: Trigger debounced event (live results)
    API->>Redis: Redlock.release
    API-->>Voter: Success (vote confirmation)

    Voter->>Pusher: Subscribe (real-time updates)
    Pusher-->>Voter: Live vote counts
```

**Security Layers:**

- **Rate Limiting**: Redis sliding window prevents brute force attacks
- **JWT Validation**: Ensures only authenticated users can vote
- **Redlock**: Distributed lock prevents race condition double-voting
- **Database Constraints**: MongoDB unique indexes on Vote collection
- **Application-Level**: User.isVoted flag as first-pass duplicate check

---

## 3. Tech Stack

### 3.1 Core Framework

- **Node.js 20+** - JavaScript runtime
- **TypeScript** - Static typing for defensive programming
- **Express 5.x** - Web framework

### 3.2 Database & Caching

- **MongoDB** - Primary data store (voter/candidate/vote data)
- **Mongoose** - ODM for MongoDB
- **Redis 7** - Rate limiting and caching
- **Redlock 5.0.0-beta.2** - Distributed locking for anti-double-voting

### 3.3 Real-time & External Services

- **Pusher** - WebSocket for real-time vote updates
- **csv-parser** - Voter CSV import parsing

### 3.4 Security

- **JWT** - Authentication tokens
- **Helmet** - HTTP security headers
- **CORS** - Cross-origin resource sharing

### 3.5 Logging & Monitoring

- **Winston 3.17.0** - Application logging (logs stored in `/src/logs`)
- **Prometheus** - Metrics collection
- **Grafana** - Visualization dashboards
- **Loki 3.4.1** - Log aggregation
- **Promtail 3.4.1** - Log shipping

### 3.6 Database Monitoring

- **Percona MongoDB Exporter 0.40.0** - MongoDB metrics
- **Prometheus Node Exporter** - System metrics

### 3.7 Development Tools

- **nodemon 3.1.10** - Hot reload during development
- **ts-node 10.9.2** - TypeScript execution
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration

---

## 4. Project Structure

```
pemilos-backend/
├── backend/
│   ├── src/
│   │   ├── configs/          # Service clients (db, redis, pusher, redlock)
│   │   ├── controllers/      # HTTP handlers (auth, voter, candidate, user, setting)
│   │   ├── dtos/             # Joi validation schemas (auth, vote, user, candidate)
│   │   ├── exceptions/       # Error handling (custom errors, global handler)
│   │   ├── middlewares/      # Express middleware (auth, rate-limit, validate, admin, async-handler)
│   │   ├── models/           # Mongoose schemas (User, Vote, Candidate)
│   │   ├── routes/           # Route definitions (v1, auth, vote, candidate, admin, health)
│   │   ├── services/         # Business logic (auth, voter, candidate, user, setting)
│   │   ├── utils/            # Utilities (jwt, logger, rbac, audit, transaction, server, variables)
│   │   └── index.ts          # Application entry point
│   ├── Dockerfile.dev        # Development multi-stage build
│   ├── Dockerfile.prod       # Production optimized build
│   ├── package.json          # Dependencies and scripts
│   └── tsconfig.json         # TypeScript compiler config
├── config/
│   ├── grafana/              # Grafana provisioning (datasources, dashboards)
│   ├── prometheus/           # Prometheus scrape config
│   ├── loki/                 # Loki configuration
│   ├── promtail/             # Promtail log shipping config
│   ├── mongo/                # MongoDB init scripts
│   └── nginx/                # Nginx reverse proxy configs (optional)
├── docker-compose.yml        # Base service definitions
├── docker-compose.dev.yml    # Development overrides
├── docker-compose.prod.yml   # Production overrides
├── Makefile                  # Automation commands (dev-up, prod-up, backup, logs, etc.)
├── .env.example              # Environment template
├── .env.dev                  # Development environment
├── .env.prod                 # Production environment
└── README.md                 # This file
```

### 4.1 Key Directories Explained

| Directory | Purpose |
|-----------|---------|
| `configs/` | Service client initialization using singleton patterns for Redis, MongoDB, Pusher, and Redlock |
| `controllers/` | Thin layer that parses requests, calls services, and formats responses |
| `services/` | Thick layer containing business logic, database transactions, and Redlock locking |
| `middlewares/` | Cross-cutting concerns: authentication, rate limiting, validation, error handling |
| `models/` | Mongoose schemas with inline documentation on indexes and relationships |
| `dtos/` | Joi schemas for request/response validation with type-safe TypeScript inference |
| `utils/` | Pure functions for shared utilities (JWT, logger, RBAC, transaction helpers) |

---

## 5. Prerequisites

Before running Pemilos Backend, ensure you have the following installed:

| Requirement | Version | Purpose |
|-------------|---------|---------|
| **Docker** | 20.10+ | Container runtime |
| **Docker Compose** | 2.0+ | Multi-container orchestration |
| **Node.js** | 20+ | Local development (optional) |
| **Make** | 3.81+ | Build automation |

**Optional for local development without Docker:**
- MongoDB 6.0+
- Redis 7+

---

## 6. Getting Started

### 6.1 Environment Setup

1. **Clone the repository:**
```bash
git clone https://github.com/algazza/pemilos-backend.git
cd pemilos-backend
```

2. **Copy environment template:**
```bash
cp .env.example .env.dev
```

3. **Configure environment variables** in `.env.dev`:

```bash
# Server Configuration
APP_PORT=8000
APP_PORT_EXTERNAL=5000
NODE_ENV=development

# JWT Secret (REQUIRED - min 32 characters)
# Generate with: openssl rand -base64 32
JWT_KEY=your-jwt-key-min-32-characters-long

# CORS: Comma-separated list of allowed origins
ALLOWED_ORIGINS=http://localhost:5174

# Rate Limiting
WINDOW_SIZE_IN_SECONDS=60
MAX_REQUESTS=100

# Redis Configuration
REDIS_USERNAME=
REDIS_PASSWORD=
REDIS_PORT=6379
REDIS_HOST=redis

# MongoDB Configuration
MONGODB_ROOT_USER=admin
MONGODB_ROOT_PASSWORD=your-mongodb-password
MONGODB_HOST=mongo_db
MONGODB_PORT=27017
MONGODB_DATABASE=pemilom

# Pusher Configuration (get from https://pusher.com)
PUSHER_APPID=your-pusher-app-id
PUSHER_KEY=your-pusher-key
PUSHER_SECRET=your-pusher-secret
PUSHER_CLUSTER=ap1
```

### 6.2 First Run

Start the development environment:

```bash
make dev-up
```

This command starts all services:
- API at http://localhost:5000
- MongoDB at localhost:27017
- Redis at localhost:6379
- Grafana at http://localhost:3000
- Loki at http://localhost:3100
- Prometheus at http://localhost:9090

---

## 7. Development

### 7.1 Starting Development Environment

```bash
# Start all services with rebuild
make dev-up BUILD=1

# Start without rebuild (faster)
make dev-up

# View logs
make dev-logs

# Stop and remove containers
make dev-down

# Rebuild everything from scratch
make dev-rebuild
```

**Useful flags:**
```bash
make dev-up BUILD=1    # Build images before starting
make dev-logs TAIL=100 # Show last 100 lines
make dev-logs TIMESTAMPS=1  # Show timestamps
```

### 7.2 Running Without Docker

For local development without Docker:

```bash
# Install dependencies
cd backend
npm install

# Run TypeScript compiler
npm run build

# Start the server
npm start
# OR for development with hot-reload
npm run dev
```

**Note:** When running without Docker, ensure MongoDB and Redis are running locally and accessible.

---

## 8. Production Deployment

### 8.1 Pre-Production Checklist

Before deploying to production, ensure:

1. **Environment variables configured:**
   - [ ] `JWT_KEY` is at least 32 characters
   - [ ] `NODE_ENV=production`
   - [ ] `ALLOWED_ORIGINS` set to production domain(s)
   - [ ] Strong passwords for MongoDB and Redis
   - [ ] Pusher credentials configured

2. **Security considerations:**
   - [ ] SSL/TLS certificates obtained
   - [ ] Firewall rules configured
   - [ ] Backup strategy in place
   - [ ] Monitoring alerts configured

3. **Generate production JWT key:**
```bash
openssl rand -base64 32
```

### 8.2 Deploying to Production

1. **Create production environment file:**
```bash
cp .env.example .env.prod
# Edit .env.prod with production values
```

2. **Start production environment:**
```bash
make prod-up BUILD=1
```

3. **Verify health:**
```bash
make prod-health
```

### 8.3 Production Considerations

#### Server Specifications (Production Environment)

Current production server configuration:
- **RAM:** 7.76GB total (6.76GB available)
- **CPU:** 2 cores
- **Disk:** 336GB (266GB available)

#### Resource Allocation (Optimized for 2-Core / 8GB RAM Server)

Production deployment uses optimized resource allocation to maximize performance on limited hardware:

| Service | CPU Limit | CPU Reserved | RAM Limit | RAM Reserved | Purpose |
|---------|-----------|--------------|-----------|--------------|---------|
| **app** | 1.5 cores | 1 core | 3GB | 2GB | Node.js backend (primary service) |
| **mongo_db** | 1 core | 0.5 core | 2GB | 1GB | Database with WiredTiger cache |
| **redis** | 0.5 core | 0.2 core | 768MB | 256MB | Cache + rate limiting (512MB maxmemory) |
| **prometheus** | 0.5 core | 0.2 core | 1GB | 256MB | Metrics storage (7-day retention) |
| **grafana** | 0.3 core | 0.1 core | 512MB | 128MB | Dashboard UI |
| **loki** | 0.3 core | 0.1 core | 512MB | 128MB | Log aggregation |
| **mongodb_exporter** | 0.5 core | 0.1 core | 128MB | 32MB | MongoDB metrics |
| **node_exporter** | 0.5 core | 0.1 core | 64MB | 16MB | System metrics |
| **promtail** | 0.5 core | 0.1 core | 128MB | 32MB | Log shipping |

**Total Allocation:**
- **CPU:** ~5.6 cores total (oversubscribed on 2-core system - Docker will share dynamically)
- **RAM:** ~8.1GB limits (slightly oversubscribed, ~4GB reserved fits in 6.76GB available)
- **Strategy:** Prioritize app (3GB) + mongo_db (2GB), monitoring services use leftover resources

**Why Oversubscription Works:**
- Not all services use max resources simultaneously
- Limits prevent any single service from monopolizing
- Reservations guarantee minimum for critical services (app: 2GB, mongo: 1GB)
- Monitoring services are low-priority and opportunistic
- Election day is single-day event with predictable traffic patterns

#### Redis Configuration

Production Redis uses aggressive caching with LRU eviction:

```bash
# Applied automatically in docker-compose.prod.yml
--maxmemory 512mb              # 512MB data limit (doubled from dev)
--maxmemory-policy allkeys-lru # Evict least recently used keys when full
```

**Benefits:**
- Maximizes cache hit rate for vote data and rate limiting
- Automatic eviction prevents OOM
- 512MB sufficient for ~2M voter sessions + rate limit counters

#### MongoDB WiredTiger Cache

MongoDB automatically uses ~50% of available RAM (after container limit):
- Container limit: 2GB
- WiredTiger cache: ~1GB (automatically configured)
- Sufficient for school election database (voters + candidates + votes)

#### Monitoring Access

Production monitoring dashboards are exposed but should be protected:

```bash
# Option 1: SSH tunnel (recommended)
ssh -L 3000:localhost:3000 user@production-server
ssh -L 9090:localhost:9090 user@production-server

# Then open locally:
http://localhost:3000  # Grafana
http://localhost:9090  # Prometheus

# Option 2: Cloudflare Access or VPN (more secure)
# Configure Cloudflare Access rules for admin@yourdomain.com
```

**Security Warning:** Do NOT expose Grafana/Prometheus ports publicly without authentication.

#### Scaling Recommendations

For high-traffic elections (>1000 concurrent voters):

**Current Setup (2 cores / 8GB RAM):**
- Handles ~500 concurrent voters comfortably
- Single-day election event (no 24/7 load)

**If scaling needed:**
1. **Upgrade to 4 cores / 16GB RAM:**
   - Increase app CPU to 3 cores, RAM to 6GB
   - Increase MongoDB CPU to 2 cores, RAM to 4GB
   - Handles ~2000 concurrent voters

2. **Horizontal Scaling (beyond 2000 voters):**
   - Multiple app instances behind load balancer
   - External Redis (AWS ElastiCache, Redis Cloud)
   - MongoDB replica set

#### Performance Optimization

**Redis Optimization:**
```bash
# Check current memory usage
docker exec pemilos-backend-redis-1 redis-cli INFO memory

# Check hit rate (should be >80%)
docker exec pemilos-backend-redis-1 redis-cli INFO stats | grep keyspace
```

**MongoDB Optimization:**
```bash
# Check cache hit rate
docker exec pemilos-backend-mongo_db-1 mongosh -u admin -p --eval "db.serverStatus().wiredTiger.cache"

# Enable slow query logging (>100ms)
docker exec -it pemilos-backend-mongo_db-1 mongosh -u admin -p
> use pemilom
> db.setProfilingLevel(1, { slowms: 100 })
```

**Application Monitoring:**
```bash
# Check request rate
curl -s http://localhost:9090/api/v1/query?query=rate\(http_requests_total\[1m\]\) | jq

# Check error rate
curl -s http://localhost:9090/api/v1/query?query=rate\(http_requests_total\{status_code=~\"5..\"\}\[1m\]\) | jq
```

---

## 9. Monitoring & Observability

### 9.1 Prometheus Metrics

Prometheus runs on port 9090 and collects:
- Application metrics (request rate, response time)
- Node Exporter (CPU, memory, disk, network)
- MongoDB Exporter (database metrics)

**Scrape Configuration:**
| Job | Target | Interval | Purpose |
|-----|--------|----------|---------|
| prometheus | localhost:9090 | 30s | Self-monitoring |
| node | node-exporter:9100 | 30s | System metrics |
| mongodb | mongo-exporter:9216 | 30s | Database metrics |
| app | app:8000/metrics | **10s** | Application metrics |

**Data Retention:** 7 days

**Access:** http://localhost:9090

**Example PromQL Queries:**

```promql
# Request rate (requests per second)
rate(http_requests_total[5m])

# Vote rate (votes per minute)
rate(votes_submitted_total[1m]) * 60

# Error rate (percentage)
rate(http_requests_total{status_code=~"5.."}[5m]) / rate(http_requests_total[5m]) * 100

# P95 latency (seconds)
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
```

### 9.2 Grafana Dashboards

Grafana runs on port 3000 with a comprehensive election monitoring dashboard.

**Dashboard:** Pemilom Election Monitoring (UID: `pemilom`)

#### Dashboard Overview

The unified dashboard provides real-time monitoring with **25 visualization panels** organized across 5 collapsible sections:

**1. Election Overview** (Always Expanded - 6 Panels)
- Total Votes, OSIS Votes, MPK Votes
- Active Users, Votes/Minute, Error Rate
- Critical at-a-glance metrics with color-coded thresholds

**2. Application Performance** (Expanded - 5 Panels)
- Request Rate (Top 10 Endpoints) - Timeseries
- Request Latency (P50/P95/P99) - Multi-percentile tracking
- Status Code Distribution - Pie chart
- Top 5 Endpoints - Table
- Slow Requests (>1s) - Counter

**3. Database & Cache** (Collapsed - 6 Panels)
- MongoDB: Ops/s, Connection Pool %, Query Latency, Uptime
- Redis: Ops/s (Top 10), Memory Usage %

**4. System Resources** (Collapsed - 4 Panels)
- CPU Usage (stacked by mode)
- Memory Usage (used, cached, swap)
- Network Traffic (Rx/Tx)
- Disk Space Usage

**5. Service Health & Logs** (Collapsed - 4 Panels)
- App Uptime, MongoDB Status
- Error Logs (Last 20) via Loki
- Application Logs (Last 50) via Loki

#### Dashboard Configuration

- **Refresh Rate:** 10 seconds (adjustable: 5s/10s/30s/1m/5m)
- **Time Range:** Last 1 hour (default, configurable)
- **Panel Types:** 10 stat, 9 timeseries, 2 gauge, 2 logs, 1 pie chart, 1 table

#### Election Day Monitoring Workflow

**Morning Setup (30 minutes before voting):**
1. Open dashboard and verify all services show "UP"
2. Check system resources have adequate headroom (CPU <70%, Memory <80%)
3. Confirm error rate is near-zero
4. Set time range to "Last 15 minutes" for real-time focus

**During Voting (Every 5-10 Minutes):**
1. **Quick Check:** Total votes increasing? Error rate <1%? Active users within capacity?
2. **Deep Check:** Expand collapsed rows to verify CPU, memory, database health
3. **On Alert:** Investigate red indicators, check logs, correlate metrics

#### Troubleshooting Dashboard

**Panels show "No Data":**
- Check datasource: Configuration → Data Sources → Prometheus → Test
- Verify metrics exist: `curl http://localhost:5000/metrics | grep http_requests_total`

**Loki logs empty:**
- Check Promtail: `docker logs pemilos-backend-promtail-1`
- Fix volume path if needed in docker-compose.yml

**Dashboard slow/high query load:**
- Increase refresh rate from 10s to 30s
- Collapse unused rows
- Reduce time range from 1h to 15m

### 9.3 Loki Log Aggregation

Loki runs on port 3100 and aggregates logs from:
- Application logs (Winston)
- Container logs (Promtail)

**Access:** http://localhost:3100

**Example LogQL Queries:**

```logql
# Get all application logs with ERROR level
{job="pemilom"} |= "ERROR"

# Filter by specific error message
{job="pemilom"} |= "vote failed"

# Get logs from the last hour
{job="pemilom"} | json | level="error"
```

### 9.4 Winston Application Logs

Application logs are stored in `/src/logs` with the following configuration:

| Setting | Value |
|---------|-------|
| **Rotation Pattern** | Hourly (YYYY-MM-DD-HH) |
| **Max File Size** | 20MB per file |
| **Retention** | 7 days |
| **Compression** | .gz (after rotation) |

**File Naming Convention:**
```
app-2026-09-18-08.log      # Current hour (uncompressed)
app-2026-09-18-07.log.gz   # Previous hours (compressed)
app-2026-09-18-06.log.gz
...
```

**Log Levels:** error, warn, info, debug

### 9.5 Service Health Checks

```bash
# Check all services
make prod-ps

# Check API health
curl http://localhost:5000/health

# View container resource usage
make prod-stats

# View running processes
make prod-top
```

---

## 10. API Documentation

### 10.1 Authentication

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/v1/auth/login` | Login with credentials | No |
| GET | `/api/v1/auth/me` | Get current user | Yes |

**Login Request:**
```bash
curl -X POST http://localhost:5000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "your-password"}'
```

**Response:**
```json
{
  "status": "success",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "...",
      "username": "admin",
      "role": "admin"
    }
  }
}
```

### 10.2 Voters (Admin)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/v1/admin/upload/csv` | Bulk upload voters from CSV | Admin |
| POST | `/api/v1/admin/upload/csv/token` | Export tokenized voters | Admin |
| GET | `/api/v1/admin/count` | Get voter count | Admin |

**CSV Format:**
```csv
nis,name,class,password
1234567890,John Doe,XIPA1,password123
```

### 10.3 Candidates

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/v1/candidate` | List all candidates | Yes |
| POST | `/api/v1/admin/candidate` | Create candidate | Admin |
| DELETE | `/api/v1/admin/candidate/:id` | Delete candidate | Admin |

### 10.4 Voting

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/v1/vote` | Cast vote | Yes |
| GET | `/api/v1/admin/vote/status` | Check voting status | No |
| PUT | `/api/v1/admin/vote/status` | Toggle voting on/off | Admin |
| PUT | `/api/v1/admin/reset` | Reset all votes | Admin |

**Cast Vote Request:**
```bash
curl -X POST http://localhost:5000/api/v1/vote \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"osis": "60d5ec49f1b2c72b8c8e4f1a", "mpk": "60d5ec49f1b2c72b8c8e4f1b"}'
```

**Note:** Candidate IDs must be valid MongoDB ObjectIDs (24-character hex strings).

### 10.5 Settings (Admin)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/v1/admin/live/count` | Get live vote count | Admin |

### 10.6 Users (Admin)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/v1/admin/user` | Create user | Admin |
| GET | `/api/v1/admin/user` | List users | Admin |
| GET | `/api/v1/admin/user/:id` | Get user by ID | Admin |
| DELETE | `/api/v1/admin/user/:id` | Delete user | Admin |

### 10.7 Metrics Endpoint

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/metrics` | Prometheus metrics | **No** |

**Example Request:**
```bash
curl http://localhost:5000/metrics
```

**Response (Prometheus format):**
```
# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="POST",status_code="200",endpoint="/api/v1/vote"} 142

# HELP http_request_duration_seconds HTTP request duration
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.1"} 89
http_request_duration_seconds_bucket{le="0.5"} 134

# HELP votes_submitted_total Total votes submitted
# TYPE votes_submitted_total counter
votes_submitted_total 71
```

---

## 11. Documentation & References

| Document | Location | Description |
|----------|----------|-------------|
| **Postman Collection** | `docs/API/Pemilos-Backend.postman_collection.json` | Complete API collection with examples |
| **Environment (Dev)** | `docs/API/Pemilos-Backend.postman_environment.dev.json` | Postman dev environment |
| **Environment (Prod)** | `docs/API/Pemilos-Backend.postman_environment.prod.json` | Postman prod environment |
| **Sample Voters** | `docs/voters.csv` | Sample voter data |
| **Sample Voters (with tokens)** | `docs/dummy_voters_with_tokens.csv` | Pre-generated voter tokens |
| **Nginx Setup** | `config/nginx/HOWTO.md` | Reverse proxy configuration |
| **MongoDB Init** | `config/mongo/init.js.example` | Database initialization script |

**Postman Import:**
1. Open Postman
2. Go to File > Import
3. Select `docs/API/Pemilos-Backend.postman_collection.json`
4. Select appropriate environment file

### 11.6 Available Application Metrics

The application exposes the following Prometheus metrics:

| Metric | Type | Description |
|--------|------|-------------|
| `http_requests_total` | Counter | Total HTTP requests by method, status, endpoint |
| `http_request_duration_seconds` | Histogram | HTTP request duration in seconds |
| `votes_submitted_total` | Counter | Total votes submitted |
| `authenticated_users_active` | Gauge | Number of currently authenticated users |
| `mongo_operations_total` | Counter | MongoDB operations by type (insert, update, query, delete) |
| `redis_operations_total` | Counter | Redis operations by type (get, set, del) |

**Example PromQL Queries:**

```promql
# Request rate by endpoint
rate(http_requests_total[5m])

# Error rate by status code
rate(http_requests_total{status_code=~"5.."}[5m]) / rate(http_requests_total[5m]) * 100

# P95 latency
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

# Votes per minute
rate(votes_submitted_total[1m]) * 60

# Active MongoDB query operations
mongo_operations_total{operation="query"}

# Redis hit rate
rate(redis_operations_total{operation="get"}[5m])
```

---

## 12. Security Considerations

> For the post-event assessment of operational gaps and prioritized fixes, see [Evaluation & Post-Mortem](#evaluation--post-mortem).

### 12.1 Security Features Implemented

The system implements multiple layers of security:

| Layer | Implementation |
|-------|----------------|
| **Authentication** | JWT with HS256 signature verification |
| **Authorization** | Role-based access control (admin/voter) |
| **Rate Limiting** | Redis-based sliding window (100 req/min) |
| **Distributed Lock** | Redlock (30s timeout) prevents double-voting |
| **Input Validation** | Joi DTO schemas with sanitization |
| **Security Headers** | Helmet with CSP, HSTS, XSS protection |
| **CORS** | Whitelist-based origin validation |
| **Database Constraints** | Unique indexes prevent duplicate votes |

### 12.2 Critical Security Notes

- **Password Storage**: All passwords are stored without hashing

### 12.9 Redis ACL Security

The system uses Redis ACL (Access Control List) to restrict commands available to the application.

**redis.conf Configuration:**

```redis
# Define admin user with full access
user admin on >adminpassword ~* +@all

# Define app user with restricted access
user appuser on >apppassword ~* +@read +@write +@list +@set +@sortedset +@hash +@string +@bitmap +@hyperloglog +@stream -@dangerous

# Denied commands for appuser
acl deny command FLUSHALL, FLUSHDB, CONFIG, SCRIPT, SHUTDOWN, DEBUG, BGSAVE, BGREWRITEAOF, SAVE, LASTSAVE, MONITOR, SLAVEOF, REPLICAOF, SHOW, MEMORY, FAILOVER
```

**User Roles:**

| User | Permissions | Denied Commands |
|------|-------------|-----------------|
| `admin` | Full access (+@all) | None |
| `appuser` | Read/Write only | FLUSHALL, FLUSHDB, CONFIG, SCRIPT, SHUTDOWN, DEBUG, BGSAVE, BGREWRITEAOF, SAVE, LASTSAVE, MONITOR, SLAVEOF, REPLICAOF, SHOW, MEMORY, FAILOVER |

**Setup Instructions:**

1. Enable ACL in redis.conf:
```redis
aclfile /usr/local/etc/redis-users.acl
```

2. Create the ACL file with the user definitions above

3. Restart Redis to load the ACL rules

4. Configure environment variables:
```bash
REDIS_USERNAME=appuser
REDIS_PASSWORD=apppassword
```

**Testing Commands:**

```bash
# Test connection with appuser
redis-cli -u redis://appuser:apppassword@localhost:6379 PING

# Verify denied commands
redis-cli -u redis://appuser:apppassword@localhost:6379 FLUSHALL
# Should return: (error) NOPERM this user has no permissions to run the 'flushall' command

# Verify allowed operations work
redis-cli -u redis://appuser:apppassword@localhost:6379 SET testkey testvalue
# Should return: OK
```

---

## 13. Troubleshooting

### 13.1 Common Issues

| Issue | Solution |
|-------|----------|
| **Server won't start** | Check that JWT_KEY is at least 32 characters |
| **MongoDB connection failed** | Ensure container is healthy: `docker ps` |
| **Rate limiting triggered** | Wait 60 seconds or adjust MAX_REQUESTS |
| **CORS errors** | Add your origin to ALLOWED_ORIGINS |
| **Double voting occurred** | Check MongoDB for duplicate vote records |

### 13.2 Health Check Commands

```bash
# Check all container status
make dev-ps

# Check API response
curl http://localhost:5000/health

# View recent logs
make dev-logs TAIL=50

# Check resource usage
make dev-stats
```

**Debug inside container:**
```bash
make dev-exec SERVICE=app CMD=sh
```

---

## 14. Makefile Commands Reference

### 14.1 Development Commands

| Command | Description |
|---------|-------------|
| `make dev-up` | Start development environment |
| `make dev-down` | Stop and remove containers |
| `make dev-stop` | Stop containers (preserve state) |
| `make dev-start` | Start stopped containers |
| `make dev-restart` | Restart services |
| `make dev-pause` | Pause containers |
| `make dev-unpause` | Resume containers |
| `make dev-build` | Build images |
| `make dev-rebuild` | Rebuild from scratch |
| `make dev-pull` | Pull latest images |
| `make dev-logs` | Show logs |
| `make dev-ps` | Show containers |
| `make dev-stats` | Show resource usage |
| `make dev-top` | Show running processes |
| `make dev-exec` | Execute command in container |

### 14.2 Production Commands

| Command | Description |
|---------|-------------|
| `make prod-up` | Start production environment |
| `make prod-down` | Stop and remove containers |
| `make prod-stop` | Stop containers |
| `make prod-start` | Start stopped containers |
| `make prod-restart` | Restart services |
| `make prod-build` | Build production images |
| `make prod-rebuild` | Rebuild production environment |
| `make prod-pull` | Pull latest images |
| `make prod-logs` | Show production logs |
| `make prod-ps` | Show production containers |
| `make prod-stats` | Show resource usage |
| `make prod-backup` | Backup MongoDB |
| `make prod-health` | Check service health |

### 14.3 General Commands

| Command | Description |
|---------|-------------|
| `make prune` | Remove dangling Docker images |
| `make clean` | Remove all dangling images |
| `make help` | Show all available commands |

### 14.4 Flag Examples

```bash
make dev-up BUILD=1              # Build before starting
make dev-up WAIT=1               # Wait for healthy services
make dev-logs TAIL=100           # Show last 100 lines
make dev-logs SINCE=10m          # Show logs from last 10 minutes
make dev-logs TIMESTAMPS=1       # Show timestamps
make dev-build CACHE=0           # Build without cache
make dev-down VOLUMES=1          # Remove volumes too
make dev-ps ALL=1                # Show all containers
make dev-ps STATUS=running       # Filter by status
make dev-exec SERVICE=app CMD=sh # Shell into app
```

---

## 15. Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

#### Added

- **Monitoring & Observability**
  - Prometheus metrics middleware with 6 custom metrics (HTTP requests, duration, vote operations, voter lookups, auth attempts, errors)
  - Grafana application dashboard with 10 monitoring panels optimized for election day
  - Winston daily log rotation (hourly, 20MB max, 7-day retention, gzip compression)
  - Promtail integration for shipping logs to Loki with `job="pemilom"` label
  - `/metrics` endpoint for Prometheus scraping
  - Health check endpoints: `/health` (root) and `/api/v1/health`

- **Security Enhancements**
  - Redis ACL configuration with role-based access (`appuser` with restricted commands, `admin` with full access)
  - `REDIS_USERNAME` and `REDIS_PASSWORD` environment variables for authenticated connections
  - Default Redis user disabled for security
  - Runtime validation for required credentials (Pusher, Redis username)

- **Documentation**
  - Comprehensive monitoring section in README (Prometheus, Grafana, Loki)
  - Redis ACL setup and testing instructions
  - Postman collection updated with `/metrics` endpoint in "Monitoring" folder
  - Service health check documentation

#### Changed

- **Infrastructure Configuration**
  - Prometheus retention reduced to 7 days (optimized for small production environment)
  - Prometheus scrape interval set to 10 seconds for real-time election monitoring
  - Grafana dashboard refresh rate set to 5 seconds for active monitoring
  - Docker Compose: Added Grafana dashboard provisioning with `app-dashboard.json` as default

- **Logging Improvements**
  - Replaced basic Winston file transport with `winston-daily-rotate-file`
  - Log files now rotate hourly with automatic compression and cleanup
  - Structured logging format for better Loki parsing
  - Removed console.log statements from production code (voter.service.ts, voter.controller.ts)

- **Dependencies**
  - Added `prom-client@15.1.3` for Prometheus metrics
  - Added `winston-daily-rotate-file@5.0.0` for log rotation

#### Removed

- Nginx reverse proxy configuration (using Cloudflare for SSL/proxy instead)
  - Deleted `config/nginx/nginx.conf`
  - Deleted `config/nginx/app.conf`
  - Deleted `config/nginx/grafana.conf`
  - Deleted `config/nginx/HOWTO.md`

#### Fixed

---

### Previous Changes

#### Added (Historical)

- Postman collection and environment files for API testing
- Sample voter CSV files
- MongoDB exporter integration for database metrics
- Node Exporter for system-level metrics
- Grafana dashboards for visualization
- Loki and Promtail for log aggregation
- Redlock distributed locking for anti-double-voting mechanism

#### Changed (Historical)

- API field name consistency: `class` instead of `kelas` across all user endpoints
- JWT signature verification: Replaced `jwt.decode()` with `jwt.verify()` for proper cryptographic validation
- Rate limiting: Implemented Redis Lua script for atomic operations
- File upload security: Added MIME type and extension validation with path traversal protection
- CORS configuration: Changed from permissive to whitelist-based origin validation

#### Fixed (Historical)

- JWT signature verification bypass vulnerability
- Race condition in voting logic with Redlock
- NoSQL injection via regex sanitization
- Unrestricted file upload vulnerabilities
- Path traversal in file upload handling
- Admin routes unprotected by authentication
- Weak password generation using Math.random()
- Missing security headers (Helmet)
- CSV injection prevention
- IP spoofing in rate limiting (Cloudflare CF-Connecting-IP trust)
- Input validation field name mismatch (class/kelas)