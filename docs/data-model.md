# Data Model — RoomieLink

| Field | Value |
| --- | --- |
| **Document Version** | 0.1 (Concept Draft) |
| **Status** | **Concept stage. Not yet built.** |
| **Target Database (Planned)** | PostgreSQL + PostGIS + `pgvector` (or Supabase managed equivalent) |
| **Tables Documented** | 20 core planned tables |
| **Real Data Included** | None (schema blueprint only; no migrations or seed code) |

> **Important:** This is a **conceptual data model** — not a deployed database. No application code or real user records are included.

---

## 1. Design Guardrails (Privacy, Fairness & Auditability)

1. **No protected-trait columns:** `profiles` and `lifestyle_preferences` intentionally contain **zero** fields for religion, caste, race, ethnicity, gender identity, sexual orientation, disability, or nationality.
2. **Exact-location separation:** `listings` keeps an approximate public grid point (`approx_point`) separate from encrypted exact address fields (`exact_address_encrypted`, `exact_point_encrypted`). Exact fields are served only after `conversations.address_reveal_mutual` is `true`.
3. **Data-minimized verification:** `verifications` stores provider status and opaque token references — **never** raw government ID images or document numbers.
4. **Verified-stay reviews only:** `reviews` requires a linked confirmed stay reference (`stay_verified = true`) before publication and restricts replies to **one public reply per side**.
5. **Immutable neutrality logs:** `score_audit_logs` is append-only so every displayed score can be explained, audited for bias, and appealed.
6. **Promotion isolation:** `is_promoted` flags on listings are display-only labels and are excluded from all scoring and organic ranking logic.

---

## 2. Conceptual Entity-Relationship Diagram (Mermaid)

```mermaid
erDiagram
    users ||--|| profiles : "has"
    users ||--o| lifestyle_preferences : "defines"
    users ||--o{ verifications : "completes"
    users ||--o{ listings : "owns_or_manages"
    listings ||--o{ listing_media : "includes"

    users ||--o{ posts : "authors"
    posts ||--o{ comments : "receives"
    users ||--o{ comments : "writes"
    users ||--o{ likes : "gives"
    users ||--o{ follows : "initiates_follow"

    users ||--o{ conversations : "participates_in"
    listings ||--o{ conversations : "context_for"
    conversations ||--o{ messages : "contains"

    users ||--o{ problems : "posts"
    problems ||--o{ solutions : "receives"
    users ||--o{ solutions : "contributes"

    users ||--o{ reviews : "writes_or_receives"
    listings ||--o{ reviews : "reviewed_in"
    conversations ||--o{ reviews : "anchors_verified_stay"

    listings ||--o{ location_reports : "evaluated_by"
    data_sources ||--o{ location_reports : "feeds_metrics"

    data_sources ||--o{ score_audit_logs : "cited_in"
    users ||--o{ reports_flags : "submits"
    users ||--o{ notifications : "receives"
```

---

## 3. Core Tables Specification (20 Planned Tables)

### 1. `users`
Core authentication and role identity table. Separated from public profile data to isolate PII.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Unique user identifier |
| `email` | `varchar` unique | Login email (private; never exposed publicly) |
| `phone_e164` | `varchar` unique nullable | Normalized phone number (private) |
| `password_hash` | `text` nullable | Nullable if OAuth / passwordless OTP is used |
| `role` | `varchar` | `seeker`, `flat_holder`, `owner_pg`, `admin_mod` |
| `account_status` | `varchar` | `active`, `suspended`, `pending_deletion`, `deleted` |
| `created_at` | `timestamptz` | Account creation timestamp |
| `last_active_at` | `timestamptz` | Used for response-time and stale-account checks |
| `deletion_requested_at` | `timestamptz` nullable | Supports GDPR/DPDP-style deletion workflows |

### 2. `profiles`
Public-facing LinkedIn-style profile attributes. **Zero protected-trait columns.**

