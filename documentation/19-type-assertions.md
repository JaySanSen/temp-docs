# 19. Type Assertions in TypeScript

[<- Previous: Type Guards](./18-type-guards.md) | [Next: keyof & typeof ->](./20-keyof-typeof.md)

---

## What Is a Type Assertion?

A type assertion tells TypeScript: "Trust me, I know what type this value is." It does not change the value at runtime - it only affects how TypeScript checks your code.

**Visual explanation:**
```
[Without Assertion]

  document.getElementById("input")
              |
              v
    TypeScript thinks: HTMLElement | null
    (could be any HTML element)
              |
              v
    element.value  <-- Error! HTMLElement has no .value


[With Assertion]

  document.getElementById("input") as HTMLInputElement
              |
              v
    TypeScript thinks: HTMLInputElement
    (specifically an input element)
              |
              v
    element.value  <-- OK! HTMLInputElement has .value
```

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

The most common way to assert types.

**General Syntax:**
```typescript
value as Type
```

Where:
- `value` is any expression
- `Type` is the type you want TypeScript to treat it as

```typescript
// Basic assertion
const input = document.getElementById("username") as HTMLInputElement;
input.value = "hello";  // Now TypeScript knows this is an input element
console.log(input.value);
// Output: hello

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

// Usage:
const user = await fetchUser();
console.log(`User: ${user.name} (${user.email})`);
// Output: User: Alice (alice@example.com)
```

### Narrowing Unions

```typescript
type Status = "pending" | "active" | "done";

// When you know a string is a valid status
function getStatus(value: string): Status {
    // Only use if you've validated the value!
    return value as Status;
}

const status = getStatus("pending");
console.log(`Status: ${status}`);
// Output: Status: pending

// Warning: No runtime check! This compiles but is wrong:
const badStatus = getStatus("invalid");
console.log(badStatus);
// Output: invalid  (TypeScript trusted you, but the value is invalid)
```

---

## Angle Bracket Syntax

An older syntax that does the same thing as `as`.

**General Syntax:**
```typescript
<Type>value
```

**Note:** This does NOT work in TSX (React) files because it looks like JSX.

```typescript
// Angle bracket syntax
const input = <HTMLInputElement>document.getElementById("username");

// Equivalent to:
const input2 = document.getElementById("username") as HTMLInputElement;

input.value = "hello";
console.log(input.value);
// Output: hello
```

Use the `as` syntax for consistency and TSX compatibility.

---

## Const Assertions

`as const` makes a value deeply readonly and infers the most specific (literal) type possible.

**General Syntax:**
```typescript
value as const
```

**What it does:**
```
[Without as const]

  const x = "hello";
        |
        v
    Type: string (general)


[With as const]

  const x = "hello" as const;
        |
        v
    Type: "hello" (literal - exactly this value)
```

### Literal Types

```typescript
// Without as const: inferred as string
let direction = "north";  // type: string
console.log(direction);
// Output: north

// With as const: inferred as literal
let direction2 = "north" as const;  // type: "north"

// Useful for string literal types
function move(dir: "north" | "south" | "east" | "west"): void {
    console.log(`Moving ${dir}`);
}

const myDir = "north" as const;
move(myDir);  // Works!
// Output: Moving north

const otherDir = "north";  // type: string
// move(otherDir);  // Error: string is not assignable to "north" | "south"...
```

### Readonly Arrays

