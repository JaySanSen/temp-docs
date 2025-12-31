# 19. Type Assertions in TypeScript

[<- Previous: Type Guards](./18-type-guards.md) | [Next: keyof & typeof ->](./20-keyof-typeof.md)

---

## Overview

Type assertions tell TypeScript to treat a value as a specific type. They don't change the runtime value - they only affect type checking.

**When to use assertions:**
- You know more about a type than TypeScript can infer
- Working with DOM elements
- Migrating JavaScript code
- Working with external data (API responses, JSON)

**When NOT to use assertions:**
- To silence errors you don't understand (find the real problem)
- When type guards would be safer
- To bypass type checking habitually

**Important:** Type assertions are NOT type casts. They don't convert values at runtime - they only tell TypeScript "trust me, I know what this is."

---

## The "as" Syntax

The most common way to assert types. Use `value as Type`:

```typescript
// Basic assertion
const input = document.getElementById("username") as HTMLInputElement;
input.value = "hello";  // Now TypeScript knows this is an input element

// Without assertion:
const element = document.getElementById("username");
// element.value = "hello";  // Error: 'value' does not exist on HTMLElement
```

### With API Data

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

// When you know the API response structure
async function fetchUser(): Promise<User> {
    const response = await fetch("/api/user");
    const data = await response.json();  // data is 'any'
    return data as User;  // Assert that data matches User
}
```

### Narrowing Unions

```typescript
type Status = "pending" | "active" | "done";

// When you know a string is a valid status
function getStatus(value: string): Status {
    // Only use if you've validated the value!
    return value as Status;
}
```

---

## Angle Bracket Syntax

An older syntax that does the same thing. Note: Does NOT work in TSX (React) files:

```typescript
// Angle bracket syntax
const input = <HTMLInputElement>document.getElementById("username");

// Equivalent to:
const input2 = document.getElementById("username") as HTMLInputElement;
```

Use the `as` syntax for consistency and TSX compatibility.

---

## Const Assertions

`as const` makes a value deeply readonly and infers the most specific (literal) type:

### Literal Types

```typescript
// Without as const: inferred as string
let direction = "north";  // type: string

// With as const: inferred as literal
let direction2 = "north" as const;  // type: "north"

// Useful for string literal types
function move(dir: "north" | "south" | "east" | "west") { }

const myDir = "north" as const;
move(myDir);  // Works!

const otherDir = "north";  // type: string
// move(otherDir);  // Error: string is not assignable to "north" | "south"...
```

### Readonly Arrays

```typescript
// Without as const: mutable array of strings
const colors = ["red", "green", "blue"];  // type: string[]
colors.push("yellow");  // OK

// With as const: readonly tuple of literals
const colors2 = ["red", "green", "blue"] as const;
// type: readonly ["red", "green", "blue"]

// colors2.push("yellow");  // Error: push does not exist on readonly array
// colors2[0] = "purple";   // Error: cannot assign to readonly

// Each element has literal type
const first = colors2[0];  // type: "red" (not string)
```

### Readonly Objects

```typescript
// Without as const
const config = {
    host: "localhost",
    port: 3000
};
// type: { host: string; port: number }
config.host = "example.com";  // OK to modify

// With as const
const config2 = {
    host: "localhost",
    port: 3000
} as const;
// type: { readonly host: "localhost"; readonly port: 3000 }

// config2.host = "example.com";  // Error: readonly
// config2.port = 8080;           // Error: readonly
```

### Use Case: Enum Alternative

```typescript
// Instead of enum, use const object
const Status = {
    Pending: "PENDING",
    Active: "ACTIVE",
    Done: "DONE"
} as const;

type Status = typeof Status[keyof typeof Status];
// type: "PENDING" | "ACTIVE" | "DONE"

function setStatus(status: Status) { }
setStatus(Status.Pending);  // "PENDING"
setStatus("ACTIVE");        // Also works
```

---

## Non-Null Assertion

The `!` operator tells TypeScript that a value is definitely not `null` or `undefined`:

```typescript
function process(value: string | null) {
    // Error: value might be null
    // console.log(value.toUpperCase());
    
    // Assert that value is not null
    console.log(value!.toUpperCase());
}
```

### With Optional Chaining

```typescript
interface User {
    name: string;
    address?: {
        city: string;
    };
}

function getCity(user: User): string {
    // If you're certain address exists
    return user.address!.city;
    
    // Safer alternative with optional chaining:
    // return user.address?.city ?? "Unknown";
}
```

### DOM Elements

```typescript
// getElementById might return null
const button = document.getElementById("submit");

// Option 1: Non-null assertion (if you're sure it exists)
button!.addEventListener("click", () => { });

// Option 2: Null check (safer)
if (button) {
    button.addEventListener("click", () => { });
}

