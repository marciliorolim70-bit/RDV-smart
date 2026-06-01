# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

- **rdv-smart** (`/`) — Brazilian Portuguese travel expense tracker (RDV = Relatório de Despesas de Viagem). React + Vite PWA. Data persisted in **Supabase** (tables: `expenses`, `settings`). Camera button does OCR/document scanning (Tesseract.js + pdfjs-dist + NFe XML). CSV + PDF export, category breakdown, balance card. Secrets: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`. Schema at `artifacts/rdv-smart/supabase-schema.sql`.
