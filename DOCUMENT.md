# Small Self-Hosted “Errors + Audit Events” Platform (Starter Spec)

This document is a **practical starting point** for building a lightweight,
self-hosted platform that gives you:

- **Sentry-like error tracking** (stack traces, grouping, releases)
- **Audit/security event logging** (logins, suspicious actions, key API events)
- One place to investigate incidents by jumping between **errors ↔ events**

It’s written for a solo developer: keep it simple, keep it cheap, avoid JVM
search stacks.

---

## 0) What we are building (human summary)

You don’t want “store every log line like ELK”. You want:

- A reliable way to capture **crashes/exceptions** from backends + mobile apps,
  see them grouped, and get alerts.
- A structured place to record “important things that happened” like logins,
  failed logins, permission changes, suspicious IPs, and notable API activity.
- A UI that lets you answer: “What happened right before/after this error?” and
  “Is this user/IP doing weird stuff?”

This is **Observability-lite**: high value, low overhead.

---

## 1) User + scale assumptions

**Human summary:** This platform should run on a normal VPS without drama.

- You: solo freelancer, multiple apps/projects
- Typical traffic: up to ~10k daily visitors (can still create lots of events)
- Goal: stable at low resources and low idle CPU
- Self-host first; keep “hosted SaaS” as optional future

---

## 2) Product shape: one UI, two pipelines (important)

**Human summary:** One dashboard feels great. One storage model for everything
usually becomes a mess. So we unify the **experience**, not the internals.

### A) Error Tracker (Sentry-compatible)
- Accept Sentry SDK traffic
- Group errors into “Issues”
- Show stack traces, release/env, counts, last seen
- Alert when something new/spiky happens

### B) Audit Event Store (structured events)
- Your own ingest endpoint for security/activity events
- Fast filters: time range, user, IP, event type, status
- Optional text search (later) for message/route/UA

**Why split:** errors are low volume and “grouping-heavy”. events can be higher
volume and “filtering-heavy”. Splitting keeps the system light and predictable.

---

## 3) Key design principles (so you don’t rebuild a monster)

**Human summary:** These rules keep it lightweight and lovable.

1) **Structured over raw:** store events as fields (type, user, ip, status).
2) **Log only what matters:** do not log every request by default.
3) **Correlation first:** standardize `user_id`, `ip`, `request_id`, `trace_id`.
4) **Search is optional:** the core must work without any search engine.
5) **Backpressure + retention:** always have limits so disk doesn’t explode.
6) **Low idle CPU:** avoid systems that “do work in the background forever”.

---

## 4) Recommended tech stack (with purpose)

**Human summary:** Pick boring tech for storage, small tech for search.

### Backend
- **Go API** (single service at first)
  - HTTP: `chi` or `gin`
  - Postgres: `pgx`
  - Migrations: `golang-migrate` or `pressly/goose`

### Frontend
- **Next.js** dashboard
  - Issues list, issue details, events explorer
  - Auth UI, project settings

### Database (core)
- **PostgreSQL**
  - Source of truth for orgs/users/projects
  - Stores error issues + error events
  - Stores audit events (at least metadata; maybe full body in MVP)

### Optional search (non-JVM)
- **Tantivy** (Rust) in a tiny sidecar `searchd`
  - Used only for full-text search on selected fields
  - Never used as “the database”

### Optional storage for raw payloads (later)
- Local disk segments or S3-compatible (MinIO)
  - Useful if audit events grow and you want Postgres to stay small

---

## 5) Two operating modes (so it’s usable early)

**Human summary:** Start simple. Add search/indexing only if you truly need it.

### Mode 1 — Simple (MVP, recommended)
- Everything in Postgres
- Filters via indexes (`project_id`, `ts`, `event_type`, `user_id`, `ip`)
- Optional basic “contains” search (limited but fine early)

Pros: easiest to ship and maintain  
Cons: not great for heavy full-text search over huge history

### Mode 2 — Indexed (upgrade path)
- Postgres keeps “catalog/metadata”
- Raw audit events stored as compressed append-only segments (disk/S3)
- Tantivy indexes:
  - `message`, `route`, `ua` (and maybe a few tags)

