# Type Aliases Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Type Aliases](../documentation/10-type-aliases.md)

Quick reference for TypeScript type aliases with detailed explanations for complex types.

---

## What Problem Type Aliases Solve

Type aliases let you:
- Name complex types for reuse (avoid repeating long type definitions)
- Create union types (a value can be one of several types)
- Define exact shapes for objects and function signatures
- Make code self-documenting (ID is clearer than string)

They catch type errors at compile time rather than runtime.

---

## Basic Type Aliases

Create semantic names for types.

```typescript
type ID = string;
type Age = number;
type IsActive = boolean;

let userId: ID = "user_123";
let userAge: Age = 25;
let active: IsActive = true;
```

---

## Object Type Aliases

```typescript
type User = {
    name: string;
    age: number;
    email: string;
};

const user: User = {
    name: "John",
    age: 25,
    email: "user@example.com"
};
```

---

## Union Types

Value can be one of several types. Use `|` to combine.

```typescript
type StringOrNumber = string | number;
type Status = "pending" | "approved" | "rejected";

let value: StringOrNumber;
value = "hello";                        // OK
value = 42;                             // OK
// value = true;                        // Error

let status: Status = "pending";         // OK
// status = "unknown";                  // Error
```

### Discriminated Unions

Use shared property (discriminator) to narrow type.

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
    // TypeScript narrows type based on discriminator
    switch (result.type) {
        case "success":
            console.log(result.data);    // TypeScript knows: result is Success
            break;
        case "error":
            console.log(result.message); // TypeScript knows: result is Error
            break;
    }
}
```

---

## Intersection Types

Combine multiple types with `&`. Result has ALL properties from ALL types.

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

// Must have ALL properties from both types
const emp: EmployeePerson = {
    name: "John",
    age: 25,
    employeeId: 12345,
    department: "Engineering"
};
```

---

## Tuple Types

Fixed-length arrays with specific types at each position.

```typescript
type Point = [number, number];
type RGB = [number, number, number];
type NameAge = [string, number];

const point: Point = [10, 20];
const color: RGB = [255, 128, 0];
const person: NameAge = ["John", 25];

// Named tuples (better readability)
type Coordinate = [x: number, y: number, z: number];
const coord: Coordinate = [1, 2, 3];

// Optional elements
type OptionalTuple = [string, number?];
const t1: OptionalTuple = ["message"];
const t2: OptionalTuple = ["message", 42];

// Rest elements
type StringAndNumbers = [string, ...number[]];
const sn: StringAndNumbers = ["data", 1, 2, 3, 4, 5];
```

---

## Function Types

```typescript
type MathOperation = (a: number, b: number) => number;

const add: MathOperation = (a, b) => a + b;
const multiply: MathOperation = (a, b) => a * b;

// Void function
type Logger = (message: string) => void;
const log: Logger = (msg) => console.log(msg);

// With generics
type Transformer<T> = (input: T) => T;
const double: Transformer<number> = (n) => n * 2;
const upper: Transformer<string> = (s) => s.toUpperCase();
```

---

## Literal Types

Exact value types (not just the type, but the specific value).

```typescript
type Direction = "north" | "south" | "east" | "west";
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;
type Answer = true | false;

let direction: Direction = "north";     // OK
// direction = "up";                    // Error: not in union

let roll: DiceRoll = 4;                 // OK
// roll = 7;                            // Error: not in union
```

---

## Template Literal Types

Combine string literal types dynamically.

```typescript
type HTTPMethod = "GET" | "POST" | "PUT" | "DELETE";
type Endpoint = "/users" | "/posts" | "/comments";

// Creates all combinations
type Route = `${HTTPMethod} ${Endpoint}`;
// Result: "GET /users" | "GET /posts" | "GET /comments" | 
//         "POST /users" | "POST /posts" | ...
//         (12 total combinations: 4 methods × 3 endpoints)

const route: Route = "GET /users";      // OK
// const bad: Route = "PATCH /users";   // Error

// With string manipulation
type EventName = `on${Capitalize<string>}`;
const event1: EventName = "onClick";    // OK
const event2: EventName = "onSubmit";   // OK
// const bad: EventName = "click";      // Error: doesn't start with "on"
```

---

## Generic Type Aliases

Reusable type templates with type parameters.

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
const strContainer: Container<string> = { value: "hello" };

const pair: Pair<string, number> = { first: "age", second: 25 };

const maybeString: Nullable<string> = null;
const definiteString: Nullable<string> = "hello";
```

---

## Built-in Utility Types

### Partial - Make All Properties Optional

**Definition:**
```typescript
type Partial<T> = { [P in keyof T]?: T[P] };
```

**Step-by-Step:**
```typescript
interface User {
    name: string;
    age: number;
    email: string;
}

