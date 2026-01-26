# 21. Utility Types in TypeScript

[<- Previous: keyof & typeof](./20-keyof-typeof.md) | [Next: Closures & Callbacks ->](./22-closures-callbacks.md)

---

## What Are Utility Types?

Utility types are **built-in TypeScript tools** that transform existing types into new ones. Think of them as "type modifiers" or "type functions" - you give them a type, and they give you back a modified version.

**In Plain Words:**
Imagine you have a blueprint for a house (a type). Utility types let you create variations:
- "Make all rooms optional" (Partial)
- "Make all rooms required" (Required)  
- "Make everything read-only" (Readonly)
- "Only include the bedroom and kitchen" (Pick)
- "Everything except the garage" (Omit)

**Visual Representation:**

```
Original Type:              Utility Type Applied:
┌─────────────────┐      ┌─────────────────┐
│ User            │      │ Partial<User>  │
├─────────────────┤      ├─────────────────┤
│ name: string    │  ─►  │ name?: string  │
│ email: string   │      │ email?: string │
│ age: number     │      │ age?: number   │
└─────────────────┘      └─────────────────┘
     Required              All Optional!
```

**Why Utility Types?**
- Avoid duplicating type definitions
- Create variations of types without rewriting them
- Keep your code DRY (Don't Repeat Yourself)
- Work with function types (extract return types, parameters)

**Common Utility Types at a Glance:**

| Utility | What It Does | Example Result |
|---------|--------------|----------------|
| `Partial<T>` | All properties optional | `{ name?: string }` |
| `Required<T>` | All properties required | `{ name: string }` |
| `Readonly<T>` | All properties readonly | `{ readonly name: string }` |
| `Pick<T, K>` | Keep only specified keys | Keep just "name" and "id" |
| `Omit<T, K>` | Remove specified keys | Remove "password" |
| `Record<K, V>` | Create key-value object type | `{ [key: string]: User }` |

---

## Partial<T>

Makes **all properties** of `T` optional (adds `?` to each property).

### What It Does

```typescript
interface User {
    name: string;
    email: string;
    age: number;
}

// All properties become optional
type PartialUser = Partial<User>;

// This is equivalent to writing:
// type PartialUser = {
//     name?: string;
//     email?: string;
//     age?: number;
// }
```

### How Partial Works Under the Hood

```typescript
// This is how Partial is implemented:
type Partial<T> = {
    [K in keyof T]?: T[K];
};
// It loops through all keys (K) in T and adds ? to each
```

### Practical Example: Update Function

```typescript
interface User {
    name: string;
    email: string;
    age: number;
}

// Without Partial - you'd need ALL fields
function updateUserBad(id: number, user: User): void {
    // Must provide name, email, AND age every time
}

// With Partial - any combination of fields works
function updateUser(id: number, updates: Partial<User>): void {
    console.log(`Updating user ${id} with:`, updates);
}

// All of these work:
updateUser(1, { name: "New Name" });  
// Output: Updating user 1 with: { name: "New Name" }

updateUser(1, { email: "new@example.com" });  
// Output: Updating user 1 with: { email: "new@example.com" }

updateUser(1, { name: "New", age: 30 });  
// Output: Updating user 1 with: { name: "New", age: 30 }

updateUser(1, {});  // Even empty is valid!
// Output: Updating user 1 with: {}
```

---

## Required<T>

Makes **all properties** of `T` required (removes optional `?` modifier). The opposite of `Partial<T>`.

### What It Does

```typescript
interface Config {
    host: string;
    port?: number;   // Optional in original
    ssl?: boolean;   // Optional in original
}

// All properties become required
type RequiredConfig = Required<Config>;

// This is equivalent to:
// type RequiredConfig = {
//     host: string;
//     port: number;     <- No longer optional!
//     ssl: boolean;     <- No longer optional!
// }
```

### How Required Works Under the Hood

```typescript
// This is how Required is implemented:
type Required<T> = {
    [K in keyof T]-?: T[K];
};
// The "-?" syntax means "remove the optional marker"
```

### Practical Example: Applying Defaults

```typescript
interface ServerConfig {
    host: string;
    port?: number;
    ssl?: boolean;
    timeout?: number;
}

// Function that applies defaults and returns fully-filled config
function applyDefaults(partial: ServerConfig): Required<ServerConfig> {
    return {
        host: partial.host,
        port: partial.port ?? 3000,       // Default: 3000
        ssl: partial.ssl ?? false,        // Default: false
        timeout: partial.timeout ?? 5000  // Default: 5000
    };
}

// Input: only host provided
const input: ServerConfig = { host: "localhost" };
const fullConfig = applyDefaults(input);

console.log(fullConfig);
// Output: { host: "localhost", port: 3000, ssl: false, timeout: 5000 }

// Now all properties are guaranteed to exist
console.log(`Port: ${fullConfig.port}`);
// Output: Port: 3000
```

### Why Use Required?

When you need to guarantee that optional values have been filled in:

```typescript
// User can provide partial input
function createServer(config: ServerConfig): void {
    const finalConfig: Required<ServerConfig> = applyDefaults(config);
    
    // Now we can safely access all properties
    console.log(`Starting server at ${finalConfig.host}:${finalConfig.port}`);
    console.log(`SSL: ${finalConfig.ssl}, Timeout: ${finalConfig.timeout}ms`);
}

createServer({ host: "example.com" });
// Output: Starting server at example.com:3000
// Output: SSL: false, Timeout: 5000ms

createServer({ host: "secure.com", ssl: true, port: 443 });
// Output: Starting server at secure.com:443
// Output: SSL: true, Timeout: 5000ms
```

---

## Readonly<T>

Makes **all properties** of `T` readonly. Prevents modification after creation.

### What It Does

```typescript
interface Point {
    x: number;
    y: number;
}

type ReadonlyPoint = Readonly<Point>;

// This is equivalent to:
// type ReadonlyPoint = {
//     readonly x: number;
//     readonly y: number;
// }
```

### How Readonly Works Under the Hood

```typescript
// This is how Readonly is implemented:
type Readonly<T> = {
    readonly [K in keyof T]: T[K];
};
// It adds "readonly" modifier to each property
```

### Practical Example: Immutable Objects

```typescript
interface Point {
    x: number;
    y: number;
}

// Create a readonly point
const origin: Readonly<Point> = { x: 0, y: 0 };

console.log(`Origin: (${origin.x}, ${origin.y})`);
// Output: Origin: (0, 0)

// This would cause a compile error:
// origin.x = 10;  
// Error: Cannot assign to 'x' because it is a read-only property
```

### Practical Example: Immutable State

```typescript
interface AppState {
    users: string[];
    count: number;
    lastUpdated: Date;
}

function getState(): Readonly<AppState> {
    return {
        users: ["user1", "user2"],
        count: 2,
        lastUpdated: new Date()
    };
}

const state = getState();

console.log(`User count: ${state.count}`);
// Output: User count: 2

console.log(`Users: ${state.users.join(", ")}`);
// Output: Users: user1, user2

// This would cause a compile error:
// state.count = 5;  
// Error: Cannot assign to 'count' because it is a read-only property
```

### Important: Readonly Is Shallow

`Readonly<T>` only makes the **top-level** properties readonly. Nested objects can still be modified:

```typescript
interface Nested {
    data: { value: number };
}

const obj: Readonly<Nested> = { data: { value: 1 } };

console.log(`Before: ${obj.data.value}`);
// Output: Before: 1

obj.data.value = 2;  // This works! data itself is readonly, but its contents are not

console.log(`After: ${obj.data.value}`);
// Output: After: 2

// But this would fail:
// obj.data = { value: 3 };  
// Error: Cannot assign to 'data' because it is a read-only property
```

---

## Pick<T, K>

Creates a type with **only** the specified properties from `T`. Use when you need a subset of an existing type.

### Visual Representation

```
Original Type:                Pick<User, "id" | "name">:
┌─────────────────────┐      ┌─────────────────┐
│ User                │      │ UserPreview   │
├─────────────────────┤      ├─────────────────┤
│ id: number          │  ─►  │ id: number    │  (kept)
│ name: string        │      │ name: string  │  (kept)
│ email: string       │      └─────────────────┘
│ password: string    │         (email, password, createdAt removed)
│ createdAt: Date     │
└─────────────────────┘
```

### Basic Example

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

// This is equivalent to:
// type UserPreview = {
//     id: number;
//     name: string;
// }
```

### Practical Example: API Response

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
    createdAt: Date;
}

// Return only safe, preview information
type UserPreview = Pick<User, "id" | "name">;

function getUserPreview(id: number): UserPreview {
    // Imagine this fetches from a database
    const fullUser: User = {
        id: 1,
        name: "Alex",
        email: "alex@example.com",
        password: "secret123",
        createdAt: new Date("2024-01-15")
    };
    
    // Return only the picked fields
    return {
        id: fullUser.id,
        name: fullUser.name
    };
}

const preview = getUserPreview(1);
console.log(preview);
// Output: { id: 1, name: "Alex" }

// TypeScript knows preview only has id and name
// console.log(preview.email);  // Error: Property 'email' does not exist
```

### Pick Multiple Properties

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

// For login form
type UserCredentials = Pick<User, "email" | "password">;

const credentials: UserCredentials = {
    email: "user@example.com",
    password: "mypassword"
};

console.log(`Login with: ${credentials.email}`);
// Output: Login with: user@example.com
```

---

## Omit<T, K>

Creates a type with **all properties except** the specified ones. The opposite of `Pick<T, K>`.

### Visual Representation

```
Original Type:              Omit<User, "password">:
┌─────────────────────┐      ┌─────────────────┐
│ User                │      │ SafeUser      │
├─────────────────────┤      ├─────────────────┤
│ id: number          │  ─►  │ id: number    │  (kept)
│ name: string        │      │ name: string  │  (kept)
│ email: string       │      │ email: string │  (kept)
│ password: string    │      └─────────────────┘
└─────────────────────┘         (password removed)
```

### Basic Example

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

// Remove password from the type
type SafeUser = Omit<User, "password">;

// This is equivalent to:
// type SafeUser = {
//     id: number;
//     name: string;
//     email: string;
// }
```

### Practical Example: Hiding Sensitive Data

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

type SafeUser = Omit<User, "password">;

function getPublicProfile(id: number): SafeUser {
    // Full user from database
    const fullUser: User = {
        id: 1,
        name: "Alex",
        email: "alex@example.com",
        password: "secret123"
    };
    
    // Use destructuring to remove password
    const { password, ...safeUser } = fullUser;
    return safeUser;
}

const profile = getPublicProfile(1);
console.log(profile);
// Output: { id: 1, name: "Alex", email: "alex@example.com" }

// TypeScript knows there's no password property
// console.log(profile.password);  // Error: Property 'password' does not exist
```

### Omit Multiple Properties

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
    secretKey: string;
}

// Remove multiple sensitive fields
type PublicUser = Omit<User, "password" | "secretKey">;

const publicData: PublicUser = {
    id: 1,
    name: "Alex",
    email: "alex@example.com"
};

console.log(`Public profile for: ${publicData.name}`);
// Output: Public profile for: Alex
```

---

## Record<K, V>

Creates an object type where **all keys** are of type `K` and **all values** are of type `V`. Useful for dictionaries and lookup tables.

### Visual Representation

```
Record<string, number>:          Record<Role, string[]>:
┌─────────────────────┐          ┌─────────────────────────┐
│ [any string]: number│          │ admin: string[]       │
├─────────────────────┤          │ user: string[]        │
│ "age": 25            │          │ guest: string[]       │
│ "score": 100         │          └─────────────────────────┘
│ "level": 5           │          (Keys are specific values)
└─────────────────────┘
  (Any string key allowed)
```

### Simple Dictionary

```typescript
// Keys are strings, values are strings
type StringDictionary = Record<string, string>;

const translations: StringDictionary = {
    hello: "hola",
    goodbye: "adios",
    thanks: "gracias"
};

console.log(translations.hello);
// Output: hola

console.log(translations["goodbye"]);
// Output: adios
```

### Record with Specific Keys

```typescript
// Define allowed keys as a union type
type Role = "admin" | "user" | "guest";

// Each role must have an array of permission strings
type RolePermissions = Record<Role, string[]>;

const permissions: RolePermissions = {
    admin: ["read", "write", "delete", "manage"],
    user: ["read", "write"],
    guest: ["read"]
};

console.log(`Admin can: ${permissions.admin.join(", ")}`);
// Output: Admin can: read, write, delete, manage

console.log(`Guest can: ${permissions.guest.join(", ")}`);
// Output: Guest can: read

// TypeScript ensures ALL roles are defined:
// const badPermissions: RolePermissions = {
//     admin: ["all"],
//     user: ["read"]
//     // Error: Property 'guest' is missing
// };
```

### Record with Complex Value Type

```typescript
interface UserInfo {
    name: string;
    age: number;
    active: boolean;
}

// User ID maps to user info
type UserDatabase = Record<string, UserInfo>;

const users: UserDatabase = {
    "user_001": { name: "Alex", age: 30, active: true },
    "user_002": { name: "Sam", age: 25, active: false },
    "user_003": { name: "Jordan", age: 35, active: true }
};

console.log(users["user_001"]);
// Output: { name: "Alex", age: 30, active: true }

console.log(`User 002 name: ${users["user_002"].name}`);
// Output: User 002 name: Sam

// Loop through all users
for (const [id, info] of Object.entries(users)) {
    if (info.active) {
        console.log(`${id}: ${info.name} is active`);
    }
}
// Output: user_001: Alex is active
// Output: user_003: Jordan is active
```

---

## Exclude<T, U>

Removes types from a union. Creates a type by **excluding** from `T` all types that are assignable to `U`.

### Visual Representation

```
Original Union:                    Exclude<AllStatuses, "cancelled">:
┌─────────────────────────────┐    ┌─────────────────────────┐
│ "pending" | "approved" |  │    │ "pending" | "approved" |
│ "rejected" | "cancelled" │    │ "rejected"             │
└─────────────────────────────┘    └─────────────────────────┘
                                  ("cancelled" removed)
```

### Basic Example

```typescript
type AllStatuses = "pending" | "approved" | "rejected" | "cancelled";

// Remove "cancelled" from the union
type ActiveStatuses = Exclude<AllStatuses, "cancelled">;
// Result: "pending" | "approved" | "rejected"

// Remove multiple values
type SuccessStatuses = Exclude<AllStatuses, "rejected" | "cancelled">;
// Result: "pending" | "approved"
```

### Practical Example: Status Handling

```typescript
type OrderStatus = "pending" | "processing" | "shipped" | "delivered" | "cancelled";

// Statuses that can still be modified
type EditableStatuses = Exclude<OrderStatus, "delivered" | "cancelled">;
// Result: "pending" | "processing" | "shipped"

function canEditOrder(status: OrderStatus): boolean {
    // Only editable if not delivered or cancelled
    const editableList: EditableStatuses[] = ["pending", "processing", "shipped"];
    return (editableList as string[]).includes(status);
}

console.log(canEditOrder("pending"));    
// Output: true

console.log(canEditOrder("processing")); 
// Output: true

console.log(canEditOrder("delivered"));  
// Output: false

console.log(canEditOrder("cancelled"));  
// Output: false
```

### Filtering Out null and undefined

```typescript
type MaybeValue = string | number | null | undefined;

// Remove null and undefined
type DefiniteValue = Exclude<MaybeValue, null | undefined>;
// Result: string | number

function processValue(value: DefiniteValue): void {
    console.log(`Processing: ${value}`);
}

processValue("hello");
// Output: Processing: hello

processValue(42);
// Output: Processing: 42

// These would cause TypeScript errors:
// processValue(null);       // Error
// processValue(undefined);  // Error
```

---

## Extract<T, U>

Extracts types from a union. Creates a type by **keeping only** types from `T` that are assignable to `U`. The opposite of `Exclude<T, U>`.

### Visual Representation

```
Original Union:                   Extract<AllTypes, string | number>:
┌───────────────────────────┐    ┌───────────────────┐
│ string | number |        │    │ string | number   │
│ boolean | null           │    └───────────────────┘
└───────────────────────────┘    (only matching types kept)
```

### Basic Example

```typescript
type AllTypes = string | number | boolean | null;

// Keep only string and number
type Primitives = Extract<AllTypes, string | number>;
// Result: string | number
```

### Practical Example: Extracting Specific Statuses

```typescript
type AllStatuses = "pending" | "processing" | "approved" | "rejected" | "cancelled";

// Extract only the "final" statuses
type FinalStatuses = Extract<AllStatuses, "approved" | "rejected" | "cancelled">;
// Result: "approved" | "rejected" | "cancelled"

function handleFinalStatus(status: FinalStatuses): string {
    switch (status) {
        case "approved":
            return "Order completed successfully";
        case "rejected":
            return "Order was rejected";
        case "cancelled":
            return "Order was cancelled";
    }
}

console.log(handleFinalStatus("approved"));
// Output: Order completed successfully

console.log(handleFinalStatus("cancelled"));
// Output: Order was cancelled

// This would cause a TypeScript error:
// handleFinalStatus("pending");  // Error: "pending" not in FinalStatuses
```

### Exclude vs Extract Comparison

```typescript
type AllStatuses = "pending" | "approved" | "rejected" | "cancelled";

// Exclude: Remove these, keep the rest
type NotFinal = Exclude<AllStatuses, "approved" | "rejected">;
// Result: "pending" | "cancelled"

// Extract: Keep only these
type OnlyFinal = Extract<AllStatuses, "approved" | "rejected">;
// Result: "approved" | "rejected"

console.log("Exclude removes, Extract keeps");
```

---

## NonNullable<T>

Removes `null` and `undefined` from a type. This is a shorthand for `Exclude<T, null | undefined>`.

### Basic Example

```typescript
type MaybeString = string | null | undefined;

type DefiniteString = NonNullable<MaybeString>;
// Result: string
```

### How NonNullable Works Under the Hood

```typescript
// This is how NonNullable is implemented:
type NonNullable<T> = T & {};
// Or equivalently: Exclude<T, null | undefined>
```

### Practical Example: Guaranteed Values

```typescript
interface FormData {
    name: string | null;
    email: string | undefined;
    age: number | null | undefined;
}

// Function that requires all non-null values
function submitForm(
    name: NonNullable<FormData["name"]>,
    email: NonNullable<FormData["email"]>,
    age: NonNullable<FormData["age"]>
): void {
    console.log(`Submitting: ${name}, ${email}, age ${age}`);
}

submitForm("Alex", "alex@example.com", 25);
// Output: Submitting: Alex, alex@example.com, age 25

// These would cause TypeScript errors:
// submitForm(null, "email", 25);        // Error: null not allowed
// submitForm("Alex", undefined, 25);    // Error: undefined not allowed
```

### Combining with ReturnType

```typescript
function findUser(id: number): { name: string; age: number } | null {
    if (id === 1) {
        return { name: "Alex", age: 25 };
    }
    return null;
}

// Get the return type, but exclude null
type User = NonNullable<ReturnType<typeof findUser>>;
// Result: { name: string; age: number }

function processUser(user: User): void {
    console.log(`Processing ${user.name}, age ${user.age}`);
}

const result = findUser(1);
if (result !== null) {
    processUser(result);
}
// Output: Processing Alex, age 25
```

---

## ReturnType<T>

Extracts the **return type** of a function type. This is useful when you want to use the type that a function returns, without manually defining it.

### Why ReturnType?

Imagine a function that returns a complex object. Instead of duplicating the type definition, you can extract it directly from the function.

### Basic Example

```typescript
function getUser() {
    return { 
        id: 1, 
        name: "Alex", 
        email: "alex@example.com" 
    };
}

// Extract the return type
type User = ReturnType<typeof getUser>;
// Result: { id: number; name: string; email: string; }

// Now use the extracted type elsewhere
const anotherUser: User = {
    id: 2,
    name: "Sam",
    email: "sam@example.com"
};

console.log(anotherUser);
// Output: { id: 2, name: "Sam", email: "sam@example.com" }
```

### Practical Example: Keeping Types in Sync

```typescript
// The function is the "source of truth"
function createConfig(environment: string) {
    return {
        host: environment === "prod" ? "api.example.com" : "localhost",
        port: environment === "prod" ? 443 : 3000,
        ssl: environment === "prod",
        debug: environment !== "prod"
    };
}

// Type is automatically derived from the function
type Config = ReturnType<typeof createConfig>;
// Result: { host: string; port: number; ssl: boolean; debug: boolean; }

function validateConfig(config: Config): void {
    console.log(`Connecting to ${config.host}:${config.port}`);
    console.log(`SSL: ${config.ssl}, Debug: ${config.debug}`);
}

const devConfig = createConfig("dev");
validateConfig(devConfig);
// Output: Connecting to localhost:3000
// Output: SSL: false, Debug: true

const prodConfig = createConfig("prod");
validateConfig(prodConfig);
// Output: Connecting to api.example.com:443
// Output: SSL: true, Debug: false
```

### Works with Arrow Functions Too

```typescript
const fetchData = async () => {
    return {
        items: ["a", "b", "c"],
        total: 3,
        page: 1
    };
};

type FetchResult = Awaited<ReturnType<typeof fetchData>>;
// Result: { items: string[]; total: number; page: number; }
```

---

## Parameters<T>

Extracts the **parameter types** of a function as a tuple (an ordered list of types).

### Why Parameters?

Useful when you want to create wrapper functions, loggers, or decorators that accept the same arguments as another function.

### Basic Example

```typescript
function updateUser(id: number, name: string, active: boolean): void {
    console.log(`Updating user ${id}: ${name}, active: ${active}`);
}

type UpdateParams = Parameters<typeof updateUser>;
// Result: [id: number, name: string, active: boolean]

// It's a tuple, so you can use it with spread
const params: UpdateParams = [1, "Alex", true];

console.log(params);
// Output: [1, "Alex", true]

updateUser(...params);
// Output: Updating user 1: Alex, active: true
```

### Practical Example: Wrapper Function

```typescript
function saveToDatabase(table: string, data: object, timestamp: Date): boolean {
    console.log(`Saving to ${table}:`, data, `at ${timestamp.toISOString()}`);
    return true;
}

// Create a logging wrapper with the same parameters
function logAndSave(...args: Parameters<typeof saveToDatabase>): boolean {
    console.log("[LOG] Calling saveToDatabase with:", args);
    const result = saveToDatabase(...args);
    console.log("[LOG] Result:", result);
    return result;
}

logAndSave("users", { name: "Alex" }, new Date("2024-01-15"));
// Output: [LOG] Calling saveToDatabase with: ["users", { name: "Alex" }, 2024-01-15...]
// Output: Saving to users: { name: "Alex" } at 2024-01-15...
// Output: [LOG] Result: true
```

### Access Individual Parameter Types

```typescript
function register(name: string, age: number, email: string): void {
    console.log(`Registering ${name}`);
}

// Access specific parameter types by index
type FirstParam = Parameters<typeof register>[0];   // string (name)
type SecondParam = Parameters<typeof register>[1];  // number (age)
type ThirdParam = Parameters<typeof register>[2];   // string (email)

const userName: FirstParam = "Alex";
const userAge: SecondParam = 25;

console.log(`Name type example: ${userName}`);
// Output: Name type example: Alex

console.log(`Age type example: ${userAge}`);
// Output: Age type example: 25
```

---

## Awaited<T>

Extracts the type that a **Promise resolves to**. This "unwraps" the Promise to get the actual value type inside.

### Why Awaited?

When working with async functions, you often need to know what type the Promise will resolve to, not the Promise itself.

### Basic Example

```typescript
type PromiseString = Promise<string>;

type Result = Awaited<PromiseString>;
// Result: string (the Promise is "unwrapped")

type PromiseNumber = Promise<number>;
type NumberResult = Awaited<PromiseNumber>;
// Result: number
```

### Works with Nested Promises

```typescript
// Even nested promises get fully unwrapped
type NestedPromise = Promise<Promise<number>>;

type FlatResult = Awaited<NestedPromise>;
// Result: number (not Promise<number>)
```

### Practical Example: Async Function Return Type

```typescript
async function fetchUser(id: number): Promise<{ id: number; name: string; email: string }> {
    // Simulate API call
    return {
        id: id,
        name: "Alex",
        email: "alex@example.com"
    };
}

// ReturnType gives us Promise<{ id: number; name: string; email: string }>
// Awaited unwraps that to get the actual object type
type User = Awaited<ReturnType<typeof fetchUser>>;
// Result: { id: number; name: string; email: string }

// Now we can use User type for the resolved value
async function displayUser(): Promise<void> {
    const user: User = await fetchUser(1);
    console.log(`User: ${user.name} (${user.email})`);
}

displayUser();
// Output: User: Alex (alex@example.com)
```

### Combining with Other Utility Types

```typescript
async function fetchUsers(): Promise<{ name: string; age: number }[]> {
    return [
        { name: "Alex", age: 25 },
        { name: "Sam", age: 30 }
    ];
}

// Get the array element type
type User = Awaited<ReturnType<typeof fetchUsers>>[number];
// Result: { name: string; age: number }

function processUser(user: User): void {
    console.log(`${user.name} is ${user.age} years old`);
}

// Usage
fetchUsers().then(users => {
    users.forEach(processUser);
});
// Output: Alex is 25 years old
// Output: Sam is 30 years old
```

---

## ConstructorParameters<T>

Extracts the **parameter types** from a class constructor as a tuple.

### Why ConstructorParameters?

Useful when creating factory functions or when you need to know what arguments a class constructor expects.

### Basic Example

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

// It's a tuple of the constructor parameters
const params: UserParams = ["Alex", 25, "alex@example.com"];

console.log(params);
// Output: ["Alex", 25, "alex@example.com"]
```

### Practical Example: Factory Function

```typescript
class Product {
    constructor(
        public id: number,
        public name: string,
        public price: number
    ) {}

    display(): void {
        console.log(`${this.name} - $${this.price.toFixed(2)}`);
    }
}

// Factory function that uses the same parameters as the constructor
function createProduct(...args: ConstructorParameters<typeof Product>): Product {
    console.log(`Creating product with:`, args);
    return new Product(...args);
}

const laptop = createProduct(1, "Laptop", 999.99);
// Output: Creating product with: [1, "Laptop", 999.99]

laptop.display();
// Output: Laptop - $999.99

const phone = createProduct(2, "Smartphone", 699.00);
// Output: Creating product with: [2, "Smartphone", 699]

phone.display();
// Output: Smartphone - $699.00
```

### Access Individual Constructor Parameter Types

```typescript
class Config {
    constructor(
        public host: string,
        public port: number,
        public ssl: boolean
    ) {}
}

type HostType = ConstructorParameters<typeof Config>[0];  // string
type PortType = ConstructorParameters<typeof Config>[1];  // number
type SSLType = ConstructorParameters<typeof Config>[2];   // boolean

const host: HostType = "localhost";
const port: PortType = 3000;

console.log(`${host}:${port}`);
// Output: localhost:3000
```

---

## InstanceType<T>

Extracts the **instance type** from a class constructor type. This gives you the type of objects created by `new Constructor()`.

### Why InstanceType?

When you have a reference to a class constructor (not an instance), and you need to describe what type of object it creates.

### Basic Example

```typescript
class User {
    constructor(public name: string) {}
    
    greet(): string {
        return `Hello, I'm ${this.name}`;
    }
}

// typeof User = the constructor function itself
// InstanceType<typeof User> = what you get when you call new User()
type UserInstance = InstanceType<typeof User>;
// Result: User (the instance type)

const user: UserInstance = new User("Alex");
console.log(user.greet());
// Output: Hello, I'm Alex
```

### Practical Example: Generic Factory Function

```typescript
class Product {
    constructor(public name: string, public price: number) {}
}

class Customer {
    constructor(public name: string, public email: string) {}
}

// Generic factory that works with any class
function create<T extends new (...args: any[]) => any>(
    Constructor: T,
    ...args: ConstructorParameters<T>
): InstanceType<T> {
    console.log(`Creating instance of ${Constructor.name}`);
    return new Constructor(...args);
}

// Create a Product
const laptop = create(Product, "Laptop", 999);
// Output: Creating instance of Product

console.log(`${laptop.name}: $${laptop.price}`);
// Output: Laptop: $999

// Create a Customer
const customer = create(Customer, "Alex", "alex@example.com");
// Output: Creating instance of Customer

console.log(`${customer.name}: ${customer.email}`);
// Output: Alex: alex@example.com

// TypeScript knows the exact types:
// laptop is Product (has name, price)
// customer is Customer (has name, email)
```

### Understanding the Difference

```typescript
class Animal {
    constructor(public species: string) {}
}

// typeof Animal = the class/constructor itself
const AnimalClass: typeof Animal = Animal;

// InstanceType<typeof Animal> = Animal = what new Animal() creates
const dog: InstanceType<typeof Animal> = new AnimalClass("Dog");

console.log(dog.species);
// Output: Dog
```

---

## Combining Utility Types

Utility types can be **combined** (nested) for more complex transformations. This is where they become really powerful.

### Visual: How Nesting Works

```
Original:          Omit<User, "id">:      Partial<Omit<User, "id">>:
┌─────────────┐    ┌─────────────┐      ┌──────────────┐
│ id: number  │    │ name: string│      │ name?: string │
│ name: string│ ─► │ email: string│  ─► │ email?: string│
│ email: string│   └─────────────┘      └──────────────┘
└─────────────┘    (id removed)        (all optional)
```

### Example: Update Function Type

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
    createdAt: Date;
}

// Partial + Omit: Optional update, but can't change id or createdAt
type UserUpdate = Partial<Omit<User, "id" | "createdAt">>;
// Result: { name?: string; email?: string; password?: string; }

function updateUser(id: number, updates: UserUpdate): void {
    console.log(`Updating user ${id} with:`, updates);
}

// All of these are valid:
updateUser(1, { name: "New Name" });
// Output: Updating user 1 with: { name: "New Name" }

updateUser(1, { email: "new@example.com", password: "newpass" });
// Output: Updating user 1 with: { email: "new@example.com", password: "newpass" }

updateUser(1, {});
// Output: Updating user 1 with: {}

// These would cause TypeScript errors:
// updateUser(1, { id: 2 });        // Error: id is not in UserUpdate
// updateUser(1, { createdAt: new Date() });  // Error: createdAt is not in UserUpdate
```

### Example: Immutable Identifiers

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

// Pick + Readonly: Immutable identifier
type UserId = Readonly<Pick<User, "id">>;
// Result: { readonly id: number; }

const userId: UserId = { id: 42 };
console.log(`User ID: ${userId.id}`);
// Output: User ID: 42

// This would cause an error:
// userId.id = 99;  // Error: Cannot assign to 'id' because it is read-only
```

### Example: Required Subset

```typescript
interface ContactForm {
    name?: string;
    email?: string;
    phone?: string;
    message?: string;
}

// Required + Pick: Ensure specific fields are filled
type RequiredContact = Required<Pick<ContactForm, "email" | "name">>;
// Result: { email: string; name: string; }

function sendMessage(contact: RequiredContact, message: string): void {
    console.log(`Sending to ${contact.name} (${contact.email}): ${message}`);
}

sendMessage({ name: "Alex", email: "alex@example.com" }, "Hello!");
// Output: Sending to Alex (alex@example.com): Hello!

// This would cause an error (missing required email):
// sendMessage({ name: "Alex" }, "Hello!");  // Error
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

// Form state: partial data during user input
type FormState = Partial<FormData>;

// Track which fields have errors
type FormErrors = Partial<Record<keyof FormData, string>>;

// Example usage
let formState: FormState = {};

// User starts typing
formState.username = "alex123";
formState.email = "alex@example.com";

console.log("Current form state:", formState);
// Output: Current form state: { username: "alex123", email: "alex@example.com" }

// Validation errors
const errors: FormErrors = {
    password: "Password must be at least 8 characters",
    confirmPassword: "Passwords do not match"
};

console.log("Form errors:", errors);
// Output: Form errors: { password: "Password must be...", confirmPassword: "Passwords do not..." }

// Check specific error
if (errors.password) {
    console.log(`Password error: ${errors.password}`);
}
// Output: Password error: Password must be at least 8 characters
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

// List view: minimal data (for performance)
type ArticlePreview = Pick<Article, "id" | "title" | "author">;

// Create request: no id or timestamps (server generates these)
type CreateArticle = Omit<Article, "id" | "createdAt" | "updatedAt">;

// Update request: partial data, no id
type UpdateArticle = Partial<Omit<Article, "id" | "createdAt" | "updatedAt">>;

// Example: Creating an article
const newArticle: CreateArticle = {
    title: "TypeScript Utility Types",
    content: "A comprehensive guide...",
    author: "Alex"
};

console.log("Creating article:", newArticle);
// Output: Creating article: { title: "TypeScript Utility Types", content: "A comprehensive...", author: "Alex" }

// Example: Updating an article (only title)
const updateData: UpdateArticle = {
    title: "TypeScript Utility Types - Updated"
};

console.log("Update payload:", updateData);
// Output: Update payload: { title: "TypeScript Utility Types - Updated" }

// Example: Article preview for list view
const previews: ArticlePreview[] = [
    { id: 1, title: "Getting Started", author: "Alex" },
    { id: 2, title: "Advanced Tips", author: "Sam" }
];

console.log("Article previews:", previews);
// Output: Article previews: [{ id: 1, title: "Getting Started", author: "Alex" }, ...]
```

### Configuration with Defaults

```typescript
interface Options {
    timeout: number;
    retries: number;
    baseUrl: string;
    headers: Record<string, string>;
}

function createClient(options: Partial<Options> = {}): Required<Options> {
    // Default values for all options
    const defaults: Required<Options> = {
        timeout: 5000,
        retries: 3,
        baseUrl: "https://api.example.com",
        headers: { "Content-Type": "application/json" }
    };
    
    // Merge user options with defaults
    const config: Required<Options> = { ...defaults, ...options };
    
    console.log("Client created with config:", config);
    return config;
}

// Override just timeout
const client1 = createClient({ timeout: 10000 });
// Output: Client created with config: { timeout: 10000, retries: 3, baseUrl: "https://...", ... }

// Use all defaults
const client2 = createClient();
// Output: Client created with config: { timeout: 5000, retries: 3, baseUrl: "https://...", ... }

// Override multiple options
const client3 = createClient({
    baseUrl: "https://staging.example.com",
    retries: 5
});
// Output: Client created with config: { timeout: 5000, retries: 5, baseUrl: "https://staging...", ... }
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
