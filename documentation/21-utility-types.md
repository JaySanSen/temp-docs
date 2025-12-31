# 21. Utility Types in TypeScript

[<- Previous: keyof & typeof](./20-keyof-typeof.md) | [Next: Closures & Callbacks ->](./22-closures-callbacks.md)

---

## Overview

Utility types are built-in TypeScript types that transform other types. They help you create new types based on existing ones without repeating yourself.

**Why Utility Types?**
- Avoid duplicating type definitions
- Create variations of types (optional, readonly, partial)
- Extract or exclude parts of types
- Work with function types

**Common Utility Types:**
- `Partial<T>` - Make all properties optional
- `Required<T>` - Make all properties required
- `Readonly<T>` - Make all properties readonly
- `Pick<T, K>` - Select specific properties
- `Omit<T, K>` - Remove specific properties
- `Record<K, V>` - Create object type with specific key/value types

---

## Partial<T>

Makes all properties of `T` optional. Useful for update operations where you only want to change some fields.

```typescript
interface User {
    name: string;
    email: string;
    age: number;
}

// All properties become optional
type PartialUser = Partial<User>;
// Equivalent to:
// {
//     name?: string;
//     email?: string;
//     age?: number;
// }

// Use case: Update function that accepts any subset of fields
function updateUser(id: number, updates: Partial<User>): void {
    // Can pass any combination of fields
}

updateUser(1, { name: "New Name" });           // OK
updateUser(1, { email: "new@example.com" });   // OK
updateUser(1, { name: "New", age: 30 });       // OK
updateUser(1, {});                              // OK (no updates)
```

---

## Required<T>

Makes all properties of `T` required (removes optional `?` modifier). The opposite of `Partial<T>`.

```typescript
interface Config {
    host: string;
    port?: number;
    ssl?: boolean;
}

// All properties become required
type RequiredConfig = Required<Config>;
// Equivalent to:
// {
//     host: string;
//     port: number;
//     ssl: boolean;
// }

// Use case: Ensure all config options are set after defaults are applied
function createServer(config: RequiredConfig): void {
    // config.port is guaranteed to exist
    console.log(`Starting on port ${config.port}`);
}

// Must provide all properties
createServer({ host: "localhost", port: 3000, ssl: true });

// Error: port and ssl are required
// createServer({ host: "localhost" });
```

---

## Readonly<T>

Makes all properties of `T` readonly. Prevents modification after creation.

```typescript
interface Point {
    x: number;
    y: number;
}

type ReadonlyPoint = Readonly<Point>;
// Equivalent to:
// {
//     readonly x: number;
//     readonly y: number;
// }

const origin: ReadonlyPoint = { x: 0, y: 0 };
// origin.x = 10;  // Error: Cannot assign to 'x' because it is a read-only property

// Use case: Immutable state
interface State {
    users: string[];
    count: number;
}

function getState(): Readonly<State> {
    return { users: ["Alice"], count: 1 };
}

const state = getState();
// state.count = 5;  // Error: readonly
```

**Note:** `Readonly<T>` is shallow. Nested objects are not made readonly:

```typescript
interface Nested {
    data: { value: number };
}

const obj: Readonly<Nested> = { data: { value: 1 } };
obj.data.value = 2;  // This works! data itself is readonly, but its contents are not
// obj.data = { value: 3 };  // Error: Cannot assign to 'data'
```

---

## Pick<T, K>

Creates a type with only the specified properties from `T`. Use when you need a subset of an existing type.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
    createdAt: Date;
}

// Pick only id and name
type UserPreview = Pick<User, "id" | "name">;
// Equivalent to:
// {
//     id: number;
//     name: string;
// }

// Use case: API response that only includes some fields
function getUserPreview(id: number): UserPreview {
    const user = findUser(id);
    return {
        id: user.id,
        name: user.name
    };
}

// Pick multiple properties
type UserCredentials = Pick<User, "email" | "password">;
```

---

## Omit<T, K>

Creates a type with all properties from `T` except the specified ones. The opposite of `Pick<T, K>`.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

// Remove password from the type
type SafeUser = Omit<User, "password">;
// Equivalent to:
// {
//     id: number;
//     name: string;
//     email: string;
// }

// Use case: Return user data without sensitive fields
function getPublicProfile(id: number): SafeUser {
    const user = findUser(id);
    const { password, ...safeUser } = user;
    return safeUser;
}

// Omit multiple properties
type UserBasic = Omit<User, "password" | "email">;
// { id: number; name: string; }
```