Pros: fast text search without JVM, better scale control  
Cons: more moving parts; you must manage indexing and reindexing

---

## 6) Data model (schema ideas + why)

**Human summary:** Design tables around your questions: “show me recent issues”,
“show login failures by IP”, “what events happened for this user”.

### 6.1 Multi-tenancy (always needed)
Tables:
- `orgs`, `users`, `org_members`
- `projects` (belongs to org)
- `project_keys` (API keys / DSN-like values)

Why: you need multiple apps and clean separation.

### 6.2 Errors (Sentry-like)
You want two levels:
- **Issue** = one bug/group
- **Event** = one occurrence

Tables (suggested):
- `error_issues`
  - grouping fingerprint, title, status, counts, first/last seen
- `error_events`
  - timestamp, platform, release/env, stacktrace JSON, tags, user/ip/request ids

Indexes to prioritize:
- issues by `last_seen_at desc`
- events by `issue_id + ts desc`
- correlation fields: `user_id`, `trace_id`, `request_id`

### 6.3 Audit / security events
Core table:
- `audit_events`
  - `ts`, `event_type`, `action`, `status`
  - `user_id`, `ip`, `ua`
  - request details: `route`, `method`, `latency_ms`
  - correlation: `request_id`, `trace_id`
  - `message` (short text)
  - `meta` (small JSON for extra details)

Indexes to prioritize:
- `(project_id, ts desc)` for timelines
- `(project_id, event_type, ts desc)` for categories
- `(project_id, user_id, ts desc)` for user investigations
- `(project_id, ip, ts desc)` for IP investigations

---

## 7) Ingestion APIs (what clients send)

**Human summary:** You want two input doors: one for Sentry SDKs, one for your
structured events. Keep both easy and stable.

### 7.1 Error ingest (Sentry-compatible)
Recommended MVP approach:
- Implement a minimal Sentry “Envelope” endpoint (Sentry SDKs already support it)
- Parse enough to extract:
  - exception type/message
  - stack frames
  - tags, release, environment
  - user/ip/request ids

You do NOT need to support every Sentry feature on day one.

### 7.2 Audit event ingest (your own API)
Endpoints:
- `POST /api/v1/projects/{project_id}/events`
- `POST /api/v1/projects/{project_id}/events:batch`

Auth:
- `Authorization: Bearer <project_api_key>` (or custom header)

Event payload:
- small JSON with standard fields + `meta` for extras

Rules:
- enforce max payload size
- reject obviously sensitive fields if possible (or redact)

---

## 8) SDK strategy (what you install in apps)

**Human summary:** Reuse Sentry SDKs for errors. Make your own tiny SDK for
audit events (because you only need a small subset).

### 8.1 Errors: use existing Sentry SDKs
- Backend: Sentry Node/Go/etc.
- Mobile: Sentry Android/iOS/React Native/Flutter (depending on your apps)
- Configure DSN to your service
- Make sure your apps attach:
  - `release`, `environment`
  - `user_id` (when known)
  - `request_id`/`trace_id` (if you have them)

### 8.2 Audit events: provide minimal helpers
Start with:
- a simple HTTP client snippet
- middleware examples:
  - log auth events
  - log admin actions
  - log only errors/slow requests for APIs

Avoid default “log everything”.

---

## 9) Tantivy integration (what it’s for / what it’s NOT for)

**Human summary:** Tantivy is your “search accelerator”, not your database. Use
it where it wins (text search). Don’t force time-series filtering into it.

### Use Tantivy for:
- searching text fields:
  - `message`, `route`, `ua`
  - maybe selected `meta` keys if you whitelist them

### Don’t use Tantivy for:
- retention
- access control as a source of truth
- storing raw events reliably

Integration pattern:
- Go stores event in Postgres first (source of truth)
- Go sends a small index document to `searchd`
- If indexing fails: app still works, search just misses that event until reindex

