# 18. Type Guards and Type Narrowing

[<- Previous: Testing](./17-testing.md) | [Next: Type Assertions ->](./19-type-assertions.md)

---

## What Is Type Narrowing?

Type narrowing is the process of **refining a type to a more specific type** within a code block. When you check the type of a value, TypeScript "narrows" its understanding and lets you use type-specific operations.

**In Plain Words:**
Imagine you have a box that might contain a string OR a number. Before you can call string methods (like `.toUpperCase()`), you need to check if it's actually a string. Once you check, TypeScript "knows" it's a string inside that code block.

**Visual Representation:**

```
Before narrowing:              After typeof check:
┌───────────────────┐          ┌────────────────────┐
│ value: string | number│ if (typeof value === "string") {
├───────────────────┤   ││ value: string      │
│ Can only use methods  │   │├────────────────────┤
│ common to BOTH types  │   ││ Now you can use    │
└───────────────────┘   ││ string methods!    │
                           │└────────────────────┘
                           }
```

**Why Type Narrowing?**
- Work safely with union types (`string | number`)
- Access properties that only exist on specific types
- Avoid runtime errors from incorrect type assumptions
- Replace unsafe `any` casts with safe narrowing

**Type Guards** are expressions that perform runtime checks and tell TypeScript to narrow a type within a scope.

---

## General Syntax

```typescript
// Basic pattern for narrowing
if (/* type guard condition */) {
    // TypeScript narrows the type here
    // You can use type-specific methods
} else {
    // TypeScript knows what's left
}
```

---

## The Problem

When you have a union type, TypeScript only allows operations that are valid for **ALL** types in the union:

```typescript
function process(value: string | number) {
    // This would error - toUpperCase only exists on string
    // return value.toUpperCase();  
    // Error: Property 'toUpperCase' does not exist on type 'number'
    
    // This would also error - arithmetic isn't valid for string
    // return value + 10;  
    // Error: Operator '+' cannot be applied to type 'string | number'
    
    // What CAN you do? Only operations valid for BOTH types:
    console.log(value);       // OK - both have toString()
    console.log(value.toString());  // OK
}
```

You need to **narrow** the type first before using type-specific operations.

---

## typeof Type Guard

The `typeof` operator checks primitive types at runtime. TypeScript understands this and narrows accordingly.

**Syntax:**
```typescript
if (typeof value === "type") {
    // value is narrowed to that type here
}
```

**Works for:** `"string"`, `"number"`, `"boolean"`, `"symbol"`, `"undefined"`, `"object"`, `"function"`, `"bigint"`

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

console.log(process("hello"));
// Output: HELLO

console.log(process(3.14159));
// Output: 3.14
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

console.log(describe("hello"));
// Output: String of length 5

console.log(describe(3.14159));
// Output: Number: 3.14

console.log(describe(true));
// Output: Boolean: true
```

### typeof Limitations

`typeof null` returns `"object"` (a JavaScript quirk), so use equality checks for null:

```typescript
function process(value: string | null) {
    if (typeof value === "object") {
        // DANGER: value could be string OR null here!
        // Because typeof null === "object"
        console.log("This might be null!");
    }
    
    // Better: explicit null check
    if (value === null) {
        return "No value";
    }
    // Now TypeScript knows value is string
    return value.toUpperCase();
}

console.log(process(null));
// Output: No value

console.log(process("hello"));
// Output: HELLO
```

---

## Truthiness Narrowing

JavaScript's truthy/falsy evaluation can narrow types. 

**Falsy values:** `false`, `0`, `""` (empty string), `null`, `undefined`, `NaN`
**Everything else is truthy.**

```typescript
function printLength(str: string | null | undefined): void {
    if (str) {
        // str is string here (truthy check eliminated null/undefined)
        console.log(`Length: ${str.length}`);
    } else {
        console.log("No string provided");
    }
}

printLength("hello");
// Output: Length: 5

printLength(null);
// Output: No string provided

printLength(undefined);
// Output: No string provided
```

```typescript
// With arrays
function first<T>(arr: T[] | undefined): T | undefined {
    if (arr) {
        // arr is T[] here (not undefined)
        return arr[0];
    }
    return undefined;
}

