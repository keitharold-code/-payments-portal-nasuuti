# Decisions log
Format: date — decision — reason.

- 2026-11-27 — Scaffold created with Next.js, Prisma + SQLite — per CLAUDE.md stack.
- 2026-11-27 — Project lives in `oikos-demo/` subfolder of the existing repo — the repo root already holds an unrelated Vite/Supabase project (Shell Nasuuti Payments Portal); user chose the subfolder option.
- 2026-11-27 — `.gitignore` ignores `.env*` but un-ignores `.env.example` (`!.env.example`) — the example file must be committable.
- 2026-11-27 — Prisma 6 (not latest) pinned — stable `prisma-client-js` generator with SQLite `url = env(...)`.
