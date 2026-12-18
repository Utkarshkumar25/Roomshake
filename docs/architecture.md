# System Architecture — RoomieLink

| Field | Value |
| --- | --- |
| **Document Version** | 0.1 (Concept Draft) |
| **Status** | **Concept stage. Not yet built.** |
| **Target City / Country (v1)** | `[YOUR CITY, COUNTRY]` |
| **Primary Audience** | Recruiters, hackathon judges, solution architects, future contributors |
| **Code Included** | None (design showcase only; all components below are **planned**) |

> **Important:** Every service, database, queue, and external integration below is **planned**. Nothing is currently deployed or running.

---

## 1. Architectural Principles

1. **Fairness & neutrality by isolation:** Protected traits (religion, caste, race, ethnicity, gender identity, etc.) are structurally absent from matching, filtering, and ranking inputs. Paid promotions live in a separate read path so they can never influence organic scores.
2. **Privacy by design:** Exact street addresses and raw verification tokens are isolated from public query paths. Addresses are revealed only after mutual consent is recorded for a conversation.
3. **Auditability first:** Every compatibility score, livability score, and owner rating emits an append-only record to `score_audit_logs` capturing formula version, inputs, data sources, timestamps, and confidence.
4. **Strict external-data compliance:** Third-party data enters exclusively through an adapter layer backed by the `data_sources` registry, enforcing rate limits, attribution tags, and license-compliant cache TTLs (no scraping).
5. **Graceful degradation:** When upstream APIs fail or sample sizes fall below threshold, services explicitly return `"insufficient data"` rather than stale guesses or fabricated averages.
6. **Start simple, scale cleanly:** Logical service boundaries are designed as a **modular monolith** first, so a solo builder or small team can start on Next.js + Supabase and split into independent services only when traffic demands it.

---

## 2. High-Level System Overview *(Planned)*

```mermaid
flowchart TB
    subgraph Client["Client Layer (Planned)"]
        WEB["Next.js Web App / PWA (TypeScript + Tailwind)"]
        MOD_UI["Admin & Moderation Console"]
    end

    subgraph Edge["Edge & Gateway (Planned)"]
        CDN["CDN + WAF + Rate Limiter"]
        GW["API Gateway / BFF (REST + WebSockets)"]
    end

    subgraph Core["Application Services / Modular Monolith (Planned)"]
        AUTH["Auth & Verification Service"]
        PROF["Profiles & Listings Service"]
        MATCH["Matching Engine (No Protected Traits)"]
        CHAT["Real-Time Chat & Consent Service"]
        FEED["Social Feed Service"]
        HUB["Problem Hub & Neutral AI Orchestrator"]
        INTEL["Location Intelligence Aggregator"]
        TRUST["Moderation, Anti-Fraud & Bias Audit Service"]
        NOTIF["Notification Worker"]
    end

    subgraph Data["Data & Storage Layer (Planned)"]
        PG[("PostgreSQL + PostGIS + pgvector")]
        REDIS[("Redis (Cache, Rate Limits, Pub/Sub, Queues)")]
        OBJ[("S3-Compatible Object Storage (Media)")]
        AUDIT[("Append-Only Score & Audit Logs (PG Partitioned)")]
    end

    subgraph External["Official / Open External Providers (Planned)"]
        MAPS["Maps, Places & Routing (OSM/ORS or Google)"]
        AIR["Air Quality (OpenAQ / WAQI)"]
        WX["Weather & Flood Risk (Open-Meteo)"]
        SAFE["Municipal Open Safety Data"]
        IDV["Third-Party ID / OTP Verifier"]
        LLM["LLM API + Moderation Classifier"]
    end

    WEB --> CDN
    MOD_UI --> CDN
    CDN --> GW

    GW --> AUTH
    GW --> PROF
    GW --> MATCH
    GW --> CHAT
    GW --> FEED
    GW --> HUB
    GW --> INTEL
    GW --> TRUST

    AUTH --> PG
    AUTH --> IDV
    PROF --> PG
    PROF --> OBJ
    MATCH --> PG
    MATCH --> REDIS
    CHAT --> PG
    CHAT --> REDIS
    FEED --> PG
    FEED --> OBJ
    FEED --> TRUST
    HUB --> PG
    HUB --> LLM
    INTEL --> PG
    INTEL --> REDIS
    INTEL --> MAPS
    INTEL --> AIR
    INTEL --> WX
    INTEL --> SAFE
    TRUST --> PG
    TRUST --> LLM
    TRUST --> AUDIT
    MATCH --> AUDIT
    INTEL --> AUDIT
    NOTIF --> REDIS
    NOTIF --> PG
```