type PartialUser = Partial<User>;

// Step 1: keyof User = "name" | "age" | "email"

// Step 2: [P in "name" | "age" | "email"] iterates over each key

// Step 3: For each key P, create property P?: User[P]
//   name?: User["name"]   →  name?: string
//   age?: User["age"]     →  age?: number
//   email?: User["email"] →  email?: string

// Final result:
type PartialUser = {
    name?: string;
    age?: number;
    email?: string;
};

// Usage
const update: PartialUser = { name: "John" }; // Only name, others optional
```

---

### Required - Make All Properties Required

**Definition:**
```typescript
type Required<T> = { [P in keyof T]-?: T[P] };
```

**Explanation:**
- `-?` removes the optional modifier
- Opposite of Partial

```typescript
interface Config {
    host?: string;
    port?: number;
    debug?: boolean;
}

type RequiredConfig = Required<Config>;

// Step 1: keyof Config = "host" | "port" | "debug"

// Step 2: [P in keyof Config]-?: Config[P]
// The -? removes the optional modifier

// Final result:
type RequiredConfig = {
    host: string;     // No longer optional
    port: number;     // No longer optional
    debug: boolean;   // No longer optional
};
```

---

### Pick - Select Specific Properties

**Definition:**
```typescript
type Pick<T, K extends keyof T> = { [P in K]: T[P] };
```

**Step-by-Step:**
```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
    createdAt: Date;
}

type PublicUser = Pick<User, "id" | "name">;

// Step 1: K = "id" | "name" (the keys we want to pick)

// Step 2: [P in "id" | "name"]: User[P]
// Only iterates over selected keys

// Step 3: For each picked key:
//   id: User["id"]     →  id: number
//   name: User["name"] →  name: string

// Final result:
type PublicUser = {
    id: number;
    name: string;
};
// email, password, createdAt are excluded
```

---

### Omit - Exclude Specific Properties

**Definition:**
```typescript
type Omit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>>;
```

**Step-by-Step:**
```typescript
interface User {
    id: number;
    name: string;
    password: string;
}

type SafeUser = Omit<User, "password">;

// Step 1: Exclude<keyof User, "password">
//   keyof User = "id" | "name" | "password"
//   Exclude removes "password"
//   Result: "id" | "name"

// Step 2: Pick<User, "id" | "name">
//   Pick only "id" and "name" properties

// Final result:
type SafeUser = {
    id: number;
    name: string;
};
// password is excluded
```

---

### Record - Create Object Type with Specific Keys

**Definition:**
```typescript
type Record<K extends keyof any, T> = { [P in K]: T };
```

**Step-by-Step:**
```typescript
type UserRole = "admin" | "user" | "guest";
type Permissions = Record<UserRole, string[]>;

// Step 1: [P in UserRole]: string[]
// Creates property for each value in UserRole union

// Step 2: For each role:
//   admin: string[]
//   user: string[]
//   guest: string[]

// Final result:
type Permissions = {
    admin: string[];
    user: string[];
    guest: string[];
};

// Usage (must have ALL keys)
const permissions: Permissions = {
    admin: ["read", "write", "delete"],
    user: ["read", "write"],
    guest: ["read"]
};
```

---

### Readonly - Make All Properties Readonly

**Definition:**
```typescript
type Readonly<T> = { readonly [P in keyof T]: T[P] };
```

**Explanation:**
```typescript
interface User {
    name: string;
    age: number;
}

type ImmutableUser = Readonly<User>;

// Step 1: keyof User = "name" | "age"

// Step 2: readonly [P in keyof User]: User[P]
// Adds readonly modifier to each property

// Final result:
type ImmutableUser = {
    readonly name: string;
    readonly age: number;
};

// Usage
const user: ImmutableUser = { name: "John", age: 25 };
// user.name = "Jane";  // Error: Cannot assign to 'name' because it is read-only
```

---

## Advanced Mapped Types

### Custom Mapped Type - Make Properties Optional

```typescript
type Optional<T> = { [K in keyof T]?: T[K] };

interface Person {
    name: string;
    age: number;
}

type OptPerson = Optional<Person>;

// Step 1: keyof Person = "name" | "age"

// Step 2: [K in "name" | "age"] means iterate over each key

// Step 3: For K = "name":
//   name?: Person["name"]  →  name?: string

// Step 4: For K = "age":
//   age?: Person["age"]    →  age?: number

// Final result:
type OptPerson = {
    name?: string;
    age?: number;
};
```

---

### Custom Mapped Type - Make Properties Readonly

```typescript
type Immutable<T> = { readonly [K in keyof T]: T[K] };

interface Point {
    x: number;
    y: number;
}