Provide admin tools:
- reindex last N days per project
- rebuild index from Postgres/segments

---

## 10) Correlation (the “one place” superpower)

**Human summary:** Correlation is why combining errors + events is worth it. If
you skip this, users will feel it’s “two apps glued together”.

Standardize these fields across both subsystems:
- `project_id`
- `env`, `release`
- `user_id`
- `ip`
- `request_id`
- `trace_id`

UI features enabled:
- Issue page → “show events for this user around this time”
- Event page → “show errors with same request_id/trace_id”

---

## 11) UI pages (minimum set)

**Human summary:** You need only a few screens to be useful.

### Projects
- list projects, create project, manage keys/DSN

### Errors
- Issues list: count, last seen, status
- Issue detail: stack trace, tags, timeline, “related events”

### Events
- Explorer: time range + filters + optional text search
- Event detail: full fields + related errors/events links

### Settings
- retention days
- quotas (optional)
- notification channels

---

## 12) Retention + quotas (must-have from day 1)

**Human summary:** This is what prevents the “disk exploded at 3am” story.

Defaults (suggested):
- Errors: keep events 90–180 days; keep issues metadata longer
- Audit events: keep 30–90 days

Controls:
- per project max events/day (soft limit)
- sampling knobs for high-volume categories
- drop policy:
  - keep `auth.*`, `security.*`, and failures
  - sample success/boring events first

---

## 13) Security & privacy checklist

**Human summary:** Logging platforms easily become “PII collectors”. Put guard
rails early.

- API keys per project; rotate/revoke
- rate limit per project key and IP
- payload size limits
- redact known sensitive keys from `meta`:
  - `password`, `token`, `authorization`, `cookie`, `secret`
- IP handling:
  - option to hash/truncate IPs if needed
- TLS required
- audit your own admin actions (meta!)

---

## 14) Deployment (self-host friendly)

**Human summary:** “docker compose up” should work. No Kafka, no Elastic, no
mystery.

MVP `docker-compose.yml`:
- `api` (Go)
- `web` (Next.js)
- `db` (Postgres)

Optional:
- `searchd` (Rust/Tantivy)
- `minio` (only when you add raw segment storage)

---

## 15) Implementation phases (practical plan)

**Human summary:** Build the part you control first (audit events), then errors,
then correlation, then optional search.

### Phase 1 — Audit events MVP
- org/projects/api keys
- ingest single + batch events
- events explorer UI
- retention job

### Phase 2 — Errors MVP
- minimal Sentry envelope ingest
- grouping into issues
- issue list + detail UI
- alert on new issue

### Phase 3 — Correlation
- link errors ↔ events by user/ip/request_id/trace_id
- “related events” panel on issue page

### Phase 4 — Tantivy search (optional)
- add `searchd`
- index selected fields
- text search UI

### Phase 5 — Hardening
- quotas, rate limits, export, backups, reindex tools

---

## 16) Event taxonomy (starter types)

**Human summary:** Standard event names make filtering and alerts easy.

Auth:
- `auth.login.success`
- `auth.login.fail`
- `auth.signup`
- `auth.password_reset.request`
- `auth.password_reset.success`

Security:
- `security.rate_limited`
- `security.suspicious_ip`
- `security.permission_changed`
- `security.admin_action`

API:
- `api.request.error` (non-2xx)
- `api.request.slow` (latency threshold exceeded)

---

## 17) Open questions (decide later, but keep in mind)

**Human summary:** These are the “rabbit holes” that can slow you down. Don’t
block MVP on them.

- Mobile symbolication / mapping files
- Attachments (screenshots, large breadcrumbs)
- Full Sentry feature parity vs “good enough”
- SaaS multi-tenancy hardening (billing, isolation, encryption at rest)

---

## 18) Suggested repo layout

**Human summary:** Keep it readable and easy for contributors.

- `/api` (Go)
- `/web` (Next.js)
- `/searchd` (Rust + Tantivy) [optional]
- `/deploy` (compose, env examples)
- `/docs` (API spec, event naming, SDK snippets)

---

End of starter spec.