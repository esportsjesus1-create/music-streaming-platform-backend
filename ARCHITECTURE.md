# Architecture

> Target architecture for `music-streaming-platform-backend`  
> This document describes the layered design, proposed folder layout, and data model sketch.

---

## 1. Proposed Target Folder Layout

```
music-streaming-platform-backend/
│
├── src/
│   ├── api/                    # HTTP layer — routes + controllers
│   │   ├── middleware/         # Auth guards, validation, rate-limit, error handler
│   │   ├── routes/             # Express Router files grouped by domain
│   │   │   ├── auth.routes.js
│   │   │   ├── users.routes.js
│   │   │   ├── tracks.routes.js
│   │   │   ├── albums.routes.js
│   │   │   ├── artists.routes.js
│   │   │   ├── playlists.routes.js
│   │   │   ├── search.routes.js
│   │   │   ├── billing.routes.js
│   │   │   └── social.routes.js
│   │   └── controllers/        # Thin handlers: parse request → call service → send response
│   │
│   ├── services/               # Business logic — orchestration, rules, transformations
│   │   ├── auth.service.js
│   │   ├── catalog.service.js
│   │   ├── streaming.service.js
│   │   ├── playlist.service.js
│   │   ├── search.service.js
│   │   ├── recommendation.service.js
│   │   ├── billing.service.js
│   │   └── notification.service.js
│   │
│   ├── db/                     # Data-access layer — repositories + models
│   │   ├── models/             # Mongoose schemas / Sequelize models
│   │   │   ├── User.js
│   │   │   ├── Track.js
│   │   │   ├── Album.js
│   │   │   ├── Artist.js
│   │   │   ├── Playlist.js
│   │   │   ├── PlayHistory.js
│   │   │   ├── Subscription.js
│   │   │   └── Genre.js
│   │   ├── repositories/       # Query abstractions (find, create, aggregate)
│   │   └── seeds/              # Seed / fixture data for dev & testing
│   │
│   ├── streaming/              # Audio delivery subsystem
│   │   ├── transcoder.js       # FFmpeg / media pipeline integration
│   │   ├── storage.js          # S3 / object-store adapter
│   │   └── urlSigner.js        # Signed/expiring stream URL generation
│   │
│   ├── workers/                # Background job processors
│   │   ├── queue.js            # BullMQ / Agenda queue setup
│   │   ├── transcode.worker.js # Audio transcoding jobs
│   │   ├── email.worker.js     # Transactional email jobs
│   │   └── analytics.worker.js # Async event aggregation
│   │
│   ├── config/                 # App configuration & env validation
│   │   ├── index.js            # Central config object (validated with Joi/zod)
│   │   ├── database.js         # DB connection (existing)
│   │   ├── redis.js            # Redis client factory
│   │   └── logger.js           # Structured logger (pino)
│   │
│   └── utils/                  # Pure helpers (pagination, slugify, etc.)
│
├── infra/                      # Infrastructure-as-Code & container configs
│   ├── Dockerfile
│   ├── docker-compose.yml      # Local dev stack (Mongo, Redis, MinIO)
│   ├── nginx/                  # Reverse-proxy config (optional)
│   └── terraform/              # Cloud provisioning (future)
│
├── docs/                       # Additional documentation
│   ├── openapi.yaml            # OpenAPI 3.1 spec
│   ├── adr/                    # Architecture Decision Records
│   └── diagrams/               # C4, sequence diagrams (PlantUML/Mermaid)
│
├── tests/
│   ├── unit/                   # Unit tests (services, utils)
│   ├── integration/            # API integration tests (supertest)
│   └── fixtures/               # Shared test data
│
├── .github/
│   └── workflows/
│       ├── ci.yml              # Lint + test + build on PR
│       └── deploy.yml          # Deploy on merge to main
│
├── server.js                   # Entry point (unchanged — bootstraps app)
├── package.json
├── .env.example
├── .eslintrc.js
├── jest.config.js
├── REPO_AUDIT.md
├── ARCHITECTURE.md
└── ROADMAP.md
```

### Rationale

| Directory | Why |
|-----------|-----|
| `src/api/` | Isolates HTTP concerns (routes, controllers, middleware) from business logic. Makes it easy to swap frameworks or add GraphQL later. |
| `src/services/` | Single place for business rules. Controllers stay thin; services are unit-testable without HTTP. |
| `src/db/` | Repository pattern decouples queries from services. Enables swapping Mongoose for Sequelize/Prisma without touching service code. |
| `src/streaming/` | Audio delivery is a distinct subsystem with its own complexity (transcoding, storage, signed URLs). Separating it prevents coupling with CRUD logic. |
| `src/workers/` | Background jobs (transcoding, emails, analytics) run in separate processes. Keeping them in one folder clarifies what runs outside the request cycle. |
| `infra/` | Infrastructure lives outside `src/` — Docker, Terraform, nginx. Keeps app code clean. |
| `docs/` | Centralizes specs (OpenAPI), ADRs, and diagrams. |
| `tests/` | Flat `unit/` + `integration/` split mirrors common Node.js conventions and aligns with Jest config. |

---

## 2. Layered Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     CLIENT (Frontend)                     │
└──────────────────────────┬───────────────────────────────┘
                           │ HTTPS
┌──────────────────────────▼───────────────────────────────┐
│  API LAYER  (src/api/)                                   │
│  • Express routes & controllers                          │
│  • Input validation (express-validator / zod)            │
│  • Auth middleware (JWT verification)                    │
│  • Rate limiting                                         │
│  • Response serialization                                │
└──────────────────────────┬───────────────────────────────┘
                           │ function calls
