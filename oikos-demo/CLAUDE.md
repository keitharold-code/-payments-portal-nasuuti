# Oikos demo — project rules

## What this is
A shareable demo of Oikos, a vehicle valuation report platform: structured inspection → review → e-sign → locked PDF with ID + QR → public verification with a tamper check. Demo only; not production.

## Source of truth
- Build brief: docs/BUILD_BRIEF.md (read before any new feature)
- Decisions log: DECISIONS.md (append every non-obvious choice)
- Architecture: ARCHITECTURE.md

## Stack (do not change without asking)
Next.js App Router, TypeScript (strict), Tailwind, Prisma + SQLite, pdf-lib or @react-pdf/renderer, qrcode, SHA-256 hashing. Deploy target: Vercel.

## Rules
- Plan first: for any feature touching more than 2 files, write a short plan and wait for approval.
- One feature per commit; conventional commit messages (feat:, fix:, chore:).
- Never edit an issued report — locking is a core rule; enforce it in the API, not just the UI.
- Data walls: every query is scoped by firmId. No exceptions.
- All data is fictional; all PDFs carry the "DEMO — not a real valuation" watermark.
- No real names of people, banks, firms or plates.
- Visual style: background #F1EFEA, ink #111111, accent #D52B1E (sparingly), grey #5F5E5A; Inter for UI, IBM Plex Mono for IDs and figures; 1–2px rules, no shadows, gradients, emoji or rounded cards.
- If a rule in the brief is ambiguous, ask — don't guess.

## Commands
- npm run dev — local server
- npm run seed — load demo data
- npm run reset — wipe and reseed
- npm run lint && npm run typecheck — run before every commit