console.log(first([1, 2, 3]));
// Output: 1

console.log(first(undefined));
// Output: undefined
```

**Caveat:** Empty string `""` is falsy, so truthiness check excludes it:

```typescript
function process(value: string | null): string {
    if (value) {
        return value;  // Excludes "" (empty string)!
    }
    return "default";
}

console.log(process("hello"));
// Output: hello

console.log(process(""));
// Output: default  (might not be intended - empty string is falsy!)

console.log(process(null));
// Output: default
```

Use explicit checks when empty string is a valid value:

```typescript
function process(value: string | null): string {
    if (value !== null) {
        return value;  // Includes "" (empty string)
    }
    return "default";
}

console.log(process(""));
// Output: (empty string - preserved!)

console.log(process(null));
// Output: default
```

---

## Equality Narrowing

Equality checks (`===`, `!==`, `==`, `!=`) narrow types when comparing against specific values.

```typescript
function example(x: string | number, y: string | boolean): void {
    if (x === y) {
        // x and y must both be string (the only common type)
        console.log(x.toUpperCase());
        console.log(y.toUpperCase());
    }
}

example("hello", "world");
// Output: HELLO
// Output: WORLD

// example(42, true);  // Will never match (different types)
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

console.log(process(null));
// Output: Value is null

console.log(process(undefined));
// Output: Value is undefined

console.log(process("hello"));
// Output: HELLO
```

```typescript
// Using != null catches both null AND undefined
function process2(value: string | null | undefined): string {
    if (value != null) {  // Note: != not !==
        // value is string here
        return value.toUpperCase();
    }
    return "No value";
}

console.log(process2("hello"));
// Output: HELLO

console.log(process2(null));
// Output: No value

console.log(process2(undefined));
// Output: No value
```

### Discriminated Unions

A common and powerful pattern: use a shared property to distinguish between types:

```typescript
interface Circle {
    kind: "circle";    // Discriminant property
    radius: number;
}

interface Rectangle {
    kind: "rectangle"; // Discriminant property
    width: number;
    height: number;
}

type Shape = Circle | Rectangle;

function getArea(shape: Shape): number {
    switch (shape.kind) {
        case "circle":
            // TypeScript knows: shape is Circle here
            return Math.PI * shape.radius ** 2;
        case "rectangle":
            // TypeScript knows: shape is Rectangle here
            return shape.width * shape.height;
    }
}

const circle: Circle = { kind: "circle", radius: 5 };
console.log(`Circle area: ${getArea(circle).toFixed(2)}`);
// Output: Circle area: 78.54

const rect: Rectangle = { kind: "rectangle", width: 4, height: 3 };
console.log(`Rectangle area: ${getArea(rect)}`);
// Output: Rectangle area: 12
```

---

## instanceof Type Guard

The `instanceof` operator checks if an object is an instance of a class. Works with classes and constructor functions.

**Syntax:**
```typescript
if (value instanceof ClassName) {
    // value is ClassName here
}
```

```typescript
class Dog {
    bark(): void { 
        console.log("Woof!"); 
    }
}

class Cat {
    meow(): void { 
        console.log("Meow!"); 
    }
}

function speak(animal: Dog | Cat): void {
    if (animal instanceof Dog) {
        // TypeScript knows: animal is Dog here
        animal.bark();
    } else {
        // TypeScript knows: animal is Cat here
        animal.meow();
    }
}

speak(new Dog());
// Output: Woof!

speak(new Cat());
// Output: Meow!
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

console.log(process(new Date("2024-01-15")));
// Output: 2024-01-15T00:00:00.000Z

console.log(process("hello"));
// Output: hello
```

```typescript
function handleError(error: unknown): string {
    if (error instanceof Error) {
        // error is Error here - has .message property
        return error.message;
    }
    return String(error);
}

console.log(handleError(new Error("Something went wrong")));
// Output: Something went wrong

