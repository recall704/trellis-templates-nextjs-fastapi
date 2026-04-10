# Hook Guidelines

> How hooks are used in this project.

---

## Overview

This project uses **TanStack Query** for client-side data fetching and caching. Server Components handle most data fetching; custom hooks are used for reusable client logic and browser APIs.

### Key Principles

1. **Server Components First**: Fetch data directly in Server Components when possible
2. **TanStack Query**: Use for client-side data fetching, caching, mutations
3. **Custom Hooks**: Extract reusable client logic
4. **Prefix**: All custom hooks start with `use`

---

## Data Fetching Patterns

### Server Components (Default)

```typescript
// app/dashboard/users/page.tsx
// Server Component - direct data fetching

import { getUsers } from "@/lib/db"

export default async function UsersPage() {
  // Direct query - no useEffect, no loading state
  const users = await getUsers()
  
  return <UserTable users={users} />
}
```

### TanStack Query (Client Components)

```typescript
// providers/query-provider.tsx
"use client"

import { QueryClient, QueryClientProvider } from "@tanstack/react-query"
import { useState } from "react"

export function QueryProvider({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(
    () =>
      new QueryClient({
        defaultOptions: {
          queries: {
            staleTime: 60 * 1000, // 1 minute
          },
        },
      })
  )

  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  )
}
```

```typescript
// hooks/use-users.ts
"use client"

import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query"
import { apiClient } from "@/lib/api-client"
import { User, CreateUserInput } from "@/types"

export function useUsers() {
  return useQuery({
    queryKey: ["users"],
    queryFn: () => apiClient.get<User[]>("/users"),
  })
}

export function useCreateUser() {
  const queryClient = useQueryClient()
  
  return useMutation({
    mutationFn: (data: CreateUserInput) => 
      apiClient.post<User>("/users", data),
    onSuccess: () => {
      // Invalidate and refetch
      queryClient.invalidateQueries({ queryKey: ["users"] })
    },
  })
}

export function useDeleteUser() {
  const queryClient = useQueryClient()
  
  return useMutation({
    mutationFn: (id: string) => 
      apiClient.delete(`/users/${id}`),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["users"] })
    },
  })
}
```

---

## Custom Hook Patterns

### Browser API Hooks

```typescript
// hooks/use-local-storage.ts
"use client"

import { useState, useEffect } from "react"

export function useLocalStorage<T>(key: string, initialValue: T) {
  const [storedValue, setStoredValue] = useState<T>(() => {
    if (typeof window === "undefined") return initialValue
    
    try {
      const item = window.localStorage.getItem(key)
      return item ? JSON.parse(item) : initialValue
    } catch {
      return initialValue
    }
  })
  
  const setValue = (value: T | ((val: T) => T)) => {
    try {
      const valueToStore = value instanceof Function 
        ? value(storedValue) 
        : value
      setStoredValue(valueToStore)
      window.localStorage.setItem(key, JSON.stringify(valueToStore))
    } catch (error) {
      console.error("Local storage error:", error)
    }
  }
  
  return [storedValue, setValue] as const
}
```

```typescript
// hooks/use-media-query.ts
"use client"

import { useState, useEffect } from "react"

export function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(false)
  
  useEffect(() => {
    if (typeof window === "undefined") return
    
    const media = window.matchMedia(query)
    
    const listener = (e: MediaQueryListEvent) => {
      setMatches(e.matches)
    }
    
    setMatches(media.matches)
    media.addEventListener("change", listener)
    
    return () => media.removeEventListener("change", listener)
  }, [query])
  
  return matches
}

export function useIsMobile() {
  return useMediaQuery("(max-width: 768px)")
}
```

### Toast Hook

```typescript
// hooks/use-toast.ts
"use client"

import { useState, useCallback } from "react"

interface Toast {
  id: string
  title?: string
  description?: string
  variant?: "default" | "destructive"
}

export function useToast() {
  const [toasts, setToasts] = useState<Toast[]>([])

  const toast = useCallback(({ 
    title, 
    description, 
    variant = "default" 
  }: Omit<Toast, "id">) => {
    const id = crypto.randomUUID()
    setToasts((prev) => [...prev, { id, title, description, variant }])
    
    // Auto dismiss after 5s
    setTimeout(() => {
      setToasts((prev) => prev.filter((t) => t.id !== id))
    }, 5000)
  }, [])

  const dismiss = useCallback((id: string) => {
    setToasts((prev) => prev.filter((t) => t.id !== id))
  }, [])

  return { toast, dismiss, toasts }
}
```

