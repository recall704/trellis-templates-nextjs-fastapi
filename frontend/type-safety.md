# Type Safety

> Type safety patterns in this project.

---

## Overview

This project uses **TypeScript strict mode** for compile-time safety and **Zod** for runtime validation. API types are generated from FastAPI OpenAPI schemas.

### Key Principles

1. **Strict Mode**: All TypeScript checks enabled
2. **No `any`**: Use `unknown` with Zod validation
3. **Validate External Data**: API responses, form data, env vars
4. **Generate Types**: From FastAPI OpenAPI spec
5. **Co-locate Types**: Keep types near the code that uses them

---

## TypeScript Configuration

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": false,
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

---

## API Type Generation

Generate TypeScript types from FastAPI OpenAPI schema:

```bash
# Using openapi-typescript
npx openapi-typescript https://your-api.com/openapi.json -o src/types/api.ts
```

### Generated API Types

```typescript
// types/api.ts (generated)
export interface User {
  id: string
  name: string
  email: string
  role: "admin" | "user" | "guest"
  created_at: string
}

export interface CreateUserRequest {
  name: string
  email: string
  password: string
}

export interface UpdateUserRequest {
  name?: string
  email?: string
  role?: "admin" | "user" | "guest"
}

export interface PaginatedResponse {
  data: User[]
  total: number
  page: number
  page_size: number
}

export interface ApiError {
  detail: string
}
```

---

## API Client

### Fetch Wrapper

```typescript
// lib/api-client.ts

type FetchOptions = RequestInit & {
  params?: Record<string, string | number | boolean>
}

class ApiClient {
  private baseUrl: string
  
  constructor(baseUrl: string = "") {
    this.baseUrl = baseUrl
  }
  
  private async request<T>(
    endpoint: string, 
    options: FetchOptions = {}
  ): Promise<T> {
    const { params, ...fetchOptions } = options
    
    let url = `${this.baseUrl}${endpoint}`
    if (params) {
      const searchParams = new URLSearchParams(
        Object.entries(params).map(([k, v]) => [k, String(v)])
      )
      url += `?${searchParams}`
    }
    
    const response = await fetch(url, {
      ...fetchOptions,
      headers: {
        "Content-Type": "application/json",
        ...fetchOptions.headers,
      },
    })
    
    if (!response.ok) {
      const error = await response.json().catch(() => ({ detail: "Request failed" }))
      throw new ApiError(error.detail || `HTTP ${response.status}`)
    }
    
    return response.json()
  }
  
  get<T>(endpoint: string, options?: FetchOptions): Promise<T> {
    return this.request<T>(endpoint, { ...options, method: "GET" })
  }
  
  post<T>(endpoint: string, data: unknown, options?: FetchOptions): Promise<T> {
    return this.request<T>(endpoint, {
      ...options,
      method: "POST",
      body: JSON.stringify(data),
    })
  }
  
  put<T>(endpoint: string, data: unknown, options?: FetchOptions): Promise<T> {
    return this.request<T>(endpoint, {
      ...options,
      method: "PUT",
      body: JSON.stringify(data),
    })
  }
  
  patch<T>(endpoint: string, data: unknown, options?: FetchOptions): Promise<T> {
    return this.request<T>(endpoint, {
      ...options,
      method: "PATCH",
      body: JSON.stringify(data),
    })
  }
  
  delete<T>(endpoint: string, options?: FetchOptions): Promise<T> {
    return this.request<T>(endpoint, { ...options, method: "DELETE" })
  }
}

export const apiClient = new ApiClient(process.env.NEXT_PUBLIC_API_URL)
```

### Usage

```typescript
// In Server Component
const users = await apiClient.get<User[]>("/users")

// In TanStack Query hook
const { data: users } = useQuery({
  queryKey: ["users"],
  queryFn: () => apiClient.get<User[]>("/users"),
})
```

---

## Zod Validation

### Why Zod?

Zod validates data at runtime and infers TypeScript types from schemas:

```typescript
import { z } from "zod"

// Define schema - TypeScript type is inferred
const UserSchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1).max(100),
  email: z.string().email(),
  role: z.enum(["admin", "user", "guest"]),
  createdAt: z.coerce.date(),
})

// Type is inferred
type User = z.infer<typeof UserSchema>

// Parse validates at runtime
const user = UserSchema.parse(apiResponse)
// user is User if parse succeeds, throws if invalid
```

### Common Validators