| Column | Type | Notes |
| --- | --- | --- |
| `user_id` | `uuid` PK, FK → `users.id` | One-to-one with `users` |
| `display_name` | `varchar` | Public name or chosen first name + initial |
| `avatar_url` | `text` nullable | CDN URL (EXIF stripped on upload) |
| `bio` | `text` | Short intro (screened for discriminatory phrasing & PII) |
| `occupation_or_college` | `varchar` | E.g., "Software Analyst" or "B.Tech Student" *(fictional examples)* |
| `budget_min` | `int` | Monthly budget lower bound (local currency) |
| `budget_max` | `int` | Monthly budget upper bound |
| `move_in_earliest` | `date` | Earliest preferred move-in date |
| `move_in_latest` | `date` | Latest preferred move-in date |
| `preferred_areas` | `jsonb` | Array of locality IDs / approximate polygons |
| `work_or_college_point` | `geography` nullable | Approximate area pin used *only* for commute calculation |
| `profile_completeness` | `smallint` | `0–100` calculated completeness indicator |
| `avg_response_minutes` | `int` nullable | Rolling median chat response time (helpful for owners/holders) |
| `updated_at` | `timestamptz` | Last profile update |

### 3. `lifestyle_preferences`
Practical, non-discriminatory inputs consumed by the Matching Engine. **Zero protected-trait columns.**

| Column | Type | Notes |
| --- | --- | --- |
| `user_id` | `uuid` PK, FK → `users.id` | One-to-one with `users` |
| `sleep_schedule` | `varchar` | `early_bird`, `moderate`, `night_owl`, `shift_work` |
| `cleanliness_level` | `smallint` | `1–5` scale |
| `smoking_habit` | `varchar` | `no`, `outside_only`, `yes`, `flexible` |
| `drinking_habit` | `varchar` | `no`, `occasional`, `social`, `flexible` |
| `diet_preference` | `varchar` | Practical kitchen preference: `veg`, `eggetarian`, `non_veg`, `vegan`, `flexible` *(cooking/kitchen logistics only — never mapped to religion/caste)* |
| `pets_preference` | `varchar` | `no_pets`, `has_pets`, `pet_friendly`, `allergic` |
| `guests_policy` | `varchar` | `rare`, `weekends_ok`, `frequent_ok`, `overnight_with_notice` |
| `noise_tolerance` | `smallint` | `1–5` (`1` = quiet library vibe, `5` = lively/music ok) |
| `wfh_days_per_week` | `smallint` | `0–7` |
| `cooking_habit` | `varchar` | `rarely`, `occasional`, `daily_light`, `daily_heavy` |
| `importance_weights` | `jsonb` | User-adjusted priority multipliers (within strict allowed bounds) |
| `updated_at` | `timestamptz` | Triggers compatibility cache invalidation |

### 4. `verifications`
Tracks earned trust badges using data minimization (no raw ID documents stored).

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Verification event ID |
| `user_id` | `uuid` FK → `users.id` | Verified user |
| `type` | `varchar` | `phone`, `email`, `gov_id_optional`, `college_email`, `employer_email` |
| `provider` | `varchar` | Internal OTP or third-party KYC/org verifier name |
| `status` | `varchar` | `pending`, `verified`, `rejected`, `expired`, `revoked` |
| `provider_ref_token` | `varchar` nullable | Opaque reference ID from verifier (**no raw ID numbers/scans**) |
| `org_domain_label` | `varchar` nullable | Verified domain label (e.g., university name) if user opts to display |
| `verified_at` | `timestamptz` nullable | Verification timestamp |
| `expires_at` | `timestamptz` nullable | Renewal expiry (e.g., annual check for student status) |

