# 12. Generics in TypeScript

[<- Previous: Enums](./11-enums.md) | [Next: OOP & Classes ->](./13-oop.md)

**Quick Reference:** [Generics Cheatsheet](../cheatsheets/generics-cheatsheet.md)

---

## What Are Generics?

Generics let you write code that works with **any type** while still keeping type safety. Think of a generic as a **placeholder for a type** that gets filled in when you use the code.

**In Plain Words:**
Imagine a shipping box. The box itself doesn't care what's inside - it could hold books, clothes, or electronics. But once you put books in, you know you'll get books out. Generics work the same way: you define a "box" (function, class, etc.) that can hold any type, and TypeScript remembers what type you put in.

**Visual Representation:**

```
Without Generics (using 'any'):
┌─────────────────┐     ┌───────────────┐     ┌───────────────┐
│  Input: string │ ─▶ │  function(any) │ ─▶ │  Output: any  │
└─────────────────┘     └───────────────┘     └───────────────┘
                                                  Type info LOST!

With Generics:
┌─────────────────┐     ┌───────────────┐     ┌───────────────┐
│  Input: string │ ─▶ │  function<T>   │ ─▶ │ Output: string│
└─────────────────┘     │  T = string   │     └───────────────┘
                       └───────────────┘      Type PRESERVED!

┌─────────────────┐     ┌───────────────┐     ┌───────────────┐
│  Input: number │ ─▶ │  function<T>   │ ─▶ │ Output: number│
└─────────────────┘     │  T = number   │     └───────────────┘
                       └───────────────┘      Type PRESERVED!
```

**Why Generics?**
- Write once, use with any type
- Preserve type information (unlike `any`)
- Catch errors at compile time, not runtime
- IDE autocomplete works correctly

**Common Generic Names:**

| Letter | Meaning | When to Use |
|--------|---------|-------------|
| `T` | Type | General purpose, most common |
| `U`, `V` | Type 2, Type 3 | Additional types in same function |
| `K` | Key | Object keys |
| `V` | Value | Object values |
| `E` | Element | Array/collection elements |
| `R` | Return | Return types |

---

## The Problem Generics Solve

Without generics, you have two bad choices:

**Option 1: Use `any` (loses type safety)**
```typescript
function identityAny(value: any): any {
    return value;
}

const result = identityAny("hello");
console.log(result);  // Output: "hello"

// Problem: TypeScript thinks result is "any"
// No autocomplete, no error checking!
result.toUpperCase();          // Works, but no autocomplete
result.nonExistentMethod();    // No error! (but will crash at runtime)
```

**Option 2: Write separate functions for each type (code duplication)**
```typescript
function returnString(value: string): string { return value; }
function returnNumber(value: number): number { return value; }
function returnBoolean(value: boolean): boolean { return value; }
// This is repetitive and doesn't scale!
```

**The Solution: Generics**
```typescript
function identity<T>(value: T): T {
    return value;
}

const str = identity("hello");
console.log(str);              // Output: "hello"
console.log(str.toUpperCase()); // Output: "HELLO" ✓ TypeScript knows it's a string!

const num = identity(42);
console.log(num);              // Output: 42
console.log(num.toFixed(2));   // Output: "42.00" ✓ TypeScript knows it's a number!

// These would cause compile errors (caught before runtime!):
// str.toFixed();      // Error! toFixed doesn't exist on string
// num.toUpperCase();  // Error! toUpperCase doesn't exist on number
```

**What's happening step by step:**
1. `<T>` declares a type parameter (a placeholder)
2. When you call `identity("hello")`, TypeScript sees `T = string`
3. The function signature becomes `(value: string): string`
4. TypeScript remembers this and gives you proper type checking

---

## Generic Functions

Generic functions use type parameters in angle brackets `<T>`. TypeScript can often infer the type, or you can specify it explicitly:

**General Syntax:**

```typescript
// Function declaration with generic
function functionName<T>(param: T): T {
    return param;
}

// Multiple type parameters
function functionName<T, U>(a: T, b: U): [T, U] {
    return [a, b];
}

// Arrow function with generic
const functionName = <T>(param: T): T => param;

// Calling generic functions
functionName<string>("hello");  // Explicit type
functionName("hello");          // Type inferred
```