console.log(handleError("plain string error"));
// Output: plain string error
```

---

## The "in" Operator

The `in` operator checks if a property exists in an object. TypeScript uses this to narrow union types.

**Syntax:**
```typescript
if ("propertyName" in value) {
    // value has that property
}
```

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
        // TypeScript knows: animal is Bird here (has fly)
        animal.fly();
    } else {
        // TypeScript knows: animal is Fish here (has swim)
        animal.swim();
    }
}

const bird: Bird = { 
    fly: () => console.log("Flying!"), 
    layEggs: () => {} 
};
move(bird);
// Output: Flying!

const fish: Fish = { 
    swim: () => console.log("Swimming!"), 
    layEggs: () => {} 
};
move(fish);
// Output: Swimming!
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
    console.log(`Name: ${person.name}`);  // Works for both
    
    if ("privileges" in person) {
        // person is Admin here
        console.log("Privileges:", person.privileges.join(", "));
    }
    
    if ("email" in person) {
        // person is User here
        console.log("Email:", person.email);
    }
}

const admin: Admin = { name: "Alice", privileges: ["create", "delete"] };
printInfo(admin);
// Output: Name: Alice
// Output: Privileges: create, delete

const user: User = { name: "Bob", email: "bob@example.com" };
printInfo(user);
// Output: Name: Bob
// Output: Email: bob@example.com
```

---

## Custom Type Guards (User-Defined)

Create your own type guards using functions that return a **type predicate**: `paramName is Type`.

**Syntax:**
```typescript
function isTypeName(value: UnionType): value is SpecificType {
    return /* boolean check */;
}
```

The `value is SpecificType` part is the **type predicate** - it tells TypeScript that if the function returns `true`, then `value` is of that specific type.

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
        // TypeScript knows: animal is Cat here
        animal.meow();
    } else {
        // TypeScript knows: animal is Dog here
        animal.bark();
    }
}

const cat: Cat = { meow: () => console.log("Meow!") };
const dog: Dog = { bark: () => console.log("Woof!") };

speak(cat);
// Output: Meow!

speak(dog);
// Output: Woof!
```

### Type Guard for Unknown

Type guards are especially useful when working with `unknown` - the safest type for external data:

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
        // TypeScript knows: data is User here
        console.log(`User: ${data.name} (${data.email})`);
    } else {
        console.log("Not a valid user");
    }
}

processData({ name: "Alice", email: "alice@example.com" });
// Output: User: Alice (alice@example.com)

processData({ name: "Bob" });  // Missing email
// Output: Not a valid user

processData("not an object");
// Output: Not a valid user

processData(null);
// Output: Not a valid user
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
        // TypeScript knows: data is string[] here
        data.forEach(str => console.log(str.toUpperCase()));
    } else {
        console.log("Not a string array");
    }
}

process(["hello", "world"]);
// Output: HELLO
// Output: WORLD

process([1, 2, 3]);  // Numbers, not strings
// Output: Not a string array

process("not an array");
// Output: Not a string array
```

---

## Assertion Functions

Assertion functions throw an error if the condition is not met. Use the `asserts` keyword.

**Syntax:**
```typescript
function assertCondition(value: unknown): asserts value is Type {
    if (/* check fails */) {
        throw new Error("message");
    }
    // If we reach here, value is Type
}
```

**Key difference from type guards:** Type guards return a boolean. Assertion functions either throw or continue (no return value).

```typescript
function assertIsString(value: unknown): asserts value is string {
    if (typeof value !== "string") {
        throw new Error("Value must be a string");
    }
}

function process(value: unknown): void {
    assertIsString(value);  // Throws if not string
    // After assertion, TypeScript knows: value is string
    console.log(value.toUpperCase());
}

process("hello");
// Output: HELLO

try {
    process(123);
} catch (e) {
    console.log((e as Error).message);
}
// Output: Value must be a string
```

### Non-null Assertion Function

```typescript
function assertDefined<T>(value: T | null | undefined): asserts value is T {
    if (value === null || value === undefined) {
        throw new Error("Value must be defined");
    }
}

function process2(value: string | null): void {
    assertDefined(value);  // Throws if null/undefined
    // TypeScript knows: value is string here (not null)
    console.log(value.toUpperCase());
}

process2("hello");
// Output: HELLO

try {
    process2(null);
} catch (e) {
    console.log((e as Error).message);
}
// Output: Value must be defined
```