```typescript
// Without as const: mutable array of strings
const colors = ["red", "green", "blue"];  // type: string[]
colors.push("yellow");  // OK
console.log(colors);
// Output: ["red", "green", "blue", "yellow"]

// With as const: readonly tuple of literals
const colors2 = ["red", "green", "blue"] as const;
// type: readonly ["red", "green", "blue"]

// colors2.push("yellow");  // Error: push does not exist on readonly array
// colors2[0] = "purple";   // Error: cannot assign to readonly

// Each element has literal type
const first = colors2[0];  // type: "red" (not string)
console.log(first);
// Output: red

console.log(colors2.length);
// Output: 3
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
console.log(config.host);
// Output: example.com

// With as const
const config2 = {
    host: "localhost",
    port: 3000
} as const;
// type: { readonly host: "localhost"; readonly port: 3000 }

// config2.host = "example.com";  // Error: readonly
// config2.port = 8080;           // Error: readonly

console.log(config2.host);
// Output: localhost
console.log(config2.port);
// Output: 3000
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

function setStatus(status: Status): void {
    console.log(`Setting status to: ${status}`);
}

setStatus(Status.Pending);
// Output: Setting status to: PENDING

setStatus("ACTIVE");        // Also works
// Output: Setting status to: ACTIVE

setStatus(Status.Done);
// Output: Setting status to: DONE
```

---

## Non-Null Assertion

The `!` postfix operator tells TypeScript that a value is definitely not `null` or `undefined`.

**General Syntax:**
```typescript
value!    // Assert: value is not null or undefined
```

```typescript
function process(value: string | null): void {
    // Error without assertion: value might be null
    // console.log(value.toUpperCase());
    
    // Assert that value is not null
    console.log(value!.toUpperCase());
}

process("hello");
// Output: HELLO

// Warning: if value IS null, this crashes at runtime!
// process(null);  // Runtime error: Cannot read property 'toUpperCase' of null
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

const user1: User = { name: "Alice", address: { city: "Paris" } };
console.log(getCity(user1));
// Output: Paris

// Warning: if address is undefined, this crashes!
const user2: User = { name: "Bob" };  // No address
// console.log(getCity(user2));  // Runtime error!
```

### DOM Elements

```typescript
// getElementById might return null
const button = document.getElementById("submit");

// Option 1: Non-null assertion (if you're sure it exists)
button!.addEventListener("click", () => {
    console.log("Button clicked!");
});
// Output (when clicked): Button clicked!

// Option 2: Null check (safer)
if (button) {
    button.addEventListener("click", () => {
        console.log("Button clicked!");
    });
}

// Option 3: Early return with explicit error
const button2 = document.getElementById("submit");
if (!button2) {
    throw new Error("Button not found");
}
// button2 is HTMLElement here, not null
button2.addEventListener("click", () => {
    console.log("Button clicked!");
});
```

**Warning:** Non-null assertions can cause runtime errors if the value is actually null. Use sparingly and only when you're certain.

---

## Double Assertion

Sometimes TypeScript won't allow a direct assertion because the types are too different. You can use a double assertion through `unknown`.

**General Syntax:**
```typescript
value as unknown as TargetType
```

```typescript
// Direct assertion fails
const value = "hello";
// const num = value as number;  // Error: cannot convert string to number

// Double assertion through unknown
const num = value as unknown as number;  // Works, but dangerous!
console.log(num);
// Output: hello  (still a string at runtime!)
console.log(typeof num);
// Output: string  (TypeScript lied - it's still a string)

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
const fakeDog = { meow: () => console.log("Meow!") } as unknown as Dog;
// fakeDog.bark();  // Runtime error! No bark method exists
```

**Warning:** Double assertions bypass TypeScript's safety checks entirely. Use only when absolutely necessary and you understand the risks.

---

## Satisfies Operator

The `satisfies` operator (TypeScript 4.9+) validates that a value conforms to a type without changing its inferred type.

**General Syntax:**
```typescript
value satisfies Type
```

**Key difference from `as`:**
- `as Type` - forces the type, loses specific info
- `satisfies Type` - validates the type, keeps specific info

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

console.log(color2.red);
// Output: 255

// Where satisfies shines: mixed value types
type Color = string | RGB;
type Theme = Record<string, Color>;

const theme = {
    primary: { red: 255, green: 0, blue: 0 },
    secondary: "#00ff00",
    background: "white"
} satisfies Theme;

