# Agent instructions — Fairhour

## Project
Fairhour: open-source, self-hostable time tracking that computes exactly what
to put on an invoice (taxable base, contributions, VAT, withholding, stamp duty,
total and net payable). Pluggable tax engine, Italy first.

## Stack
- TypeScript monorepo managed with pnpm (corepack), Node.js >= 22.18
- Web app: Next.js. Desktop app: Tauri. Docs site: apps/docs (GitHub Pages)
- Database: Postgres via Docker; Mailpit for email in development

## Packages
- @fairhour/money: exact bigint money arithmetic
- @fairhour/core: DST-safe durations, 6/15/30-minute rounding, rates, budgets,
  quick add, invoice drafts
- @fairhour/tax-core: rule pipeline, explanation trace, JSON snapshots,
  conformance suite
- @fairhour/tax-pack-it: Italian pack (forfettario and ordinario)
- @fairhour/tax-pack-generic: generic VAT pack

## Before you start
1. Read README.md, plus AGENTS.md, CLAUDE.md and CONTRIBUTING.md if they exist.
   Their rules take priority over this file.
2. Read the relevant files in docs/design/ for the area you touch
   (e.g. docs/design/tax-engine.md for money and tax code).
3. Check the root package.json for the exact script names
   (test, lint, typecheck, build).

## Commands
- Install: pnpm install
- Database: docker compose up -d, then pnpm db:migrate && pnpm db:seed
- Tests: pnpm test (verify the name in package.json)

## Rules
- NEVER use floating point for money: always use @fairhour/money.
- Tax packs must keep passing the conformance suite and golden fixtures.
  Update snapshots only when the change is intended by the issue.
- If you change a published package, add a changeset file in .changeset/,
  written by hand (do not run interactive commands). Format:
    ---
    "@fairhour/core": patch
    ---
    Short description of the change.
- Licensing: apps are AGPL-3.0; money, tax-core and tax-pack-* are MIT.
  Do not copy AGPL code into the MIT packages.
- Follow the existing code style. Write code and comments in English.
- Add tests for every change.
- Do not modify anything in .github/. Do not add dependencies unless necessary.

## Done means
Typecheck, lint and all tests pass.
