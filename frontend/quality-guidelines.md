# Quality Guidelines

> Code quality standards for frontend development.

---

## Overview

This project maintains high code quality through strict TypeScript configuration, ESLint + Prettier enforcement, and consistent patterns.

### Key Principles

1. **Strict TypeScript**: All strict checks enabled
2. **No `any`**: Use `unknown` with Zod validation
3. **Server First**: Default to server components
4. **ESLint + Prettier**: Enforced via CI
5. **Named Exports**: For components, named exports required

---

## Forbidden Patterns

### ❌ `any` Type

```typescript
// Forbidden
function processData(data: any) {
  return data.foo.bar
}

// Use unknown with type guard
function processData(data: unknown) {
  if (typeof data === "object" && data !== null && "foo" in data) {
    return (data as { foo: { bar: string } }).foo.bar
  }
  throw new Error("Invalid data shape")
}

// Or validate with Zod
import { z } from "zod"

const DataSchema = z.object({
  foo: z.object({ bar: z.string() }),
})

function processData(data: unknown) {
  const parsed = DataSchema.parse(data)
  return parsed.foo.bar
}
```

### ❌ `as` Type Assertions

```typescript
// Forbidden - assumes correct shape
const user = response.data as User

// Safe alternative - validate first
const user = UserSchema.parse(response.data)
```

### ❌ Inline Styles

```typescript
// Forbidden
<div style={{ display: "flex", padding: "16px" }}>

// Required - Tailwind classes
<div className="flex p-4">
```

### ❌ `var` Keyword

```typescript
// Forbidden
var name = "value"

// Required - const or let
const name = "immutable"
let count = 0
```

### ❌ Non-Functional Imports for Side Effects

```typescript
// Forbidden
import "./styles.css"  // Use <link> or CSS instead
```

---

## Required Patterns

### ✅ Named Exports for Components

```typescript
// ✅ Good - named export
export function Button() {}

// ❌ Bad - default export for component
export default function Button() {}

// Exception: Pages MUST use default export
// app/dashboard/page.tsx
export default function DashboardPage() {}
```

### ✅ Explicit Return Types for Exports

```typescript
// Required for exported functions
export function formatDate(date: Date): string {
  return new Intl.DateTimeFormat("en-US").format(date)
}
```

### ✅ Error Boundaries

```typescript
// app/error.tsx
"use client"

export default function Error({ 
  error, 
  reset 
}: { 
  error: Error & { digest?: string }
  reset: () => void 
}) {
  return (
    <div className="p-4 text-center">
      <h2>Something went wrong</h2>
      <Button onClick={reset}>Try again</Button>
    </div>
  )
}
```

### ✅ Loading States

```typescript
// Use Suspense + loading.tsx or skeletons
// app/users/loading.tsx
export default function Loading() {
  return <UserTableSkeleton />
}
```

---

## Linting & Formatting

### ESLint Configuration

```json
{
  "extends": [
    "next/core-web-vitals",
    "typescript-eslint"
  ],
  "rules": {
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/no-non-null-assertion": "error",
    "@typescript-eslint/no-unused-vars": ["error", { 
      "argsIgnorePattern": "^_",
      "varsIgnorePattern": "^_" 
    }],
    "no-console": ["warn", { "allow": ["warn", "error"] }],
    "react/require-default-props": "off",
    "react/jsx-key": "error"
  }
}
```

### Prettier Configuration

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100,
  "bracketSpacing": true,
  "arrowParens": "always"
}
```

### Package.json Scripts

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "typecheck": "tsc --noEmit",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "ci-check": "npm run typecheck && npm run lint && npm run format:check"
  }
}
```

---

## Testing Requirements

### Coverage Targets

| Type | Target | Location |
|------|--------|----------|
| Unit | 70%+ | Utils, validators, helpers |
| Integration | 50%+ | Server actions, API routes |
| Component | 40%+ | Interactive components |

### Test Patterns with Vitest

```typescript
// lib/utils.test.ts
import { describe, it, expect } from "vitest"
import { cn } from "./utils"

describe("cn utility", () => {
  it("merges class names", () => {
    expect(cn("foo", "bar")).toBe("foo bar")
  })
  
  it("handles conditional classes", () => {
    expect(cn("foo", false && "bar")).toBe("foo")
  })
  
  it("handles undefined", () => {
    expect(cn("foo", undefined)).toBe("foo")
  })
})
```

### Component Testing with Testing Library

```typescript
// components/ui/button.test.tsx
import { render, screen, fireEvent } from "@testing-library/react"
import { describe, it, expect, vi } from "vitest"
import { Button } from "./button"

describe("Button", () => {
  it("renders with children", () => {
    render(<Button>Click me</Button>)
    expect(screen.getByRole("button", { name: "Click me" })).toBeInTheDocument()
  })
  
  it("calls onClick handler", () => {
    const handleClick = vi.fn()
    render(<Button onClick={handleClick}>Click me</Button>)
    
    fireEvent.click(screen.getByRole("button"))
    
    expect(handleClick).toHaveBeenCalledOnce()
  })
  
  it("is disabled when loading", () => {
    render(<Button isLoading>Loading</Button>)
    expect(screen.getByRole("button")).toBeDisabled()
  })
})
```

---

## Code Review Checklist

### Pre-Merge Review

- [ ] TypeScript compiles without errors (`pnpm typecheck`)
- [ ] ESLint passes with no errors (`pnpm lint`)
- [ ] Tests pass (if changed)
- [ ] No `any` types introduced
- [ ] No `as` type assertions (unless validated)
- [ ] Server/client split is correct
- [ ] No unnecessary client components
- [ ] Error states are handled
- [ ] Loading states exist for async operations

### Security Checklist

- [ ] User input is validated with Zod
- [ ] No sensitive data in client-side code
- [ ] API routes have proper auth checks
- [ ] No hardcoded secrets (use env vars)

### Performance Checklist

- [ ] Images use `next/image`
- [ ] Large lists use virtualization (if needed)
- [ ] No unnecessary re-renders (use `useMemo`, `useCallback`)
- [ ] Server components used by default
- [ ] Dynamic imports for heavy components

---

## TypeScript Strict Configuration

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": false
  }
}
```

---

**Language**: All documentation should be written in **English**.
