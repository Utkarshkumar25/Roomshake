# RoomieLink

![Status: Concept](https://img.shields.io/badge/Status-Concept%20Stage%20(Not%20Yet%20Built)-blue)
![License: TBD](https://img.shields.io/badge/License-TBD%20(MIT%20%2F%20CC--BY--4.0%20Recommended)-lightgrey)
![PRs & Feedback: Welcome](https://img.shields.io/badge/Feedback-Welcome-brightgreen)

> **Status: Concept stage. Not yet built.**  
> This repository is a product, architecture, and design showcase for **RoomieLink**. It contains **no application code, no live APIs, no real user data, and no secrets**. Every feature, architecture component, and data integration described here is **planned**.

## One-Line Pitch

**RoomieLink is "LinkedIn for roommates"** — connecting compatible roommates, trustworthy rooms/flats/PGs, practical conflict resolution, and unbiased, data-backed location intelligence in one transparent platform.

---

## Assumptions & Target Scope

Because the initial launch parameters are configurable template placeholders:
- **Target city / country (v1):** `[YOUR CITY, COUNTRY]` *(illustrative examples across these docs assume a dense metro rental market with flats, shared rooms, and Paying Guest [PG] accommodations)*
- **First users (v1):** `[students / working professionals / PG seekers]` *(docs address all three cohorts; narrow to one primary cohort before an actual MVP build)*
- **Sample data:** All names, rents, scores, addresses, and listings in this repository are **100% fictional**.

---

## The Problem

Finding a compatible roommate or shared home is still stuck in fragmented, low-trust channels:

1. **Lifestyle mismatches go undetected:** Classifieds and chat groups list rent and square footage, not sleep schedules, cleanliness habits, work-from-home needs, or guest policies.
2. **Unverified claims and broker spam:** Duplicate photos, bait-and-switch pricing, and fake reviews hurt both honest seekers and trustworthy landlords/PG managers.
3. **Hidden neighborhood risks:** Seekers often discover waterlogging, unreliable power/water, noisy roads, poor air quality, or inflated rents only *after* paying a deposit.
4. **One-sided trust:** Tenants lack objective property history; owners lack verified roommate reliability signals beyond unstructured messaging.
5. **No neutral path for everyday friction:** Once people move in together, minor disputes over bills, chores, guests, or deposit refunds often escalate without neutral tools or templates.

---

## The Solution

RoomieLink combines four complementary pillars underpinned by a strict neutrality framework:

1. **LinkedIn-style Profiles & Verified Trust:** Rich lifestyle profiles, optional identity/work/college verification badges, and endorsements/reviews restricted to verified past stays (two-sided, one reply per side).
2. **Instagram-style Shared-Living Feed:** Photos, short videos, and stories showcasing room tours, flat life, neighborhood snapshots, and moving tips — moderated for spam and NSFW content.
3. **Roommate Problem-Solving Hub:** A structured hub with practical guides, reusable templates (house rules, expense splits, polite notices), a neutral AI mediation assistant (explicitly labeled *not legal advice*), and community Q&A.
4. **Location & Property Intelligence Panel *(Key Differentiator)*:** An unbiased, multi-source report comparing rent benchmarks, commute feasibility, safety indicators, utilities, food options, environment, and owner track records — always displaying sources, dates, sample sizes, and confidence levels.

---

## Planned Feature Overview

All features below are **planned** (concept stage, not yet built).

| Feature Area | Planned Capabilities | Key Safeguard / Differentiator | Stage |
| --- | --- | --- | --- |
| **1. Profiles** | Basic info, photo, bio, occupation/college, budget, move-in date, preferred areas; lifestyle fields (sleep, cleanliness 1–5, smoking/drinking, diet, pets, guests, noise, WFH, cooking); verification badges (phone, email, optional gov ID, college/employer email); verified-stay endorsements & reviews | Past-roommate reviews locked to verified stays only; optional sensitive verifications never expose raw ID documents | Planned (MVP core) |
| **2. Roommate Matching** | 0–100 compatibility score across lifestyle, budget overlap, location overlap, and schedule; filters, shortlist, saved searches, in-app chat | Explainable score breakdown; **never** filters or scores by religion, caste, race, ethnicity, gender identity, or other protected traits | Planned (MVP core) |
| **3. Listings** | Photos/videos, rent, deposit, maintenance, utilities, furnishing, size, floor, availability, lease terms, house rules; linked owner profile | Exact address hidden until mutual consent; owner two-sided ratings & response-time metrics | Planned (MVP core) |
| **4. Social Feed** | Photos, short videos, stories, likes, comments, saves, follows, hashtags, location tags | Automated + human moderation for spam, scams, and NSFW content | Planned (Post-MVP) |
| **5. Problem-Solving Hub** | Topics (rent split, cleanliness, noise, bills, guests, landlord disputes, repairs, deposits, conflicts); AI step-by-step assistant, reusable templates, neutral two-side mediation mode; community answers with upvotes & "verified helpful" badges | Clear **"not legal advice"** banners and links to local tenancy/consumer resources | Planned (Basic AI in MVP; Community Post-MVP) |
| **6. Location & Property Intelligence** | Interactive map & nearby POIs; peak/off-peak commute, safety indicators, flood/waterlogging, power/water reliability; rent benchmark range vs. area; food & groceries cost; air quality, noise, greenery, vibe; owner reliability; Overall Livability Score | Multi-source data with source attribution, date, sample size, confidence level, and `"insufficient data"` fallback | Planned (Basic in MVP; Full Post-MVP) |
| **7. Neutrality & Anti-Bias System** | Auditable score logs, fake/paid review detection, side-by-side pros & cons, no paid ranking, public methodology page, appeal workflow, regular bias audits | Paid promotions clearly labeled and strictly barred from influencing search rank or scores | Planned (Core Policy + MVP Foundations) |

---

## What Makes RoomieLink Different

| Typical Classifieds / Broker Apps | RoomieLink (Planned Concept) |
| --- | --- |
| Keyword search on rent & BHK only | **Explainable 0–100 compatibility score** across daily living habits, budget, schedule, and commute |
| Opaque or unverified reviews | **Two-sided reviews** unlocked only after a verified stay, with one public reply per side |
| "Sponsored" listings mixed invisibly into results | **No paid ranking** — promotions are explicitly labeled and cannot alter scores or organic ordering |
| Marketing descriptions hide area downsides | **Neutral Location Intelligence Report** showing positives & negatives side by side with sample size and date |
| Platform disappears after move-in | **Problem-Solving Hub** with templates, neutral AI mediation, and community answers |
| Protected traits sometimes used as informal filters | **Strict anti-discrimination design** — scores and filters use lifestyle and practical preferences only |

---

## Planned User Flow

```mermaid
flowchart TD
    START["New User Visits RoomieLink"] --> ROLE{"Select User Type"}
    ROLE -->|"Seeker"| PROF_S["Create Profile + Lifestyle Preferences"]
    ROLE -->|"Room / Flat Holder"| PROF_H["Create Profile + Room Listing Draft"]
    ROLE -->|"Owner / PG Manager"| PROF_O["Verify Owner Profile + Create Listing"]

    PROF_S --> VERIFY["Complete Verification Badges (Phone, Email, Optional ID / Org)"]
    PROF_H --> VERIFY
    PROF_O --> VERIFY

    VERIFY --> DISC["Discover Matches & Listings"]
    DISC --> MATCH["View Explainable Compatibility Score (0-100)"]
    DISC --> INTEL["Inspect Neutral Location & Property Report"]

    MATCH --> CHAT["In-App Chat (Address Hidden)"]
    INTEL --> CHAT

    CHAT --> CONSENT{"Mutual Consent?"}
    CONSENT -->|"No"| DISC
    CONSENT -->|"Yes"| REVEAL["Reveal Exact Address & Schedule Visit"]

    REVEAL --> STAY["Verified Move-In / Stay Period"]
    STAY --> HUB["Use Problem-Solving Hub (Templates / Neutral AI / Community)"]
    STAY --> REVIEW["Two-Sided Verified Review (1 Public Reply Per Side)"]
    REVIEW --> AUDIT["Anti-Bias & Fake-Review Check + Auditable Score Log"]
```

---

## Planned Tech Stack *(Not Yet Implemented)*

All technologies below are **planned** choices for a future build.

| Layer | Planned Production Stack | Beginner-Friendly Alternative *(Recommended for First Prototype)* |
| --- | --- | --- |
| **Frontend** | Next.js (App Router) + TypeScript + Tailwind CSS | Next.js + TypeScript + Tailwind CSS |
| **Backend / API** | Node.js (NestJS/Express) or Python (FastAPI) | Next.js Route Handlers + Supabase RPC / Edge Functions |
| **Database & Geo** | PostgreSQL + PostGIS (spatial queries) | Supabase (hosted PostgreSQL + PostGIS extension) |
| **Vector Search** | `pgvector` (semantic search for Problem Hub & posts) | Supabase `pgvector` |
| **Cache & Queues** | Redis (caching, rate limits, background jobs) | Upstash Redis or deferred until traffic warrants |
| **Real-Time Chat** | WebSockets (Socket.IO / native WS) | Supabase Realtime |
| **Media Storage** | S3-compatible object storage + CDN | Supabase Storage or Cloudflare R2 |
| **DevOps & CI** | Docker + GitHub Actions | Vercel + Supabase managed deploys + GitHub Actions |

**Planned External Data Sources (official APIs / open or licensed data only — no scraping that violates terms):**
OpenStreetMap / Google Maps & Places, OpenRouteService / Google Directions, OpenAQ / WAQI, Open-Meteo (weather & flood risk), official municipal open data (safety indicators), verified on-platform listings (rent benchmarks), and verified user-generated reviews.

---

## Roadmap Summary *(Planned)*

The detailed 10-phase plan will live in `docs/roadmap.md` (Group 4). High-level summary:

| Phase | Milestone | Status |
| --- | --- | --- |
| **Phase 1–3 (MVP Core)** | Profiles & verification foundations, explainable lifestyle matching, listings, basic Location Intelligence Report, in-app chat, basic Problem-Solving AI | Planned |
| **Phase 4–6 (Trust & Community)** | Two-sided verified reviews, score audit logs & appeals, Instagram-style social feed & moderation, community Q&A hub | Planned |
| **Phase 7–8 (Intelligence & Fairness)** | Full multi-source Location Intelligence, fake-review detection, automated bias audit pipeline, public methodology page | Planned |
| **Phase 9–10 (Scale & Governance)** | Mobile-optimized PWA/apps, multi-city expansion framework, official tenancy resource partnerships, independent review audits | Planned |

---

## Legal, Ethical & Safety Commitments

RoomieLink explicitly flags the following risks before any code is written:
- **Anti-discrimination:** Protected traits (religion, caste, race, ethnicity, gender identity, etc.) are excluded from matching and filtering by design; local fair-housing compliance must be reviewed per launch city.
- **Privacy:** Exact street addresses remain hidden until mutual consent; optional ID checks must use data-minimized verification (no raw ID retention where avoidable), with export and deletion rights.
- **Defamation & reviews:** Only verified stays generate reviews; factual claims require dispute/appeal workflows and moderation standards.
- **Data licensing:** Only official APIs, open data, or licensed feeds will be used; attribution and caching rules (e.g., OSM ODbL, Google Maps ToS) must be enforced.
- **AI disclaimers:** Problem-solving AI outputs are informational and mediation-oriented — **not legal advice**.

---

## Planned Documentation Map

| File | Description | Status |
| --- | --- | --- |
| [`README.md`](./README.md) | Concept overview, pitch, feature table, stack, user flow | Available (Group 1) |
| [`docs/PRD.md`](./docs/PRD.md) | Product Requirements Document: vision, personas, 24 user stories, KPIs, risks | Available (Group 1) |
| `docs/architecture.md` | System architecture, Mermaid diagrams, caching & scaling notes | Planned (Group 2) |
| `docs/data-model.md` | Mermaid ER diagram and 20-table schema design | Planned (Group 2) |
| `docs/neutrality-system.md` | Scoring formulas, confidence levels, fake-review detection, bias audits, appeals | Planned (Group 3) |
| `docs/matching-algorithm.md` | Weights, example breakdown, protected-trait exclusion | Planned (Group 3) |
| `docs/location-intelligence.md` | Data sources, update cadences, fictional sample report | Planned (Group 3) |
| `docs/wireframes.md` | Detailed text specs for 8 key screens (Figma/Canva-ready) | Planned (Group 4) |
| `docs/trust-safety-legal.md` | Privacy, anti-discrimination, scams, disclaimers, licensing, moderation | Planned (Group 4) |
| `docs/roadmap.md` | 10-phase roadmap from MVP to full product | Planned (Group 4) |
| `CONTRIBUTING.md` | How to suggest ideas, review docs, and collaborate | Planned (Group 4) |
| `prompts/` & Community Kit | AI-assisted build guide, Discussions welcome post, 10 good-first-idea issues, publish checklist | Planned (Group 5) |

---

## Feedback & Collaboration

This is an open **concept showcase** created for discussion with recruiters, hackathon judges, designers, engineers, and future co-builders.

- **Have feedback on matching fairness or neutrality?** Open a topic in `[GITHUB_DISCUSSIONS_URL_PLACEHOLDER]`.
- **Spotted a legal, privacy, or UX blind spot?** File an issue in `[GITHUB_ISSUES_URL_PLACEHOLDER]`.
- **Interested in collaborating on a prototype?** Reach out via `[CONTACT_EMAIL_OR_LINKEDIN_PLACEHOLDER]`.

---

## License Note

No application code is included in this repository. Recommended licensing (to be finalized in Group 4): **MIT License** for any future sample code/schemas and **CC BY 4.0** for documentation and concept artifacts so others can reference RoomieLink with attribution.