---

## 3. Planned Service Responsibilities

*(In an early MVP, these run as well-separated modules inside one repository; independent deployment is only planned at higher scale.)*

| Service / Module | Planned Responsibilities | Key Data Stores | Critical Safeguard |
| --- | --- | --- | --- |
| **Auth & Verification** | Session auth (JWT/cookies), phone/email OTP, org/college email checks, handoff to optional ID verifier | `users`, `verifications`, Redis sessions | Never store raw government ID documents or scans; persist opaque status tokens only |
| **Profiles & Listings** | CRUD for profiles, lifestyle preferences, structured listings, media upload pre-signed URLs | `profiles`, `lifestyle_preferences`, `listings`, `listing_media`, S3 | Public APIs serve jittered/approximate coordinates only; exact address encrypted separately |
| **Matching Engine** | Deterministic 0–100 score calculation, explainable breakdown, practical filters, saved searches | `lifestyle_preferences`, `profiles`, `score_audit_logs`, Redis | Schema-level exclusion of protected traits; formula version logged per computation |
| **Real-Time Chat & Consent** | WebSocket messaging, typing/read receipts, mutual address-reveal workflow | `conversations`, `messages`, Redis Pub/Sub | Address reveal unlocks strictly when both participant flags are true and timestamped |
| **Social Feed** | Posts, short videos, stories, likes, comments, saves, follows, tag/location indexing | `posts`, `comments`, `likes`, `follows`, S3 + CDN | Pre-publish async moderation queue for spam, NSFW, and disguised broker ads |
| **Problem Hub & AI Orchestrator** | Topic Q&A, reusable templates, RAG over vetted tenancy guides, neutral two-side mediation mode | `problems`, `solutions`, `pgvector`, external LLM | Hardcoded system guardrails + persistent `"not legal advice"` UI banner |
| **Location Intelligence Aggregator** | Scheduled ingestion from official APIs, PostGIS distance/commute calculations, rent benchmark aggregation | `location_reports`, `data_sources`, `listings`, Redis | Checks `data_sources` TTL/license rules; emits `"insufficient data"` below min sample size |
| **Trust, Anti-Fraud & Bias Audit** | Spam/NSFW checks, fake-review heuristics (duplicate text, burst timing, device/IP clustering), appeal workflow, periodic fairness audits | `reviews`, `reports_flags`, `score_audit_logs` | Immutable evidence snapshots; human-in-the-loop required for permanent bans/removals |
| **Notification Worker** | Async email/push/in-app alerts for matches, messages, review windows, and appeals | `notifications`, Redis queue | Respects user quiet hours and notification preferences; no sensitive details in push text |

---

## 4. Key Data Flows *(Planned)*

### Flow 1: Location Intelligence Report Generation (with Compliance & Fallback)

