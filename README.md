# WhatsApp AI Scheduling Assistant

**English** | [Português](README.pt-BR.md) | [Español](README.es.md)

AI assistant that serves a barbershop's customers on WhatsApp, by text and voice, and books, lists and cancels appointments directly in the shop's scheduling system.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

> **Note:** the source code is private because this project was built for a client. This repository contains technical documentation only. A live demo is available on request: see [Author and contact](#author-and-contact).

---

## Problem and result

Customer service depended on manual replies on WhatsApp. Messages sent outside business hours or during appointments could go unanswered.

The assistant now answers **24/7** and covers the full cycle: questions, availability lookup, booking, listing and cancellation. In the first quarter of operation, the solution **contributed to a 30% increase in the client's revenue**.

It has been in production with a pilot client since 2026 and is being evolved into a multi-client product (see [Roadmap](#roadmap)).

## Features

- **Text and voice:** voice messages are transcribed and handled as text.
- **Services and prices:** catalog read from the scheduling system.
- **Availability lookup:** by date, service and time of day (morning, afternoon or evening).
- **Booking, listing and cancellation:** done directly in the scheduling system, with no manual step.
- **Name change and shop information:** the customer can fix their name; address and other details come from the system.
- **Guided registration:** new customers are registered on first contact; existing customers are recognized by phone, with no questions.
- **Web admin panel:** login, WhatsApp connection by QR code, editing of the assistant's business rules and an operational event feed.
- **Human handoff:** the assistant pauses itself when a staff member replies in the conversation.
- **Message batching:** consecutive messages from the same customer get a single answer.

## Architecture

The code is organized as a **modular, domain-based architecture, with module boundaries enforced by tests**. Each folder owns one concern: `whatsapp/` (connection, intake, batching, handoff, onboarding), `ai/` (prompt, tool loop, history, guardrail), a scheduling-system gateway (HTTP client, rate limit, catalog, availability, appointments), `panel/` (admin web app), `db/` (SQLite connection and idempotent migrations) and `utils/` (pure helpers).

Dependencies flow one way: `db/` and `utils/` import nothing from the domain folders, the gateway does not know WhatsApp or the AI, and the panel receives the WhatsApp state by parameter. Source files stay small: the largest has about 200 lines.

| Module | Responsibility |
|---|---|
| `whatsapp/` | Connection and reconnection, message intake, batching, handoff, onboarding |
| `ai/` | Layered prompt, tool loop, history window, guardrail, audio transcription |
| Scheduling gateway | HTTP client, rate-limit queue, catalog, availability, appointments, cancellation |
| `panel/` | Server-rendered admin panel: authentication, accounts, QR code, prompt editing, events |
| `db/` | SQLite connection and idempotent migrations |
| `utils/` | Pure helpers: phone, dates and timezone, validation, text |

```mermaid
flowchart LR
    U["Customer on WhatsApp"] -->|"text or audio"| G["WhatsApp gateway<br/>(drops stale events)"]
    G -->|"staff reply"| HP["Pause bot for 1 h"]
    G --> B["Per-phone batching<br/>(silence window + cap)"]
    B --> Q["Per-phone queue"]
    Q --> H{"Bot paused?"}
    H -->|"yes"| X["No reply"]
    H -->|"no"| T["Audio transcription"]
    T --> R{"Registered customer?"}
    R -->|"no"| ON["Deterministic onboarding"]
    R -->|"yes"| L["LLM with tools<br/>(bounded rounds)"]
    L <-->|"tool calls"| V["Server-side validation<br/>and business rules"]
    V --> A["Scheduling API client<br/>(rate-limit queue + cache)"]
    A <--> EXT[("Scheduling system")]
    ON --> A
    L --> GR["Guardrail:<br/>claimed vs. executed actions"]
    ON --> OUT["Reply with humanized timing"]
    GR --> OUT
    OUT --> G
```

## Technical decisions

**1. Agentic RAG via function calling, without a vector database**
- *Problem:* services, prices, availability and the customer's appointments change constantly and already live in the scheduling system.
- *Solution:* the model receives typed tools and fetches data on demand. There are no embeddings to keep in sync, and answers always use live data.

**2. Editable business context and a sliding window**
- *Problem:* long histories raise token cost, and business rules hard-coded in the source require a deploy for every change.
- *Solution:* the prompt has two layers: a fixed core in code (tool rules, safety) that takes priority, and a business text the owner edits in the panel. Only the last 3 customer turns go to the model, and inactive conversations are dropped after 2 hours.

**3. Two-level cache**
- *Problem:* calling the external API on every message is slow and consumes a billed request quota.
- *Solution:* the catalog is cached for 24 hours. Availability for the next 48 hours is always fetched live; dates further ahead use a 2-hour TTL. Bookings, cancellations and the customer's own appointments never come from the cache.

**4. Rate limit with a queue**
- *Problem:* the scheduling API limits requests per minute and per hour, and concurrent conversations can exceed it.
- *Solution:* every call goes through a queue (p-queue). The client reads the API's `X-RateLimit-*` headers, waits for the reset when the wait is short and, when it is long, answers the customer with a fixed "temporary instability" message instead of hitting the limit.

**5. Catalog abstraction in the adapter**
- *Problem:* the external API returns inconsistent fields and internal identifiers that must not reach the customer.
- *Solution:* the adapter normalizes responses into a compact format. The AI uses identifiers only inside tool calls and never shows them, which also saves tokens.

**6. Automatic pause when a human takes over**
- *Problem:* the AI and a staff member answering at the same time confuse the customer.
- *Solution:* any message sent from the shop's own account pauses the assistant in that conversation for 1 hour. A resume phrase ends the pause earlier.

**7. Classified, user-friendly API errors**
- *Problem:* external failures would reach the customer as technical errors, and an outage is not the same as invalid data.
- *Solution:* 5xx responses and timeouts are treated as instability; 4xx responses are business refusals (such as a duplicate e-mail). Both become structured results that the AI turns into clear guidance.

**8. Deterministic onboarding before the AI**
- *Problem:* letting the model handle registration produces inconsistent data and wastes tokens.
- *Solution:* a state machine collects name and e-mail, validates them and creates the customer in the API. The local record is written only after the API confirms, so a failed call does not create a duplicate. The AI starts only after registration.

**9. Configuration validated at startup**
- *Problem:* a missing environment variable would only show up as a runtime error in the middle of a conversation.
- *Solution:* the environment is validated with Zod at startup, and the process refuses to start with incomplete configuration.

**10. Humanized conversation**
- *Problem:* instant, long replies feel artificial and automated behavior increases the risk of the number being blocked.
- *Solution:* the assistant marks messages as read, shows "typing" (or "recording" while it processes audio) and waits a time proportional to the reply length, with a cap.

**11. Per-phone batching and queue**
- *Problem:* customers often split one request into several messages, and parallel processing could answer out of order.
- *Solution:* messages from the same phone wait for a 12-second silence window (extended while the customer is typing, capped at 60 seconds) and become a single input. A per-phone queue keeps order without blocking other customers.

**12. JSON-safe history**
- *Problem:* cutting a long tool result in the middle produced invalid JSON, and old error results made the AI repeat "the system is down" in later turns.
- *Solution:* tool results are shortened by removing whole list items, never mid-string. Old tool errors are replaced with a neutral "retry" marker before being stored.

**13. Stale-event filter**
- *Problem:* after a reconnection, WhatsApp can deliver a backlog of old messages.
- *Solution:* messages older than 10 minutes are ignored, so the assistant does not answer conversations that have already moved on.

## AI reliability: the model proposes, the server validates

- **IDs are checked:** service and professional IDs sent by the model are validated against the cache before any write.
- **The slot must be free:** the requested time must be among the professional's available slots; the duration comes from the catalog, not from the model.
- **Safe cancellation:** only appointments that belong to the customer's own phone can be cancelled. When one cancellation removes more than one service, the customer must confirm first.
- **Bounded tool loop:** at most 5 model calls per message; the last one has tools disabled and must answer in text.
- **Guardrail:** if a reply claims a booking that no successful booking call backs up in that turn, an alert is logged for review.
- **Structured results:** every tool returns `{ ok, data, error }` (success, empty or error); an unknown or failed tool still returns an error result, so a failure never breaks the conversation.

## Security and privacy

- **Admin panel:** admin and client roles, single-use invitations, password hashing with scrypt, login attempt limits per IP and per user, `Secure`/`HttpOnly` session cookies and destructive actions only via POST (with a confirmation screen to disconnect WhatsApp). Pages are server-rendered, with no client-side JavaScript, and all external content is HTML-escaped.
- **Logs:** no message content or transcriptions, phones masked, and a filter that blocks session-key material printed by dependencies. An automated test scans the source tree and fails if personal data is logged.
- **WhatsApp session:** stored in the database, not in loose files.
- **Transport and backups:** HTTPS in production and encrypted off-site backups.

## Tests and CI

- **890+ automated tests in 70 suites** (unit and integration), with Jest.
- **Realistic mocks:** API fixtures were built from real responses, with personal data masked. Multi-turn conversations run against a scripted OpenAI mock, and date-sensitive tests use a fake clock.
- **Covered areas:**
  - business rules: phone normalization, São Paulo timezone, booking and cancellation, registration;
  - AI: history window, ID validation, tool contract, guardrail;
  - security: panel authorization, HTML escaping, attempt limits, cookies, log privacy;
  - infrastructure: reconnection with backoff, queue and batching, backups, idempotent migrations, module boundaries.
- **Manual mutation testing** on critical paths.
- **CI with GitHub Actions:** typecheck and tests on every push and pull request, plus a daily scheduled run that catches tests that break as dates move forward.

## Production operation

- **Runtime:** PM2 with a memory limit and log rotation, on a Linux VPS, behind Nginx with HTTPS (Let's Encrypt).
- **Server hardening:** firewall and intrusion prevention.
- **Deploy:** by tag, with a database backup before, an atomic build (the running build is never left empty), a real smoke test against the scheduling API after, and a documented rollback.
- **Backups:** daily database snapshot with integrity check, plus an encrypted off-site copy. A weekly check downloads the copy and compares its hash, and the restore procedure is documented.

## Stack

| Category | Technologies |
|---|---|
| Language and runtime | TypeScript, Node.js |
| AI | OpenAI (GPT model with function calling, audio transcription) |
| Messaging | Baileys (unofficial WhatsApp library) |
| Web | Express, express-session |
| Data | SQLite (WAL mode) |
| Integration | Axios, p-queue (rate limit) |
| Validation | Zod |
| Tests | Jest |
| Operation | PM2, Nginx, Let's Encrypt, GitHub Actions |

## Pilot numbers

Approximate monthly values from the pilot:

- about 800 replies;
- about 4 million tokens;
- AI cost of around US$ 2–3.

A short history window and no vector database keep the cost low.

## Roadmap

Planned, not yet delivered:

- **Multi-client:** one database per shop, an explicit tenant context, a super-admin panel and usage metrics for billing.
- **Swappable transport:** Baileys is an unofficial library. The plan isolates the WhatsApp transport behind an adapter interface precisely so it can be swapped for the official WhatsApp API.

## Author and contact

**Matheus Brito Sampaio**

- LinkedIn: [linkedin.com/in/matheus-b-sampaio](https://www.linkedin.com/in/matheus-b-sampaio/)
- GitHub: [github.com/MBritoS19](https://github.com/MBritoS19)
- E-mail: [britosampaio6@gmail.com](mailto:britosampaio6@gmail.com)
