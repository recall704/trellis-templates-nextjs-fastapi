# Component Guidelines

> How components are built in this project.

---

## Overview

This project uses **shadcn/ui** for UI primitives and builds feature-specific components on top. Components follow React Server Component patterns by default, with `"use client"` only when interactivity or browser APIs are needed.

### Component Hierarchy

```
ui/ (shadcn primitives)     →  primitives/ (light wrappers)  →  blocks/ (composed)  →  forms/ & modals/
```

### Key Principles

1. **Server Components Default**: No `"use client"` unless needed
2. **Compose Over Modify**: Build complex UIs by combining shadcn components
3. **Use `cn()`**: Always use for className composition
4. **Use `cva`**: For component variants (sizes, colors, states)
5. **Support Dark Mode**: All components must work with `next-themes`

---

## Server vs Client Components

### Server Component (Default)

```typescript
// app/dashboard/users/page.tsx
// No "use client" - server component by default

import { UserTable } from "@/components/blocks/user-table"
import { getUsers } from "@/lib/db"

export default async function UsersPage() {
  const users = await getUsers()
  
  return <UserTable users={users} />
}
```

### Client Component (When Needed)

```typescript
// components/forms/user-search.tsx
"use client"  // Required at TOP of file

import { useState, useCallback } from "react"
import { SearchInput } from "@/components/ui/input"
import { UserTable } from "@/components/blocks/user-table"

interface UserSearchProps {
  initialUsers: User[]
}

export function UserSearch({ initialUsers }: UserSearchProps) {
  const [query, setQuery] = useState("")
  
  const filtered = useCallback(
    () => initialUsers.filter(u => u.name.includes(query)),
    [query]
  )
  
  return (
    <div className="space-y-4">
      <SearchInput 
        placeholder="Search users..." 
        value={query} 
        onChange={setQuery} 
      />
      <UserTable users={filtered()} />
    </div>
  )
}
```

### When to Use `"use client"`

Required for:
- `useState`, `useReducer`, `useContext`
- `useEffect`, lifecycle methods
- Browser APIs (`window`, `localStorage`, `navigator`)
- Event handlers (`onClick`, `onChange`, etc.)
- TanStack Query hooks
- react-hook-form

Not required for:
- Data fetching in Server Components
- Static rendering
- Passing props to client components

---

## ClassName Composition

### Always Use `cn()` Utility

```typescript
import { cn } from "@/lib/utils"

export function MyComponent({ className, ...props }: MyComponentProps) {
  return (
    <div 
      className={cn(
        "base-classes-here",
        "hover:opacity-80",
        className
      )} 
      {...props} 
    />
  )
}
```

### Conditional Classes

```typescript
import { cn } from "@/lib/utils"

// Boolean conditions
<Button className={cn(isActive && "bg-primary")} />

// Multiple conditions
<Input className={cn(
  "w-full",
  hasError && "border-destructive",
  isDisabled && "opacity-50"
)} />
```

---

## Component Variants with cva

Use `class-variance-authority` (cva) for component variants:

### Button Variant

```typescript
// components/ui/button.tsx
import { cva, type VariantProps } from "class-variance-authority"
import { cn } from "@/lib/utils"

const buttonVariants = cva(
  "inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground shadow hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground shadow-sm hover:bg-destructive/90",
        outline: "border border-input bg-background shadow-sm hover:bg-accent hover:text-accent-foreground",
        secondary: "bg-secondary text-secondary-foreground shadow-sm hover:bg-secondary/80",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-9 px-4 py-2",
        sm: "h-8 rounded-md px-3 text-xs",
        lg: "h-10 rounded-md px-8",
        icon: "h-9 w-9",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {}

const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, ...props }, ref) => {
    return (
      <button
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        {...props}
      />
    )
  }
)
Button.displayName = "Button"

export { Button, buttonVariants }
```

---

## Composition Patterns

### Building Blocks from shadcn/ui

```typescript
// components/blocks/user-card.tsx
// Composition: shadcn components + custom logic

import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import { Badge } from "@/components/ui/badge"
import { Button } from "@/components/ui/button"
import { User } from "@/types"

interface UserCardProps {
  user: User
  onEdit?: (user: User) => void
  onDelete?: (user: User) => void
}

export function UserCard({ user, onEdit, onDelete }: UserCardProps) {
  return (
    <Card>
      <CardHeader>
        <CardTitle>{user.name}</CardTitle>
        <Badge variant={user.role === "admin" ? "destructive" : "secondary"}>
          {user.role}
        </Badge>
      </CardHeader>
      <CardContent>
        <p className="text-sm text-muted-foreground">{user.email}</p>
        <div className="mt-4 flex gap-2">
          <Button variant="outline" size="sm" onClick={() => onEdit?.(user)}>
            Edit
          </Button>
          <Button variant="destructive" size="sm" onClick={() => onDelete?.(user)}>
            Delete
          </Button>
        </div>
      </CardContent>
    </Card>
  )
}
```