### 5. `listings`
Structured rooms, shared flats, and PG accommodations.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Listing ID |
| `owner_id` | `uuid` FK → `users.id` | Owner, PG manager, or flat holder |
| `listing_type` | `varchar` | `shared_room`, `private_room_in_flat`, `full_flat`, `pg_bed`, `pg_private` |
| `title` | `varchar` | Descriptive headline (screened for discriminatory text) |
| `description` | `text` | Details, neighborhood context, honest caveats |
| `approx_locality` | `varchar` | Public neighborhood/ward name |
| `approx_point` | `geography` | Jittered/grid-snapped public PostGIS point |
| `exact_address_encrypted` | `bytea` | Encrypted full address (revealed only after mutual consent) |
| `exact_point_encrypted` | `bytea` | Encrypted exact lat/lng (used internally for accurate commute calc) |
| `monthly_rent` | `int` | Base monthly rent |
| `deposit_amount` | `int` | Security deposit |
| `maintenance_monthly` | `int` | Recurring society/maintenance fee |
| `utilities_included` | `jsonb` | Flags for water, electricity, Wi-Fi, gas, backup power |
| `furnishing` | `varchar` | `unfurnished`, `semi_furnished`, `fully_furnished` |
| `size_sqft` | `int` nullable | Room or unit area |
| `floor_number` | `smallint` nullable | Floor level + elevator flag in metadata |
| `available_from` | `date` | Availability date |
| `lease_terms` | `jsonb` | Minimum stay months, notice period, lock-in |
| `house_rules` | `jsonb` | Structured practical rules (quiet hours, guests, smoking, pets) |
| `is_promoted` | `boolean` | Display-only flag; **strictly ignored** by scores and organic ranking |
| `status` | `varchar` | `draft`, `pending_review`, `active`, `paused`, `occupied`, `removed` |
| `created_at` | `timestamptz` | Publish/create time |
| `updated_at` | `timestamptz` | Last modification |

### 6. `listing_media`
Photos and short video tours belonging to a listing.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Media asset ID |
| `listing_id` | `uuid` FK → `listings.id` | Parent listing |
| `media_type` | `varchar` | `image`, `video` |
| `object_key` | `text` | S3-compatible storage key |
| `thumbnail_key` | `text` nullable | Generated preview key |
| `perceptual_hash` | `varchar` nullable | Helps detect duplicate/stolen photos across scam listings |
| `exif_stripped` | `boolean` | Must be `true` before becoming `active` |
| `moderation_status` | `varchar` | `pending`, `approved`, `flagged`, `rejected` |
| `sort_order` | `smallint` | Display order |
| `created_at` | `timestamptz` | Upload timestamp |

### 7. `posts`
Instagram-style social feed content (room tours, flat life, area tips, stories).

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Post ID |
| `author_id` | `uuid` FK → `users.id` | Creator |
| `post_format` | `varchar` | `photo`, `short_video`, `story` |
| `caption` | `text` | Text caption |
| `media_keys` | `jsonb` | Ordered list of EXIF-stripped storage keys |
| `hashtags` | `text[]` | Indexed tags (e.g., `#RoomTour`, `#FlatLife`) |
| `location_tag` | `varchar` nullable | General neighborhood tag (never exact private address) |
| `embedding` | `vector` nullable | `pgvector` embedding for discovery & duplicate detection |
| `expires_at` | `timestamptz` nullable | Set to +24h for ephemeral `story` format |
| `moderation_status` | `varchar` | `pending`, `approved`, `flagged`, `removed` |
| `created_at` | `timestamptz` | Publish timestamp |

### 8. `comments`
Threaded comments on social feed posts.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Comment ID |
| `post_id` | `uuid` FK → `posts.id` | Parent post |
| `author_id` | `uuid` FK → `users.id` | Commenter |
| `parent_comment_id` | `uuid` nullable, FK → `comments.id` | Supports one level of replies |
| `body` | `text` | Comment text (moderated for spam/harassment) |
| `moderation_status` | `varchar` | `active`, `flagged`, `removed` |
| `created_at` | `timestamptz` | Creation time |

### 9. `likes`
Unified lightweight engagement table (likes/saves/upvotes).

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Interaction ID |
| `user_id` | `uuid` FK → `users.id` | Acting user |
| `target_type` | `varchar` | `post`, `comment`, `listing_save`, `solution_upvote`, `profile_shortlist` |
| `target_id` | `uuid` | Target entity ID |
| `created_at` | `timestamptz` | Timestamp (unique constraint on `user_id, target_type, target_id`) |