### Basic Syntax Explained

```typescript
//        Type parameter declaration
//               ↓
function identity<T>(value: T): T {
    //                   ↑       ↑
    //            Parameter   Return type
    //            uses T      uses T
    return value;
}

// TypeScript infers T from the argument
const str = identity("hello");  // T inferred as string
const num = identity(42);       // T inferred as number
const bool = identity(true);    // T inferred as boolean

console.log(str);   // Output: "hello"
console.log(num);   // Output: 42
console.log(bool);  // Output: true

// You can also explicitly specify T
const explicit = identity<string>("explicit");
console.log(explicit);  // Output: "explicit"
```

### Multiple Type Parameters

When you need more than one type:

```typescript
function pair<T, U>(first: T, second: U): [T, U] {
    return [first, second];
}

// T = string, U = number
const result1 = pair("age", 25);
console.log(result1);           // Output: ["age", 25]
console.log(result1[0].toUpperCase());  // Output: "AGE" (TypeScript knows index 0 is string)
console.log(result1[1].toFixed(1));     // Output: "25.0" (TypeScript knows index 1 is number)

// T = number, U = boolean
const result2 = pair(1, true);
console.log(result2);  // Output: [1, true]
```

### Transforming Arrays with Generics

```typescript
function mapArray<T, U>(arr: T[], transform: (item: T) => U): U[] {
    return arr.map(transform);
}

// T = string, U = number (get lengths)
const lengths = mapArray(["hello", "world", "hi"], str => str.length);
console.log(lengths);  // Output: [5, 5, 2]

// T = number, U = string (convert to strings)
const strings = mapArray([1, 2, 3], num => `Number: ${num}`);
console.log(strings);  // Output: ["Number: 1", "Number: 2", "Number: 3"]
```

### Arrow Function Generics

Arrow functions with generics need the type parameter before the parentheses:

```typescript
// Regular arrow function with generic
const identity = <T>(value: T): T => value;

// In .tsx files (React), add a comma to avoid JSX confusion
const identityTSX = <T,>(value: T): T => value;

// Example with array
const getFirst = <T>(arr: T[]): T | undefined => arr[0];

console.log(getFirst([1, 2, 3]));      // Output: 1
console.log(getFirst(["a", "b"]));     // Output: "a"
console.log(getFirst([]));             // Output: undefined
```

---

## Generic Interfaces

Interfaces can have type parameters too. When you use the interface, you specify the concrete type:

**General Syntax:**

```typescript
// Generic interface
interface InterfaceName<T> {
    property: T;
    method(): T;
}

// Using the interface (must specify type)
const obj: InterfaceName<string> = {
    property: "value",
    method() { return this.property; }
};

// Interface with multiple type parameters
interface Pair<K, V> {
    key: K;
    value: V;
}
```

### Basic Generic Interface

```typescript
interface Box<T> {
    value: T;
    getValue(): T;
}

// Box that holds strings
const stringBox: Box<string> = {
    value: "hello",
    getValue() {
        return this.value;
    }
};
console.log(stringBox.getValue());  // Output: "hello"

// Box that holds numbers
const numberBox: Box<number> = {
    value: 42,
    getValue() {
        return this.value;
    }
};
console.log(numberBox.getValue());  // Output: 42
```

### Practical Example: API Response Interface

```typescript
// Generic API response - works with any data type
interface ApiResponse<T> {
    data: T;
    status: number;
    message: string;
}

interface User {
    id: number;
    name: string;
}

interface Product {
    id: number;
    title: string;
    price: number;
}

// Response containing a User
const userResponse: ApiResponse<User> = {
    data: { id: 1, name: "user1" },
    status: 200,
    message: "Success"
};
console.log(userResponse.data.name);  // Output: "user1"

// Response containing a Product
const productResponse: ApiResponse<Product> = {
    data: { id: 101, title: "Laptop", price: 999 },
    status: 200,
    message: "Success"
};
console.log(productResponse.data.price);  // Output: 999

// Response containing an array
const usersResponse: ApiResponse<User[]> = {
    data: [
        { id: 1, name: "user1" },
        { id: 2, name: "user2" }
    ],
    status: 200,
    message: "Success"
};
console.log(usersResponse.data.length);  // Output: 2
```

---