type ReadonlyPoint = Immutable<Point>;

// Step 1: keyof Point = "x" | "y"

// Step 2: readonly [K in "x" | "y"]: Point[K]

// Step 3: For each key:
//   readonly x: Point["x"] →  readonly x: number
//   readonly y: Point["y"] →  readonly y: number

// Final result:
type ReadonlyPoint = {
    readonly x: number;
    readonly y: number;
};
```

---

### Custom Mapped Type - Nullable Properties

```typescript
type Nullable<T> = { [K in keyof T]: T[K] | null };

interface User {
    name: string;
    age: number;
}

type NullableUser = Nullable<User>;

// Step 1: keyof User = "name" | "age"

// Step 2: [K in keyof User]: User[K] | null

// Step 3: For each property, add | null:
//   name: User["name"] | null  →  name: string | null
//   age: User["age"] | null    →  age: number | null

// Final result:
type NullableUser = {
    name: string | null;
    age: number | null;
};
```

---

### Advanced Mapped Type - Getters

```typescript
type Getters<T> = {
    [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface User {
    name: string;
    age: number;
}

type UserGetters = Getters<User>;

// Step 1: keyof User = "name" | "age"

// Step 2: [K in keyof User as `get${Capitalize<string & K>}`]
// Remaps key names using template literal

// Step 3: For K = "name":
//   New key: `get${Capitalize<"name">}` = "getName"
//   Type: () => User["name"] = () => string

// Step 4: For K = "age":
//   New key: `get${Capitalize<"age">}` = "getAge"
//   Type: () => User["age"] = () => number

// Final result:
type UserGetters = {
    getName: () => string;
    getAge: () => number;
};
```

---

## Conditional Types

Choose between types based on condition. Think `if-else` for types.

**Syntax:**
```typescript
T extends U ? X : Y
```
If T extends (is assignable to) U, return X, else return Y.

### Basic Conditional Type

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;              // true
type B = IsString<number>;              // false

// How it works:
// IsString<string>: string extends string ? true : false  →  true
// IsString<number>: number extends string ? true : false  →  false
```

---

### Conditional Type - Extract Non-Nullable

```typescript
type NonNullable<T> = T extends null | undefined ? never : T;

type A = NonNullable<string | null>;    // string
type B = NonNullable<number | undefined>; // number
type C = NonNullable<string | null | undefined>; // string

// How it works:
// NonNullable<string | null>:
//   Step 1: Distribute over union
//     string extends null | undefined ? never : string  →  string
//     null extends null | undefined ? never : null      →  never
//   Step 2: Union results: string | never = string
```

---

### Conditional Type with `infer`

`infer` extracts types from other types.

```typescript
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type Fn1 = () => string;
type Fn2 = (x: number) => boolean;

type R1 = ReturnType<Fn1>;              // string
type R2 = ReturnType<Fn2>;              // boolean

// How it works:
// ReturnType<() => string>:
//   Step 1: () => string extends (...args: any[]) => infer R ? R : never
//   Step 2: Pattern matches, R is inferred as string
//   Result: string

// Another example: Extract array element type
type ElementType<T> = T extends (infer E)[] ? E : never;

type Arr1 = ElementType<string[]>;      // string
type Arr2 = ElementType<number[]>;      // number

// How it works:
// ElementType<string[]>:
//   Step 1: string[] extends (infer E)[] ? E : never
//   Step 2: Pattern matches, E is inferred as string
//   Result: string
```

---

### Conditional Type - Extract Function Parameters

```typescript
type Parameters<T> = T extends (...args: infer P) => any ? P : never;

type Fn = (name: string, age: number) => void;
type Params = Parameters<Fn>;

// How it works:
// Step 1: (name: string, age: number) => void extends (...args: infer P) => any ? P : never
// Step 2: Pattern matches, P is inferred as [name: string, age: number]
// Result: [string, number]

type Params = [string, number];

// Usage
function myFunc(...args: Params) {
    // args is [string, number]
}
```

---

### Exclude and Extract Utility Types

```typescript
// Exclude: Remove types from union
type Exclude<T, U> = T extends U ? never : T;

type A = Exclude<"a" | "b" | "c", "a">;         // "b" | "c"
type B = Exclude<string | number, string>;      // number

// How Exclude works:
// Exclude<"a" | "b" | "c", "a">:
//   Distribute over union:
//     "a" extends "a" ? never : "a"  →  never
//     "b" extends "a" ? never : "b"  →  "b"
//     "c" extends "a" ? never : "c"  →  "c"
//   Result: never | "b" | "c" = "b" | "c"

// Extract: Keep only types in union
type Extract<T, U> = T extends U ? T : never;

type C = Extract<"a" | "b" | "c", "a" | "b">;   // "a" | "b"
type D = Extract<string | number, string>;      // string

// How Extract works:
// Extract<"a" | "b" | "c", "a" | "b">:
//   Distribute over union:
//     "a" extends "a" | "b" ? "a" : never  →  "a"
//     "b" extends "a" | "b" ? "b" : never  →  "b"
//     "c" extends "a" | "b" ? "c" : never  →  never
//   Result: "a" | "b" | never = "a" | "b"
```

---

## Recursive Types

Types that reference themselves. Useful for nested structures.

### JSON Type

```typescript
type JSONValue = 
    | string 
    | number 
    | boolean 
    | null 
    | JSONValue[]              // Array of JSONValue (recursive)
    | { [key: string]: JSONValue };  // Object with JSONValue (recursive)

// Usage
const data: JSONValue = {
    name: "John",
    age: 25,
    hobbies: ["coding", "reading"],  // Array of JSONValue
    address: {                       // Object of JSONValue
        city: "Seattle",
        coords: [47.6062, -122.3321]   // Nested array
    }
};

// Why recursive? Each property can contain more JSONValue types
```

---

### Tree Structure

```typescript
type TreeNode<T> = {
    value: T;
    children?: TreeNode<T>[];  // Recursive: children are also TreeNodes
};

const tree: TreeNode<string> = {
    value: "root",
    children: [
        { 
            value: "child1",
            children: [
                { value: "grandchild1" },
                { value: "grandchild2" }
            ]
        },
        { value: "child2" }
    ]
};

// Why recursive? children property contains more TreeNodes
```

---

### Linked List

```typescript
type ListNode<T> = {
    value: T;
    next?: ListNode<T>;  // Recursive: next is also a ListNode
};

const list: ListNode<number> = {
    value: 1,
    next: {
        value: 2,
        next: {
            value: 3,
            next: undefined  // End of list
        }
    }
};
```

---

## Type vs Interface

| Feature | Type Alias | Interface |
|---------|------------|-----------|
| Object types | Yes - `type User = {...}` | Yes - `interface User {...}` |
| Primitives | Yes - `type ID = string` | No |
| Unions | Yes - `type A = B \| C` | No |
| Intersections | Yes - `type A = B & C` | Yes - `extends` |
| Tuples | Yes - `type T = [string, number]` | No |
| Functions | Yes - `type F = () => void` | Yes - `interface F { (): void }` |
| Declaration merging | No | Yes |
| Mapped types | Yes - `{ [K in T]: U }` | No |
| Conditional types | Yes - `T extends U ? X : Y` | No |
| Template literals | Yes - \`${A}${B}\` | No |

### When to Use What

```typescript
// Use TYPE for:
type ID = string;                       // Primitives
type Status = "on" | "off";             // Unions
type Point = [number, number];          // Tuples
type Callback = () => void;             // Functions
type Optional<T> = T | null;            // Generic utilities
type A = B & C;                         // Intersections

// Use INTERFACE for:
interface User {                        // Object shapes
    name: string;
}

interface Admin extends User {          // Inheritance
    permissions: string[];
}

class MyClass implements IService {}    // Class contracts

// Declaration merging (augmenting existing types)
interface Window {
    myProperty: string;
}
```

---

## Quick Reference - Type Syntax

```typescript
// Basic
type Name = Type;

// Union (OR)
type A = B | C | D;

// Intersection (AND)
type A = B & C;

// Tuple
type Point = [number, number];

// Function
type Fn = (arg: T) => R;

// Generic
type Box<T> = { value: T };

// Conditional
type Result<T> = T extends U ? X : Y;

// Mapped (transform properties)
type Mapped<T> = { [K in keyof T]: NewType };

// Template literal
type Route = `${Method} ${Path}`;

// Recursive
type Tree<T> = { value: T; children?: Tree<T>[] };
```

---

## Common Patterns

```typescript
// Make properties mutable (remove readonly)
type Mutable<T> = {
    -readonly [P in keyof T]: T[P];
};

// Deep partial (nested optional)
type DeepPartial<T> = {
    [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};

// Function that returns same type as input
type Identity<T> = (arg: T) => T;

// Extract keys of a certain type
type KeysOfType<T, U> = {
    [K in keyof T]: T[K] extends U ? K : never;
}[keyof T];

interface User {
    name: string;
    age: number;
    active: boolean;
}

type StringKeys = KeysOfType<User, string>;  // "name"
type NumberKeys = KeysOfType<User, number>;  // "age"

// Promise unwrapping
type Awaited<T> = T extends Promise<infer U> ? U : T;

type A = Awaited<Promise<string>>;      // string
type B = Awaited<number>;               // number
```