// TypeScript knows the specific type of each property!
console.log(theme.primary.red);      // Works! Knows primary is RGB
// Output: 255

console.log(theme.secondary);
// Output: #00ff00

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

console.log(colors.red);
// Output: [255, 0, 0]

console.log(colors.green);
// Output: #00FF00

// colors.red is a tuple, so we can access by index
console.log(colors.red[0]);
// Output: 255
```

---

## Type Assertions vs Type Guards

Type assertions tell TypeScript to trust you. Type guards prove the type at runtime.

```
[Assertion vs Guard]

  Assertion: "Trust me, it's a string"
      |
      v
  (value as string).toUpperCase()
      |
      v
  If wrong: Runtime crash!


  Guard: "Let me check if it's a string"
      |
      v
  if (typeof value === "string") { ... }
      |
      v
  If wrong: Handled gracefully
```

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
console.log(processAssert("hello"));
// Output: HELLO

try {
    processAssert(123);  // Runtime error!
} catch (e) {
    console.log("Error:", (e as Error).message);
}
// Output: Error: (value as string).toUpperCase is not a function

// Type guard: runtime check with clear error
console.log(processGuard("hello"));
// Output: HELLO

try {
    processGuard(123);
} catch (e) {
    console.log("Error:", (e as Error).message);
}
// Output: Error: Expected string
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

// Usage
input.value = "user@example.com";
console.log(input.value);
// Output: user@example.com

// Canvas
const canvas = document.getElementById("canvas") as HTMLCanvasElement;
const ctx = canvas.getContext("2d");  // ctx is CanvasRenderingContext2D | null

if (ctx) {
    ctx.fillStyle = "blue";
    ctx.fillRect(0, 0, 100, 100);
    console.log("Drew a blue rectangle");
}
// Output: Drew a blue rectangle
```

### Event Handling

```typescript
function handleClick(event: Event): void {
    const target = event.target as HTMLButtonElement;
    console.log(`Button text: ${target.textContent}`);
}

// With type guard (safer)
function handleClickSafe(event: Event): void {
    if (event.target instanceof HTMLButtonElement) {
        console.log(`Button text: ${event.target.textContent}`);
    } else {
        console.log("Not a button");
    }
}

// Simulating a button click
const button = document.createElement("button");
button.textContent = "Click Me";
button.addEventListener("click", handleClickSafe);
button.click();
// Output: Button text: Click Me
```

### JSON Parsing

```typescript
interface Config {
    host: string;
    port: number;
}

// Simple assertion (use when you trust the source)
const jsonString = '{"host": "localhost", "port": 3000}';
const config = JSON.parse(jsonString) as Config;
console.log(`Server: ${config.host}:${config.port}`);
// Output: Server: localhost:3000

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

console.log(parseConfig('{"host": "api.example.com", "port": 8080}'));
// Output: { host: 'api.example.com', port: 8080 }

try {
    parseConfig('{"host": "localhost"}');  // Missing port
} catch (e) {
    console.log((e as Error).message);
}
// Output: Invalid config format
```

---

## Summary

| Syntax | Purpose | Safety | Example |
|--------|---------|--------|----------|
| `value as Type` | Assert a specific type | Low - no runtime check | `data as User` |
| `<Type>value` | Same as `as` (older syntax) | Low - no runtime check | `<User>data` |
| `value as const` | Make readonly with literal types | High - immutable | `"north" as const` |
| `value!` | Assert not null/undefined | Low - no runtime check | `element!.click()` |
| `value as unknown as Type` | Force incompatible assertion | Very low - bypasses checks | `str as unknown as number` |
| `value satisfies Type` | Validate without changing type | High - type validated | `obj satisfies Config` |

**Best Practice:** Use type guards and runtime validation when possible. Reserve assertions for cases where you have knowledge TypeScript doesn't.