### 10. `follows`
User-to-user or user-to-locality follow graph.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Follow edge ID |
| `follower_id` | `uuid` FK → `users.id` | User following |
| `target_type` | `varchar` | `user`, `hashtag`, `locality` |
| `target_ref` | `varchar` | Target user UUID or normalized tag/locality slug |
| `created_at` | `timestamptz` | Timestamp |

### 11. `conversations`
Direct chat threads, also governing **mutual-consent address reveal** and **stay verification**.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Conversation ID |
| `participant_a_id` | `uuid` FK → `users.id` | First participant |
| `participant_b_id` | `uuid` FK → `users.id` | Second participant |
| `listing_id` | `uuid` nullable, FK → `listings.id` | Optional linked listing |
| `consent_reveal_a` | `boolean` | Participant A opted in to reveal/receive exact address |
| `consent_reveal_b` | `boolean` | Participant B opted in |
| `address_reveal_mutual` | `boolean` | Derived/enforced `true` only when both consent flags are `true` |
| `address_revealed_at` | `timestamptz` nullable | Audit timestamp of mutual reveal |
| `stay_confirmed_a` | `boolean` | Both confirm actual shared stay / tenancy |
| `stay_confirmed_b` | `boolean` | Both confirm actual shared stay / tenancy |
| `stay_start_date` | `date` nullable | Confirmed move-in date |
| `stay_end_date` | `date` nullable | Move-out date (unlocks review window) |
| `status` | `varchar` | `open`, `archived`, `blocked` |
| `created_at` | `timestamptz` | Thread start time |

### 12. `messages`
Individual chat messages within a conversation (partitionable by month).

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Message ID |
| `conversation_id` | `uuid` FK → `conversations.id` | Parent thread |
| `sender_id` | `uuid` FK → `users.id` | Sender |
| `message_type` | `varchar` | `text`, `system_event`, `consent_request`, `template_card` |
| `body` | `text` | Message content (scam-link / pre-visit fee heuristic warnings supported) |
| `read_at` | `timestamptz` nullable | Read receipt timestamp |
| `created_at` | `timestamptz` | Sent timestamp |

### 13. `problems`
Roommate Problem-Solving Hub threads and mediation sessions.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Problem ID |
| `author_id` | `uuid` FK → `users.id` | Creator (masked publicly if `is_anonymous = true`) |
| `topic` | `varchar` | `rent_split`, `cleanliness`, `noise`, `bills`, `guests`, `landlord_dispute`, `repairs`, `deposit_refund`, `conflict` |
| `mode` | `varchar` | `community_qa`, `ai_guide`, `neutral_mediation` |
| `title` | `varchar` | Issue summary (screened for doxxing/names) |
| `description` | `text` | Context (PII redacted before AI calls) |
| `is_anonymous` | `boolean` | Hides author identity in public hub views |
| `legal_disclaimer_shown` | `boolean` | Confirms `"not legal advice"` notice was displayed |
| `embedding` | `vector` nullable | `pgvector` embedding for similar-problem lookup |
| `status` | `varchar` | `open`, `resolved`, `moderated_hidden` |
| `created_at` | `timestamptz` | Created timestamp |

### 14. `solutions`
Community answers, reusable templates, and neutral AI mediation outputs.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Solution ID |
| `problem_id` | `uuid` FK → `problems.id` | Parent problem |
| `author_id` | `uuid` nullable, FK → `users.id` | Null when `solution_type = ai_assistant` |
| `solution_type` | `varchar` | `community_answer`, `template`, `ai_assistant`, `mediation_summary` |
| `body` | `text` | Step-by-step guidance, template text, or neutral summary |
| `not_legal_advice_label` | `boolean` | Always `true` for AI/dispute outputs |
| `upvote_count` | `int` | Denormalized upvote counter |
| `verified_helpful` | `boolean` | Badge awarded via community threshold or moderator review |
| `moderation_status` | `varchar` | `active`, `flagged`, `removed` |
| `created_at` | `timestamptz` | Timestamp |

