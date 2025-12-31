# 3. Type Annotations in TypeScript

[<- Previous: Variables](./02-variables.md) | [Next: Conditionals & Loops ->](./04-conditionals-loops.md)

---

## Overview

Type annotations let you explicitly specify what type a variable, parameter, or return value should have. They serve as documentation and allow TypeScript to catch type errors before your code runs.

**When to use explicit annotations:**
- Function parameters (TypeScript can't infer these)
- When inference doesn't give you the type you want
- When declaring empty arrays or variables initialized to null
- For public API and exported functions (clarity for others)

**When to rely on inference:**
- Variable initialization with a value
- Return types of simple functions
- When the type is obvious from context

---

## Basic Types

### Primitive Types

```typescript
// String
let name: string = "Sanjay";

// Number (integers and floats)
let age: number = 25;
let price: number = 99.99;

// Boolean
let isActive: boolean = true;

// Null and Undefined
let nothing: null = null;
let notDefined: undefined = undefined;
```

---

## Special Types

TypeScript has several special types that handle edge cases JavaScript can't express:

### any

The `any` type completely opts out of type checking. Use it sparingly - it defeats the purpose of TypeScript. Common scenarios: migrating JavaScript code, working with dynamic third-party libraries.

```typescript
let anything: any = "hello";
anything = 42;         // OK
anything = true;       // OK
anything.foo.bar;      // No error (dangerous!)
```

### unknown

The `unknown` type is the type-safe counterpart of `any`. You can assign anything to it, but you must narrow the type (using typeof, instanceof, etc.) before using it. Use this when you genuinely don't know what type you'll receive:

```typescript
let value: unknown = "hello";

// Must check type before using
if (typeof value === "string") {
    console.log(value.toUpperCase());  // OK after check
}
```

### void
For functions that don't return anything:

```typescript
function logMessage(msg: string): void {
    console.log(msg);
}
```

### never

The `never` type represents values that never occur. Use it for functions that always throw an error or have infinite loops. It's also useful for exhaustive type checking in switch statements:

```typescript
function throwError(message: string): never {
    throw new Error(message);
}

function infiniteLoop(): never {
    while (true) {}
}
```

---

## Arrays

```typescript
// Two syntax options (prefer first)
let numbers: number[] = [1, 2, 3];
let names: Array<string> = ["Alice", "Bob"];

// Mixed types with union
let mixed: (string | number)[] = [1, "two", 3];
```

---

## Tuples

Tuples are fixed-length arrays where each position has a specific type. Unlike regular arrays where all elements share the same type, tuples let you express "the first element is a string, the second is a number." Useful for returning multiple values from functions:

```typescript
let person: [string, number] = ["Sanjay", 25];

// Accessing elements
let name = person[0];  // string
let age = person[1];   // number

// Named tuples (for clarity)
let employee: [name: string, id: number, active: boolean] = 
    ["Sanjay", 101, true];
```

---

## Objects

```typescript
// Inline object type
let user: { name: string; age: number } = {
    name: "Sanjay",
    age: 25
};

// Optional properties with ?
let config: { host: string; port?: number } = {
    host: "localhost"
    // port is optional
};

// Readonly properties
let point: { readonly x: number; readonly y: number } = {
    x: 10,
    y: 20
};
// point.x = 5;  // Error: Cannot assign to readonly
```

---

## Union Types

Union types allow a value to be one of several types, written with the `|` operator. This is powerful for expressing "this can be A or B." However, you can only use operations that are valid for ALL types in the union until you narrow it down:

```typescript
let id: string | number;

id = "abc123";  // OK
id = 12345;     // OK
// id = true;   // Error

// Type narrowing required
function printId(id: string | number) {
    if (typeof id === "string") {
        console.log(id.toUpperCase());  // string methods
    } else {
        console.log(id.toFixed(2));     // number methods
    }
}
```

---

## Literal Types

Exact value types:

```typescript
// String literals
let direction: "left" | "right" | "up" | "down";
direction = "left";    // OK
// direction = "diagonal"; // Error

// Numeric literals
let dice: 1 | 2 | 3 | 4 | 5 | 6;
dice = 4;              // OK
// dice = 7;           // Error

// Boolean literal
let alwaysTrue: true = true;
```

---

## Type Assertions

Tell TypeScript you know better:

```typescript
// as syntax (preferred)
let value: unknown = "hello";
let length: number = (value as string).length;

// Angle bracket syntax (not in JSX)
let length2: number = (<string>value).length;

// Non-null assertion (!)
let element = document.getElementById("app");
let content = element!.innerHTML;  // Assert element exists
```

---

## Function Types

```typescript
// Parameter and return types
function add(a: number, b: number): number {
    return a + b;
}

// Optional parameters
function greet(name: string, greeting?: string): string {
    return `${greeting || "Hello"}, ${name}`;
}

// Default parameters
function greet2(name: string, greeting: string = "Hello"): string {
    return `${greeting}, ${name}`;
}

// Arrow function types
const multiply = (a: number, b: number): number => a * b;
```

---

## Type Inference vs Annotation

```typescript
// Inference works well here
let count = 10;           // TypeScript knows it's number
let items = ["a", "b"];   // TypeScript knows it's string[]

// Annotation needed here
let result: number | null = null;  // Intent not clear from value
function calculate(x: number): number {  // Parameter types needed
    return x * 2;
}
```

---

## Quick Reference Table

| Type | Example |
|------|---------|
| `string` | `"hello"`, `'world'` |
| `number` | `42`, `3.14` |
| `boolean` | `true`, `false` |
| `null` | `null` |
| `undefined` | `undefined` |
| `any` | anything (avoid) |
| `unknown` | safe any |
| `void` | no return |
| `never` | never returns |
| `string[]` | array of strings |
| `[string, number]` | tuple |
| `string \| number` | union |

---

[<- Previous: Variables](./02-variables.md) | [Next: Conditionals & Loops ->](./04-conditionals-loops.md)