// Option 3: Early return
const button2 = document.getElementById("submit");
if (!button2) {
    throw new Error("Button not found");
}
// button2 is HTMLElement here, not null
button2.addEventListener("click", () => { });
```

**Warning:** Non-null assertions can cause runtime errors if the value is actually null. Use sparingly and only when you're certain.

---

## Double Assertion

Sometimes TypeScript won't allow a direct assertion because the types are too different. You can use a double assertion through `unknown`:

```typescript
// Direct assertion fails
const value = "hello";
// const num = value as number;  // Error: cannot convert string to number

// Double assertion through unknown
const num = value as unknown as number;  // Works, but dangerous!

// Use case: Testing scenarios
interface Dog {
    bark(): void;
}

interface Cat {
    meow(): void;
}

// Cannot directly assert unrelated types
// const cat = { meow: () => {} } as Dog;  // Error

// Double assertion works (but be careful)
const fakeDog = { meow: () => {} } as unknown as Dog;
```

**Warning:** Double assertions bypass TypeScript's safety checks entirely. Use only when absolutely necessary and you understand the risks.

---

## Satisfies Operator

The `satisfies` operator (TypeScript 4.9+) validates that a value conforms to a type without changing its inferred type:

```typescript
interface RGB {
    red: number;
    green: number;
    blue: number;
}

// Without satisfies: type is exactly RGB
const color1: RGB = { red: 255, green: 0, blue: 0 };

// With satisfies: validates against RGB but keeps literal types
const color2 = {
    red: 255,
    green: 0,
    blue: 0
} satisfies RGB;

// color2.red is type number, and TypeScript validates the structure

// Where satisfies shines: mixed value types
type Color = string | RGB;
type Theme = Record<string, Color>;

const theme = {
    primary: { red: 255, green: 0, blue: 0 },
    secondary: "#00ff00",
    background: "white"
} satisfies Theme;

// TypeScript knows the specific type of each property
theme.primary.red;      // Works! Knows primary is RGB
theme.secondary;        // type: string
// theme.primary.toUpperCase();  // Error: RGB doesn't have toUpperCase
```

### Satisfies vs As

```typescript
const colors = {
    red: [255, 0, 0],
    green: "#00FF00"
} as const satisfies Record<string, readonly number[] | string>;

// Combines const assertion with type validation
// colors.red is readonly [255, 0, 0]
// colors.green is "#00FF00" (literal, not just string)
```

---

## Type Assertions vs Type Guards

Type assertions tell TypeScript to trust you. Type guards prove the type at runtime.

```typescript
// Type assertion: "trust me"
function processAssert(value: unknown): string {
    return (value as string).toUpperCase();
    // Dangerous! Will throw at runtime if value isn't a string
}

// Type guard: "let me prove it"
function processGuard(value: unknown): string {
    if (typeof value === "string") {
        return value.toUpperCase();  // Safe
    }
    throw new Error("Expected string");
}

// Type assertion: no runtime check
processAssert(123);  // Runtime error: toUpperCase is not a function

// Type guard: runtime check
processGuard(123);   // Throws Error: Expected string (clear message)
```

**Prefer type guards when possible.** Use assertions only when:
- You have external knowledge TypeScript doesn't have
- You've already validated the type elsewhere
- You're working with trusted data

---

## Common Patterns

### DOM Element Assertions

```typescript
// Form elements
const form = document.getElementById("myForm") as HTMLFormElement;
const input = document.querySelector("input[name='email']") as HTMLInputElement;
const select = document.querySelector("select") as HTMLSelectElement;

// Canvas
const canvas = document.getElementById("canvas") as HTMLCanvasElement;
const ctx = canvas.getContext("2d");  // ctx is CanvasRenderingContext2D | null
```

### Event Handling

```typescript
function handleClick(event: Event) {
    const target = event.target as HTMLButtonElement;
    console.log(target.textContent);
}

// With type guard (safer)
function handleClickSafe(event: Event) {
    if (event.target instanceof HTMLButtonElement) {
        console.log(event.target.textContent);
    }
}
```

### JSON Parsing

```typescript
interface Config {
    host: string;
    port: number;
}

// Simple assertion
const config = JSON.parse(jsonString) as Config;

// Safer: validate after parsing
function parseConfig(json: string): Config {
    const parsed = JSON.parse(json);
    
    if (
        typeof parsed === "object" &&
        parsed !== null &&
        typeof parsed.host === "string" &&
        typeof parsed.port === "number"
    ) {
        return parsed as Config;
    }
    
    throw new Error("Invalid config format");
}
```

---

## Summary

| Syntax | Purpose | Safety |
|--------|---------|--------|
| `value as Type` | Assert a specific type | Low - no runtime check |
| `<Type>value` | Same as `as` (older syntax) | Low - no runtime check |
| `value as const` | Make readonly with literal types | High - immutable |
| `value!` | Assert not null/undefined | Low - no runtime check |
| `value as unknown as Type` | Force incompatible assertion | Very low - bypasses checks |
| `value satisfies Type` | Validate without changing type | High - type validated |

**Best Practice:** Use type guards and runtime validation when possible. Reserve assertions for cases where you have knowledge TypeScript doesn't.