```typescript
import { z } from "zod"

// String validators
z.string()
z.string().min(1)              // Non-empty
z.string().email()             // Email format
z.string().url()               // Valid URL
z.string().regex(/^\d+$/)     // Regex pattern

// Number validators
z.number()
z.number().int()              // Integer
z.number().min(0)             // Non-negative
z.number().max(100)           // Bounded

// Optional & nullable
z.string().optional()         // string | undefined
z.string().nullable()         // string | null
z.string().nullish()          // string | null | undefined

// Default value
z.string().default("")

// Transformations
z.coerce.date()               // Parse string to Date
z.coerce.number()             // Parse string to number

// Arrays
z.array(z.string())           // string[]
z.array(z.string()).min(1)   // Non-empty array

// Objects
z.object({
  name: z.string(),
  email: z.string(),
})

// Unions
z.union([z.string(), z.number()])
z.enum(["pending", "done"])   // Union of literals
```

### Complex Schemas

```typescript
// Nested objects
const AddressSchema = z.object({
  street: z.string(),
  city: z.string(),
  country: z.string(),
  zip: z.string().regex(/^\d{5}(-\d{4})?$/),
})

const UserWithAddressSchema = z.object({
  name: z.string().min(1),
  email: z.string().email(),
  addresses: z.array(AddressSchema).min(1),
})

// Discriminated unions
const EventSchema = z.discriminatedUnion("type", [
  z.object({ type: z.literal("click"), x: z.number(), y: z.number() }),
  z.object({ type: z.literal("keydown"), key: z.string() }),
])

type Event = z.infer<typeof EventSchema>
```

### API Response Validation

```typescript
// Validate API responses
async function fetchUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`)
  const json = await response.json()
  
  return UserSchema.parse(json) // Throws if invalid
}

// Safe parse for conditional handling
async function fetchUserSafe(id: string) {
  const response = await fetch(`/api/users/${id}`)
  const json = await response.json()
  
  const result = UserSchema.safeParse(json)
  if (!result.success) {
    console.error("Invalid user data:", result.error)
    return null
  }
  return result.data
}
```

### Environment Variables

```typescript
// lib/env.ts
import { z } from "zod"

const envSchema = z.object({
  NEXT_PUBLIC_APP_URL: z.string().url(),
  NEXT_PUBLIC_API_URL: z.string().url(),
  DATABASE_URL: z.string().url(),
  API_SECRET: z.string().min(1),
})

const parseResult = envSchema.safeParse(process.env)

if (!parseResult.success) {
  console.error("Invalid environment variables:", parseResult.error.flatten())
  throw new Error("Invalid environment configuration")
}

export const env = parseResult.data
```

---

## Type Organization

### Shared Types

```typescript
// types/index.ts
export interface BaseEntity {
  id: string
  createdAt: Date
  updatedAt: Date
}

export interface PaginatedRequest {
  page?: number
  pageSize?: number
}

export interface ApiResponse<T> {
  data: T
  message?: string
}
```

### Co-located Types

```typescript
// features/users/types/user.ts
export interface User {
  id: string
  name: string
  email: string
  role: "admin" | "user" | "guest"
}

export interface UserCreate {
  name: string
  email: string
  password: string
}

export interface UserUpdate extends Partial<UserCreate> {
  id: string
}
```

### Component Props Types

```typescript
// Prefer interface for object shapes
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: "default" | "outline" | "ghost" | "destructive"
  size?: "sm" | "md" | "lg" | "icon"
  isLoading?: boolean
}

// Prefer type for unions/primitives
type BadgeVariant = "default" | "success" | "warning" | "error"
type IconName = "plus" | "minus" | "edit" | "delete"
```

---

## Type Guards

```typescript
// Manual type guard
function isUser(obj: unknown): obj is User {
  return (
    typeof obj === "object" &&
    obj !== null &&
    "id" in obj &&
    "email" in obj &&
    typeof (obj as User).id === "string"
  )
}

// Zod-generated guard
const UserSchema = z.object({
  id: z.string(),
  email: z.string(),
})

function isUser(obj: unknown): obj is User {
  return UserSchema.safeParse(obj).success
}
```

---

## Forbidden Patterns

### ❌ `any`

```typescript
// Forbidden
function process(data: any) { ... }

// Use unknown with Zod
function process(data: unknown) {
  const validated = MySchema.parse(data)
}
```

### ❌ `as` Assertions

```typescript
// Forbidden
const user = response.data as User

// Use safe parsing
const user = UserSchema.parse(response.data)
```

### ❌ Non-null Assertion `!`

```typescript
// Forbidden
const name = user!.name

// Check explicitly
const name = user?.name ?? "Anonymous"
```

### ❌ Index Signatures with `any`

```typescript
// Forbidden
interface LooseUser {
  [key: string]: any
}

// Use explicit properties
interface StrictUser {
  id: string
  name: string
  email: string
}
```

---

**Language**: All documentation should be written in **English**.