---

## Server Actions with useActionState

```typescript
// actions/user-actions.ts
"use server"

import { z } from "zod"
import { revalidatePath } from "next/cache"

const CreateUserSchema = z.object({
  name: z.string().min(1, "Name is required"),
  email: z.string().email("Invalid email"),
})

export type ActionState = {
  errors?: Record<string, string[]>
  success?: boolean
}

export async function createUserAction(
  _prevState: ActionState,
  formData: FormData
): Promise<ActionState> {
  const data = {
    name: formData.get("name"),
    email: formData.get("email"),
  }
  
  const parsed = CreateUserSchema.safeParse(data)
  
  if (!parsed.success) {
    return { 
      errors: parsed.error.flatten().fieldErrors 
    }
  }
  
  await createUser(parsed.data)
  revalidatePath("/users")
  
  return { success: true }
}
```

```typescript
// components/forms/user-form.tsx
"use client"

import { useActionState } from "react"
import { createUserAction } from "@/actions/user-actions"
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"

const initialState = {
  errors: {},
  success: false,
}

export function UserForm() {
  const [state, action, isPending] = useActionState(createUserAction, initialState)
  
  return (
    <form action={action} className="space-y-4">
      <div>
        <Label htmlFor="name">Name</Label>
        <Input id="name" name="name" />
        {state.errors?.name && (
          <p className="text-sm text-destructive">{state.errors.name}</p>
        )}
      </div>
      
      <div>
        <Label htmlFor="email">Email</Label>
        <Input id="email" name="email" type="email" />
        {state.errors?.email && (
          <p className="text-sm text-destructive">{state.errors.email}</p>
        )}
      </div>
      
      <Button type="submit" disabled={isPending}>
        {isPending ? "Creating..." : "Create User"}
      </Button>
    </form>
  )
}
```

---

## Naming Conventions

| Pattern | Convention | Example |
|---------|------------|---------|
| Custom hooks | `use*` | `useLocalStorage`, `useUsers` |
| Query keys | `["resource"]` or `["resource", id]` | `["users"]`, `["user", userId]` |
| Mutations | `use*Mutation` | `useCreateUser`, `useDeleteUser` |
| Event handlers | `handle*` | `handleSubmit`, `handleClick` |
| Boolean state | `is*`, `has*`, `should*` | `isLoading`, `hasError` |

---

## Shared Hooks Location

Global hooks live in `src/hooks/`:

```
src/hooks/
├── use-local-storage.ts     # localStorage wrapper
├── use-media-query.ts       # Responsive breakpoints
├── use-debounce.ts          # Input debouncing
├── use-toast.ts             # Toast notifications
└── use-current-user.ts      # Auth user state
```

Feature-specific hooks co-locate:

```
src/features/users/
├── hooks/
│   ├── use-users.ts         # Users query/mutation hooks
│   └── use-user-form.ts    # User form logic
└── components/
    └── user-form.tsx
```

---

## Common Mistakes

### ❌ Unnecessary Client Fetching

```typescript
// Bad - server can handle this
"use client"

export function UsersPage() {
  const [users, setUsers] = useState([])
  
  useEffect(() => {
    fetch("/api/users").then(res => res.json()).then(setUsers)
  }, [])
  
  return <UserTable users={users} />
}
```

### ✅ Server Component

```typescript
// Good - server fetches
export default async function UsersPage() {
  const users = await fetchUsers()
  return <UserTable users={users} />
}
```

### ❌ Missing Dependencies

```typescript
// Bad
useEffect(() => {
  fetchData(id)
}, []) // Missing `id`!
```

### ✅ Complete Dependencies

```typescript
// Good
useEffect(() => {
  if (!id) return
  fetchData(id)
}, [id])
```

### ❌ Not Cleaning Up Subscriptions

```typescript
// Bad
useEffect(() => {
  const ws = new WebSocket(url)
  ws.onmessage = handler
}, [url])
```

### ✅ Cleanup

```typescript
// Good
useEffect(() => {
  const ws = new WebSocket(url)
  ws.onmessage = handler
  
  return () => ws.close()
}, [url])
```

---

**Language**: All documentation should be written in **English**.