┌──────────────────────────▼───────────────────────────────┐
│  SERVICE LAYER  (src/services/)                          │
│  • Business rules & orchestration                        │
│  • Transaction boundaries                                │
│  • Event emission (for workers)                          │
│  • External API integrations (Stripe, email, etc.)       │
└────────────┬─────────────────────────────┬───────────────┘
             │                             │
   function calls                    enqueue jobs
             │                             │
┌────────────▼────────────┐  ┌─────────────▼──────────────┐
│  REPOSITORY LAYER       │  │  WORKER LAYER              │
│  (src/db/repositories/) │  │  (src/workers/)            │
│  • Query building       │  │  • Transcoding             │
│  • Data mapping         │  │  • Email dispatch          │
│  • Aggregations         │  │  • Analytics rollups       │
└────────────┬────────────┘  └─────────────────────────────┘
             │
┌────────────▼────────────┐
│  DATABASE LAYER         │
│  (MongoDB / PostgreSQL) │
│  + Redis cache          │
│  + S3 object store      │
└─────────────────────────┘
```

### Key Principles

1. **Unidirectional dependency** — each layer only imports from the layer directly below it.
2. **Thin controllers** — controllers parse HTTP input and delegate to services; no business logic in routes.
3. **Services own transactions** — a single service method = one logical unit of work.
4. **Repositories abstract storage** — services never import `mongoose` directly; they call repository methods.
5. **Workers are event-driven** — services emit events / enqueue jobs; workers consume them asynchronously.
6. **Config is centralized** — a single validated config object; no scattered `process.env` access.

---

## 3. Data Model Sketch

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│    User      │       │   Artist     │       │    Genre     │
├──────────────┤       ├──────────────┤       ├──────────────┤
│ _id          │       │ _id          │       │ _id          │
│ email        │──┐    │ name         │       │ name         │
│ passwordHash │  │    │ bio          │       │ slug         │
│ displayName  │  │    │ imageUrl     │       │ color        │
│ avatarUrl    │  │    │ verified     │       └──────────────┘
│ role         │  │    │ genres[]     │──────────────┘
│ subscription │  │    │ monthlyListeners│
│ createdAt    │  │    └──────────────┘
└──────────────┘  │           │
       │          │           │ 1:N
       │          │    ┌──────▼───────┐       ┌──────────────┐
       │          │    │    Album     │       │    Track     │
       │          │    ├──────────────┤       ├──────────────┤
       │          │    │ _id          │  1:N  │ _id          │
       │          │    │ title        │──────▶│ title        │
       │          │    │ artist       │       │ album        │
       │          │    │ coverUrl     │       │ artist       │
       │          │    │ releaseDate  │       │ duration     │
       │          │    │ trackCount   │       │ audioUrl     │
       │          │    └──────────────┘       │ playCount    │
       │          │                           │ genres[]     │
       │          │                           │ bpm          │
       │          │                           └──────────────┘
       │          │                                  │
       │          │    ┌──────────────┐              │
       │          └───▶│  Playlist    │              │
       │               ├──────────────┤              │
       │               │ _id          │              │
       │               │ owner (User) │              │
       │               │ title        │              │
       │               │ description  │              │
       │               │ tracks[]     │◀─────────────┘
       │               │ isPublic     │
       │               │ collaborative│
       │               └──────────────┘
       │
       │          ┌──────────────┐       ┌──────────────────┐
       └─────────▶│ PlayHistory  │       │  Subscription    │
                  ├──────────────┤       ├──────────────────┤
                  │ _id          │       │ _id              │
                  │ user         │       │ user             │
                  │ track        │       │ plan (free/prem) │
                  │ playedAt     │       │ stripeCustomerId │
                  │ durationMs   │       │ currentPeriodEnd │
                  │ source       │       │ status           │
                  └──────────────┘       └──────────────────┘
```

### Index Strategy (MongoDB)

| Collection | Indexes |
|------------|---------|
| users | `email` (unique), `role` |
| artists | `name` (text), `genres` |
| albums | `artist`, `releaseDate` |
| tracks | `artist`, `album`, `title` (text), `genres`, `playCount` (desc) |
| playlists | `owner`, `isPublic`, `title` (text) |
| playHistory | `user` + `playedAt` (compound, desc), `track` |
| subscriptions | `user` (unique), `currentPeriodEnd` |

---

## 4. Key Architectural Decisions

| # | Decision | Rationale |
|---|----------|-----------|
| ADR-001 | MongoDB as primary datastore | Flexible schema suits evolving catalog; Mongoose already declared |
| ADR-002 | Redis for caching + session store | Low-latency reads for trending/charts; pub/sub for real-time |
| ADR-003 | S3-compatible object storage for audio | Proven scalability; signed URLs for secure streaming |
| ADR-004 | BullMQ for background jobs | Redis-backed, supports retries, priorities, rate-limiting |
| ADR-005 | JWT (access + refresh tokens) | Stateless auth for horizontal scaling; refresh token rotation for security |
| ADR-006 | OpenAPI spec as source of truth | Enables code-gen, client SDKs, and automated contract tests |
| ADR-007 | Pino for structured logging | JSON output, low overhead, compatible with log aggregators |

---

## 5. Future Considerations

- **GraphQL gateway** — could layer on top of REST for frontend flexibility.
- **gRPC internal services** — if backend splits into microservices (recommendation engine, transcoding service).
- **Event sourcing for play history** — enables replay and complex analytics.
- **CDN edge caching** — CloudFront / Cloudflare for audio chunks close to users.
- **WebSocket** — real-time collaborative playlists, live activity feed.
