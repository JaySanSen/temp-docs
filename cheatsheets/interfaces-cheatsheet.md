# Interfaces Cheat Sheet
[<- Back to Guide](../guide.md) | **Full Documentation:** [Interfaces](../documentation/09-interfaces.md)
Quick reference for TypeScript interfaces (object “contracts”) with beginner-friendly, commented examples.

---

## What Problem Interfaces Solve (In Plain English)

In JavaScript, any object can have any shape at runtime. That flexibility is powerful, but it also makes it easy to accidentally pass the wrong object to a function (missing fields, wrong field types).

TypeScript interfaces act like a **blueprint** for objects.
- JavaScript alone: You can call `sendEmail({ name: 123 })` and only discover it breaks at runtime.
- With interfaces: TypeScript warns you early (like spell-check) if the object doesn’t match the expected shape.

Important: **Interfaces do not exist at runtime**. They produce **zero JavaScript**.

---

## Basic Interface (Object Shape)

```ts
// This interface describes the shape (contract) of a User object.
// TypeScript will ensure any value typed as User has these properties.
interface User {
    name: string;  // A label saying: name must be text
    age: number;   // A label saying: age must be a number
    email: string; // A label saying: email must be text
}

// This object matches the User contract, so it is allowed.
const user: User = {
    name: "John",
    age: 25,
    email: "user@example.com"
};

// Without TypeScript, a typo like "emali" would silently pass.
// With TypeScript, it becomes an error because the required property is missing.
```

---

## Optional Properties (`?`)

Optional means “may be present or may be missing”.

```ts
// Optional properties are useful for configuration objects.
// Some options are required, some are not.
interface Config {
    host: string;     // Required
    port: number;     // Required
    ssl?: boolean;    // Optional
    timeoutMs?: number; // Optional
}

// This is valid because ssl and timeoutMs are optional.
const config1: Config = {
    host: "localhost",
    port: 3000
};

// This is also valid; optional properties can be included.
const config2: Config = {
    host: "localhost",
    port: 443,
    ssl: true,
    timeoutMs: 5000
};

// Without types, code might assume ssl is always present and crash.
// With types, TypeScript forces you to handle the optional case.
```

---

## Readonly Properties (`readonly`)

Readonly means “TypeScript will not let you assign to it after creation”.
This is compile-time safety only (runtime JavaScript can still mutate).

```ts
interface Point {
    readonly x: number; // Cannot be reassigned
    readonly y: number; // Cannot be reassigned
}

const p: Point = { x: 10, y: 20 };

// p.x = 5;
// Error (TypeScript): Cannot assign to 'x' because it is a read-only property.

// Readonly array type: you can read items but cannot push/pop, etc.
interface Data {
    readonly items: readonly number[];
}

const data: Data = { items: [1, 2, 3] };

// data.items.push(4);
// Error (TypeScript): Property 'push' does not exist on type 'readonly number[]'.
```

---

## Method Signatures (Two Common Styles)

Interfaces can describe methods.

```ts
interface Calculator {
    // Method signature style
    add(a: number, b: number): number;
    subtract(a: number, b: number): number;

    // Property function style
    multiply: (a: number, b: number) => number;
}

const calc: Calculator = {
    // These methods must match the types declared above.
    add(a, b) {
        return a + b;
    },
    subtract(a, b) {
        return a - b;
    },
    multiply: (a, b) => a * b
};

// Without TypeScript, you might accidentally return a string.
// With TypeScript, return types are checked.
```

---

## Extending Interfaces (`extends`)

Extending is like “reuse this blueprint and add more fields”.

```ts
interface Person {
    name: string;
    age: number;
}

// Employee automatically includes Person's fields + its own.
interface Employee extends Person {
    employeeId: number;
    department: string;
}

const emp: Employee = {
    name: "John",
    age: 25,
    employeeId: 12345,
    department: "Engineering"
};

// Without interfaces, you might duplicate fields and drift over time.
// Extends keeps the shared shape consistent.
```

---

## Extending Multiple Interfaces

```ts
interface Printable {
    print(): void;
}

interface Loggable {
    log(): void;
}

// Report must satisfy both Printable and Loggable.
interface Report extends Printable, Loggable {
    title: string;
}

const report: Report = {
    title: "Annual Report",

    // Must implement print()
    print() {
        console.log(`Printing: ${this.title}`);
    },

    // Must implement log()
    log() {
        console.log(`Logging: ${this.title}`);
    }
};
```

---

## Interfaces for Functions (Call Signatures)

An interface can describe a function type.

```ts
// This interface means: "MathOperation is a function taking two numbers and returning a number".
interface MathOperation {
    (a: number, b: number): number;
}

const add: MathOperation = (a, b) => a + b;
const multiply: MathOperation = (a, b) => a * b;

// Without types, you might pass strings and only fail later.
// With types, invalid calls are blocked early.
```

### Function Overloads in Interfaces

```ts
// Overloads are multiple call signatures.
// Think: same function name, different valid parameter lists.
interface StringFormatter {
    (value: string): string;
    (value: string, uppercase: boolean): string;
}

const format: StringFormatter = (value: string, uppercase?: boolean) => {
    // This implementation matches both overloads using an optional parameter.
    return uppercase ? value.toUpperCase() : value;
};
```

