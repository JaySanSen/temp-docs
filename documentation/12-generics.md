# 12. Generics in TypeScript

[<- Previous: Enums](./11-enums.md) | [Next: OOP & Classes ->](./13-oop.md)

**Quick Reference:** [Generics Cheatsheet](../cheatsheets/generics-cheatsheet.md)

---

## Overview

Generics allow you to write reusable code that works with multiple types while maintaining type safety.

**Why Generics?**
- Write once, use with any type
- Preserve type information (unlike `any`)
- Catch errors at compile time, not runtime
- IDE autocomplete works correctly

**Common Generic Names:**
- `T` - Type (most common)
- `K` - Key
- `V` - Value
- `E` - Element
- `R` - Return type

---

## The Problem Generics Solve

Without generics, you either lose type safety (using `any`) or duplicate code for each type:

```typescript
// Without generics - loses type information
function identityAny(value: any): any {
    return value;
}
const result = identityAny("hello");  // result is 'any', not 'string'

// With generics - preserves type information
function identity<T>(value: T): T {
    return value;
}
const result2 = identity("hello");  // result2 is 'string'
const result3 = identity(42);       // result3 is 'number'
```

---

## Generic Functions

Generic functions use type parameters in angle brackets `<T>`. TypeScript can often infer the type, or you can specify it explicitly:

### Basic Syntax

```typescript
function identity<T>(value: T): T {
    return value;
}

// Type inference
const str = identity("hello");  // T = string
const num = identity(42);       // T = number

// Explicit type argument
const bool = identity<boolean>(true);
```

### Multiple Type Parameters

```typescript
function pair<T, U>(first: T, second: U): [T, U] {
    return [first, second];
}

const p1 = pair("age", 25);        // [string, number]
const p2 = pair(1, true);          // [number, boolean]

function map<T, U>(arr: T[], fn: (item: T) => U): U[] {
    return arr.map(fn);
}

const numbers = map(["1", "2", "3"], str => parseInt(str));
// numbers: number[]
```

### Arrow Function Generics

Arrow functions with generics need special syntax. In `.tsx` files, add a trailing comma to distinguish from JSX:

```typescript
const identity = <T>(value: T): T => value;

// In JSX files, use trailing comma to avoid confusion with JSX
const identityJSX = <T,>(value: T): T => value;
```

---

## Generic Interfaces

Interfaces can be parameterized with types. When you use the interface, you specify the concrete type:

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

// Generic interface for API responses
interface ApiResponse<T> {
    data: T;
    status: number;
    timestamp: Date;
}

interface User {
    id: number;
    name: string;
}

const userResponse: ApiResponse<User> = {
    data: { id: 1, name: "Sanjay" },
    status: 200,
    timestamp: new Date()
};
```

---

## Generic Type Aliases

```typescript
type Container<T> = {
    value: T;
};

type Nullable<T> = T | null;

type Result<T, E> = 
    | { success: true; data: T }
    | { success: false; error: E };

// Usage
const maybeString: Nullable<string> = null;
const result: Result<number, string> = { success: true, data: 42 };
```

---

## Generic Classes

Classes can have type parameters that apply to all properties and methods. The type is specified when creating an instance:

```typescript
class Stack<T> {
    private items: T[] = [];
    
    push(item: T): void {
        this.items.push(item);
    }
    
    pop(): T | undefined {
        return this.items.pop();
    }
    
    peek(): T | undefined {
        return this.items[this.items.length - 1];
    }
    
    isEmpty(): boolean {
        return this.items.length === 0;
    }
    
    size(): number {
        return this.items.length;
    }
}

const numberStack = new Stack<number>();
numberStack.push(1);
numberStack.push(2);
console.log(numberStack.pop());  // 2

const stringStack = new Stack<string>();
stringStack.push("hello");
stringStack.push("world");
console.log(stringStack.pop());  // "world"
```

---

## Generic Constraints

Constraints limit what types can be used with a generic. Use `extends` to require certain properties or types:

### Using extends

```typescript
// T must have a length property
function logLength<T extends { length: number }>(item: T): void {
    console.log(item.length);
}

logLength("hello");      // OK: string has length
logLength([1, 2, 3]);    // OK: array has length
logLength({ length: 5 }); // OK: object with length
// logLength(42);        // Error: number doesn't have length
```

### Constraining to Interface

```typescript
interface HasId {
    id: number;
}

function findById<T extends HasId>(items: T[], id: number): T | undefined {
    return items.find(item => item.id === id);
}

interface User {
    id: number;
    name: string;
}

const users: User[] = [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" }
];

const user = findById(users, 1);  // User | undefined
```

### keyof Constraint

```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