---

## Record<K, V>

Creates an object type where all keys are of type `K` and all values are of type `V`. Useful for dictionaries and lookup tables.

```typescript
// Simple dictionary
type StringDictionary = Record<string, string>;

const translations: StringDictionary = {
    hello: "hola",
    goodbye: "adios"
};

// With specific keys (string literal union)
type Role = "admin" | "user" | "guest";

type RolePermissions = Record<Role, string[]>;

const permissions: RolePermissions = {
    admin: ["read", "write", "delete"],
    user: ["read", "write"],
    guest: ["read"]
};

// With complex value type
interface UserInfo {
    name: string;
    age: number;
}

type UserDatabase = Record<string, UserInfo>;

const users: UserDatabase = {
    "user_1": { name: "Alice", age: 30 },
    "user_2": { name: "Bob", age: 25 }
};
```

---

## Exclude<T, U>

Removes types from a union. Creates a type by excluding from `T` all types that are assignable to `U`.

```typescript
type AllStatuses = "pending" | "approved" | "rejected" | "cancelled";

// Remove specific values from union
type ActiveStatuses = Exclude<AllStatuses, "cancelled">;
// Result: "pending" | "approved" | "rejected"

type SuccessStatuses = Exclude<AllStatuses, "rejected" | "cancelled">;
// Result: "pending" | "approved"

// Use case: Filter out null/undefined
type MaybeString = string | null | undefined;
type DefiniteString = Exclude<MaybeString, null | undefined>;
// Result: string
```

---

## Extract<T, U>

Extracts types from a union. Creates a type by extracting from `T` all types that are assignable to `U`. The opposite of `Exclude<T, U>`.

```typescript
type AllTypes = string | number | boolean | null;

// Extract only string and number
type Primitives = Extract<AllTypes, string | number>;
// Result: string | number

// Use case: Extract specific statuses
type AllStatuses = "pending" | "approved" | "rejected" | "cancelled";
type FinalStatuses = Extract<AllStatuses, "approved" | "rejected">;
// Result: "approved" | "rejected"
```

---

## NonNullable<T>

Removes `null` and `undefined` from a type.

```typescript
type MaybeString = string | null | undefined;

type DefiniteString = NonNullable<MaybeString>;
// Result: string

// Practical example
function getValue(): string | null {
    return Math.random() > 0.5 ? "value" : null;
}

function processValue(value: NonNullable<ReturnType<typeof getValue>>): void {
    // value is guaranteed to be string, not null
    console.log(value.toUpperCase());
}
```

---

## ReturnType<T>

Extracts the return type of a function type.

```typescript
function getUser() {
    return { id: 1, name: "Alice", email: "alice@example.com" };
}

// Extract the return type
type User = ReturnType<typeof getUser>;
// Result: { id: number; name: string; email: string; }

// Use the extracted type
const user: User = {
    id: 2,
    name: "Bob",
    email: "bob@example.com"
};

// Works with arrow functions too
const createConfig = () => ({
    host: "localhost",
    port: 3000
});

type Config = ReturnType<typeof createConfig>;
// Result: { host: string; port: number; }
```

---

## Parameters<T>

Extracts the parameter types of a function as a tuple.

```typescript
function updateUser(id: number, name: string, active: boolean): void {
    // ...
}

type UpdateParams = Parameters<typeof updateUser>;
// Result: [id: number, name: string, active: boolean]

// Use case: Wrapper function with same parameters
function logAndUpdate(...args: Parameters<typeof updateUser>): void {
    console.log("Updating with:", args);
    updateUser(...args);
}

logAndUpdate(1, "Alice", true);

// Access individual parameter types
type FirstParam = Parameters<typeof updateUser>[0];  // number
type SecondParam = Parameters<typeof updateUser>[1]; // string
```

---

## Awaited<T>

Extracts the type that a Promise resolves to. Useful for async function return types.

```typescript
type PromiseString = Promise<string>;
type Result = Awaited<PromiseString>;
// Result: string

// Works with nested promises
type NestedPromise = Promise<Promise<number>>;
type FlatResult = Awaited<NestedPromise>;
// Result: number

// Practical example with async function
async function fetchUser(): Promise<{ id: number; name: string }> {
    return { id: 1, name: "Alice" };
}

type User = Awaited<ReturnType<typeof fetchUser>>;
// Result: { id: number; name: string }
```