---

## Interfaces for Arrays (Indexing by Number)

```ts
// This says: when you access arr[0], you get a string.
interface StringArray {
    [index: number]: string;
}

const arr: StringArray = ["a", "b", "c"];

// TypeScript knows arr[0] is a string.
const first = arr[0];
```

---

## Index Signatures (Dynamic Keys)

Use when you don’t know all property names upfront.

```ts
// Dictionary: any string key maps to a string value.
interface Dictionary {
    [key: string]: string;
}

const dict: Dictionary = {
    hello: "world",
    foo: "bar"
};

// Number index signature example
interface NumberDict {
    [key: number]: string;
}

const numDict: NumberDict = {
    1: "one",
    2: "two"
};

// Mixed: specific properties must match the index value type.
interface UserMap {
    [key: string]: { name: string; age: number };
    admin: { name: string; age: number }; // Must be the same shape as the index type
}
```

---

## Declaration Merging (Interfaces Only)

If the same interface name appears multiple times, TypeScript merges them.
This is one reason interfaces are used for public APIs and type augmentation.

```ts
interface User {
    name: string;
}

interface User {
    age: number;
}

// The merged User requires BOTH name and age.
const merged: User = {
    name: "John",
    age: 25
};

// Type aliases do NOT do this automatic merging.
```

---

## Implementing Interfaces in Classes (`implements`)

A class that `implements` an interface promises to provide all required members.

```ts
interface Drawable {
    draw(): void;
}

interface Resizable {
    resize(width: number, height: number): void;
}

class Rectangle implements Drawable, Resizable {
    // These fields are needed so draw() and resize() can work.
    width: number = 0;
    height: number = 0;

    draw(): void {
        // Using fields that are known to exist.
        console.log(`Drawing ${this.width}x${this.height} rectangle`);
    }

    resize(width: number, height: number): void {
        // TypeScript enforces the parameter types.
        this.width = width;
        this.height = height;
    }
}

// Without implements, you might forget to add required methods.
// With implements, TypeScript warns you immediately.
```

---

## Hybrid Types (Callable Objects)

Sometimes you want a value that behaves like BOTH a function and an object.

```ts
interface Counter {
    (): number;       // Callable signature: counter() returns a number
    count: number;    // Property
    reset(): void;    // Method
}

function createCounter(): Counter {
    // Create a function and then attach properties to it.
    // JavaScript allows functions to have properties.
    const counter = function () {
        counter.count++;
        return counter.count;
    } as Counter; // We assert it matches Counter once we attach the members.

    counter.count = 0;

    counter.reset = function () {
        counter.count = 0;
    };

    return counter;
}

const counter = createCounter();
counter();      // 1
counter();      // 2
counter.reset();
counter();      // 1

// Without TypeScript, you'd easily forget reset() or count.
// With the interface, you get strict shape checking.
```

---

## Generic Interfaces

Generics let an interface stay reusable while keeping type safety.

```ts
// Box<T> is a blueprint where the value has the same type as T.
interface Box<T> {
    value: T;
    getValue(): T;
}

const stringBox: Box<string> = {
    value: "hello",
    getValue() {
        return this.value;
    }
};

const numberBox: Box<number> = {
    value: 42,
    getValue() {
        return this.value;
    }
};

// Without generics, you might use any and lose safety.
// With generics, the box remembers what it contains.
```

### Generic API Response Example

```ts
interface ApiResponse<T> {
    data: T;
    status: number;
    message: string;
}

interface UserSummary {
    id: number;
    name: string;
}

const response: ApiResponse<UserSummary> = {
    data: { id: 1, name: "John" },
    status: 200,
    message: "Success"
};
```

---

## Interface vs Type Alias (Quick Comparison)

| Feature | Interface | Type Alias |
|---------|-----------|------------|
| Object shapes | Yes | Yes |
| Extend | `extends` | `&` (intersection) |
| Implement in class | Yes | Yes |
| Declaration merging | Yes | No |
| Union types (`A | B`) | No | Yes |
| Primitives (`type ID = string`) | No | Yes |
| Tuples (`[string, number]`) | No | Yes |

---

## Best Practices (Practical Rules)

```ts
// 1) Use descriptive names that communicate intent.
interface UserCredentials {
    username: string;
    password: string;
}

// 2) Prefer interfaces for object shapes, especially public APIs.
interface UserProfile {
    name: string;
}

// 3) Use readonly for data you don’t want reassigned.
interface AppConfig {
    readonly apiKey: string;
}

// 4) Use optional properties for fields that may be missing.
interface Response {
    data?: object;
    error?: string;
}
```

---

## Quick Reference (Patterns)

```ts
// Basic interface
interface Name {
    property: string;
}

// Optional property
interface NameWithOptional {
    property?: string;
}

// Readonly property
interface NameWithReadonly {
    readonly property: string;
}

// Method
interface WithMethod {
    method(): number;
}

// Extending
interface Child extends Name {
    extra: number;
}

// Index signature
interface Dict {
    [key: string]: number;
}

// Generic interface
interface Box<T> {
    value: T;
}

// Class implementation
interface MyInterface {
    run(): void;
}

class MyClass implements MyInterface {
    run(): void {
        // TypeScript forces the method to exist.
        console.log("running");
    }
}
```