### 15. `reviews`
Two-sided, verified-stay-only reviews for roommates, owners, and properties.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Review ID |
| `conversation_id` | `uuid` FK → `conversations.id` | Anchors verified stay record |
| `reviewer_id` | `uuid` FK → `users.id` | Author of review |
| `reviewer_role` | `varchar` | `tenant`, `roommate`, `owner_pg` |
| `subject_type` | `varchar` | `user`, `listing` |
| `subject_id` | `uuid` | Target user or listing UUID |
| `stay_verified` | `boolean` | Must be `true` before status can become `published` |
| `overall_rating` | `smallint` | `1–5` |
| `category_ratings` | `jsonb` | Structured sub-scores (e.g., cleanliness, communication, deposit fairness, maintenance speed) |
| `body` | `text` | Written review (checked for duplicate/defamatory phrasing) |
| `public_reply_text` | `text` nullable | **Single public reply** allowed from the reviewed side |
| `public_reply_at` | `timestamptz` nullable | Reply timestamp (enforces max 1 reply) |
| `fraud_signal_score` | `numeric` | Internal fake-review risk indicator (not shown publicly as guilt) |
| `status` | `varchar` | `pending_verification`, `published`, `under_review`, `removed_appeal` |
| `created_at` | `timestamptz` | Submission timestamp |

### 16. `location_reports`
Multi-source neutral intelligence report for a listing or neighborhood cell.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Report ID |
| `listing_id` | `uuid` nullable, FK → `listings.id` | Nullable for standalone neighborhood reports |
| `area_cell_id` | `varchar` | Geospatial grid/ward identifier (e.g., H3/hex or ward ID) |
| `location_section` | `jsonb` | Distances to metro, bus, hospital, market, POIs |
| `feasibility_section` | `jsonb` | Peak/off-peak commute, safety indicators, flood risk, power/water reliability |
| `rent_benchmark_section` | `jsonb` | Asking rent vs. area median/range, `sample_size`, date window, or `"insufficient data"` |
| `food_section` | `jsonb` | Nearby messes, restaurants, groceries, delivery coverage, estimated monthly cost |
| `environment_section` | `jsonb` | AQI, noise, greenery, cleanliness, neighborhood vibe notes |
| `owner_section` | `jsonb` | Verification badges, response time, verified-stay ratings, resolved/open issues |
| `pros_list` | `jsonb` | Side-by-side factual positives |
| `cons_list` | `jsonb` | Side-by-side factual caveats/negatives |
| `overall_livability_score` | `numeric` nullable | `0–100`, nullable if insufficient cross-section coverage |
| `overall_confidence` | `varchar` | `high`, `medium`, `low`, `insufficient_data` |
| `source_ids` | `uuid[]` | References to `data_sources.id` |
| `generated_at` | `timestamptz` | Report computation time |
| `expires_at` | `timestamptz` | Respects strictest source cache TTL |

### 17. `data_sources`
Registry of every approved official API, open dataset, or internal data feed. Enforces license compliance and multi-source transparency.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Data source ID |
| `name` | `varchar` | E.g., `OpenStreetMap`, `OpenAQ`, `Open-Meteo`, `RoomieLink Verified Listings` |
| `category` | `varchar` | `maps_poi`, `routing`, `air_quality`, `weather_flood`, `safety`, `rent_internal`, `reviews` |
| `license_type` | `varchar` | E.g., `ODbL`, `CC BY 4.0`, `Commercial API ToS`, `Internal First-Party` |
| `terms_url` | `text` | Link to provider licensing/terms documentation |
| `attribution_text` | `text` | Required UI attribution string |
| `max_cache_ttl_hours` | `int` | Maximum permitted cache duration |
| `reliability_tier` | `smallint` | `1–3` weight tier used in neutrality formulas |
| `last_verified_at` | `timestamptz` | Last manual legal/availability audit |
| `is_active` | `boolean` | Kill-switch for broken or deprecated sources |

