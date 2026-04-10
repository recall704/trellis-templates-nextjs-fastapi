# Frontend Development Guidelines

> Best practices for frontend development in this project.

---

## Tech Stack

- **Framework**: Next.js 16 (App Router) + Turbopack
- **Language**: TypeScript (strict mode)
- **Styling**: Tailwind CSS + `cn()` utility
- **UI Components**: shadcn/ui (as source code)
- **Forms**: react-hook-form + zod resolver
- **Data Fetching**: TanStack Query + Server Actions
- **Themes**: next-themes (dark mode support)
- **Toasts**: sonner or shadcn Toast

---

## Project Initialization (AI Must Follow)

Create new projects with this command:

```bash
npx create-next-app@latest . --typescript --tailwind --eslint --app --yes --src-dir
```

### Requirements

- **App Router**: Use `app/` directory (not `pages/`)
- **TypeScript**: Strict mode (`"strict": true` in tsconfig.json)
- **Tailwind CSS**: With `cn()` utility in `lib/utils.ts`
- **shadcn/ui**: Components copied as source to `components/ui/`
- **Server Components**: Default for pages/layouts (no `'use client'` unless needed)

---

## Overview

This project follows the Next.js App Router conventions with server components as the default. Client components (`"use client"`) should be used sparingly and only when browser APIs, interactivity, or state are required.

### Key Principles

1. **Server First**: Default to server components. Add `"use client"` only when needed.
2. **Colocation**: Keep components, hooks, and utilities close to where they're used.
3. **Type Safety**: Use TypeScript strictly. Validate runtime data with Zod.
4. **shadcn/ui**: Treat as source code. Compose over modification.
5. **Tailwind**: Use utility classes. Extract patterns with cva when repeated.
6. **Forms**: Always use react-hook-form + zod resolver.

---

## Guidelines Index

| Guide | Description | Status |
|-------|-------------|--------|
| [Directory Structure](./directory-structure.md) | Full project layout with blocks/forms/providers | Ready |
| [Component Guidelines](./component-guidelines.md) | shadcn/ui patterns, cva, composition | Ready |
| [Hook Guidelines](./hook-guidelines.md) | Custom hooks, TanStack Query | Ready |
| [State Management](./state-management.md) | Server state, TanStack Query, Zustand | Ready |
| [Quality Guidelines](./quality-guidelines.md) | Code standards, forbidden patterns | Ready |
| [Type Safety](./type-safety.md) | TypeScript patterns, Zod validation | Ready |
| [Form Handling](./form-handling.md) | react-hook-form + zod patterns | Ready |

---

## Quick Rules

### Do

- Use `interface` for object shapes, `type` for unions/primitives
- Co-locate types with the code that uses them
- Use `zod` for runtime validation of external data
- Use `cn()` for all className composition
- Use `cva` (class-variance-authority) for component variants
- Support dark mode with `next-themes`
- Export pages as default (`export default function Page()`)
- Export components as named exports (`export function Button()`)

### Don't

- Use `any` — use `unknown` and validate with Zod
- Use `"use client"` unless necessary (browser APIs, hooks, interactivity)
- Use inline styles — use Tailwind utility classes
- Create barrel exports (`index.ts`) unless needed
- Use default exports for components (use named exports)
- Skip error boundaries or loading states

---

**Language**: All documentation should be written in **English**.
