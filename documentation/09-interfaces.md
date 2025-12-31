# 9. Interfaces in TypeScript

[<- Previous: Collections](./08-collections.md) | [Next: Type Aliases ->](./10-type-aliases.md)

**Quick Reference:** [Interfaces Cheatsheet](../cheatsheets/interfaces-cheatsheet.md)

---

## Overview

Interfaces define contracts for object shapes. They describe what properties and methods an object must have, without implementing any behavior.

**Key Concepts:**
- Interfaces are purely for type checking - they don't generate any JavaScript code
- They define "what" an object must have, not "how" it works
- Objects can have more properties than the interface requires
- Classes can implement interfaces to guarantee they follow the contract

**When to use interfaces:**
- Defining the shape of objects (most common use)
- Creating contracts for class implementations
- Describing function signatures
- API response types

---

## Basic Interface

The simplest interface defines required properties with their types. Any object using this interface MUST have all these properties:

```typescript
interface User {
    name: string;
    age: number;
    email: string;
}

const user: User = {
    name: "Sanjay",
    age: 25,
    email: "sanjay@example.com"
};
```

---

## Optional Properties

Use `?` after the property name to make it optional. The object can include it or omit it:

```typescript
interface Config {
    host: string;
    port: number;
    ssl?: boolean;      // Optional
    timeout?: number;   // Optional
}

const config1: Config = {
    host: "localhost",
    port: 3000
};

const config2: Config = {
    host: "localhost",
    port: 443,
    ssl: true,
    timeout: 5000
};
```

---

## Readonly Properties

Use `readonly` to prevent modification after creation. This is a compile-time check only - it won't stop runtime modifications:

```typescript
interface Point {
    readonly x: number;
    readonly y: number;
}

const point: Point = { x: 10, y: 20 };
// point.x = 5;  // Error: Cannot assign to readonly

// Readonly array
interface Data {
    readonly items: readonly number[];
}

const data: Data = { items: [1, 2, 3] };
// data.items.push(4);  // Error: Cannot modify readonly array
```

---

## Method Signatures

Interfaces can define methods in two syntaxes. Both work the same - choose based on your style preference:

```typescript
interface Calculator {
    // Method signature
    add(a: number, b: number): number;
    subtract(a: number, b: number): number;
    
    // Property function syntax
    multiply: (a: number, b: number) => number;
}

const calc: Calculator = {
    add(a, b) {
        return a + b;
    },
    subtract(a, b) {
        return a - b;
    },
    multiply: (a, b) => a * b
};
```

---

## Extending Interfaces

Interfaces can extend other interfaces to inherit their properties. This promotes code reuse and creates hierarchies:

```typescript
interface Person {
    name: string;
    age: number;
}

interface Employee extends Person {
    employeeId: number;
    department: string;
}

const emp: Employee = {
    name: "Sanjay",
    age: 25,
    employeeId: 12345,
    department: "Engineering"
};

// Multiple inheritance
interface Manager extends Employee {
    teamSize: number;
}

interface Contractor extends Person {
    contractEnd: Date;
}
```

---

## Extending Multiple Interfaces

```typescript
interface Printable {
    print(): void;
}

interface Loggable {
    log(): void;
}

interface Report extends Printable, Loggable {
    title: string;
}

const report: Report = {
    title: "Annual Report",
    print() {
        console.log(`Printing: ${this.title}`);
    },
    log() {
        console.log(`Logging: ${this.title}`);
    }
};
```

---

## Interface for Functions

```typescript
interface MathOperation {
    (a: number, b: number): number;
}

const add: MathOperation = (a, b) => a + b;
const multiply: MathOperation = (a, b) => a * b;

// With overloads
interface StringFormatter {
    (value: string): string;
    (value: string, uppercase: boolean): string;
}
```

---

## Interface for Arrays

```typescript
interface StringArray {
    [index: number]: string;
}

const arr: StringArray = ["a", "b", "c"];
console.log(arr[0]);  // "a"
```

