# Form Handling

> Form patterns using react-hook-form + zod + shadcn Form.

---

## Overview

All forms in this project use **react-hook-form** with **zod resolver** for validation and **shadcn Form components** for UI.

### Stack

- **react-hook-form**: Form state management
- **@hookform/resolvers/zod**: Zod integration
- **shadcn Form**: Form UI components
- **Server Actions**: Form submission

---

## Project Setup

### Install Dependencies

```bash
npm install react-hook-form @hookform/resolvers zod
# or
pnpm add react-hook-form @hookform/resolvers zod
```

### shadcn Form Components

```bash
npx shadcn@latest add form
```

This adds `components/ui/form.tsx` and `components/ui/input.tsx`, `components/ui/label.tsx`, `components/ui/card.tsx`.

---

## Zod Schema Definition

Define validation schema first:

```typescript
// lib/validators/user.ts
import { z } from "zod"

export const CreateUserSchema = z.object({
  name: z
    .string()
    .min(1, "Name is required")
    .max(100, "Name must be less than 100 characters"),
  email: z
    .string()
    .min(1, "Email is required")
    .email("Invalid email format"),
  password: z
    .string()
    .min(8, "Password must be at least 8 characters")
    .regex(/[A-Z]/, "Password must contain an uppercase letter")
    .regex(/[0-9]/, "Password must contain a number"),
  role: z.enum(["admin", "user", "guest"]),
})

export const UpdateUserSchema = CreateUserSchema.partial()

export const LoginSchema = z.object({
  email: z.string().min(1, "Email is required").email("Invalid email"),
  password: z.string().min(1, "Password is required"),
})

// Infer types
export type CreateUserInput = z.infer<typeof CreateUserSchema>
export type UpdateUserInput = z.infer<typeof UpdateUserSchema>
export type LoginInput = z.infer<typeof LoginSchema>
```

---

## Form Component Pattern

### Complete Form Component

```typescript
// components/forms/user-form.tsx
"use client"

import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"
import { CreateUserSchema, CreateUserInput } from "@/lib/validators/user"
import {
  Form,
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form"
import { Input } from "@/components/ui/input"
import { Button } from "@/components/ui/button"
import { useActionState } from "react"
import { createUserAction } from "@/actions/user-actions"

interface UserFormProps {
  onSuccess?: () => void
}

export function UserForm({ onSuccess }: UserFormProps) {
  const [state, action, isPending] = useActionState(createUserAction, null)

  const form = useForm<CreateUserInput>({
    resolver: zodResolver(CreateUserSchema),
    defaultValues: {
      name: "",
      email: "",
      password: "",
      role: "user",
    },
  })

  // Handle server action response
  useEffect(() => {
    if (state?.success && onSuccess) {
      onSuccess()
      form.reset()
    }
  }, [state, onSuccess, form])

  return (
    <Form {...form}>
      <form action={action} className="space-y-6">
        <FormField
          control={form.control}
          name="name"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Name</FormLabel>
              <FormControl>
                <Input placeholder="John Doe" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="email"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Email</FormLabel>
              <FormControl>
                <Input type="email" placeholder="john@example.com" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="password"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Password</FormLabel>
              <FormControl>
                <Input type="password" placeholder="••••••••" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="role"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Role</FormLabel>
              <FormControl>
                <select {...field} className="flex h-9 w-full rounded-md border border-input bg-transparent px-3 py-1 text-sm shadow-sm">
                  <option value="user">User</option>
                  <option value="admin">Admin</option>
                  <option value="guest">Guest</option>
                </select>
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        {state?.errors && (
          <div className="text-sm text-destructive">
            {Object.values(state.errors).flat().map((error, i) => (
              <p key={i}>{error}</p>
            ))}
          </div>
        )}

        <Button type="submit" className="w-full" disabled={isPending}>
          {isPending ? "Creating..." : "Create User"}
        </Button>
      </form>
    </Form>
  )
}
```

---

## Server Action Handler

