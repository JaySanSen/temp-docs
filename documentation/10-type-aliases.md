# 10. Type Aliases in TypeScript

[<- Previous: Interfaces](./09-interfaces.md) | [Next: Enums ->](./11-enums.md)

**Quick Reference:** [Type Aliases Cheatsheet](../cheatsheets/type-aliases-cheatsheet.md)

---

## Overview

Type aliases create custom names for types. They're flexible and can represent primitives, unions, tuples, and complex types.

**Type Alias vs Interface:**
- Type aliases can represent ANY type (primitives, unions, tuples, functions)
- Interfaces can only represent object shapes
- Type aliases cannot be merged (interfaces can)
- Use type aliases for unions, tuples, mapped types
- Use interfaces for objects/classes when inheritance is needed

---

## Basic Type Alias

Create semantic names for primitive types to make code more readable and self-documenting:

```typescript
// Primitive alias
type ID = string;
type Age = number;
type IsActive = boolean;

// Usage
let userId: ID = "user_123";
let userAge: Age = 25;
let active: IsActive = true;
```

---

## Object Type Alias

```typescript
type User = {
    name: string;
    age: number;
    email: string;
};

const user: User = {
    name: "Sanjay",
    age: 25,
    email: "sanjay@example.com"
};
```

---

## Union Types

Union types allow a value to be one of several types. Use `|` to combine types. TypeScript will only allow operations valid for ALL types in the union:

Combine multiple types with `|`:

```typescript
type StringOrNumber = string | number;
type Status = "pending" | "approved" | "rejected";
type Result = Success | Error;

let value: StringOrNumber;
value = "hello";  // OK
value = 42;       // OK
// value = true;  // Error

let status: Status = "pending";
// status = "unknown";  // Error
```

### Discriminated Unions

A common pattern: use a shared property (discriminator) to narrow the type. TypeScript narrows the type automatically in switch/if blocks:

```typescript
type Success = {
    type: "success";
    data: string;
};

type Error = {
    type: "error";
    message: string;
};

type Result = Success | Error;

function handleResult(result: Result) {
    switch (result.type) {
        case "success":
            console.log(result.data);
            break;
        case "error":
            console.log(result.message);
            break;
    }
}
```

---

## Intersection Types

Intersection types combine multiple types into one using `&`. The resulting type has ALL properties from ALL types:

Combine multiple types with `&`:

```typescript
type Person = {
    name: string;
    age: number;
};

type Employee = {
    employeeId: number;
    department: string;
};

type EmployeePerson = Person & Employee;

const emp: EmployeePerson = {
    name: "Sanjay",
    age: 25,
    employeeId: 12345,
    department: "Engineering"
};
```

---

## Tuple Types

Tuples are fixed-length arrays where each position has a specific type. Unlike arrays, tuples know exactly what type is at each index:

Fixed-length arrays with specific types:

```typescript
type Point = [number, number];
type RGB = [number, number, number];
type NameAge = [string, number];

const point: Point = [10, 20];
const color: RGB = [255, 128, 0];
const person: NameAge = ["Sanjay", 25];

// Named tuples
type Coordinate = [x: number, y: number, z: number];
const coord: Coordinate = [1, 2, 3];

// Optional elements
type OptionalTuple = [string, number?];
const t1: OptionalTuple = ["hello"];
const t2: OptionalTuple = ["hello", 42];

// Rest elements
type StringAndNumbers = [string, ...number[]];
const sn: StringAndNumbers = ["values", 1, 2, 3, 4, 5];
```

---

## Function Types

```typescript
type MathOperation = (a: number, b: number) => number;

const add: MathOperation = (a, b) => a + b;
const multiply: MathOperation = (a, b) => a * b;

// Void function
type Logger = (message: string) => void;

// With generics
type Transformer<T> = (input: T) => T;
const double: Transformer<number> = (n) => n * 2;
```

---

## Literal Types

Exact value types:

```typescript
type Direction = "north" | "south" | "east" | "west";
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;
type Answer = true | false;

let direction: Direction = "north";
// direction = "up";  // Error

let roll: DiceRoll = 4;
// roll = 7;  // Error
```

---

## Template Literal Types

```typescript
type HTTPMethod = "GET" | "POST" | "PUT" | "DELETE";
type Endpoint = "/users" | "/posts" | "/comments";

type Route = `${HTTPMethod} ${Endpoint}`;
// "GET /users" | "GET /posts" | "GET /comments" | 
// "POST /users" | "POST /posts" | ...

const route: Route = "GET /users";  // OK
// const bad: Route = "PATCH /users";  // Error

// Dynamic string patterns
type EventName = `on${Capitalize<string>}`;
const event: EventName = "onClick";  // OK
```

---

## Generic Type Aliases

