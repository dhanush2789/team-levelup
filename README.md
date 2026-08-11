# CampusConnect

CampusConnect is a monorepo for a college community portal.

## Structure

- `apps/api` - Express backend with TypeScript
- `apps/web` - React + Vite frontend
- `packages/shared-types` - shared TypeScript types
- `database/schema.sql` - Postgres schema
- `database/seed/seed.sql` - demo seed data
- `docker-compose.yml` - Postgres + Redis local services

## Local setup

1. Copy `.env.example` to `.env`
2. Start local services:
   ```bash
   docker-compose up -d
   ```
3. Install dependencies:
   ```bash
   npm install
   npm install --workspace @campusconnect/api
   npm install --workspace @campusconnect/web
   ```
4. Run database seed after Postgres is ready:
   ```bash
   docker exec -i $(docker ps --filter "ancestor=ankane/pgvector:latest" --format "{{.ID}}") psql -U campusconnect -d campusconnect -f /docker-entrypoint-initdb.d/database/seed/seed.sql
   ```
5. Start development servers:
   ```bash
   npm run dev
   ```

## Phase 1 status

- Monorepo scaffold complete
- Docker Compose with Postgres + `pgvector` and Redis configured
- Basic API routes for auth, clubs, events, announcements, feed, notifications, opportunities
- Minimal React UI for landing, feed, clubs, and events