```typescript
// actions/user-actions.ts
"use server"

import { z } from "zod"
import { revalidatePath } from "next/cache"
import { CreateUserSchema } from "@/lib/validators/user"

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
    password: formData.get("password"),
    role: formData.get("role"),
  }

  const parsed = CreateUserSchema.safeParse(data)

  if (!parsed.success) {
    return {
      errors: parsed.error.flatten().fieldErrors,
    }
  }

  try {
    await createUser(parsed.data)
    revalidatePath("/users")
    return { success: true }
  } catch (error) {
    return {
      errors: { _form: ["Failed to create user"] },
    }
  }
}
```

---

## Form Variants

### Login Form

```typescript
// lib/validators/auth.ts
import { z } from "zod"

export const LoginSchema = z.object({
  email: z.string().min(1, "Email is required").email("Invalid email"),
  password: z.string().min(1, "Password is required"),
})

export type LoginInput = z.infer<typeof LoginSchema>
```

```typescript
// components/forms/login-form.tsx
"use client"

import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"
import { LoginSchema, LoginInput } from "@/lib/validators/auth"
import {
  Form,
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form"
import { Input } from "@/components/ui/input"
import { Button } from "@/components/ui/button"
import { loginAction } from "@/actions/auth-actions"

export function LoginForm() {
  const form = useForm<LoginInput>({
    resolver: zodResolver(LoginSchema),
    defaultValues: {
      email: "",
      password: "",
    },
  })

  return (
    <Form {...form}>
      <form action={loginAction} className="space-y-4">
        <FormField
          control={form.control}
          name="email"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Email</FormLabel>
              <FormControl>
                <Input type="email" placeholder="admin@example.com" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="password"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Password</FormLabel>
              <FormControl>
                <Input type="password" placeholder="••••••••" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        <Button type="submit" className="w-full">
          Sign In
        </Button>
      </form>
    </Form>
  )
}
```

---

## Form Field Components

### Reusable Select Field

```typescript
// components/forms/fields/select-field.tsx
"use client"

import { useForm } from "react-hook-form"
import {
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form"
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select"

interface SelectFieldProps {
  control: any
  name: string
  label: string
  placeholder?: string
  options: { value: string; label: string }[]
}

export function SelectField({
  control,
  name,
  label,
  placeholder,
  options,
}: SelectFieldProps) {
  return (
    <FormField
      control={control}
      name={name}
      render={({ field }) => (
        <FormItem>
          <FormLabel>{label}</FormLabel>
          <FormControl>
            <Select onValueChange={field.onChange} defaultValue={field.value}>
              <SelectTrigger>
                <SelectValue placeholder={placeholder} />
              </SelectTrigger>
              <SelectContent>
                {options.map((option) => (
                  <SelectItem key={option.value} value={option.value}>
                    {option.label}
                  </SelectItem>
                ))}
              </SelectContent>
            </Select>
          </FormControl>
          <FormMessage />
        </FormItem>
      )}
    />
  )
}
```

### Usage

```typescript
// In form
<SelectField
  control={form.control}
  name="role"
  label="Role"
  placeholder="Select a role"
  options={[
    { value: "user", label: "User" },
    { value: "admin", label: "Admin" },
  ]}
/>
```

---

## Validation Patterns

### Custom Validation

```typescript
// Schema with custom validation
const ProfileSchema = z.object({
  username: z
    .string()
    .min(3, "Username must be at least 3 characters")
    .max(20, "Username must be less than 20 characters")
    .regex(/^[a-zA-Z0-9_]+$/, "Only letters, numbers, and underscores"),
  
  website: z
    .string()
    .url("Invalid URL")
    .optional()
    .or(z.literal("")),
  
  bio: z
    .string()
    .max(160, "Bio must be less than 160 characters")
    .optional(),
})

// Async validation example
const UniqueEmailSchema = z.object({
  email: z.string().email().refine(
    async (email) => {
      const exists = await checkEmailExists(email)
      return !exists
    },
    { message: "Email already in use" }
  ),
})
```

### Dependent Fields

```typescript
const DateRangeSchema = z.object({
  startDate: z.date(),
  endDate: z.date(),
}).refine((data) => data.endDate > data.startDate, {
  message: "End date must be after start date",
  path: ["endDate"],
})
```

---

## Error Display

### Inline Errors (Recommended)

