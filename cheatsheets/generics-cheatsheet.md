# Generics Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Generics](../documentation/12-generics.md)

Quick reference for TypeScript generics: write reusable code that keeps type safety.

---

## What Problem Generics Solve

In JavaScript, you can write “works for anything” functions, but you often lose correctness.

Without generics, people often use `any`, which removes type safety:

```ts
// Using any loses type information.
// TypeScript will stop helping you (no safety, weak autocomplete).
function identityAny(value: any): any {
    return value;
}

const a = identityAny("hello");
// a is any, so TypeScript cannot protect you:
// a.toFixed(2); // This compiles but would crash at runtime.
```

With generics, you keep the exact type:

```ts
// T is a placeholder: it becomes whatever type you pass in.
function identity<T>(value: T): T {
    return value;
}

const s = identity("hello");
// s is string, so autocomplete and checks work.

const n = identity(42);
// n is number.
```

Analogy: Generics are like a **reusable box template**.
- `Box<string>` is a box labeled “string”.
- `Box<number>` is the same box design but labeled “number”.

---

## Common Generic Names

- `T` = Type
- `K` = Key
- `V` = Value
- `E` = Element
- `R` = Return type

These are just conventions; you can use longer names when things get complex.

---

## Generic Functions

### Basic Syntax

```ts
function identity<T>(value: T): T {
    // Whatever type comes in, the same type goes out.
    return value;
}

// TypeScript infers T from the argument:
const x = identity("hello"); // T = string
const y = identity(123);      // T = number

// You can also specify T explicitly:
const z = identity<boolean>(true);
```

### Multiple Type Parameters

```ts
// Two placeholders: T and U.
function pair<T, U>(first: T, second: U): [T, U] {
    // The returned tuple remembers both types.
    return [first, second];
}

const p1 = pair("age", 25); // [string, number]
const p2 = pair(1, true);    // [number, boolean]
```

### Generic “map” (Transform Array Items)

```ts
function mapArray<TInput, TOutput>(
    arr: TInput[],
    fn: (item: TInput) => TOutput
): TOutput[] {
    // We transform each element using fn.
    return arr.map(fn);
}

const numbers = mapArray(["1", "2", "3"], (s) => Number.parseInt(s, 10));
// numbers is number[]
```

---

## Generic Arrow Functions

```ts
// Arrow function with generics.
const identityArrow = <T>(value: T): T => {
    return value;
};

// In TSX files (React), <T> can look like JSX.
// The comma disambiguates it.
const identityTsx = <T,>(value: T): T => {
    return value;
};
```

### More Generic Arrow Examples (Common Patterns)

```ts
// Multiple type parameters in an arrow function.
// This is useful when two inputs are different types.
const makePair = <T, U>(first: T, second: U): [T, U] => {
    return [first, second];
};

const p1 = makePair("age", 25);
// p1 is [string, number]

const p2 = makePair(true, { enabled: true });
// p2 is [boolean, { enabled: boolean }]
```

```ts
// Generic constraint in an arrow function.
// T must have a length: number property.
const logLengthArrow = <T extends { length: number }>(item: T): void => {
    console.log(item.length);
};

logLengthArrow("hello");
logLengthArrow([1, 2, 3]);
logLengthArrow({ length: 5 });

// logLengthArrow(42);
// Error: number does not have a length property.
```

```ts
// keyof pattern in an arrow function.
// K can only be a real key of T.
const getProp = <T, K extends keyof T>(obj: T, key: K): T[K] => {
    return obj[key];
};

const person2 = { name: "John", age: 25 };
const name2 = getProp(person2, "name");
// name2 is string
```

---

## Generic Interfaces

```ts
// Box<T> is a reusable shape that stores one value of type T.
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
```

### Generic API Response

```ts
interface ApiResponse<T> {
    data: T;
    status: number;
    timestamp: Date;
}

interface UserSummary {
    id: number;
    name: string;
}

const userResponse: ApiResponse<UserSummary> = {
    data: { id: 1, name: "John" },
    status: 200,
    timestamp: new Date()
};
```

---

## Generic Type Aliases

```ts
// A generic container type.
type Container<T> = {
    value: T;
};

// Nullable: either T or null.
type Nullable<T> = T | null;

// Result type: either success with data, or failure with error.
type Result<TData, TError> =
    | { success: true; data: TData }
    | { success: false; error: TError };

const maybeName: Nullable<string> = null;
const ok: Result<number, string> = { success: true, data: 42 };
```

---

## Generic Classes

```ts
class Stack<T> {
    // This array will only store T values.
    private items: T[] = [];

    push(item: T): void {
        this.items.push(item);
    }

    pop(): T | undefined {
        // pop() might return undefined if the stack is empty.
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
numberStack.pop();

const stringStack = new Stack<string>();
stringStack.push("hello");
stringStack.push("world");
stringStack.pop();
```

---

## Generic Constraints (`extends`)

Constraints prevent using types that don’t have the features you need.

### Constraint by “shape” (Must Have `length`)

```ts
// T must have a length: number property.
function logLength<T extends { length: number }>(item: T): void {
    console.log(item.length);
}

logLength("hello");       // string has length
logLength([1, 2, 3]);     // array has length
logLength({ length: 5 }); // object with length

// logLength(42);
// Error: number does not have a length property.
```

