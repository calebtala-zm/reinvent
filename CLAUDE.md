# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

- **Name:** Reinvent
- **Stack:** React 19 + TypeScript + Vite 7 + Tailwind CSS 4
- **Description:** A platform for creating comprehensive reverse-engineering documentation and strategies to rebuild existing software from public sources.

## Commands

- **Dev:** `pnpm dev`
- **Build:** `pnpm build`
- **Lint:** `pnpm lint`
- **Typecheck:** `pnpm typecheck`
- **Test:** `pnpm test`
- **Test (watch):** `pnpm test:watch`
- **Test (coverage):** `pnpm test:coverage`
- **Single test:** `pnpm test -- src/path/to/file.test.tsx`
- **Preview:** `pnpm preview`

## Architecture

```
src/
  App.tsx          — Root application component
  main.tsx         — Entry point, mounts React to DOM
  index.css        — Global styles (Tailwind CSS import)
  App.css          — App-specific styles
  assets/          — Static assets (images, fonts, etc.)
  test/
    setup.ts       — Vitest test setup (jest-dom matchers)
reference-designs/ — Design references and mockups
docs/
  bmad/            — BMAD workflow artifacts
```

## Key Conventions

- **Styling:** Tailwind CSS 4 utility classes. Custom styles in component CSS modules when needed.
- **Testing:** Vitest + React Testing Library. Test files colocated as `*.test.tsx`.
- **State:** React hooks (useState, useReducer, useContext) for local/shared state.
- **Routing:** TBD — add react-router when multi-page navigation is needed.

## BMAD

BMAD workflow artifacts are stored in `docs/bmad/`. Status tracked in `docs/bmad/.bmad-status.json`.
Use `/bmad:product-brief` to start the product lifecycle.

## Skills

- Design system: `~/.claude/skills/design-system/SKILL.md` (frontend)
- Docker: `~/.claude/skills/docker/SKILL.md`