## Generic Type Aliases

Type aliases can also be generic:
**General Syntax:**

```typescript
// Generic type alias
type TypeName<T> = {
    value: T;
};

// Generic union type
type Result<T, E> = T | E;

// Generic with conditional
type Nullable<T> = T | null;
```

**Examples:**
```typescript
// Simple container type
type Container<T> = {
    value: T;
};

const numContainer: Container<number> = { value: 42 };
const strContainer: Container<string> = { value: "hello" };

console.log(numContainer.value);  // Output: 42
console.log(strContainer.value);  // Output: "hello"
```

### Nullable Type

```typescript
// T or null
type Nullable<T> = T | null;

let maybeNumber: Nullable<number> = 42;
console.log(maybeNumber);  // Output: 42

maybeNumber = null;
console.log(maybeNumber);  // Output: null
```

### Result Type (Success or Error)

```typescript
type Result<T, E> = 
    | { success: true; data: T }
    | { success: false; error: E };

function divide(a: number, b: number): Result<number, string> {
    if (b === 0) {
        return { success: false, error: "Cannot divide by zero" };
    }
    return { success: true, data: a / b };
}

const result1 = divide(10, 2);
if (result1.success) {
    console.log(result1.data);  // Output: 5
}

const result2 = divide(10, 0);
if (!result2.success) {
    console.log(result2.error);  // Output: "Cannot divide by zero"
}
```

---

## Generic Classes

Classes can have type parameters that apply to all properties and methods:

**General Syntax:**

```typescript
class ClassName<T> {
    private data: T;
    
    constructor(value: T) {
        this.data = value;
    }
    
    getValue(): T {
        return this.data;
    }
}

// Creating instances
const instance = new ClassName<string>("hello");
const inferred = new ClassName(42);  // Type inferred as number
```

### Stack Data Structure Example

```typescript
class Stack<T> {
    private items: T[] = [];
    
    // Add item to top of stack
    push(item: T): void {
        this.items.push(item);
    }
    
    // Remove and return top item
    pop(): T | undefined {
        return this.items.pop();
    }
    
    // View top item without removing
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

// Stack of numbers
const numberStack = new Stack<number>();
numberStack.push(1);
numberStack.push(2);
numberStack.push(3);
console.log(numberStack.peek());  // Output: 3 (view top)
console.log(numberStack.pop());   // Output: 3 (remove top)
console.log(numberStack.pop());   // Output: 2
console.log(numberStack.size());  // Output: 1

// Stack of strings
const stringStack = new Stack<string>();
stringStack.push("first");
stringStack.push("second");
console.log(stringStack.pop());  // Output: "second"
console.log(stringStack.pop());  // Output: "first"
console.log(stringStack.isEmpty());  // Output: true
```
```

---

## Generic Constraints

Sometimes you need to limit what types can be used with a generic. Constraints use the `extends` keyword.

**Visual: How Constraints Work:**

```
    Without Constraint:
    function fn<T>(x: T) { ... }
    
    T can be ANYTHING:
    ✓ string, number, boolean, object, array, null...
    
    With Constraint:
    function fn<T extends { length: number }>(x: T) { ... }
    
    T must have a 'length' property:
    ✓ string (has length)
    ✓ array (has length)
    ✓ { length: 10 } (has length)
    ✗ number (no length property)
    ✗ boolean (no length property)
```

### Why Constraints?

```typescript
// Problem: This doesn't work!
function getLength<T>(item: T): number {
    return item.length;  // Error! T might not have .length
}

// Solution: Constrain T to types that HAVE .length
function getLength<T extends { length: number }>(item: T): number {
    return item.length;  // Now TypeScript knows T has .length
}

console.log(getLength("hello"));       // Output: 5 (strings have length)
console.log(getLength([1, 2, 3]));     // Output: 3 (arrays have length)
console.log(getLength({ length: 10 })); // Output: 10 (object with length)

// These would cause errors:
// getLength(42);    // Error! number doesn't have .length
// getLength(true);  // Error! boolean doesn't have .length
```

### Constraining to an Interface

```typescript
interface HasId {
    id: number;
}

// T must have an id property
function findById<T extends HasId>(items: T[], targetId: number): T | undefined {
    return items.find(item => item.id === targetId);
}

