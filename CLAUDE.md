# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, run migrations
npm run dev          # Start dev server with Turbopack (http://localhost:3000)
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run Vitest test suite
npm run db:reset     # Reset SQLite database (destructive)
```

Run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

## Environment

Copy `.env` and add `ANTHROPIC_API_KEY`. Without it, the app falls back to a `MockLanguageModel` that returns static responses (defined in `src/lib/provider.ts`).

Database is SQLite at `prisma/dev.db`. Schema is in `prisma/schema.prisma`.

## Architecture

**UIGen** is a Next.js 15 App Router application that lets users generate React components via Claude AI. The core loop:

1. User sends a chat message → `POST /api/chat` streams a response from Claude
2. Claude calls tools (`str_replace_editor`, `file_manager`) to create/modify files
3. Tool results update the **virtual file system** (in-memory, never touches disk)
4. Files are transpiled in the browser via Babel and rendered in a sandboxed `<iframe>`

### Key abstractions

**Virtual File System** (`src/lib/file-system.ts`, `src/lib/contexts/file-system-context.tsx`)
In-memory tree structure. `FileSystemContext` handles AI tool call results and bridges Claude's file operations to React state. Files are serialized as JSON and stored in the `Project.data` column.

**AI integration** (`src/app/api/chat/route.ts`, `src/lib/tools/`)
Uses Vercel AI SDK `streamText()` with two Claude tools: `str_replace_editor` (targeted edits) and `file_manager` (create/delete/rename). On stream completion, messages and file state are persisted to the database.

**Live preview** (`src/components/preview/PreviewFrame.tsx`)
Transpiles JSX to plain JS using `@babel/standalone` inside the browser, then writes an HTML document into an `<iframe>` with an import map. Entry point detection tries `App.jsx`, `index.tsx`, etc.

**State management**
Two React Contexts wrap the main UI: `ChatContext` (Vercel AI SDK `useChat` state) and `FileSystemContext` (file tree + selected file). Both are provided in `src/app/main-content.tsx`.

**Auth** (`src/lib/auth.ts`, `src/actions/index.ts`, `src/middleware.ts`)
Stateless JWT sessions (7-day expiry) in httpOnly cookies. Passwords hashed with bcrypt. Anonymous users can work without signing in; their work is tracked via localStorage (`src/lib/anon-work-tracker.ts`) and migrated on sign-in.

**Database** (`prisma/schema.prisma`)
SQLite via Prisma. Two models: `User` (email + hashed password) and `Project` (name, `messages` JSON, `data` JSON, optional `userId`). Projects without a userId are anonymous.

### Layout

`MainContent` uses resizable panels: **Chat** (left, 35%) and **Preview/Code** (right, 65%). The Code view splits into a file tree and Monaco editor.

### Path aliases

`@/*` maps to `src/*` (configured in `tsconfig.json`).

## Code style

Use comments sparingly. Only comment complex code.