---

## Index Signatures

Index signatures allow objects with dynamic keys. Use when you don't know all property names upfront but know their types:

```typescript
// String index
interface Dictionary {
    [key: string]: string;
}

const dict: Dictionary = {
    hello: "world",
    foo: "bar"
};

// Number index
interface NumberDict {
    [key: number]: string;
}

const numDict: NumberDict = {
    1: "one",
    2: "two"
};

// Mixed with specific properties
interface UserMap {
    [key: string]: { name: string; age: number };
    admin: { name: string; age: number };  // Must match index type
}
```

---

## Declaration Merging

Interfaces with the same name merge automatically. This is useful for extending third-party types:

```typescript
interface User {
    name: string;
}

interface User {
    age: number;
}

// User now has both properties
const user: User = {
    name: "Sanjay",
    age: 25
};
```

---

## Implementing Interfaces in Classes

Classes use `implements` to promise they'll have all interface properties/methods. TypeScript will error if the class doesn't fulfill the contract:

```typescript
interface Drawable {
    draw(): void;
}

interface Resizable {
    resize(width: number, height: number): void;
}

class Rectangle implements Drawable, Resizable {
    width: number = 0;
    height: number = 0;
    
    draw(): void {
        console.log(`Drawing ${this.width}x${this.height} rectangle`);
    }
    
    resize(width: number, height: number): void {
        this.width = width;
        this.height = height;
    }
}
```

---

## Hybrid Types

Interface for objects that can be called like functions:

```typescript
interface Counter {
    (): number;          // Callable
    count: number;       // Property
    reset(): void;       // Method
}

function createCounter(): Counter {
    const counter = function() {
        counter.count++;
        return counter.count;
    } as Counter;
    
    counter.count = 0;
    counter.reset = function() {
        counter.count = 0;
    };
    
    return counter;
}

const counter = createCounter();
console.log(counter());  // 1
console.log(counter());  // 2
counter.reset();
console.log(counter());  // 1
```

---

## Generic Interfaces

```typescript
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

// Generic interface for response
interface ApiResponse<T> {
    data: T;
    status: number;
    message: string;
}

interface User {
    id: number;
    name: string;
}

const response: ApiResponse<User> = {
    data: { id: 1, name: "Sanjay" },
    status: 200,
    message: "Success"
};
```

---

## Interface vs Type Alias

| Feature | Interface | Type Alias |
|---------|-----------|------------|
| Object shapes | Yes | Yes |
| Extend | `extends` | `&` intersection |
| Implement in class | Yes | Yes |
| Declaration merging | Yes | No |
| Union types | No | Yes |
| Primitives | No | Yes |
| Tuples | No | Yes |

### When to Use Interface
- Defining object shapes
- When you need declaration merging
- For class implementations
- Public API definitions

### When to Use Type Alias
- Union types
- Primitive types
- Tuples
- Complex type operations

---

## Best Practices

```typescript
// 1. Use descriptive names
interface UserCredentials {  // Good: Clear
    username: string;
    password: string;
}

// 2. Prefer interfaces for objects
interface User {  // Good: Interface
    name: string;
}

// 3. Use readonly for immutable data
interface Config {
    readonly apiKey: string;
}

// 4. Use optional for nullable properties
interface Response {
    data?: object;
    error?: string;
}
```

---

## Quick Reference

```typescript
// Basic interface
interface Name {
    property: type;
}

// Optional property
interface Name {
    property?: type;
}

// Readonly property
interface Name {
    readonly property: type;
}

// Method
interface Name {
    method(): returnType;
}

// Extending
interface Child extends Parent {
    newProperty: type;
}

// Index signature
interface Dict {
    [key: string]: type;
}

// Generic interface
interface Box<T> {
    value: T;
}

// Class implementation
class MyClass implements MyInterface {
    // implement all required members
}
```

---

[<- Previous: Collections](./08-collections.md) | [Next: Type Aliases ->](./10-type-aliases.md)