// Works with any object that has id
const users = [
    { id: 1, name: "user1", email: "user1@test.com" },
    { id: 2, name: "user2", email: "user2@test.com" }
];

const found = findById(users, 2);
console.log(found);  // Output: { id: 2, name: "user2", email: "user2@test.com" }

// TypeScript preserves the full type
if (found) {
    console.log(found.name);   // Output: "user2" - TypeScript knows it has name
    console.log(found.email);  // Output: "user2@test.com" - TypeScript knows it has email
}
```

### The keyof Constraint Explained

`keyof T` gives you a union of all keys in type T:

```typescript
// K must be a key that exists on T
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

const person = { 
    name: "user1", 
    age: 25, 
    city: "Boston" 
};

// TypeScript knows the return type based on the key!
const name = getProperty(person, "name");  // type: string
const age = getProperty(person, "age");    // type: number
const city = getProperty(person, "city");  // type: string

console.log(name);  // Output: "user1"
console.log(age);   // Output: 25
console.log(city);  // Output: "Boston"

// This would cause an error:
// getProperty(person, "email");  // Error! "email" is not a key of person
```

**How keyof Works:**
```typescript
type PersonKeys = keyof typeof person;
// PersonKeys = "name" | "age" | "city"

// So K extends keyof T means:
// K can only be "name" | "age" | "city"
```

---

## Default Type Parameters

Generics can have default values, just like function parameters:

**Visual: How Defaults Work:**

```
    interface Container<T = string> { value: T; }
    
    Container         → T = string (uses default)
    Container<number> → T = number (overrides default)
```

**Examples:**

```typescript
// T defaults to string if not specified
interface Container<T = string> {
    value: T;
}

// Using the default (T = string)
const strContainer: Container = { value: "hello" };
console.log(strContainer.value);  // Output: "hello"

// Overriding the default (T = number)
const numContainer: Container<number> = { value: 42 };
console.log(numContainer.value);  // Output: 42

// Multiple defaults
interface Response<TData = any, TError = Error> {
    data?: TData;
    error?: TError;
}

// Use all defaults
const response1: Response = { data: "anything" };

// Override first, use default for second
const response2: Response<number> = { data: 42 };

// Override both
const response3: Response<string, { code: number }> = {
    error: { code: 404 }
};
```

---

## Generic Utility Types Preview

TypeScript provides built-in utility types that use generics. Here's a quick preview (see [Utility Types](./21-utility-types.md) for full details):

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

// Partial<T> - all properties become optional
type PartialUser = Partial<User>;
// Result: { id?: number; name?: string; email?: string; }

const update: PartialUser = { name: "newName" };  // Only update name
console.log(update);  // Output: { name: "newName" }

// Required<T> - all properties become required
type RequiredUser = Required<PartialUser>;
// All optional ? removed

// Readonly<T> - all properties become readonly
type ReadonlyUser = Readonly<User>;
const user: ReadonlyUser = { id: 1, name: "user1", email: "a@b.com" };
// user.name = "other";  // Error! Cannot assign to readonly property

// Pick<T, K> - select specific properties
type UserPreview = Pick<User, "id" | "name">;
// Result: { id: number; name: string; }

const preview: UserPreview = { id: 1, name: "user1" };
console.log(preview);  // Output: { id: 1, name: "user1" }

// Omit<T, K> - exclude specific properties
type UserWithoutEmail = Omit<User, "email">;
// Result: { id: number; name: string; }

// Record<K, T> - create object type with keys K and values T
type UserMap = Record<string, User>;
// Result: { [key: string]: User }

const users: UserMap = {
    "u1": { id: 1, name: "user1", email: "a@b.com" },
    "u2": { id: 2, name: "user2", email: "c@d.com" }
};
console.log(users["u1"].name);  // Output: "user1"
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

Conditional types select between types based on a condition (like if-else for types):

**Visual: Conditional Type Flow:**

```
    type IsString<T> = T extends string ? true : false
    
    ┌──────────────┐
    │  T = string  │  ──▶  T extends string?  ──▶  YES  ──▶  true
    └──────────────┘
    
    ┌──────────────┐
    │  T = number  │  ──▶  T extends string?  ──▶  NO   ──▶  false
    └──────────────┘
