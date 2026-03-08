# Soundtrack Moodboard

A playful client-side app where you build “moodboards” made of colors, adjectives, and short notes, then pair each board with a generated mini playlist of embedded audio previews (user-provided links or local files) and a simple animated visualizer. Create, edit, and reorder boards, tag them (e.g., “focus”, “rainy”, “hype”), and search/filter your library; everything is saved to localStorage. Includes a “Shuffle a Vibe” mode that randomly combines a color palette + prompt words + animation style to spark new boards, with clear modular components for boards, tags, audio slots, and the visualizer.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