```mermaid
sequenceDiagram
    participant User as Seeker (Web App)
    participant API as API Gateway
    participant Intel as Location Intelligence Service
    participant Cache as Redis Cache
    participant DB as PostgreSQL + PostGIS
    participant Ext as Licensed External APIs

    User->>API: Request Location Report for Listing L1
    API->>Intel: GetReport(listing_id = L1, user_work_pin)
    Intel->>Cache: Check cached area report + license TTL
    alt Valid cache hit
        Cache-->>Intel: Cached report payload
    else Cache miss or expired
        Intel->>DB: Query data_sources registry (active + TTL rules)
        Intel->>DB: Compute nearby POIs + rent benchmark (min sample check)
        Intel->>Ext: Fetch AQI (OpenAQ), weather/flood (Open-Meteo), routing
        Ext-->>Intel: Provider responses (or timeout/partial error)
        Intel->>Intel: Compute Livability Score + confidence per section
        Intel->>DB: Save location_report + append score_audit_log
        Intel->>Cache: Cache result (strictly within source TTL)
    end
    Intel-->>API: Report with pros/cons, sources, dates, sample size, or "insufficient data"
    API-->>User: Render Neutral Location Intelligence Panel
```

### Flow 2: Media Upload & Moderation (Listings & Social Feed)
1. Client requests a short-lived **pre-signed upload URL** from the API (file type and size validated server-side).
2. Media uploads directly to **S3-compatible object storage**, avoiding backend memory bottlenecks.
3. Storage event triggers an async background worker that strips EXIF metadata (crucial for **privacy** so home GPS isn't leaked in raw photos), creates thumbnails/compressed video renditions, and runs NSFW/spam + duplicate-image hash checks.
4. Clean assets move to `active` status and serve through a CDN; flagged assets route to `reports_flags` for human moderation.

### Flow 3: Neutral AI Mediation Mode (Problem-Solving Hub)
1. Both roommates open a linked mediation session from a shared topic (neither side sees the other's raw draft until both submit).
2. The AI Orchestrator retrieves vetted shared-living guidelines and local tenancy resource links using `pgvector` semantic search.
3. Structured prompt enforces neutrality: summarize shared interests, reflect each side's perspective fairly, suggest 2–3 non-binding options, and attach `"not legal advice"` + local resource links.
4. PII redaction strips phone numbers, full addresses, and IDs before calling any external LLM provider; conversation logs follow short retention policies.

---

## 5. Planned Tech Stack Justification

### Primary Production Stack *(Planned)*

| Layer | Planned Choice | Why Chosen |
| --- | --- | --- |
| **Frontend** | Next.js (App Router) + TypeScript + Tailwind CSS | Strong SEO for public area guides/listings, React Server Components for fast report pages, end-to-end type safety |
| **Backend** | Node.js (NestJS/Express) **or** Python (FastAPI) | Node.js shares TypeScript types and excels at WebSockets; FastAPI is strong for scoring, NLP, and bias-audit pipelines *(pick one primary + optional Python worker)* |
| **Database** | PostgreSQL + PostGIS | Relational integrity for verified stays, reviews, and audit logs; PostGIS natively handles radius queries, polygons, and commute proximity |
| **Vector Search** | `pgvector` | Avoids operating a separate vector DB initially while enabling semantic search across Problem Hub guides, Q&A, and community posts |
| **Cache & Broker** | Redis | Sub-millisecond caching for public area metrics, API rate limiting, WebSocket Pub/Sub fan-out, and lightweight job queues |
| **Object Storage** | S3-compatible storage (e.g., AWS S3 / Cloudflare R2) + CDN | Cost-effective media delivery for room photos, video tours, and ephemeral stories |
| **Real-Time** | WebSockets (Socket.IO or native WS) | Low-latency chat, typing indicators, and instant mutual-consent address-reveal updates |
| **Infra / CI** | Docker + GitHub Actions | Reproducible local/staging environments, automated lint/schema/security checks, and smooth deployment pipelines |

### Simpler Beginner-Friendly Alternative *(Recommended for First Prototype)*

If building an initial MVP alone or for a hackathon, the full stack above is **overkill**. A leaner starting architecture preserves the exact same data model while cutting operational complexity:

- **App + API:** **Next.js** (App Router + Server Actions / Route Handlers) deployed on Vercel
- **DB + Geo + Vector + Auth + Chat + Storage:** **Supabase** (managed PostgreSQL with `PostGIS` and `pgvector` enabled, built-in Auth, Realtime channels for chat, and Storage buckets)
- **Background Jobs:** Scheduled cron via Vercel Cron or Supabase Edge Functions (replace with Redis/BullMQ or Celery only once volume grows)
- **Migration trigger to full stack:** Move chat, workers, or AI/analytics pipelines to dedicated Node.js/FastAPI + Redis services only when sustained concurrency, custom WebSocket logic, or heavy batch pipelines exceed managed tier limits.

---

## 6. Caching Strategy & Data-License TTL Rules *(Planned)*

Caching is governed by **both** performance needs **and** external provider licensing rules:

| Data Type | Cache Store | Planned TTL | Notes / Compliance Caution |
| --- | --- | --- | --- |
| Area POIs (OpenStreetMap) | PostgreSQL + Redis | 7–30 days | Requires visible OSM attribution (ODbL); respect Overpass fair-use limits or self-host extracts |
| Google Maps / Places / Directions | Minimal / No persistent cache | Follow exact Google ToS | **Legal risk:** Google Maps Platform prohibits bulk/long-term caching of most place/route fields; compute live or verify permitted TTLs (e.g., `place_id` only) |
| Air Quality (OpenAQ / WAQI) | Redis | 30–60 minutes | Display station distance and exact measurement timestamp |
| Weather & Flood Indicators (Open-Meteo) | Redis | 3–6 hours (forecast); 30 days (historical baseline) | Flag seasonal data clearly (e.g., monsoon vs. dry month) |
| Rent Benchmarks (On-platform verified) | Redis + Materialized View | 24 hours | Recompute nightly; always include sample size `N` and window dates |
| Compatibility Scores (Pairwise) | Redis | 6–24 hours (invalidate on profile edit) | Include `formula_version` in cache key so audits never mix versions |
| Listing Cards & Public Feed | CDN + Redis | 1–5 minutes | Purge immediately on moderation flag or owner edit |

---

## 7. Scalability, Security & Reliability Notes *(Planned)*

### Scalability Path
- **Database:** Composite + PostGIS `GIST` indexes on approximate locations, `GIN` indexes on JSONB tags/attributes, and `HNSW` indexes on `pgvector` embeddings; add read replicas once search/intel reads dominate writes.
- **Partitioning:** Time-partition `score_audit_logs`, `messages`, and `notifications` by month to keep hot indexes small.
- **WebSockets:** Run stateless WS nodes behind sticky load balancing with Redis Pub/Sub so users connected to different nodes still receive real-time messages.
- **Feed/Media:** Serve images and videos exclusively via CDN using adaptive formats (WebP/AVIF, HLS for short videos) with strict duration/size caps.

### Security & Privacy Controls
- **Encryption:** TLS 1.3 in transit; encryption at rest for database and object storage; field-level encryption (envelope KMS key placeholder) for `exact_address_encrypted` and `exact_point_encrypted`.
- **EXIF stripping:** Remove embedded GPS/camera metadata on all uploaded room and feed photos.
- **Zero-trust authorization:** Strict row-level ownership checks (or Postgres RLS in Supabase) ensuring users only read their own chats, private address unlocks after mutual consent, and private drafts.
- **Rate limiting & abuse prevention:** Per-IP and per-account rate limits on chat initiation, review submission, listing creation, and AI queries (to prevent prompt abuse and cost spikes).
- **Secrets management:** Store all API keys strictly in environment vaults (never in git); rotate keys regularly.

### Reliability & Observability
- **Health checks & circuit breakers:** If OpenAQ or routing APIs time out, the Location Intelligence Report still renders remaining sections and marks only the affected section `"temporarily unavailable"` with zero guessed fallback values.
- **Planned telemetry:** Structured request logs (with PII scrubbed), OpenTelemetry tracing, error tracking, API quota alerts, and automated uptime checks.
- **Backups:** Automated daily encrypted DB backups with periodic restore drills before public launch.
