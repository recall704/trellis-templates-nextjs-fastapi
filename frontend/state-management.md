# State Management

> How state is managed in this project.

---

## Overview

State management follows the principle: **server state belongs on the server, client state belongs on the client**. Use the right tool for each state category.

### State Categories

| Category | Tool | Examples |
|----------|------|----------|
| Server State | Server Components + TanStack Query | Database queries, API data |
| URL State | `searchParams`, `useSearchParams` | Filters, pagination, search |
| Form State | react-hook-form | Form inputs, validation |
| Client State | `useState`, `useReducer` | UI toggles, local cache |
| Global State | Zustand | Theme, auth user, cart |

---

## Server State (Primary)

Fetch data directly in Server Components:

```typescript
// app/dashboard/page.tsx
export default async function DashboardPage() {
  const [users, stats, recentActivity] = await Promise.all([
    getUsers(),
    getStats(),
    getRecentActivity(),
  ])
  
  return (
    <Dashboard 
      users={users} 
      stats={stats} 
      activity={recentActivity} 
    />
  )
}
```

### Caching with TanStack Query

For client-side server state management:

```typescript
// hooks/use-users.ts
"use client"

import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query"
import { apiClient } from "@/lib/api-client"

export function useUsers() {
  return useQuery({
    queryKey: ["users"],
    queryFn: () => apiClient.get<User[]>("/users"),
    staleTime: 5 * 60 * 1000, // 5 minutes
  })
}

export function useCreateUser() {
  const queryClient = useQueryClient()
  
  return useMutation({
    mutationFn: (data: CreateUserInput) => 
      apiClient.post<User>("/users", data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["users"] })
    },
  })
}
```

### Next.js Cache Revalidation

```typescript
// In Server Actions
import { revalidatePath, revalidateTag } from "next/cache"

export async function deleteUserAction(userId: string) {
  await deleteUser(userId)
  
  revalidatePath("/users")        // Revalidate specific path
  revalidateTag("users")          // Or revalidate by tag
}
```

---

## URL State

URL state is the source of truth for shareable filters and pagination.

### Server Component with searchParams

```typescript
// app/products/page.tsx
import { Suspense } from "react"

export default async function ProductsPage({
  searchParams,
}: {
  searchParams: Promise<{ page?: string; category?: string }>
}) {
  const params = await searchParams
  const page = Number(params.page) || 1
  const category = params.category || "all"
  
  const products = await getProducts({ page, category })
  
  return (
    <div>
      <ProductGrid products={products} />
      <Pagination page={page} category={category} />
    </div>
  )
}
```

### Client-Side URL Sync

```typescript
// components/blocks/product-filter.tsx
"use client"

import { useRouter, useSearchParams, usePathname } from "next/navigation"
import { useCallback } from "react"

export function ProductFilter() {
  const router = useRouter()
  const searchParams = useSearchParams()
  
  const updateFilter = useCallback((key: string, value: string) => {
    const params = new URLSearchParams(searchParams.toString())
    params.set(key, value)
    router.push(`${pathname}?${params.toString()}`)
  }, [router, pathname, searchParams])
  
  return (
    <Select onValueChange={(v) => updateFilter("category", v)}>
      <SelectTrigger>{searchParams.get("category") || "All"}</SelectTrigger>
      <SelectContent>
        <SelectItem value="all">All</SelectItem>
        <SelectItem value="electronics">Electronics</SelectItem>
      </SelectContent>
    </Select>
  )
}
```

---

## Form State

See [Form Handling](./form-handling.md) for detailed patterns.

```typescript
// react-hook-form handles form state automatically
import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"

const form = useForm({
  resolver: zodResolver(schema),
  defaultValues: {},
})
```

---

## Client State

Use `useState` for local UI state that doesn't need to be global:

### Local State Examples

```typescript
// Component-local state
function Toggle() {
  const [isOpen, setIsOpen] = useState(false)
  return <Button onClick={() => setIsOpen(!isOpen)}>Toggle</Button>
}

// Derived state
function UserList({ users }: { users: User[] }) {
  const [filter, setFilter] = useState("")
  
  const filteredUsers = useMemo(() => {
    return users.filter(u => u.name.includes(filter))
  }, [users, filter])
  
  return (
    <>
      <Input value={filter} onChange={e => setFilter(e.target.value)} />
      <UserTable users={filteredUsers} />
    </>
  )
}
```

