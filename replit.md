# Pulseify

A full-stack music streaming app powered by Spotify's API and YouTube/yt-dlp for audio streaming, with JWT authentication and a PostgreSQL database for user libraries, playlists, and play history.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/pulseify run dev` — run the frontend (port 19979)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 19 + Vite 7, TailwindCSS v4, Framer Motion, Wouter, TanStack Query
- API: Express 5 + esbuild bundle
- DB: PostgreSQL + Drizzle ORM
- Auth: JWT (via `jsonwebtoken`, secret from `SESSION_SECRET` env var)
- Validation: Zod v4 (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Streaming: YouTube via `@distube/ytdl-core` + `play-dl` + `yt-dlp` binary at `artifacts/api-server/bin/yt-dlp`

## Where things live

- `lib/api-spec/openapi.yaml` — single source of truth for all API contracts
- `lib/api-client-react/src/generated/` — generated React Query hooks (do not edit)
- `lib/api-zod/src/generated/` — generated Zod schemas (do not edit)
- `lib/db/src/schema/index.ts` — Drizzle ORM schema (users, likedTracks, playHistory, playlists, playlistTracks)
- `artifacts/pulseify/src/` — React frontend
- `artifacts/api-server/src/` — Express API backend
- `artifacts/api-server/src/lib/spotify.ts` — Spotify API client
- `artifacts/api-server/src/lib/youtube.ts` — YouTube streaming lib
- `artifacts/api-server/src/routes/` — Express route handlers

## Architecture decisions

- **OpenAPI-first**: all contracts live in `lib/api-spec/openapi.yaml`; hooks and Zod schemas are generated from it. Never hand-write API client code.
- **Monorepo with path routing**: Pulseify frontend at `/`, API server at `/api` — routed by the shared Replit proxy.
- **JWT auth**: stateless bearer tokens, secret is `SESSION_SECRET` env var (falls back to a default in dev). No sessions/cookies.
- **esbuild bundle**: the API server compiles to a single `dist/index.mjs` bundle for fast startup.
- **yt-dlp binary**: `artifacts/api-server/bin/yt-dlp` is a pre-downloaded Linux x64 binary used for YouTube streaming. Must be executable (`chmod +x`).

## Product

- Home page with featured tracks, new releases, and trending music from Spotify
- Search, explore by category/mood, trending tracks
- Full music player with queue, shuffle, repeat, and audio visualizer
- User library: liked songs, recently played, playlist management
- User auth: register, login, profile
- YouTube audio streaming via yt-dlp fallback

## Required Environment Variables

- `DATABASE_URL` — Postgres connection string (auto-set by Replit DB)
- `SESSION_SECRET` — JWT signing secret (set in Replit Secrets)
- `SPOTIFY_CLIENT_ID` — Spotify app client ID
- `SPOTIFY_CLIENT_SECRET` — Spotify app client secret

## User preferences

- Spotify credentials must be added as Replit Secrets before music data loads

## Gotchas

- Run `pnpm --filter @workspace/api-spec run codegen` after any OpenAPI spec change, before editing frontend code
- The `yt-dlp` binary in `artifacts/api-server/bin/` must have execute permissions
- `lib/db/src/index.ts` throws at import if `DATABASE_URL` is not set — always provision the DB first
- Vite fs.strict is set to `false` with an allow list for the monorepo root — needed for workspace lib resolution

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