const person = { name: "Sanjay", age: 25 };

const name = getProperty(person, "name");  // string
const age = getProperty(person, "age");    // number
// getProperty(person, "email");           // Error: "email" not in keyof
```

---

## Default Type Parameters

```typescript
interface Container<T = string> {
    value: T;
}

const c1: Container = { value: "hello" };        // T = string (default)
const c2: Container<number> = { value: 42 };    // T = number

// Multiple defaults
type Response<T = any, E = Error> = {
    data?: T;
    error?: E;
};
```

---

## Generic Utility Types

### Built-in Utilities

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

// Partial<T> - all properties optional
type PartialUser = Partial<User>;
// { id?: number; name?: string; email?: string; }

// Required<T> - all properties required
type RequiredUser = Required<PartialUser>;

// Readonly<T> - all properties readonly
type ReadonlyUser = Readonly<User>;

// Pick<T, K> - select specific properties
type UserPreview = Pick<User, "id" | "name">;
// { id: number; name: string; }

// Omit<T, K> - exclude specific properties
type UserWithoutEmail = Omit<User, "email">;
// { id: number; name: string; }

// Record<K, T> - create object type with keys K and values T
type UserMap = Record<string, User>;
// { [key: string]: User }
```

### Creating Custom Utilities

```typescript
// Make specific properties optional
type PartialBy<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>;

type UserWithOptionalEmail = PartialBy<User, "email">;

// Make specific properties required
type RequiredBy<T, K extends keyof T> = Omit<T, K> & Required<Pick<T, K>>;

// Deep partial
type DeepPartial<T> = {
    [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};
```

---

## Conditional Types with Generics

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;  // true
type B = IsString<number>;  // false

// Extract types
type ExtractArrayType<T> = T extends (infer U)[] ? U : never;

type C = ExtractArrayType<string[]>;  // string
type D = ExtractArrayType<number[]>;  // number

// Function return type
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type E = ReturnType<() => string>;  // string
```

---

## Generic Patterns

### Factory Pattern

```typescript
interface Animal {
    name: string;
    speak(): void;
}

function createAnimal<T extends Animal>(
    constructor: new (name: string) => T,
    name: string
): T {
    return new constructor(name);
}

class Dog implements Animal {
    constructor(public name: string) {}
    speak() { console.log("Woof!"); }
}

const dog = createAnimal(Dog, "Buddy");  // Dog
```

### Repository Pattern

```typescript
interface Entity {
    id: number;
}

class Repository<T extends Entity> {
    private items: T[] = [];
    
    findById(id: number): T | undefined {
        return this.items.find(item => item.id === id);
    }
    
    findAll(): T[] {
        return [...this.items];
    }
    
    save(item: T): void {
        const index = this.items.findIndex(i => i.id === item.id);
        if (index >= 0) {
            this.items[index] = item;
        } else {
            this.items.push(item);
        }
    }
    
    delete(id: number): boolean {
        const index = this.items.findIndex(i => i.id === id);
        if (index >= 0) {
            this.items.splice(index, 1);
            return true;
        }
        return false;
    }
}

interface User extends Entity {
    name: string;
    email: string;
}

const userRepo = new Repository<User>();
userRepo.save({ id: 1, name: "Sanjay", email: "s@test.com" });
```

---

## Best Practices

### Do

```typescript
// Use descriptive type parameter names for complex generics
function transform<TInput, TOutput>(
    input: TInput,
    transformer: (item: TInput) => TOutput
): TOutput {
    return transformer(input);
}

// Use constraints when needed
function merge<T extends object>(target: T, source: Partial<T>): T {
    return { ...target, ...source };
}
```

### Don't

```typescript
// Don't use generics when not needed
function badGeneric<T>(value: T): T {
    return value;  // Generic adds no value here if not using T
}

// Don't over-constrain
function tooConstrained<T extends string>(value: T): T {
    return value;  // Just use string directly
}
```

---

## Quick Reference

```typescript
// Generic function
function fn<T>(arg: T): T { return arg; }

// Generic interface
interface Box<T> { value: T; }

// Generic class
class Stack<T> { items: T[] = []; }

// Generic type alias
type Container<T> = { value: T };

// Constraint
function fn<T extends SomeType>(arg: T): T { }

// Multiple type params
function fn<T, U>(a: T, b: U): [T, U] { }

// Default type
interface Box<T = string> { value: T; }

// keyof constraint
function get<T, K extends keyof T>(obj: T, key: K): T[K] { }
```

---

[<- Previous: Enums](./11-enums.md) | [Next: OOP & Classes ->](./13-oop.md)
