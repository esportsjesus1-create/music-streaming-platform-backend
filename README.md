# Music Streaming Platform - Backend API

> **DEPRECATED** — This repo has been superseded by the unified backend in
> [`comet-spine-v3-clean/packages/backend`](https://gitlab.com/esportsjesus1-group/comet-spine-v3-clean/-/tree/limitless/packages/backend).
>
> All planned endpoints (auth, tracks, playlists, artists, albums, search,
> favorites, social, analytics) are fully implemented there using Prisma +
> PostgreSQL + Next.js API routes. This repo contained only an empty Express
> scaffold with zero implemented routes.
>
> **Do not develop here.** Use the unified backend instead.

## Migration Reference

| This repo planned | Unified backend location |
|-------------------|--------------------------|
| `/api/auth/*` | `packages/backend/src/domains/auth/` |
| `/api/tracks/*` | `packages/backend/src/domains/music/service.ts` → `/api/music/tracks` |
| `/api/artists/*` | `packages/backend/src/domains/music/service.ts` → `/api/music/artists` |
| `/api/playlists/*` | `packages/backend/src/domains/music/service.ts` → `/api/music/playlists` |
| `/api/user/profile` | `packages/backend/src/domains/profile/` → `/api/profile` |
| `/api/search` | `packages/backend/src/domains/search/` → `/api/search` |
| `/api/social/*` | `packages/backend/src/domains/people/` + `messaging/` |
| `/api/analytics/*` | `packages/backend/src/domains/analytics/` → `/api/analytics/creator` |
| `/api/favorites` | `packages/backend/src/domains/engagement/` (likes/watch-later) |

## Original Status

This repo was created as an initial Express.js scaffold but never had any routes
implemented beyond a health check endpoint. The single source file
(`src/config/database.js`) contained an unused Mongoose connection helper.