```typescript
// shadcn FormMessage shows error automatically
<FormField
  control={form.control}
  name="email"
  render={({ field }) => (
    <FormItem>
      <FormLabel>Email</FormLabel>
      <FormControl>
        <Input {...field} />
      </FormControl>
      <FormMessage />  {/* Shows error if field has error */}
    </FormItem>
  )}
/>
```

### Form-level Error

```typescript
{state?.errors?._form && (
  <div className="p-3 rounded-md bg-destructive/10 text-destructive text-sm">
    {state.errors._form.map((error, i) => (
      <p key={i}>{error}</p>
    ))}
  </div>
)}
```

---

## Loading States

### Submit Button State

```typescript
// With Server Actions and useActionState
const [state, action, isPending] = useActionState(createUserAction, null)

<Button type="submit" disabled={isPending}>
  {isPending ? (
    <>
      <span className="mr-2">...</span>
      Creating...
    </>
  ) : (
    "Create User"
  )}
</Button>
```

### Form-level Disabled

```typescript
// Disable entire form during submission
<form onSubmit={form.handleSubmit(action)} className="space-y-4">
  {/* Form fields */}
</form>

// When isPending, all fields are visually disabled
// The disabled attribute propagates automatically
```

---

## Best Practices

### ✅ Do: Reset Form on Success

```typescript
useEffect(() => {
  if (state?.success) {
    form.reset()
    onSuccess?.()
  }
}, [state, form, onSuccess])
```

### ✅ Do: Provide Default Values

```typescript
const form = useForm({
  resolver: zodResolver(Schema),
  defaultValues: {
    name: "",
    email: "",
  },
})
```

### ✅ Do: Use Field Arrays for Dynamic Lists

```typescript
// For dynamic form fields (emails, skills, etc.)
import { useFieldArray } from "react-hook-form"

const { fields, append, remove } = useFieldArray({
  control: form.control,
  name: "emails",
})
```

### ❌ Don't: Mix Validation Libraries

```typescript
// ❌ Bad - mixing zod with yup
const { resolver } = useForm({
  resolver: zodResolver(schema), // OR yupResolver
})
```

### ❌ Don't: Skip Server Validation

```typescript
// ❌ Bad - only client validation
// Always validate on server too with Server Actions
export async function submitAction(data: FormData) {
  const parsed = MySchema.safeParse(Object.fromEntries(data))
  // Server-side validation
}
```

---

## Common Patterns

### Image Upload Form

```typescript
const ImageUploadSchema = z.object({
  file: z
    .instanceof(File, { message: "File is required" })
    .refine((file) => file.size <= 5 * 1024 * 1024, "Max 5MB")
    .refine(
      (file) => ["image/jpeg", "image/png", "image/webp"].includes(file.type),
      "Only JPG, PNG, or WebP"
    ),
  caption: z.string().max(500).optional(),
})

// In form component
<FormField
  control={form.control}
  name="file"
  render={({ field: { value, onChange, ...fieldProps } }) => (
    <FormItem>
      <FormLabel>Image</FormLabel>
      <FormControl>
        <Input
          type="file"
          accept="image/*"
          onChange={(e) => onChange(e.target.files?.[0])}
          {...fieldProps}
        />
      </FormControl>
      <FormMessage />
    </FormItem>
  )}
/>
```

### Search Form

```typescript
const SearchSchema = z.object({
  query: z.string().min(1, "Search query required"),
  category: z.string().optional(),
})

// In component
"use client"

import { useRouter, useSearchParams } from "next/navigation"

export function SearchForm() {
  const router = useRouter()
  const searchParams = useSearchParams()
  
  const form = useForm({
    resolver: zodResolver(SearchSchema),
    defaultValues: {
      query: searchParams.get("q") || "",
      category: searchParams.get("category") || "",
    },
  })
  
  const onSubmit = (data: z.infer<typeof SearchSchema>) => {
    const params = new URLSearchParams()
    if (data.query) params.set("q", data.query)
    if (data.category) params.set("category", data.category)
    router.push(`/search?${params}`)
  }
  
  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)}>
        {/* fields */}
      </form>
    </Form>
  )
}
```

---

**Language**: All documentation should be written in **English**.