### Constraint by Interface

```ts
interface HasId {
    id: number;
}

function findById<T extends HasId>(items: T[], id: number): T | undefined {
    // We can safely access item.id because of the constraint.
    return items.find((item) => item.id === id);
}

interface User {
    id: number;
    name: string;
}

const users: User[] = [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" }
];

const user = findById(users, 1);
// user is User | undefined
```

---

## `keyof` Constraint (Safe Property Access)

This pattern prevents typos like asking for a key that doesn’t exist.

```ts
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    // K is guaranteed to be one of the real keys of obj.
    return obj[key];
}

const person = { name: "John", age: 25 };

const name = getProperty(person, "name");
// name is string

const age = getProperty(person, "age");
// age is number

// getProperty(person, "email");
// Error: "email" is not assignable to "name" | "age".
```

What TypeScript is doing:
- `keyof T` produces a union of the object’s keys.
- `K extends keyof T` means “K must be one of those keys”.
- Return type `T[K]` means “the property type at that key”.

---

## Default Type Parameters

Defaults make generics easier to use when you have a common case.

```ts
interface Container<T = string> {
    value: T;
}

const c1: Container = { value: "hello" };
// T defaults to string

const c2: Container<number> = { value: 42 };
// T is number

// Multiple defaults
// Avoid using any by default; unknown keeps safety.
type Response<TData = unknown, TError = Error> = {
    data?: TData;
    error?: TError;
};
```

---

## Generic Utility Types (Quick Reminder)

Many built-in utility types are generic:

```ts
interface User {
    id: number;
    name: string;
    email: string;
}

// Partial<T>: make all properties optional.
type PartialUser = Partial<User>;

// Pick<T, K>: keep only selected keys.
type UserPreview = Pick<User, "id" | "name">;

// Omit<T, K>: remove selected keys.
type UserWithoutEmail = Omit<User, "email">;

// Record<K, T>: create an object type with keys K and values T.
type UserMap = Record<string, User>;
```

---

## Conditional Types with Generics (Advanced, But Common)

### “If-Else” for Types

```ts
type IsString<T> = T extends string ? true : false;

type A = IsString<string>; // true
type B = IsString<number>; // false
```

### `infer` (Extract a Type From Another Type)

```ts
// Extract the array element type.
// If T is an array (something[]), infer the element type as E.
// Otherwise, return never.
type ElementType<T> = T extends (infer E)[] ? E : never;

type S = ElementType<string[]>; // string
type N = ElementType<number[]>; // number

type NotArray = ElementType<string>; // never
```

```ts
// Extract the return type of a function.
// We use unknown[] instead of any[] to keep safety.
type FnReturn<T> = T extends (...args: unknown[]) => infer R ? R : never;

type R1 = FnReturn<() => string>;            // string
type R2 = FnReturn<(x: number) => boolean>;  // boolean
```

---

## Patterns (Practical Generic Designs)

### Factory Pattern

```ts
interface Animal {
    name: string;
    speak(): void;
}

function createAnimal<T extends Animal>(
    constructor: new (name: string) => T,
    name: string
): T {
    // We return the specific subtype (Dog, Cat, etc.), not just Animal.
    return new constructor(name);
}

class Dog implements Animal {
    constructor(public name: string) {}

    speak(): void {
        console.log("Woof");
    }
}

const dog = createAnimal(Dog, "Buddy");
// dog is Dog
```

### Repository Pattern

```ts
interface Entity {
    id: number;
}

class Repository<T extends Entity> {
    private items: T[] = [];

    findById(id: number): T | undefined {
        return this.items.find((item) => item.id === id);
    }

    findAll(): T[] {
        // Return a copy so callers can't mutate internal state accidentally.
        return [...this.items];
    }

    save(item: T): void {
        const index = this.items.findIndex((i) => i.id === item.id);
        if (index >= 0) {
            this.items[index] = item;
            return;
        }
        this.items.push(item);
    }

    delete(id: number): boolean {
        const index = this.items.findIndex((i) => i.id === id);
        if (index < 0) {
            return false;
        }
        this.items.splice(index, 1);
        return true;
    }
}

interface UserEntity extends Entity {
    name: string;
    email: string;
}

const userRepo = new Repository<UserEntity>();
userRepo.save({ id: 1, name: "John", email: "user@example.com" });
```

---

## Best Practices

Do:
- Use generics when the output type depends on the input type.
- Prefer descriptive generic names (`TInput`, `TOutput`) when there are multiple types.
- Add constraints only when you need a property/method.

Avoid:
- Using generics when a normal type works (`string`, `number`, etc.).
- Falling back to `any` when `unknown` or a generic can preserve safety.

---

## Quick Reference

```ts
// Generic function
function fn<T>(arg: T): T {
    return arg;
}

// Multiple type params
function pair<T, U>(a: T, b: U): [T, U] {
    return [a, b];
}

// Constraint
function withLength<T extends { length: number }>(x: T): number {
    return x.length;
}

// keyof constraint
function get<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

// Default generic
interface Box<T = string> {
    value: T;
}
```