---

## ConstructorParameters<T>

Extracts the parameter types from a class constructor.

```typescript
class User {
    constructor(
        public name: string,
        public age: number,
        public email: string
    ) {}
}

type UserParams = ConstructorParameters<typeof User>;
// Result: [name: string, age: number, email: string]

// Use case: Factory function
function createUser(...args: ConstructorParameters<typeof User>): User {
    return new User(...args);
}

const user = createUser("Alice", 30, "alice@example.com");
```

---

## InstanceType<T>

Extracts the instance type from a class constructor type.

```typescript
class User {
    constructor(public name: string) {}
    greet() { return `Hello, ${this.name}`; }
}

type UserInstance = InstanceType<typeof User>;
// Result: User

// Use case: Generic factory function
function create<T extends new (...args: any[]) => any>(
    Constructor: T,
    ...args: ConstructorParameters<T>
): InstanceType<T> {
    return new Constructor(...args);
}

const user = create(User, "Alice");
// user is of type User
```

---

## Combining Utility Types

Utility types can be combined for more complex transformations:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
    createdAt: Date;
}

// Partial + Omit: Optional update without id
type UserUpdate = Partial<Omit<User, "id" | "createdAt">>;
// Result: { name?: string; email?: string; password?: string; }

// Pick + Readonly: Immutable identifier
type UserId = Readonly<Pick<User, "id">>;
// Result: { readonly id: number; }

// Required + Pick: Ensure specific fields exist
type RequiredEmail = Required<Pick<User, "email" | "name">>;
// Result: { email: string; name: string; }
```

---

## Practical Examples

### Form Handling

```typescript
interface FormData {
    username: string;
    email: string;
    password: string;
    confirmPassword: string;
}

// Form state with partial data during input
type FormState = Partial<FormData>;

// Validation errors for each field
type FormErrors = Partial<Record<keyof FormData, string>>;

const errors: FormErrors = {
    email: "Invalid email format",
    password: "Password too short"
};
```

### API Response Types

```typescript
interface Article {
    id: number;
    title: string;
    content: string;
    author: string;
    createdAt: Date;
    updatedAt: Date;
}

// List view: minimal data
type ArticlePreview = Pick<Article, "id" | "title" | "author">;

// Create request: no id or timestamps
type CreateArticle = Omit<Article, "id" | "createdAt" | "updatedAt">;

// Update request: partial data, no id
type UpdateArticle = Partial<Omit<Article, "id" | "createdAt" | "updatedAt">>;
```

### Configuration with Defaults

```typescript
interface Options {
    timeout: number;
    retries: number;
    baseUrl: string;
    headers: Record<string, string>;
}

// User can provide partial config
function createClient(options: Partial<Options> = {}): void {
    const defaults: Required<Options> = {
        timeout: 5000,
        retries: 3,
        baseUrl: "https://api.example.com",
        headers: {}
    };
    
    const config: Options = { ...defaults, ...options };
    // config is now complete with all required fields
}

createClient({ timeout: 10000 });  // Override just timeout
createClient();                     // Use all defaults
```

---

## Summary Table

| Utility Type | Description | Example |
|--------------|-------------|---------|
| `Partial<T>` | All properties optional | `Partial<User>` |
| `Required<T>` | All properties required | `Required<Config>` |
| `Readonly<T>` | All properties readonly | `Readonly<State>` |
| `Pick<T, K>` | Select properties | `Pick<User, "id" \| "name">` |
| `Omit<T, K>` | Remove properties | `Omit<User, "password">` |
| `Record<K, V>` | Object with key/value types | `Record<string, number>` |
| `Exclude<T, U>` | Remove from union | `Exclude<Status, "cancelled">` |
| `Extract<T, U>` | Keep from union | `Extract<Status, "active">` |
| `NonNullable<T>` | Remove null/undefined | `NonNullable<string \| null>` |
| `ReturnType<T>` | Function return type | `ReturnType<typeof fn>` |
| `Parameters<T>` | Function parameters | `Parameters<typeof fn>` |
| `Awaited<T>` | Promise resolved type | `Awaited<Promise<string>>` |
| `ConstructorParameters<T>` | Class constructor params | `ConstructorParameters<typeof Class>` |
| `InstanceType<T>` | Class instance type | `InstanceType<typeof Class>` |
