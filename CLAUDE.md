# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps, Prisma generate, DB migrations
npm run dev          # Start dev server with Turbopack at http://localhost:3000
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run all Vitest tests
npm run db:reset     # Reset SQLite database (destructive)
```

To run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

## Architecture

UIGen is an AI-powered React component generator. Users describe a component in a chat interface; Claude generates and iteratively refines it using structured tool calls, with a live preview rendered in the browser.

### Request Flow

1. User sends a message → `/src/app/api/chat/route.ts`
2. Route calls `streamText` (Vercel AI SDK) with the system prompt from `/src/lib/prompts/generation.tsx`
3. Claude responds using two tools: `str_replace_editor` (create/edit files) and `file_manager` (rename/delete)
4. Tool results update the **virtual file system** (in-memory, no disk I/O) via `FileSystemContext`
5. `PreviewFrame` re-renders the component live using the virtual FS

### State Management

Two React Contexts drive the app:
- **`FileSystemContext`** (`/src/lib/contexts/file-system-context.tsx`) — owns the in-memory virtual FS; all file operations go through it
- **`ChatContext`** (`/src/lib/contexts/chat-context.tsx`) — owns chat message history and Vercel AI SDK `useChat` state

### Virtual File System

`/src/lib/file-system.ts` implements an in-memory tree of files. The AI always writes to `/App.jsx` as the entry point. Imports use the `@/` alias (maps to the virtual FS root, not `./src/`). No files are written to disk during generation.

### AI Provider

`/src/lib/provider.ts` returns either:
- **Real:** `claude-haiku-4-5` via `@ai-sdk/anthropic` (requires `ANTHROPIC_API_KEY` in `.env`)
- **Mock:** `MockLanguageModel` — used automatically when no API key is set

### Authentication

JWT-based sessions stored in HttpOnly cookies (`/src/lib/auth.ts`). Server actions in `/src/actions/` handle sign-in, sign-up, and project CRUD. Middleware at `/src/middleware.ts` protects `/api/projects` and `/api/filesystem` routes. Projects are stored in SQLite via Prisma; `messages` and file system `data` are serialized as JSON strings.

### Layout

`/src/app/main-content.tsx` renders three resizable panels: **Chat** (left) | **Preview** (center) | **Code Editor** (right). The editor uses Monaco; the preview re-renders on every file change.

## Key Conventions

- `@/*` path alias resolves to `./src/*` (TypeScript / Next.js)
- Tailwind v4 — utility classes, no custom CSS files
- shadcn/ui components live in `/src/components/ui/` (New York style, Neutral base color)
- Tests use Vitest + jsdom + `@testing-library/react`
- The AI-generated component entry point is always `/App.jsx` in the virtual FS
