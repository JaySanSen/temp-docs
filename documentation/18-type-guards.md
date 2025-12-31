# 18. Type Guards and Type Narrowing

[<- Previous: Testing](./17-testing.md) | [Next: Type Assertions ->](./19-type-assertions.md)

---

## Overview

Type narrowing is the process of refining a type to a more specific type within a code block. TypeScript tracks your checks and narrows types automatically.

**Why Type Narrowing?**
- Work safely with union types
- Access properties that only exist on specific types
- Avoid runtime errors from incorrect type assumptions
- Replace unsafe `any` casts with safe narrowing

**Type Guards** are expressions that perform runtime checks and tell TypeScript to narrow a type within a scope.

---

## The Problem

When you have a union type, TypeScript only allows operations that are valid for ALL types in the union:

```typescript
function process(value: string | number) {
    // Error: Property 'toUpperCase' does not exist on type 'number'
    // return value.toUpperCase();
    
    // Error: Operator '+' cannot be applied to type 'string'
    // return value + 10;
}
```

You need to narrow the type first before using type-specific operations.

---

## typeof Type Guard

The `typeof` operator checks primitive types at runtime. TypeScript understands this and narrows accordingly.

**Works for:** `string`, `number`, `boolean`, `symbol`, `undefined`, `object`, `function`, `bigint`

```typescript
function process(value: string | number): string {
    if (typeof value === "string") {
        // TypeScript knows: value is string here
        return value.toUpperCase();
    } else {
        // TypeScript knows: value is number here
        return value.toFixed(2);
    }
}

process("hello");  // "HELLO"
process(3.14159);  // "3.14"
```

### Multiple typeof Checks

```typescript
function describe(value: string | number | boolean): string {
    if (typeof value === "string") {
        return `String of length ${value.length}`;
    } else if (typeof value === "number") {
        return `Number: ${value.toFixed(2)}`;
    } else {
        // TypeScript knows: value is boolean here
        return `Boolean: ${value}`;
    }
}
```

### typeof Limitations

`typeof null` returns `"object"` (a JavaScript quirk), so use equality checks for null:

```typescript
function process(value: string | null) {
    if (typeof value === "object") {
        // value could be string OR null here!
        // typeof null === "object"
    }
    
    // Better: explicit null check
    if (value === null) {
        return "No value";
    }
    // Now value is string
    return value.toUpperCase();
}
```

---

## Truthiness Narrowing

JavaScript's truthy/falsy evaluation can narrow types. Falsy values: `false`, `0`, `""`, `null`, `undefined`, `NaN`.

```typescript
function printLength(str: string | null | undefined): void {
    if (str) {
        // str is string here (truthy check eliminated null/undefined)
        console.log(str.length);
    } else {
        console.log("No string provided");
    }
}

// With arrays
function first<T>(arr: T[] | undefined): T | undefined {
    if (arr) {
        // arr is T[] here
        return arr[0];
    }
    return undefined;
}
```

**Caveat:** Empty string `""` is falsy, so truthiness check excludes it:

```typescript
function process(value: string | null): string {
    if (value) {
        return value;  // Excludes "" (empty string)
    }
    return "default";
}

process("");   // Returns "default" (might not be intended!)
process(null); // Returns "default"
```

Use explicit checks when empty string is a valid value:

```typescript
function process(value: string | null): string {
    if (value !== null) {
        return value;  // Includes "" (empty string)
    }
    return "default";
}
```

---

## Equality Narrowing

Equality checks (`===`, `!==`, `==`, `!=`) narrow types when comparing against specific values.

```typescript
function example(x: string | number, y: string | boolean) {
    if (x === y) {
        // x and y must both be string (only common type)
        console.log(x.toUpperCase());
        console.log(y.toUpperCase());
    }
}
```

### Null/Undefined Checks

```typescript
function process(value: string | null | undefined): string {
    if (value === null) {
        return "Value is null";
    }
    if (value === undefined) {
        return "Value is undefined";
    }
    // value is string here
    return value.toUpperCase();
}

// Using != null catches both null and undefined
function process2(value: string | null | undefined): string {
    if (value != null) {  // Note: != not !==
        // value is string here
        return value.toUpperCase();
    }
    return "No value";
}
```

### Discriminated Unions

A common pattern: use a shared property to distinguish between types:

```typescript
interface Circle {
    kind: "circle";
    radius: number;
}

interface Rectangle {
    kind: "rectangle";
    width: number;
    height: number;
}

type Shape = Circle | Rectangle;

function getArea(shape: Shape): number {
    switch (shape.kind) {
        case "circle":
            // shape is Circle here
            return Math.PI * shape.radius ** 2;
        case "rectangle":
            // shape is Rectangle here
            return shape.width * shape.height;
    }
}
```

---

## instanceof Type Guard

The `instanceof` operator checks if an object is an instance of a class. Works with classes and constructor functions.

```typescript
class Dog {
    bark() { console.log("Woof!"); }
}

class Cat {
    meow() { console.log("Meow!"); }
}

function speak(animal: Dog | Cat): void {
    if (animal instanceof Dog) {
        // animal is Dog here
        animal.bark();
    } else {
        // animal is Cat here
        animal.meow();
    }
}
```

### With Built-in Types

```typescript
function process(value: Date | string): string {
    if (value instanceof Date) {
        // value is Date here
        return value.toISOString();
    }
    // value is string here
    return value;
}

function handleError(error: unknown): string {
    if (error instanceof Error) {
        // error is Error here
        return error.message;
    }
    return String(error);
}
```

---

## The "in" Operator

The `in` operator checks if a property exists in an object. TypeScript uses this to narrow union types.