### State Colocation

```typescript
// ❌ Wrong - state too high
function DashboardPage() {
  const [selectedId, setSelectedId] = useState<string | null>(null)
  
  return (
    <Sidebar>
      <NavItems onSelect={setSelectedId} />
    </Sidebar>
    <Main>
      <UserDetail id={selectedId} />
    </Main>
  )
}

// ✅ Right - state where it's used
function DashboardPage() {
  return (
    <Sidebar>
      <NavItems />
    </Sidebar>
    <Main>
      <UserDetail />
    </Main>
  )
}

function NavItems() {
  const [selectedId, setSelectedId] = useState<string | null>(null)
  // Only NavItems knows about selection
}
```

---

## Global State (Zustand)

Only promote to global state when truly needed across the app.

### When to Use Zustand

- **Theme** (dark/light mode) — use with `next-themes`
- **Auth user** (current logged-in user)
- **Cart** (e-commerce checkout flow)
- **UI elements** (sidebar open state, modals)

### Zustand Store Pattern

```typescript
// lib/stores/use-user-store.ts
import { create } from "zustand"
import { persist } from "zustand/middleware"

interface UserState {
  user: User | null
  setUser: (user: User | null) => void
  logout: () => void
}

export const useUserStore = create<UserState>()(
  persist(
    (set) => ({
      user: null,
      setUser: (user) => set({ user }),
      logout: () => set({ user: null }),
    }),
    { name: "user-storage" }
  )
)
```

### Store Usage

```typescript
// components/layout/user-menu.tsx
"use client"

import { useUserStore } from "@/lib/stores/use-user-store"

export function UserMenu() {
  const { user, logout } = useUserStore()
  
  if (!user) return <SignInButton />
  
  return (
    <DropdownMenu>
      <DropdownMenuTrigger>{user.name}</DropdownMenuTrigger>
      <DropdownMenuContent>
        <DropdownMenuItem onClick={logout}>Sign Out</DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  )
}
```

### Separate Stores by Domain

```typescript
// ✅ Good - focused stores
const useUserStore = create((set) => ({ user: null, setUser: ... }))
const useCartStore = create((set) => ({ items: [], addItem: ... }))
const useUIStore = create((set) => ({ sidebarOpen: false, toggleSidebar: ... }))

// ❌ Bad - god store
const useStore = create((set) => ({
  user: null,
  cart: [],
  sidebar: false,
  // ... hundreds of unrelated items
}))
```

---

## Providers Setup

### Required Providers

```typescript
// app/layout.tsx
import { ThemeProvider } from "@/providers/theme-provider"
import { QueryProvider } from "@/providers/query-provider"
import { Toaster } from "@/components/ui/sonner"  // or shadcn toast

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body>
        <ThemeProvider defaultTheme="system" storageKey="theme">
          <QueryProvider>
            {children}
            <Toaster />
          </QueryProvider>
        </ThemeProvider>
      </body>
    </html>
  )
}
```

---

## Common Mistakes

### ❌ Overusing Global State

```typescript
// Bad
const useStore = create((set) => ({
  count: 0,
  setCount: (count) => set({ count }),
  // ... everything here
}))
```

### ✅ Focused Stores

```typescript
// Good
const useCountStore = create((set) => ({ count: 0, setCount: ... }))
```

### ❌ Storing Server Data in Client State

```typescript
// Bad - redundant fetching
"use client"
export function UsersPage() {
  const [users, setUsers] = useState([])
  useEffect(() => {
    fetch("/api/users").then(res => res.json()).then(setUsers)
  }, [])
}
```

### ✅ Fetch on Server

```typescript
// Good - server fetches, pass to client
export default async function UsersPage() {
  const users = await fetchUsers()
  return <UsersTable users={users} />
}
```

### ❌ No Cleanup in Subscriptions

```typescript
// Bad
useEffect(() => {
  const ws = new WebSocket(url)
  ws.onmessage = handler
}, [url])
```

### ✅ Proper Cleanup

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