---

## Control Flow Analysis

TypeScript tracks assignments and narrows types based on control flow. This happens automatically as you write code.

```
[Control Flow Visual]

  value: string | number | null
            |
            v
     if (value === null) return
            |
            v
  value: string | number  <-- null eliminated
            |
            v
     if (typeof value === "string") return
            |
            v
      value: number  <-- string eliminated
```

```typescript
function example(value: string | number | null): string {
    // value is string | number | null here
    
    if (value === null) {
        return "null value";  // Early return
    }
    // value is string | number here (null eliminated)
    
    if (typeof value === "string") {
        return value.toUpperCase();
    }
    // value is number here (string eliminated)
    
    return value.toFixed(2);
}

console.log(example(null));
// Output: null value

console.log(example("hello"));
// Output: HELLO

console.log(example(3.14159));
// Output: 3.14
```

### Assignment Narrowing

TypeScript narrows the type based on what you assign:

```typescript
let value: string | number;

value = "hello";
// TypeScript knows: value is string here
console.log(value.toUpperCase());
// Output: HELLO

value = 42;
// TypeScript knows: value is number here
console.log(value.toFixed(2));
// Output: 42.00
```

---

## Exhaustiveness Checking

Use the `never` type to ensure all cases in a union are handled. This catches missing cases at compile time.

**How it works:** After handling all possible types in a union, the variable's type becomes `never` (no possible values left). If you try to assign it to a `never` variable, TypeScript will error if any case is unhandled.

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

console.log(handleStatus("pending"));
// Output: Waiting for review

console.log(handleStatus("approved"));
// Output: Request approved

console.log(handleStatus("rejected"));
// Output: Request rejected

// If you add a new status like "cancelled" to the type:
// type Status = "pending" | "approved" | "rejected" | "cancelled";
// 
// But forget to add a case for it, TypeScript will error:
// Type '"cancelled"' is not assignable to type 'never'
```

---

## Practical Examples

### API Response Handling

Discriminated unions are perfect for handling different API response types:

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
        // TypeScript knows: response is SuccessResponse
        console.log(`Data: ${response.data.name} (ID: ${response.data.id})`);
    } else {
        // TypeScript knows: response is ErrorResponse
        console.log(`Error: ${response.message}`);
    }
}

const success: SuccessResponse = { 
    status: "success", 
    data: { id: 1, name: "Alice" } 
};
handleResponse(success);
// Output: Data: Alice (ID: 1)

const error: ErrorResponse = { 
    status: "error", 
    message: "User not found" 
};
handleResponse(error);
// Output: Error: User not found
```

### Event Handling

Discriminated unions work great for event systems:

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
            // TypeScript knows: event is ClickEvent
            console.log(`Clicked at (${event.x}, ${event.y})`);
            break;
        case "keydown":
            // TypeScript knows: event is KeyEvent
            console.log(`Key pressed: ${event.key}`);
            break;
    }
}

handleEvent({ type: "click", x: 100, y: 200 });
// Output: Clicked at (100, 200)

handleEvent({ type: "keydown", key: "Enter" });
// Output: Key pressed: Enter
```

---

## Summary

| Guard Type | Syntax | Best For | Example |
|------------|--------|----------|----------|
| `typeof` | `typeof x === "string"` | Primitives (string, number, boolean) | `if (typeof x === "string")` |
| Truthiness | `if (x)` | Quick null/undefined checks | `if (value) { ... }` |
| Equality | `x === value` | Specific values, discriminants | `if (status === "success")` |
| `instanceof` | `x instanceof Class` | Class instances | `if (x instanceof Date)` |
| `in` | `"prop" in x` | Property existence | `if ("email" in person)` |
| Custom | `function isX(x): x is T` | Complex type validation | `if (isUser(data)) { ... }` |
| Assertion | `function assert(x): asserts x is T` | Throw on invalid data | `assertDefined(value);` |
