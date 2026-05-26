# Roadmap

> Phased plan to evolve this repo from scaffold to production-grade music streaming backend.  
> Each milestone builds on the previous; no milestone should be started until its predecessor is merged and stable.

---

## Milestone 0 — Developer Experience & CI (1 week)

**Goal:** Make the repo contributable and enforce quality gates.

| Task | Details |
|------|---------|
| Dockerized local stack | `docker-compose.yml` with MongoDB, Redis, MinIO (S3-compat) |
| ESLint + Prettier config | Enforce consistent style |
| Jest config + first smoke test | `GET /api/health` returns 200 |
| GitHub Actions CI | Lint → Test → Build on every PR |
| Environment validation | `src/config/index.js` validates required env vars on startup (Joi / zod) |
| Structured logging | Replace morgan with pino; JSON output in prod |
| Pre-commit hooks | Husky + lint-staged |
| OpenAPI stub | `docs/openapi.yaml` with info + servers block |

**Exit criteria:** `npm test` passes in CI; local `docker compose up` starts all infra.

---

## Milestone 1 — Auth & User Management (1–2 weeks)

**Goal:** Users can register, log in, and manage profiles.

| Task | Details |
|------|---------|
| User model | email, passwordHash, displayName, avatarUrl, role, createdAt |
| Auth service | register, login (bcrypt + JWT access/refresh), logout (token blacklist in Redis) |
| Auth routes | `POST /api/auth/register`, `login`, `logout`, `GET /api/auth/me` |
| Auth middleware | `requireAuth` (verify JWT), `requireRole('admin')` |
| User profile routes | `GET/PUT /api/user/profile`, `GET /api/user/stats` |
| Password reset | Email-based flow (token + expiry) |
| Rate limiting | `express-rate-limit` on auth endpoints |
| Integration tests | Register → login → access protected route |

**Exit criteria:** Full auth lifecycle working; 90%+ test coverage on auth service.

---

## Milestone 2 — Catalog (Artists, Albums, Tracks, Genres) (2 weeks)

**Goal:** Content can be created, queried, and browsed.

| Task | Details |
|------|---------|
| Models | Artist, Album, Track, Genre (see ARCHITECTURE.md data model) |
| Repositories | CRUD + pagination + filtering for each entity |
| Services | Catalog service with validation, slug generation, relationship management |
| Routes | All `/api/artists`, `/api/albums`, `/api/tracks`, `/api/genres` endpoints |
| Seed script | Populate 50 artists, 200 albums, 1000 tracks for development |
| Admin guard | Only admin/artist roles can create/update catalog entries |
| Image upload | Multer + S3 for cover art |

**Exit criteria:** Can browse catalog via API with pagination; seed data available.

---

## Milestone 3 — Streaming & Playback (2 weeks)

**Goal:** Users can stream audio tracks with secure, expiring URLs.

| Task | Details |
|------|---------|
| Storage adapter | S3 upload/download with multipart support |
| URL signer | Generate pre-signed URLs (15-min expiry) for `GET /api/tracks/:id/stream` |
| Transcoder worker | BullMQ job: accept upload → transcode to 128k/256k/320k MP3 + HLS segments |
| Play recording | `POST /api/tracks/:id/play` increments count, writes PlayHistory |
| Bandwidth throttle | Limit stream bitrate per subscription tier |
| Audio upload route | Admin-only `POST /api/tracks/:id/audio` |

**Exit criteria:** Audio plays in browser via signed URL; play history recorded.

---

## Milestone 4 — Playlists & Library (1–2 weeks)

**Goal:** Users can curate personal collections.

| Task | Details |
|------|---------|
| Playlist model + repo | owner, title, description, tracks[], isPublic, collaborative |
| Playlist CRUD routes | Create, read, update, delete, add/remove tracks, reorder |
| Library service | Save/unsave tracks, albums, artists to user library |
| Favorites | `POST/DELETE /api/favorites/:id`, `GET /api/favorites` |
| Recently played | `GET /api/user/recently-played` (from PlayHistory) |
| Collaborative playlists | Invite by userId; multi-owner editing |

**Exit criteria:** User can create playlist, add tracks, view library; integration tests pass.

---

## Milestone 5 — Search & Discovery (1–2 weeks)

**Goal:** Fast, relevant search across all content.

| Task | Details |
|------|---------|
| Search index | Integrate Meilisearch (or Elasticsearch) |
| Indexing pipeline | On catalog write → sync to search index (via worker) |
| Search route | `GET /api/search?q=...&type=track,album,artist,playlist` |
| Autocomplete | Prefix-based suggestions endpoint |
| Trending | `GET /api/trending/tracks` — top N by play count in last 7 days |
| Browse by genre | `GET /api/genres/:slug/tracks` |