### 18. `score_audit_logs`
Append-only transparency ledger supporting explainability, bias audits, and user appeals.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Audit log entry ID |
| `subject_type` | `varchar` | `compatibility_pair`, `listing_livability`, `owner_rating`, `roommate_rating` |
| `subject_id` | `varchar` | Entity ID or hashed pair ID |
| `formula_version` | `varchar` | E.g., `compat_v0.1`, `livability_v0.1` |
| `computed_score` | `numeric` nullable | Resulting score (null when `"insufficient data"`) |
| `confidence_level` | `varchar` | `high`, `medium`, `low`, `insufficient_data` |
| `input_snapshot` | `jsonb` | Redacted snapshot of weights, sub-scores, sample sizes (no protected traits, no raw PII) |
| `source_ids` | `uuid[]` | Sources contributing to this computation |
| `appeal_status` | `varchar` | `none`, `appealed`, `upheld`, `adjusted` |
| `created_at` | `timestamptz` | Immutable timestamp |

### 19. `reports_flags`
Unified trust & safety queue for automated flags, user reports, and score/review appeals.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Ticket ID |
| `reporter_id` | `uuid` nullable, FK → `users.id` | Null if generated by automated detector |
| `target_type` | `varchar` | `post`, `comment`, `listing`, `review`, `user`, `message`, `score_audit_log` |
| `target_id` | `uuid` | Flagged entity ID |
| `detection_source` | `varchar` | `user_report`, `auto_spam_nsfw`, `auto_fake_review`, `auto_discrimination`, `appeal` |
| `reason_code` | `varchar` | `spam`, `nsfw`, `scam`, `discrimination`, `defamation`, `fake_review`, `doxxing`, `score_dispute`, `other` |
| `evidence_snapshot` | `jsonb` | Frozen copy of text/signals (e.g., duplicate-text hash, burst count, hashed IP/device cluster indicator) |
| `assigned_mod_id` | `uuid` nullable, FK → `users.id` | Handling moderator |
| `status` | `varchar` | `open`, `investigating`, `resolved_action_taken`, `resolved_no_action`, `escalated` |
| `resolution_note` | `text` nullable | Written reasoning shared in appeals |
| `created_at` | `timestamptz` | Ticket creation time |
| `resolved_at` | `timestamptz` nullable | Resolution timestamp (tracks `<= 24h` SLA) |

### 20. `notifications`
In-app, email, and push notification log (partitionable by month).

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Notification ID |
| `user_id` | `uuid` FK → `users.id` | Recipient |
| `type` | `varchar` | `new_match`, `chat_message`, `consent_request`, `review_unlocked`, `solution_reply`, `appeal_update`, `safety_alert` |
| `channel` | `varchar` | `in_app`, `email`, `push` |
| `payload` | `jsonb` | Safe display summary (never includes unconsented exact address or raw dispute details) |
| `is_read` | `boolean` | Read flag |
| `sent_at` | `timestamptz` nullable | Delivery timestamp |
| `created_at` | `timestamptz` | Created timestamp |

---

## 4. Planned Indexing & Retention Highlights

- **Spatial queries:** `GIST` index on `listings.approx_point` and `profiles.work_or_college_point`.
- **Semantic & duplicate detection:** `HNSW` index (`pgvector`) on `posts.embedding` and `problems.embedding`.
- **Hot feed & inbox reads:** Composite B-tree indexes on `(moderation_status, created_at DESC)` for `posts` and `(conversation_id, created_at DESC)` for `messages`.
- **Anti-fraud lookups:** Partial indexes on `reviews(subject_id, created_at)` and `listing_media(perceptual_hash)`.
- **Retention & privacy:**
  - `posts` with `post_format = 'story'` expire after 24 hours (soft-delete + object-storage lifecycle rule).
  - Account deletion cascades/anonymizes PII across `users`, `profiles`, `messages`, and `notifications`, while retaining anonymized aggregate metrics where lawful (flag exact legal retention periods for counsel review before launch).
  - Raw hashed IP/device signals used for fake-review checks in `reports_flags` are kept strictly internal and purged on a fixed rolling window (e.g., 90 days) unless frozen for an active dispute.