```

**Examples:**

```typescript
// Syntax: T extends U ? TrueType : FalseType

// Is T a string?
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;   // true
type B = IsString<"hello">;  // true (literal is a string)
type C = IsString<number>;   // false
type D = IsString<boolean>;  // false

// Extract array element type using 'infer'
type ElementType<T> = T extends (infer E)[] ? E : never;

type E1 = ElementType<string[]>;   // string
type E2 = ElementType<number[]>;   // number
type E3 = ElementType<boolean>;    // never (not an array)

// Extract function return type
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type R1 = MyReturnType<() => string>;           // string
type R2 = MyReturnType<() => number>;           // number
type R3 = MyReturnType<(x: number) => boolean>; // boolean
```

**The `infer` Keyword:**

`infer` declares a type variable within the condition, letting you extract parts of a type:

```typescript
// Extract first parameter type
type FirstParam<T> = T extends (first: infer F, ...rest: any[]) => any 
    ? F 
    : never;

type P1 = FirstParam<(name: string, age: number) => void>;  // string
type P2 = FirstParam<(id: number) => void>;                  // number
```

---

## Generic Patterns

### Factory Pattern

Create instances of classes using a generic factory:

```typescript
interface Animal {
    name: string;
    speak(): void;
}

// Factory function that creates instances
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

class Cat implements Animal {
    constructor(public name: string) {}
    speak() { console.log("Meow!"); }
}

const dog = createAnimal(Dog, "Buddy");
dog.speak();  // Output: Woof!

const cat = createAnimal(Cat, "Whiskers");
cat.speak();  // Output: Meow!
```

### Repository Pattern

Generic data access layer:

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
userRepo.save({ id: 1, name: "user1", email: "user1@test.com" });
userRepo.save({ id: 2, name: "user2", email: "user2@test.com" });

console.log(userRepo.findById(1));  // Output: { id: 1, name: "user1", email: "user1@test.com" }
console.log(userRepo.findAll().length);  // Output: 2

userRepo.delete(1);
console.log(userRepo.findAll().length);  // Output: 1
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

const result = transform("hello", s => s.length);
console.log(result);  // Output: 5

// Use constraints when you need specific properties
function merge<T extends object>(target: T, source: Partial<T>): T {
    return { ...target, ...source };
}

const merged = merge({ a: 1, b: 2 }, { b: 3 });
console.log(merged);  // Output: { a: 1, b: 3 }

// Use generics to maintain type relationships
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}
```

### Don't

```typescript
// DON'T use generics when not needed
// Bad: Generic adds no value
function badGeneric<T>(value: T): T {
    return value;  // Just use the value type directly
}

// DON'T over-constrain
// Bad: If T must be string, just use string
function tooConstrained<T extends string>(value: T): T {
    return value;  // Just use: (value: string): string
}

// DON'T use 'any' when you mean generic
// Bad:
function processAny(items: any[]): any { ... }
// Good:
function processGeneric<T>(items: T[]): T[] { ... }
```

---

## Quick Reference

**Generic Declarations:**

```typescript
// Generic function
function fn<T>(arg: T): T { return arg; }

// Generic arrow function
const fn = <T>(arg: T): T => arg;

// Generic interface
interface Box<T> { value: T; }

// Generic class
class Stack<T> { items: T[] = []; }

// Generic type alias
type Container<T> = { value: T };
```

**Constraints and Defaults:**

```typescript
// Constraint (T must have length property)
function fn<T extends { length: number }>(arg: T): number {
    return arg.length;
}

// Multiple type params
function fn<T, U>(a: T, b: U): [T, U] {
    return [a, b];
}

// Default type
interface Box<T = string> { value: T; }

// keyof constraint (K must be a key of T)
function get<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}
```

**Common Patterns:**

| Pattern | Syntax | Use Case |
|---------|--------|----------|
| Identity | `<T>(x: T): T` | Return same type as input |
| Pair | `<T, U>(a: T, b: U): [T, U]` | Combine two different types |
| Constrained | `<T extends Base>` | Limit to subtypes |
| Key access | `<T, K extends keyof T>` | Type-safe property access |
| Default | `<T = string>` | Provide fallback type |

---

[<- Previous: Enums](./11-enums.md) | [Next: OOP & Classes ->](./13-oop.md)