**Exit criteria:** Sub-200ms search latency on 1k-track dataset; trending updates daily.

---

## Milestone 6 — Recommendations & Personalization (2–3 weeks)

**Goal:** Serve personalized content based on listening history.

| Task | Details |
|------|---------|
| Listening history aggregation | Worker rolls up PlayHistory into user taste vectors |
| Collaborative filtering | Item-item similarity (cosine on co-listen counts) |
| Content-based signals | Genre/BPM/era affinity per user |
| Recommendation routes | `GET /api/recommendations/tracks`, `/playlists` |
| "Daily Mix" generation | Nightly worker creates personalized playlists |
| Radio endpoint | `GET /api/radio?seed=trackId` — infinite queue |

**Exit criteria:** Recommendations differ per user; A/B test framework scaffolded.

---

## Milestone 7 — Billing & Subscriptions (2 weeks)

**Goal:** Monetize with free/premium tiers via Stripe.

| Task | Details |
|------|---------|
| Subscription model | plan, stripeCustomerId, currentPeriodEnd, status |
| Stripe integration | Checkout session creation, customer portal |
| Webhook handler | `POST /api/billing/webhook` — handle invoice.paid, subscription.updated/deleted |
| Tier enforcement | Middleware checks subscription status; free tier gets ads + lower bitrate |
| Plan management routes | `GET /api/billing/plans`, `POST /api/billing/subscribe`, `POST /api/billing/cancel` |
| Invoice history | `GET /api/billing/invoices` |

**Exit criteria:** Can subscribe via Stripe test mode; tier-gated streaming verified.

---

## Milestone 8 — Social & Real-Time (1–2 weeks)

**Goal:** Social features and live activity.

| Task | Details |
|------|---------|
| Follow system | Follow/unfollow artists and users |
| Activity feed | "X listened to Y", "X created playlist Z" |
| WebSocket gateway | Socket.io for live feed + now-playing status |
| Friends | Add/remove friends, friend activity feed |
| Share | Generate shareable links for tracks/playlists |

**Exit criteria:** Activity feed populates in real-time; friend list functional.

---

## Milestone 9 — Observability & Hardening (1 week)

**Goal:** Production-ready reliability.

| Task | Details |
|------|---------|
| Health checks | Deep health (DB, Redis, S3 connectivity) |
| Prometheus metrics | Request latency, error rate, queue depth |
| Alerting rules | PagerDuty / Slack on error spike |
| Graceful shutdown | Drain connections on SIGTERM |
| Security audit | Helmet CSP, CORS lockdown, dependency audit (`npm audit`) |
| Load testing | k6 script for streaming + search endpoints |

**Exit criteria:** p99 < 200ms under 100 RPS; zero critical `npm audit` findings.

---

## Milestone 10 — Deployment & Infrastructure (1 week)

**Goal:** Automated deploy pipeline to cloud.

| Task | Details |
|------|---------|
| Production Dockerfile | Multi-stage build, non-root user |
| Terraform / Pulumi | Provision MongoDB Atlas, ElastiCache, S3, ECS/EKS |
| GitHub Actions deploy | On merge to main → build image → push ECR → deploy |
| CDN | CloudFront distribution for audio chunks |
| Domain + TLS | Custom domain, auto-renewed certs |
| Secrets management | AWS Secrets Manager / Vault integration |

**Exit criteria:** `git push` to main triggers zero-downtime deploy; rollback tested.

---

## Timeline Summary

| Milestone | Estimated Duration | Cumulative |
|-----------|--------------------|------------|
| M0 — DevEx & CI | 1 week | 1 week |
| M1 — Auth | 1–2 weeks | 2–3 weeks |
| M2 — Catalog | 2 weeks | 4–5 weeks |
| M3 — Streaming | 2 weeks | 6–7 weeks |
| M4 — Playlists & Library | 1–2 weeks | 7–9 weeks |
| M5 — Search | 1–2 weeks | 8–11 weeks |
| M6 — Recommendations | 2–3 weeks | 10–14 weeks |
| M7 — Billing | 2 weeks | 12–16 weeks |
| M8 — Social | 1–2 weeks | 13–18 weeks |
| M9 — Observability | 1 week | 14–19 weeks |
| M10 — Deploy | 1 week | 15–20 weeks |

**Total estimated:** 15–20 weeks to full production parity with a Spotify-like backend.

---

## Prioritization Notes

- **Milestones 0–4** deliver an MVP (auth + catalog + streaming + playlists) — enough to power the existing frontend.
- **Milestone 5** is high-impact/low-effort and dramatically improves UX.
- **Milestones 6–7** unlock monetization and retention.
- **Milestones 8–10** are polish / scale; defer if resources are tight.

Each milestone should produce a deployable increment — no "big bang" releases.
