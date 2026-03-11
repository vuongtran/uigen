# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # Install deps + generate Prisma client + run migrations
npm run dev          # Start dev server with Turbopack (http://localhost:3000)
npm run build        # Production build
npm run lint         # ESLint
npm test             # Run tests with Vitest
npm run db:reset     # Reset database (destructive)
```

Run a single test file: `npx vitest run <path/to/test>`

Requires `ANTHROPIC_API_KEY` in `.env` for real AI responses; falls back to a mock provider returning static demo components.

## Architecture

UIGen is a Next.js 15 App Router application where users chat with Claude to generate React components, previewed live in a virtual file system (no disk writes).

### Request Flow

1. User types in chat → `ChatInterface` component
2. POST to `/api/chat/route.ts` → Vercel AI SDK streams Claude responses
3. Claude uses tools (`str_replace_editor`, `file_manager`) to create/modify files
4. Tool results update `FileSystemContext` → live preview re-renders via `@babel/standalone`
5. On save, project serialized and persisted to SQLite via Prisma

### Key Abstractions

**Virtual File System** (`src/lib/file-system.ts`): In-memory tree with `createFile`, `updateFile`, `deleteFile`, `serialize`/`deserialize`. Never writes to disk.

**ChatContext** (`src/lib/contexts/chat-context.tsx`): Wraps Vercel AI SDK's `useChat`, processes tool call results, bridges AI responses to the file system.

**FileSystemContext** (`src/lib/contexts/file-system-context.tsx`): Manages file selection state and dispatches refresh events to the preview iframe.

**Provider** (`src/lib/provider.ts`): Returns Claude Haiku 4.5 when `ANTHROPIC_API_KEY` is set, otherwise a `MockLanguageModel` with hardcoded demo components.

**Tools** (`src/lib/tools/`): `str_replace_editor` handles file CRUD with string-based diffing; `file_manager` handles directory operations.

### Layout

`main-content.tsx` renders a 3-panel resizable layout:
- Left (35%): Chat panel
- Right (65%): Preview iframe or Monaco code editor (switchable via tabs)

### Auth

JWT-based sessions via `jose` (7-day expiry), stored in HTTP-only cookies. Anonymous users can generate components; authenticated users get project persistence. Server actions in `src/actions/`.

### Database

Prisma with SQLite (`prisma/dev.db`). Two models: `User` and `Project`. Chat messages and file system state are stored as serialized JSON strings in the `Project` table.

### Path Alias

`@/*` maps to `src/*` (configured in `tsconfig.json`).