```typescript
interface Bird {
    fly(): void;
    layEggs(): void;
}

interface Fish {
    swim(): void;
    layEggs(): void;
}

function move(animal: Bird | Fish): void {
    if ("fly" in animal) {
        // animal is Bird here
        animal.fly();
    } else {
        // animal is Fish here
        animal.swim();
    }
}
```

### With Optional Properties

```typescript
interface Admin {
    name: string;
    privileges: string[];
}

interface User {
    name: string;
    email: string;
}

function printInfo(person: Admin | User): void {
    console.log(person.name);  // Works for both
    
    if ("privileges" in person) {
        // person is Admin here
        console.log("Privileges:", person.privileges);
    }
    
    if ("email" in person) {
        // person is User here
        console.log("Email:", person.email);
    }
}
```

---

## Custom Type Guards (User-Defined)

Create your own type guards using functions that return a type predicate: `paramName is Type`.

### Basic Type Guard Function

```typescript
interface Cat {
    meow(): void;
}

interface Dog {
    bark(): void;
}

// Type guard function
function isCat(animal: Cat | Dog): animal is Cat {
    return (animal as Cat).meow !== undefined;
}

function speak(animal: Cat | Dog): void {
    if (isCat(animal)) {
        // animal is Cat here
        animal.meow();
    } else {
        // animal is Dog here
        animal.bark();
    }
}
```

### Type Guard for Unknown

```typescript
interface User {
    name: string;
    email: string;
}

function isUser(value: unknown): value is User {
    return (
        typeof value === "object" &&
        value !== null &&
        "name" in value &&
        "email" in value &&
        typeof (value as User).name === "string" &&
        typeof (value as User).email === "string"
    );
}

function processData(data: unknown): void {
    if (isUser(data)) {
        // data is User here
        console.log(data.name, data.email);
    } else {
        console.log("Not a valid user");
    }
}
```

### Array Type Guard

```typescript
function isStringArray(value: unknown): value is string[] {
    return (
        Array.isArray(value) &&
        value.every(item => typeof item === "string")
    );
}

function process(data: unknown): void {
    if (isStringArray(data)) {
        // data is string[] here
        data.forEach(str => console.log(str.toUpperCase()));
    }
}
```

---

## Assertion Functions

Assertion functions throw an error if the condition is not met. Use `asserts` keyword.

```typescript
function assertIsString(value: unknown): asserts value is string {
    if (typeof value !== "string") {
        throw new Error("Value must be a string");
    }
}

function process(value: unknown): void {
    assertIsString(value);
    // After assertion, value is string
    console.log(value.toUpperCase());
}

// Non-null assertion function
function assertDefined<T>(value: T | null | undefined): asserts value is T {
    if (value === null || value === undefined) {
        throw new Error("Value must be defined");
    }
}

function process2(value: string | null): void {
    assertDefined(value);
    // value is string here (not null)
    console.log(value.toUpperCase());
}
```

---

## Control Flow Analysis

TypeScript tracks assignments and narrows types based on control flow:

```typescript
function example(value: string | number | null) {
    // value is string | number | null here
    
    if (value === null) {
        return;  // Early return
    }
    // value is string | number here (null eliminated)
    
    if (typeof value === "string") {
        return value.toUpperCase();
    }
    // value is number here
    
    return value.toFixed(2);
}
```

### Assignment Narrowing

```typescript
let value: string | number;

value = "hello";
// value is string here
console.log(value.toUpperCase());

value = 42;
// value is number here
console.log(value.toFixed(2));
```

---

## Exhaustiveness Checking

Use the `never` type to ensure all cases in a union are handled:

```typescript
type Status = "pending" | "approved" | "rejected";

function handleStatus(status: Status): string {
    switch (status) {
        case "pending":
            return "Waiting for review";
        case "approved":
            return "Request approved";
        case "rejected":
            return "Request rejected";
        default:
            // If all cases are handled, status is never here
            const exhaustiveCheck: never = status;
            return exhaustiveCheck;
    }
}

// If you add a new status like "cancelled" but forget to handle it,
// TypeScript will error because "cancelled" can't be assigned to never
```

---

## Practical Examples

### API Response Handling

```typescript
interface SuccessResponse {
    status: "success";
    data: { id: number; name: string };
}

interface ErrorResponse {
    status: "error";
    message: string;
}

type ApiResponse = SuccessResponse | ErrorResponse;

function handleResponse(response: ApiResponse): void {
    if (response.status === "success") {
        // response is SuccessResponse
        console.log("Data:", response.data.name);
    } else {
        // response is ErrorResponse
        console.log("Error:", response.message);
    }
}
```

### Event Handling

```typescript
interface ClickEvent {
    type: "click";
    x: number;
    y: number;
}

interface KeyEvent {
    type: "keydown";
    key: string;
}

type Event = ClickEvent | KeyEvent;

function handleEvent(event: Event): void {
    switch (event.type) {
        case "click":
            console.log(`Clicked at (${event.x}, ${event.y})`);
            break;
        case "keydown":
            console.log(`Key pressed: ${event.key}`);
            break;
    }
}
```

---

## Summary

| Guard Type | Syntax | Best For |
|------------|--------|----------|
| `typeof` | `typeof x === "string"` | Primitives |
| Truthiness | `if (x)` | Null/undefined checks |
| Equality | `x === value` | Specific values, discriminants |
| `instanceof` | `x instanceof Class` | Class instances |
| `in` | `"prop" in x` | Property existence |
| Custom | `function isX(x): x is T` | Complex type checks |
| Assertion | `function assert(x): asserts x is T` | Throwing on invalid |
