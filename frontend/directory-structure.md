# Directory Structure

> How frontend code is organized in this project.

---

## Overview

This project uses the **Next.js App Router** with a feature-based directory structure. All route-related files go in `app/`, while business logic, components, and utilities live in shared folders.

---

## Full Directory Layout

```
src/
├── app/                          # Next.js App Router (ONLY route files)
│   ├── (auth)/                   # Route group: authentication
│   │   ├── login/page.tsx
│   │   ├── register/page.tsx
│   │   └── layout.tsx
│   ├── (dashboard)/              # Route group: main application
│   │   ├── page.tsx              # Dashboard home
│   │   ├── settings/page.tsx
│   │   └── layout.tsx
│   ├── api/                      # Route Handlers (if needed)
│   │   └── users/route.ts
│   ├── globals.css               # Global styles (Tailwind @import)
│   ├── layout.tsx                # Root layout (metadata, Providers)
│   └── page.tsx                  # Landing page
│
├── components/                   # All components
│   ├── ui/                       # shadcn/ui components (DO NOT modify core)
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── dialog.tsx
│   │   └── form.tsx
│   ├── primitives/               # Light wrappers around shadcn/ui
│   │   └── enhanced-button.tsx
│   ├── blocks/                   # Business-level composed components
│   │   ├── data-table/           # Complex component blocks
│   │   │   ├── data-table.tsx
│   │   │   ├── data-table-toolbar.tsx
│   │   │   └── data-table-pagination.tsx
│   │   ├── user-form-block.tsx
│   │   └── stats-card.tsx
│   ├── layout/                   # Layout components
│   │   ├── navbar.tsx
│   │   ├── sidebar.tsx
│   │   └── footer.tsx
│   ├── forms/                    # Form components
│   │   ├── login-form.tsx
│   │   └── user-form.tsx
│   ├── modals/                   # Dialog components
│   │   └── confirm-dialog.tsx
│   └── common/                   # Generic reusable components
│       ├── page-header.tsx
│       ├── empty-state.tsx
│       └── loading-spinner.tsx
│
├── lib/                          # Utilities and libraries
│   ├── utils.ts                  # REQUIRED: cn() utility
│   ├── validators.ts             # Zod schemas
│   ├── constants.ts              # App constants
│   └── api-client.ts             # Fetch wrapper
│
├── hooks/                        # Custom Hooks (mostly Client Components)
│   ├── use-current-user.ts
│   └── use-toast.ts
│
├── types/                        # TypeScript type definitions
│   ├── index.ts                  # Shared types
│   └── api.ts                    # FastAPI-generated types
│
├── actions/                      # Server Actions (for mutations)
│   ├── user-actions.ts
│   └── auth-actions.ts
│
├── providers/                    # Context / Providers
│   ├── theme-provider.tsx        # next-themes
│   ├── query-provider.tsx        # TanStack Query
│   └── toast-provider.tsx
│
└── config/                       # Configuration
    ├── site.ts                   # Site metadata
    └── theme.ts                  # Theme configuration
```

---

## Route Groups

Route groups `(auth)`, `(dashboard)` etc. group routes without affecting the URL:

```
app/
├── (auth)/                       # /login, /register (no prefix in URL)
│   ├── login/page.tsx           # → /login
│   ├── register/page.tsx        # → /register
│   └── layout.tsx               # Auth-specific layout
├── (dashboard)/                 # /dashboard, /settings (no prefix)
│   ├── page.tsx                 # → /dashboard
│   ├── settings/page.tsx        # → /settings
│   └── layout.tsx               # Dashboard layout with sidebar
└── (marketing)/                  # /pricing, /about
    ├── page.tsx                 # → /
    ├── pricing/page.tsx         # → /pricing
    └── layout.tsx
```

---

## Rules

### Route Files (app/)

Only these file types belong in `app/`:

| File | Purpose |
|------|---------|
| `page.tsx` | Page component (export as default) |
| `layout.tsx` | Layout component |
| `loading.tsx` | Suspense loading state |
| `error.tsx` | Error boundary |
| `not-found.tsx` | 404 page |
| `route.ts` | Route Handler |
| `globals.css` | Global styles |

### Components vs Routes

```
❌ Wrong
app/
├── components/                   # Components don't belong here
│   └── my-component.tsx

✅ Correct
src/
├── components/                  # All components here
│   └── my-component.tsx
app/
├── page.tsx                     # Routes only in app/
```

### Feature Folders (For Large Features)

For complex features, use feature folders but keep route files in `app/`:

```
src/
├── features/
│   └── users/
│       ├── components/         # User-specific components
│       │   ├── user-table.tsx
│       │   └── user-form.tsx
│       ├── hooks/               # User-specific hooks
│       │   └── use-users.ts
│       ├── validators/         # Zod schemas
│       │   └── user.ts
│       └── types/              # User types
│           └── user.ts
app/
└── users/
    ├── page.tsx                # Imports from features/users/
    └── [id]/
        └── page.tsx
```

---

## Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Pages | `page.tsx`, default export | `export default function UsersPage()` |
| Layouts | `layout.tsx`, default export | `export default function DashboardLayout()` |
| Components | PascalCase, named export | `export function UserTable()` |
| Hooks | `use*.ts`, camelCase | `use-current-user.ts` |
| Utils | `*.ts`, camelCase | `cn.ts`, `format-date.ts` |
| Validators | `*.ts`, camelCase | `user.validator.ts` |
| Actions | `*.ts`, camelCase | `user.actions.ts` |
| Types | `*.ts`, PascalCase | `api.types.ts` |

---

## shadcn/ui Components

shadcn/ui components live in `components/ui/` and are managed via CLI:

```bash
# Add a component
npx shadcn@latest add button

# This creates:
# components/ui/button.tsx (source code - can customize)
```

**Important**:
- Components in `components/ui/` are source code (git-tracked)
- DO NOT modify the core logic directly — create wrappers in `primitives/` or `blocks/`
- Use composition (combine shadcn components) before modifying them

---

## Aliases

TypeScript path aliases in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

```typescript
// Use @/ prefix for all imports within src/
import { Button } from "@/components/ui/button"
import { cn } from "@/lib/utils"
import { userSchema } from "@/lib/validators"
```

---

**Language**: All documentation should be written in **English**.