Generic type aliases work with type parameters, allowing you to create reusable type templates:

```typescript
type Container<T> = {
    value: T;
};

type Pair<T, U> = {
    first: T;
    second: U;
};

type Nullable<T> = T | null;

// Usage
const numContainer: Container<number> = { value: 42 };
const pair: Pair<string, number> = { first: "age", second: 25 };
const maybeString: Nullable<string> = null;
```

---

## Utility Type Aliases

TypeScript provides built-in utility types that transform existing types. These are incredibly useful for deriving new types without repeating yourself:

### Partial - All Optional

```typescript
type User = {
    name: string;
    age: number;
    email: string;
};

type PartialUser = Partial<User>;
// { name?: string; age?: number; email?: string; }

const update: PartialUser = { name: "Sanjay" };
```

### Required - All Required

```typescript
type Config = {
    host?: string;
    port?: number;
};

type RequiredConfig = Required<Config>;
// { host: string; port: number; }
```

### Pick - Select Properties

```typescript
type User = {
    id: number;
    name: string;
    email: string;
    password: string;
};

type PublicUser = Pick<User, "id" | "name">;
// { id: number; name: string; }
```

### Omit - Exclude Properties

```typescript
type User = {
    id: number;
    name: string;
    password: string;
};

type SafeUser = Omit<User, "password">;
// { id: number; name: string; }
```

### Record - Key-Value Mapping

```typescript
type UserRole = "admin" | "user" | "guest";
type Permissions = Record<UserRole, string[]>;

const permissions: Permissions = {
    admin: ["read", "write", "delete"],
    user: ["read", "write"],
    guest: ["read"]
};
```

### Readonly - All Readonly

```typescript
type User = {
    name: string;
    age: number;
};

type ReadonlyUser = Readonly<User>;
// { readonly name: string; readonly age: number; }

const user: ReadonlyUser = { name: "Sanjay", age: 25 };
// user.name = "John";  // Error
```

---

## Conditional Types

Conditional types choose between types based on a condition. Think of them as `if-else` for types:

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;  // true
type B = IsString<number>;  // false

// Extract non-null
type NonNullable<T> = T extends null | undefined ? never : T;
type C = NonNullable<string | null>;  // string

// Infer return type
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
type D = ReturnType<() => string>;  // string
```

---

## Mapped Types

Mapped types iterate over keys of a type to transform it. They're like `map()` for types:

```typescript
type User = {
    name: string;
    age: number;
};

// Make all optional
type Optional<T> = {
    [K in keyof T]?: T[K];
};

// Make all readonly
type Immutable<T> = {
    readonly [K in keyof T]: T[K];
};

// Custom mapping
type Getters<T> = {
    [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type UserGetters = Getters<User>;
// { getName: () => string; getAge: () => number; }
```

---

## Recursive Types

Types that reference themselves. Useful for nested data structures like trees, JSON, or linked lists:

```typescript
type JSONValue = 
    | string 
    | number 
    | boolean 
    | null 
    | JSONValue[] 
    | { [key: string]: JSONValue };

const data: JSONValue = {
    name: "Sanjay",
    age: 25,
    hobbies: ["coding", "reading"],
    address: {
        city: "Delhi"
    }
};

// Tree structure
type TreeNode<T> = {
    value: T;
    children?: TreeNode<T>[];
};

const tree: TreeNode<string> = {
    value: "root",
    children: [
        { value: "child1" },
        { value: "child2", children: [{ value: "grandchild" }] }
    ]
};
```

---

## Type Alias vs Interface

| Feature | Type Alias | Interface |
|---------|------------|-----------|
| Object types | Yes | Yes |
| Primitives | Yes | No |
| Union types | Yes | No |
| Intersection | `&` | `extends` |
| Tuples | Yes | No |
| Declaration merging | No | Yes |
| Computed properties | Yes | No |

### Best Practice

```typescript
// Use type for:
type ID = string;                    // Primitives
type Status = "on" | "off";          // Unions
type Point = [number, number];       // Tuples
type Callback = () => void;          // Functions

// Use interface for:
interface User { name: string; }     // Object shapes
interface Service extends Base { }  // Extension
class MyClass implements IService { } // Class contracts
```

---

## Quick Reference

```typescript
// Basic alias
type Name = existing_type;

// Union
type A = B | C | D;

// Intersection
type A = B & C;

// Tuple
type Point = [number, number];

// Function
type Fn = (arg: T) => R;

// Generic
type Box<T> = { value: T };

// Conditional
type IsX<T> = T extends X ? Y : Z;

// Mapped
type Opt<T> = { [K in keyof T]?: T[K] };

// Template literal
type Event = `on${string}`;
```

---

[<- Previous: Interfaces](./09-interfaces.md) | [Next: Enums ->](./11-enums.md)
