# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in a chat interface, and an AI (Claude via Vercel AI SDK) generates React/JSX code that renders in a sandboxed iframe preview. Components live in a virtual file system (nothing written to disk).

## Commands

- **Setup:** `npm run setup` (installs deps, generates Prisma client, runs migrations)
- **Dev server:** `npm run dev` (Next.js with Turbopack on port 3000)
- **Build:** `npm run build`
- **Lint:** `npm run lint`
- **Tests:** `npm test` (vitest with jsdom)
- **Run single test:** `npx vitest run src/components/chat/__tests__/MessageList.test.tsx`
- **DB reset:** `npm run db:reset`
- **Prisma generate:** `npx prisma generate` (after schema changes)
- **Prisma migrate:** `npx prisma migrate dev` (after schema changes)

## Architecture

### Core Data Flow

1. User sends a message via the chat interface (`ChatProvider` → `POST /api/chat`)
2. The API route creates a `VirtualFileSystem` from serialized file data sent by the client
3. `streamText` (Vercel AI SDK) calls Claude with two tools: `str_replace_editor` and `file_manager`
4. Tool calls manipulate the `VirtualFileSystem` on both server (for AI multi-step) and client (for live updates via `onToolCall` in `ChatProvider`)
5. The `PreviewFrame` component transforms JSX files via `@babel/standalone`, creates blob URLs with an import map, and renders them in a sandboxed iframe
6. For authenticated users, conversation and file state are persisted to SQLite via Prisma

### Key Abstractions

- **VirtualFileSystem** (`src/lib/file-system.ts`): In-memory file system with serialize/deserialize. Used on both server (API route) and client (React context). All generated files live here — nothing touches disk.
- **JSX Transformer** (`src/lib/transform/jsx-transformer.ts`): Transforms JSX/TSX via Babel in the browser, creates blob URLs, builds an import map. Third-party imports are resolved via `esm.sh`. Missing local imports get placeholder modules.
- **Mock Provider** (`src/lib/provider.ts`): When `ANTHROPIC_API_KEY` is not set, a `MockLanguageModel` returns static component code so the app works without an API key.

### AI Tools (given to Claude for component generation)

- **str_replace_editor** (`src/lib/tools/str-replace.ts`): view, create, str_replace, insert commands on the virtual FS
- **file_manager** (`src/lib/tools/file-manager.ts`): rename and delete operations on the virtual FS

### Context Providers

- **FileSystemProvider** (`src/lib/contexts/file-system-context.tsx`): Wraps `VirtualFileSystem`, manages selected file state, handles tool call side effects on the client
- **ChatProvider** (`src/lib/contexts/chat-context.tsx`): Wraps Vercel AI SDK's `useChat`, sends file system state with each request, tracks anonymous work in sessionStorage

### Routing

- `/` — Anonymous user landing or redirects authenticated users to their most recent project
- `/[projectId]` — Authenticated project page (redirects to `/` if not logged in)
- `/api/chat` — Streaming chat endpoint

### Auth

JWT-based sessions stored in httpOnly cookies (via `jose`). Passwords hashed with `bcrypt`. Middleware protects `/api/projects` and `/api/filesystem` routes. Server actions handle sign-up/sign-in/sign-out (`src/actions/index.ts`).

### Database

SQLite via Prisma. Schema at `prisma/schema.prisma`. Prisma client is generated to `src/generated/prisma/`. Two models: `User` and `Project`. Project stores messages and file system data as JSON strings.

## Key Conventions

- Path alias: `@/*` maps to `./src/*`
- UI components use shadcn/ui (new-york style) in `src/components/ui/`
- Styling: Tailwind CSS v4
- The generated component's entry point is always `/App.jsx` in the virtual FS
- `node-compat.cjs` is required via `NODE_OPTIONS` to fix Node.js 25+ SSR issues with `localStorage`/`sessionStorage` globals
