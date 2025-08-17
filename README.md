# Betting Starter (Free-to-play)

This is a minimal starter to run locally. It contains:
- apps/api (NestJS + Prisma)
- apps/web (Next.js user PWA)
- apps/admin (Next.js admin)

## Quick start (recommended - Docker)
1. Copy `.env.example` to `.env` and adjust values.
2. Run `docker compose up --build`
3. After services start, run migrations:
   `docker compose exec api npx prisma migrate deploy || true`
4. Open:
   - User site: http://localhost:3000
   - Admin: http://localhost:3001
   - API: http://localhost:4000

This is a demo free-to-play setup. If you plan to operate with real money, seek legal counsel and integrate KYC, geoblocking, and licensed payment providers.