### Primitives Wrapper

```typescript
// components/primitives/enhanced-button.tsx
// Light wrapper around shadcn Button

import { Button, ButtonProps } from "@/components/ui/button"
import { cn } from "@/lib/utils"

interface EnhancedButtonProps extends ButtonProps {
  loading?: boolean
}

export function EnhancedButton({ 
  loading, 
  children, 
  className, 
  disabled,
  ...props 
}: EnhancedButtonProps) {
  return (
    <Button 
      className={cn(loading && "opacity-50 cursor-not-allowed")}
      disabled={disabled || loading}
      {...props}
    >
      {loading && <span className="mr-2">...</span>}
      {children}
    </Button>
  )
}
```

---

## Styling Patterns

### Tailwind Classes Only

```typescript
// ✅ Good - Tailwind utilities
<div className="flex items-center justify-between p-4 border-b">

// ❌ Bad - inline styles
<div style={{ display: "flex", padding: "16px" }}>
```

### Dark Mode Support

```typescript
// Use dark: prefix for dark mode
<div className="bg-background text-foreground dark:bg-slate-900 dark:text-white">

// Or rely on CSS variables (shadcn default)
<div className="bg-background text-foreground">
```

### Responsive Design

```typescript
// Mobile-first with sm:, md:, lg: breakpoints
<div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
```

---

## Props Conventions

### Interface for Props

```typescript
// ✅ Good - interface
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: "default" | "outline" | "ghost"
  size?: "sm" | "md" | "lg"
  isLoading?: boolean
}

// ❌ Bad - type alias for component props
type ButtonProps = React.ButtonHTMLAttributes<HTMLButtonElement> & {
  variant?: "default" | "outline" | "ghost"
}
```

### Required vs Optional

```typescript
interface UserCardProps {
  user: User                  // Required
  variant?: "compact" | "expanded"  // Optional with default
  onSelect?: (user: User) => void  // Optional callback
}
```

---

## Accessibility

shadcn/ui components use Radix primitives with built-in ARIA support. Ensure:

### Proper Labels

```typescript
// Icon-only buttons need aria-label
<Button variant="ghost" size="icon" aria-label="Close menu">
  <X className="h-4 w-4" />
</Button>
```

### Loading States

```typescript
<Button disabled={isLoading} aria-busy={isLoading}>
  {isLoading ? (
    <>
      <span className="sr-only">Loading...</span>
      <Spinner aria-hidden />
    </>
  ) : (
    "Submit"
  )}
</Button>
```

### Form Error Association

```typescript
<label htmlFor="email">Email</label>
<Input 
  id="email" 
  aria-describedby={hasError ? "email-error" : undefined}
  aria-invalid={hasError}
/>
{hasError && (
  <p id="email-error" className="text-sm text-destructive" role="alert">
    {hasError}
  </p>
)}
```

---

## Loading & Error States

### Skeleton Loading

```typescript
// components/common/user-card-skeleton.tsx
import { Card, CardContent, CardHeader } from "@/components/ui/card"
import { Skeleton } from "@/components/ui/skeleton"

export function UserCardSkeleton() {
  return (
    <Card>
      <CardHeader>
        <Skeleton className="h-4 w-1/3" />
        <Skeleton className="h-3 w-1/2" />
      </CardHeader>
      <CardContent>
        <Skeleton className="h-3 w-1/4" />
      </CardContent>
    </Card>
  )
}
```

### Error Boundary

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
    <div className="flex flex-col items-center justify-center p-4 gap-4">
      <h2 className="text-lg font-semibold">Something went wrong</h2>
      <p className="text-muted-foreground">{error.message}</p>
      <Button onClick={reset}>Try again</Button>
    </div>
  )
}
```

---

## Common Mistakes

### ❌ Prop Drilling

```typescript
// Bad
<Parent user={user} onUpdate={onUpdate} />
  <Child1 user={user} onUpdate={onUpdate} />
    <Child2 user={user} onUpdate={onUpdate} />
```

### ✅ Use Composition or Context

```typescript
// Better - composition
<Card>
  <CardHeader>
    <UserBadge user={user} />
  </CardHeader>
</Card>

// Or context for deeply nested state
<UserProvider>
  <Parent />
</UserProvider>
```

### ❌ Default Exports for Components

```typescript
// ❌ Bad - default export
export default function Button() {}

// ✅ Good - named export
export function Button() {}
```

### ❌ No Loading States

```typescript
// Bad - no feedback during loading
{users.map(user => <UserCard user={user} />)}
```

### ✅ Always Handle Loading

```typescript
// Good
{isLoading ? (
  <UserCardSkeleton />
) : (
  users.map(user => <UserCard key={user.id} user={user} />)
)}
```

---

**Language**: All documentation should be written in **English**.
