# 24. Advanced Type Patterns

[<- Previous: Decorators](./23-decorators.md) | [Next: Declaration Files ->](./25-declaration-files.md)

**Quick Reference:** [Advanced Types Cheatsheet](../cheatsheets/advanced-types-cheatsheet.md)

---

## What Are Advanced Type Patterns?

Advanced type patterns let you create **dynamic types** that transform and manipulate other types. Think of them as "type functions" - you give them a type as input, and they produce a new type as output.

**In Plain Words:**
Imagine you have a type like `User`. Advanced patterns let you:
- Create a type where all User properties are optional
- Create a type that only includes certain properties
- Create a type that transforms property names
- Create types that depend on conditions

**Visual Overview:**

```
Input Type:              Advanced Pattern:         Output Type:
┌───────────────┐      ┌────────────────┐      ┌────────────────┐
│ User          │      │ Conditional    │      │ Different type │
│ - id: number  │  ─►  │ Template Lit.  │  ─►  │ based on the   │
│ - name: string│      │ Mapped Types   │      │ pattern used   │
└───────────────┘      └────────────────┘      └────────────────┘
```

**Topics Covered:**
- Conditional Types - Types that depend on conditions
- Template Literal Types - String manipulation at the type level
- Mapped Types - Transform properties of existing types
- Key Remapping - Rename keys during mapping
- Recursive Types - Types that reference themselves

**When Would You Use These?**
- Building reusable type utilities
- Library and framework development
- Complex type transformations
- Generating types from existing code

---

## Conditional Types

Conditional types select one of two types based on a condition, similar to the ternary operator (`? :`) in JavaScript.

**Visual: How Conditional Types Work:**

```
    T extends U ? X : Y
    
    Step 1: Check if T extends U
    
    ┌────────────────────────────────────┐
    │  Does T extend U?              │
    └─────────────────┬──────────────────┘
                      │
            ┌────────┴────────┐
            │                 │
          YES               NO
            │                 │
            ▼                 ▼
        Return X          Return Y
    
    Example: IsString<T> = T extends string ? true : false
    
    IsString<"hello">  →  "hello" extends string?  →  YES  →  true
    IsString<42>       →  42 extends string?       →  NO   →  false
```

### The Basic Pattern

```
T extends U ? X : Y

In plain words:
"If T can be assigned to U, then use type X, otherwise use type Y"
```

### Basic Syntax

```typescript
// Syntax: T extends U ? X : Y
// If T is assignable to U, the type is X, otherwise Y

type IsString<T> = T extends string ? true : false;

type A = IsString<string>;   // true
type B = IsString<number>;   // false  
type C = IsString<"hello">;  // true ("hello" is a string)

// You can use these for type checking
function checkString<T>(value: T): IsString<T> {
    return (typeof value === "string") as IsString<T>;
}

console.log(checkString("hello"));
// Output: true

console.log(checkString(42));
// Output: false
```

### Practical Examples

```typescript
// Extract array element type
type ElementType<T> = T extends (infer E)[] ? E : never;

type Nums = ElementType<number[]>;     // number
type Strs = ElementType<string[]>;     // string
type None = ElementType<boolean>;      // never (not an array)

// Usage
const numArray: Nums[] = [1, 2, 3];
console.log(numArray);
// Output: [1, 2, 3]
```

```typescript
// Unwrap Promise - extract what a Promise resolves to
type Awaited<T> = T extends Promise<infer R> ? R : T;

type A = Awaited<Promise<string>>;     // string
type B = Awaited<Promise<number[]>>;   // number[]
type C = Awaited<string>;              // string (not a promise, returns as-is)

// Example
const value: A = "hello";  // string, not Promise<string>
console.log(value);
// Output: hello
```

```typescript
// Get function return type
type ReturnOf<T> = T extends (...args: any[]) => infer R ? R : never;

type R1 = ReturnOf<() => string>;           // string
type R2 = ReturnOf<(x: number) => boolean>; // boolean

// Usage
const result: R1 = "hello";
console.log(result);
// Output: hello
```

### The `infer` Keyword

The `infer` keyword declares a type variable within the condition, letting you **extract and use parts of a type**. Think of it as "capture this part and give it a name."

**Visual: How infer Works:**

```
    Type: Promise<string>
    
    T extends Promise<infer U> ? U : never
                       │
                       └──▶ "Capture what's inside Promise and call it U"
    
    Step 1: Match pattern: Promise<string> matches Promise<infer U>
    Step 2: Extract: U = string
    Step 3: Return: string
    
    Result: Promise<string> → string
```

**Examples:**

```typescript
// Extract parameter types from a function
type Parameters<T> = T extends (...args: infer P) => any ? P : never;

type Params = Parameters<(a: string, b: number) => void>;
// Result: [a: string, b: number]

// Use the extracted type
const myParams: Params = ["hello", 42];
console.log(myParams);
// Output: ["hello", 42]
```

```typescript
// Extract first parameter only
type FirstParam<T> = T extends (first: infer F, ...rest: any[]) => any 
    ? F 
    : never;

type First = FirstParam<(name: string, age: number) => void>;
// Result: string

const firstName: First = "Alex";
console.log(firstName);
// Output: Alex
```

```typescript
// Extract what's inside a Promise
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;

type Inner = UnwrapPromise<Promise<{ id: number }>>;
// Result: { id: number }

const data: Inner = { id: 42 };
console.log(data);
// Output: { id: 42 }
```

### Distributive Conditional Types

When a conditional type is applied to a **union type**, it **distributes** over each member of the union. This is a powerful feature but can be surprising:

**Visual: How Distribution Works:**

```
    ToArray<string | number>
    
    Step 1: Distribute over union
    
    ┌────────────────────────────────────────┐
    │       string | number             │
    └─────────────────┬──────────────────────┘
                      │
            ┌────────┴────────┐
            │                 │
        string            number
            │                 │
            ▼                 ▼
       ToArray<string>   ToArray<number>
            │                 │
            ▼                 ▼
         string[]         number[]
            │                 │
            └────────┬────────┘
                    │
                    ▼
          string[] | number[]
    
    Result: Two separate array types, NOT a mixed array!
```

```typescript
type ToArray<T> = T extends any ? T[] : never;

// Input: string | number
// Distributes to: ToArray<string> | ToArray<number>
// Result: string[] | number[] (two separate array types!)

type Result = ToArray<string | number>;
// Result: string[] | number[]

// This means:
const a: Result = ["hello", "world"];  // OK (string[])
const b: Result = [1, 2, 3];           // OK (number[])
// const c: Result = ["hello", 1];     // Error! Can't mix

console.log(a);
// Output: ["hello", "world"]
```

**Preventing Distribution:**

```typescript
// Wrap in tuple brackets to prevent distribution
type ToArrayNonDist<T> = [T] extends [any] ? T[] : never;

type Result2 = ToArrayNonDist<string | number>;
// Result: (string | number)[] - single array that can hold both!

// Now mixing is allowed
const mixed: Result2 = ["hello", 1, "world", 2];
console.log(mixed);
// Output: ["hello", 1, "world", 2]
```

### Filtering with Conditional Types

Conditional types are powerful for filtering unwanted types from unions:

```typescript
// Remove null and undefined from a type
type NonNullable<T> = T extends null | undefined ? never : T;

type MaybeString = string | null | undefined;
type Clean = NonNullable<MaybeString>;  // string

const value: Clean = "hello";
// const bad: Clean = null;  // Error!

console.log(value);
// Output: hello
```

```typescript
// Extract only string types from a union
type OnlyStrings<T> = T extends string ? T : never;

type Mixed = "a" | 1 | "b" | 2 | "c";
type Strings = OnlyStrings<Mixed>;  // "a" | "b" | "c"

const str: Strings = "a";
// const num: Strings = 1;  // Error!

console.log(str);
// Output: a
```

```typescript
// Extract only function types
type OnlyFunctions<T> = T extends (...args: any[]) => any ? T : never;

type Mixed2 = string | (() => void) | number | ((x: number) => string);
type Fns = OnlyFunctions<Mixed2>;
// Result: (() => void) | ((x: number) => string)

const fn: Fns = () => console.log("hello");
fn();
// Output: hello
```

---

## Template Literal Types

Template literal types build **string types** using template syntax (backticks). They enable string manipulation at the type level - something no other language does!

### What They Look Like

```
`prefix${SomeType}suffix`

This creates a type that must:
- Start with "prefix"
- End with "suffix"
- Have something matching SomeType in the middle
```

### Basic Syntax

```typescript
type Greeting = `Hello, ${string}`;

const a: Greeting = "Hello, World";      // OK
const b: Greeting = "Hello, TypeScript"; // OK
// const c: Greeting = "Hi, World";      // Error: doesn't start with "Hello, "

console.log(a);
// Output: Hello, World
```

### Combining Types (Cartesian Product)

When you combine union types in a template literal, TypeScript creates **all possible combinations**:

**Visual: How Combinations Work:**

```
    Color = "red" | "blue"
    Size = "small" | "large"
    
    Template: `${Size}-${Color}`
    
    TypeScript generates all combinations:
    
         red          blue
          │            │
    small-+------------+──▶ "small-red"  "small-blue"
          │            │
    large-+------------+──▶ "large-red"  "large-blue"
    
    Result: "small-red" | "small-blue" | "large-red" | "large-blue"
    
    Total combinations: 2 sizes x 2 colors = 4 types
```

```typescript
type Direction = "left" | "right" | "up" | "down";
type Action = `move-${Direction}`;
// Result: "move-left" | "move-right" | "move-up" | "move-down"

const action: Action = "move-left";
console.log(action);
// Output: move-left

// const bad: Action = "move-diagonal";  // Error!
```

```typescript
type Color = "red" | "blue";
type Size = "small" | "large";
type Variant = `${Size}-${Color}`;
// Result: "small-red" | "small-blue" | "large-red" | "large-blue"

const variant: Variant = "large-blue";
console.log(variant);
// Output: large-blue

// All 4 combinations are valid:
const variants: Variant[] = ["small-red", "small-blue", "large-red", "large-blue"];
console.log(variants);
// Output: ["small-red", "small-blue", "large-red", "large-blue"]
```

### Building Event Names

```typescript
type EventName<T extends string> = `on${Capitalize<T>}`;

type ClickEvent = EventName<"click">;    // "onClick"
type ChangeEvent = EventName<"change">;  // "onChange"
type FocusEvent = EventName<"focus">;    // "onFocus"

const event: ClickEvent = "onClick";
console.log(event);
// Output: onClick
```

```typescript
// Generate all event combinations
type Entity = "user" | "post" | "comment";
type Action = "create" | "update" | "delete";
type EventType = `${Entity}:${Action}`;
// Result: 9 combinations!
// "user:create" | "user:update" | "user:delete" | 
// "post:create" | "post:update" | "post:delete" |
// "comment:create" | "comment:update" | "comment:delete"

function handleEvent(event: EventType): void {
    console.log(`Handling event: ${event}`);
}

handleEvent("user:create");
// Output: Handling event: user:create

handleEvent("post:delete");
// Output: Handling event: post:delete

// handleEvent("user:view");  // Error: "view" not in Action
```

### String Manipulation Types (Built-in)

TypeScript provides built-in types for transforming strings:

```typescript
// Uppercase<T> - Convert to uppercase
type Upper = Uppercase<"hello">;  // "HELLO"

const up: Upper = "HELLO";
console.log(up);
// Output: HELLO

// Lowercase<T> - Convert to lowercase
type Lower = Lowercase<"HELLO">;  // "hello"

const low: Lower = "hello";
console.log(low);
// Output: hello

// Capitalize<T> - Capitalize first letter
type Cap = Capitalize<"hello">;   // "Hello"

const cap: Cap = "Hello";
console.log(cap);
// Output: Hello

// Uncapitalize<T> - Lowercase first letter
type Uncap = Uncapitalize<"Hello">;  // "hello"

const uncap: Uncap = "hello";
console.log(uncap);
// Output: hello
```

### Practical Examples

```typescript
// Create getter method names from properties
type Getters<T> = {
    [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface Person {
    name: string;
    age: number;
}

type PersonGetters = Getters<Person>;
// Result:
// {
//     getName: () => string;
//     getAge: () => number;
// }

// Implementation example
const personApi: PersonGetters = {
    getName: () => "Alex",
    getAge: () => 25
};

console.log(personApi.getName());
// Output: Alex

console.log(personApi.getAge());
// Output: 25
```

```typescript
// API endpoints type
type Resource = "users" | "posts";
type Endpoint = `/${Resource}` | `/${Resource}/:id`;
// Result: "/users" | "/users/:id" | "/posts" | "/posts/:id"

function fetchResource(endpoint: Endpoint): void {
    console.log(`Fetching: ${endpoint}`);
}

fetchResource("/users");
// Output: Fetching: /users

fetchResource("/posts/:id");
// Output: Fetching: /posts/:id

// fetchResource("/comments");  // Error: not a valid endpoint
```

### Inferring from Template Literals

You can use `infer` to extract parts of template literal strings:

```typescript
// Parse event strings like "user:created" into an object type
type ParseEvent<T extends string> = 
    T extends `${infer Entity}:${infer Action}`
        ? { entity: Entity; action: Action }
        : never;

type UserCreated = ParseEvent<"user:created">;
// Result: { entity: "user"; action: "created" }

type PostDeleted = ParseEvent<"post:deleted">;
// Result: { entity: "post"; action: "deleted" }

// Usage
const event: UserCreated = { entity: "user", action: "created" };
console.log(event);
// Output: { entity: "user", action: "created" }
```

```typescript
// Extract route parameters from URL patterns
type ExtractParam<T extends string> = 
    T extends `${string}:${infer Param}/${infer Rest}`
        ? Param | ExtractParam<Rest>
        : T extends `${string}:${infer Param}`
            ? Param
            : never;

type UserPostParams = ExtractParam<"/users/:userId/posts/:postId">;
// Result: "userId" | "postId"

// Now you can type your route handlers
interface RouteParams {
    userId: string;
    postId: string;
}

function handleRoute(params: Record<UserPostParams, string>): void {
    console.log(`User: ${params.userId}, Post: ${params.postId}`);
}

handleRoute({ userId: "123", postId: "456" });
// Output: User: 123, Post: 456
```

---

## Mapped Types

Mapped types create new types by **transforming properties** of an existing type. They "map over" each property and can modify it.

**Visual: How Mapped Types Transform Properties:**

```
    Source Type: { id: number; name: string; }
    
    Mapped Type: { [K in keyof T]: T[K] | null }
    
    Step 1: Iterate over each key
    
    ┌───────────────────────────────────────────────────┐
    │  For K = "id"                                   │
    │    T[K] = number                                │
    │    Result: id: number | null                    │
    ├───────────────────────────────────────────────────┤
    │  For K = "name"                                 │
    │    T[K] = string                                │
    │    Result: name: string | null                  │
    └───────────────────────────────────────────────────┘
    
    Final: { id: number | null; name: string | null; }
```

### How Mapped Types Work

```
{ [K in keyof T]: NewType }

In plain words:
"For each key K in type T, create a property with type NewType"
```

### Basic Syntax

```typescript
// Syntax: { [K in keyof T]: NewType }

// Make all properties readonly
type Readonly<T> = {
    readonly [K in keyof T]: T[K];
};

// Make all properties optional
type Optional<T> = {
    [K in keyof T]?: T[K];
};

interface User {
    id: number;
    name: string;
}

type ReadonlyUser = Readonly<User>;
// Result: { readonly id: number; readonly name: string; }

type OptionalUser = Optional<User>;
// Result: { id?: number; name?: string; }

// Usage
const readonlyUser: ReadonlyUser = { id: 1, name: "Alex" };
// readonlyUser.id = 2;  // Error: Cannot assign to 'id' because it is read-only

console.log(readonlyUser);
// Output: { id: 1, name: "Alex" }

const optionalUser: OptionalUser = { name: "Sam" };  // id is optional
console.log(optionalUser);
// Output: { name: "Sam" }
```

### Modifying Property Modifiers

You can **add or remove** modifiers using `+` and `-` syntax:

```typescript
// Add readonly modifier
type AddReadonly<T> = {
    readonly [K in keyof T]: T[K];
};

// Remove readonly modifier (with -)
type RemoveReadonly<T> = {
    -readonly [K in keyof T]: T[K];
};

// Add optional modifier
type AddOptional<T> = {
    [K in keyof T]?: T[K];
};

// Remove optional modifier (with -)
type RemoveOptional<T> = {
    [K in keyof T]-?: T[K];
};

interface Config {
    readonly host: string;
    readonly port?: number;
}

type MutableConfig = RemoveReadonly<Config>;
// Result: { host: string; port?: number; } (no longer readonly)

type RequiredConfig = RemoveOptional<Config>;
// Result: { readonly host: string; readonly port: number; } (port now required)

// Usage
const mutable: MutableConfig = { host: "localhost" };
mutable.host = "example.com";  // OK - no longer readonly
console.log(mutable);
// Output: { host: "example.com" }

// This would error - port is required now:
// const required: RequiredConfig = { host: "localhost" }; // Error: port missing
const required: RequiredConfig = { host: "localhost", port: 3000 };
console.log(required);
// Output: { host: "localhost", port: 3000 }
```

### Transforming Property Types

You can transform the **type** of each property, not just modifiers:

```typescript
// Make all properties nullable
type Nullable<T> = {
    [K in keyof T]: T[K] | null;
};

// Wrap all properties in Promise
type Async<T> = {
    [K in keyof T]: Promise<T[K]>;
};

// Convert all properties to getter functions
type Getters<T> = {
    [K in keyof T]: () => T[K];
};

interface Data {
    id: number;
    name: string;
}

type NullableData = Nullable<Data>;
// Result: { id: number | null; name: string | null; }

const nullable: NullableData = { id: null, name: "Alex" };
console.log(nullable);
// Output: { id: null, name: "Alex" }
```

```typescript
type AsyncData = Async<Data>;
// Result: { id: Promise<number>; name: Promise<string>; }

const asyncData: AsyncData = {
    id: Promise.resolve(42),
    name: Promise.resolve("Alex")
};

asyncData.name.then(name => console.log(name));
// Output: Alex
```

```typescript
type DataGetters = Getters<Data>;
// Result: { id: () => number; name: () => string; }

const getters: DataGetters = {
    id: () => 42,
    name: () => "Alex"
};

console.log(getters.id());
// Output: 42

console.log(getters.name());
// Output: Alex
```

### Filtering Properties

You can filter which properties to include using the `as` clause with `never`:

```typescript
// Only include string properties
type StringProps<T> = {
    [K in keyof T as T[K] extends string ? K : never]: T[K];
};

interface Mixed {
    id: number;
    name: string;
    active: boolean;
    email: string;
}

type OnlyStrings = StringProps<Mixed>;
// Result: { name: string; email: string; }

const strings: OnlyStrings = { name: "Alex", email: "alex@example.com" };
console.log(strings);
// Output: { name: "Alex", email: "alex@example.com" }
```

```typescript
// Generic: only include properties of a specific type
type PropsOfType<T, U> = {
    [K in keyof T as T[K] extends U ? K : never]: T[K];
};

interface Mixed {
    id: number;
    name: string;
    count: number;
    active: boolean;
}

type NumberProps = PropsOfType<Mixed, number>;
// Result: { id: number; count: number; }

type BoolProps = PropsOfType<Mixed, boolean>;
// Result: { active: boolean; }

const nums: NumberProps = { id: 1, count: 10 };
console.log(nums);
// Output: { id: 1, count: 10 }
```

---

## Key Remapping (as clause)

The `as` clause lets you **rename keys** during mapping. This is powerful for generating new property names.

**Visual: How Key Remapping Works:**

```
    Source: { name: string; age: number; }
    
    Pattern: [K in keyof T as `get${Capitalize<K>}`]
    
    Step 1: Process each key with the "as" transformation
    
    Original Key     as Clause                    New Key
    ───────────────────────────────────────────────────────────
       "name"    →  `get${Capitalize<"name">}`  →  "getName"
       "age"     →  `get${Capitalize<"age">}`   →  "getAge"
    
    Result: { getName: () => string; getAge: () => number; }
    
    Filtering: If "as" returns "never", the key is excluded!
    
       K as (condition ? K : never)
       "password" → condition false → never → KEY EXCLUDED
```

### Basic Key Remapping

```typescript
// Rename all keys to uppercase
type UppercaseKeys<T> = {
    [K in keyof T as Uppercase<string & K>]: T[K];
};

interface Config {
    host: string;
    port: number;
}

type UpperConfig = UppercaseKeys<Config>;
// Result: { HOST: string; PORT: number; }

const config: UpperConfig = { HOST: "localhost", PORT: 3000 };
console.log(config);
// Output: { HOST: "localhost", PORT: 3000 }
```

### Creating Getters and Setters

```typescript
type Getters<T> = {
    [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type Setters<T> = {
    [K in keyof T as `set${Capitalize<string & K>}`]: (value: T[K]) => void;
};

interface Person {
    name: string;
    age: number;
}

type PersonGetters = Getters<Person>;
// Result:
// {
//     getName: () => string;
//     getAge: () => number;
// }

type PersonSetters = Setters<Person>;
// Result:
// {
//     setName: (value: string) => void;
//     setAge: (value: number) => void;
// }

// Implementation example
let personData = { name: "Alex", age: 25 };

const personGetters: PersonGetters = {
    getName: () => personData.name,
    getAge: () => personData.age
};

console.log(personGetters.getName());
// Output: Alex

console.log(personGetters.getAge());
// Output: 25

// Combine getters and setters
type PersonAccessors = Getters<Person> & Setters<Person>;
// Has: getName, getAge, setName, setAge
```

### Filtering Keys with as

```typescript
// Exclude specific keys by returning never
type ExcludeKeys<T, K extends keyof T> = {
    [P in keyof T as P extends K ? never : P]: T[P];
};

interface User {
    id: number;
    name: string;
    password: string;
    email: string;
}

type PublicUser = ExcludeKeys<User, "password">;
// Result: { id: number; name: string; email: string; }

const publicUser: PublicUser = { id: 1, name: "Alex", email: "alex@example.com" };
console.log(publicUser);
// Output: { id: 1, name: "Alex", email: "alex@example.com" }
// No password field allowed!
```

```typescript
// Only include keys starting with specific prefix
type StartsWith<T, Prefix extends string> = {
    [K in keyof T as K extends `${Prefix}${string}` ? K : never]: T[K];
};

interface API {
    getUsers: () => string[];
    getUser: () => string;
    createUser: () => void;
    deleteUser: () => void;
}

type GetMethods = StartsWith<API, "get">;
// Result: { getUsers: () => string[]; getUser: () => string; }

const getMethods: GetMethods = {
    getUsers: () => ["Alex", "Sam"],
    getUser: () => "Alex"
};

console.log(getMethods.getUsers());
// Output: ["Alex", "Sam"]
```

### Transforming Keys

```typescript
// Remove prefix from keys and adjust casing
type RemovePrefix<T, Prefix extends string> = {
    [K in keyof T as K extends `${Prefix}${infer Rest}` 
        ? Uncapitalize<Rest> 
        : K
    ]: T[K];
};

interface Actions {
    onClickHandler: () => void;
    onChangeHandler: () => void;
    onSubmitHandler: () => void;
}

type CleanActions = RemovePrefix<Actions, "on">;
// Result:
// {
//     clickHandler: () => void;
//     changeHandler: () => void;
//     submitHandler: () => void;
// }

const actions: CleanActions = {
    clickHandler: () => console.log("Clicked"),
    changeHandler: () => console.log("Changed"),
    submitHandler: () => console.log("Submitted")
};

actions.clickHandler();
// Output: Clicked
```

---

## Recursive Types

Recursive types **reference themselves**, useful for nested data structures like trees, JSON, or deeply nested objects.

**Visual: How Recursive Types Work:**

```
    Recursive Type Definition:
    
    type TreeNode<T> = {
        value: T;
        children?: TreeNode<T>[];   <───┐
    }                                   │
           │                           │
           └───────────────────────────┘
               References itself!
    
    This creates a structure that can nest infinitely:
    
    TreeNode<string>
        ├── value: string
        └── children: TreeNode<string>[]
                        ├── value: string
                        └── children: TreeNode<string>[]
                                        ├── value: string
                                        └── children: ...
```

### Basic Recursive Types

```typescript
// JSON type - can nest arbitrarily deep
type JSONValue = 
    | string 
    | number 
    | boolean 
    | null 
    | JSONValue[]           // Array of JSON values
    | { [key: string]: JSONValue };  // Object with JSON values

const data: JSONValue = {
    name: "Alex",
    age: 30,
    active: true,
    address: {
        city: "New York",
        zip: 10001,
        coordinates: {
            lat: 40.7128,
            lng: -74.0060
        }
    },
    hobbies: ["reading", "coding", { name: "gaming", hours: 10 }]
};

console.log(JSON.stringify(data, null, 2));
// Output: formatted JSON object
```

### Deep Readonly

Make all properties readonly at **every level** of nesting:

```typescript
type DeepReadonly<T> = T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
    : T;

interface Nested {
    user: {
        profile: {
            name: string;
            settings: {
                theme: string;
            };
        };
    };
}

type ReadonlyNested = DeepReadonly<Nested>;
// All properties at every level are readonly

const config: ReadonlyNested = {
    user: {
        profile: {
            name: "Alex",
            settings: {
                theme: "dark"
            }
        }
    }
};

console.log(config.user.profile.settings.theme);
// Output: dark

// All of these would cause errors:
// config.user = {};                              // Error
// config.user.profile.name = "Sam";             // Error
// config.user.profile.settings.theme = "light"; // Error
```

### Deep Partial

Make all properties optional at **every level** of nesting:

```typescript
type DeepPartial<T> = T extends object
    ? { [K in keyof T]?: DeepPartial<T[K]> }
    : T;

interface Config {
    server: {
        host: string;
        port: number;
        ssl: {
            enabled: boolean;
            cert: string;
        };
    };
}

type PartialConfig = DeepPartial<Config>;
// All nested properties are optional

// You can provide as little or as much as you want
const simpleConfig: PartialConfig = {
    server: {
        port: 8080
    }
};

console.log(simpleConfig);
// Output: { server: { port: 8080 } }

const fullConfig: PartialConfig = {
    server: {
        host: "localhost",
        port: 443,
        ssl: {
            enabled: true,
            cert: "/path/to/cert"
        }
    }
};

console.log(fullConfig.server?.ssl?.enabled);
// Output: true
```

### Tree Structure Type

```typescript
// Recursive tree type
interface TreeNode<T> {
    value: T;
    children?: TreeNode<T>[];
}

const fileTree: TreeNode<string> = {
    value: "root",
    children: [
        {
            value: "src",
            children: [
                { value: "index.ts" },
                { value: "utils.ts" }
            ]
        },
        { value: "package.json" }
    ]
};

function printTree<T>(node: TreeNode<T>, indent = 0): void {
    console.log(" ".repeat(indent) + node.value);
    node.children?.forEach(child => printTree(child, indent + 2));
}

printTree(fileTree);
// Output:
// root
//   src
//     index.ts
//     utils.ts
//   package.json
```

---

## Combining Patterns

These patterns become even more powerful when combined.

**Visual: Building Complex Types from Simple Patterns:**

```
    Goal: Create type-safe event handlers from an event map
    
    Step 1: Define Event Map
    
    EventMap = {
        click: { x: number; y: number };
        change: { value: string };
    }
    
    Step 2: Apply Key Remapping + Template Literals
    
    [K in keyof T as `on${Capitalize<K>}`]
    
         click  →  onClick
        change  →  onChange
    
    Step 3: Transform Value Types
    
    (event: T[K]) => void
    
    Step 4: Final Result
    
    {
        onClick: (event: { x: number; y: number }) => void;
        onChange: (event: { value: string }) => void;
    }
```

### Event Emitter Type

```typescript
type EventMap = {
    click: { x: number; y: number };
    change: { value: string };
    submit: { formId: string };
};

// Generate handler method names from event types
type EventHandlers<T> = {
    [K in keyof T as `on${Capitalize<string & K>}`]: (event: T[K]) => void;
};

type Handlers = EventHandlers<EventMap>;
// Result:
// {
//     onClick: (event: { x: number; y: number }) => void;
//     onChange: (event: { value: string }) => void;
//     onSubmit: (event: { formId: string }) => void;
// }

const handlers: Handlers = {
    onClick: (e) => console.log(`Clicked at ${e.x}, ${e.y}`),
    onChange: (e) => console.log(`Changed to: ${e.value}`),
    onSubmit: (e) => console.log(`Submitted form: ${e.formId}`)
};

handlers.onClick({ x: 100, y: 200 });
// Output: Clicked at 100, 200

handlers.onChange({ value: "new value" });
// Output: Changed to: new value
```

### Builder Pattern Type

```typescript
type Builder<T> = {
    [K in keyof T as `set${Capitalize<string & K>}`]: (value: T[K]) => Builder<T>;
} & {
    build: () => T;
};

interface User {
    name: string;
    email: string;
    age: number;
}

type UserBuilder = Builder<User>;
// Result:
// {
//     setName: (value: string) => Builder<User>;
//     setEmail: (value: string) => Builder<User>;
//     setAge: (value: number) => Builder<User>;
//     build: () => User;
// }

// Example implementation
function createUserBuilder(): UserBuilder {
    let user: Partial<User> = {};
    
    const builder: UserBuilder = {
        setName: (value) => { user.name = value; return builder; },
        setEmail: (value) => { user.email = value; return builder; },
        setAge: (value) => { user.age = value; return builder; },
        build: () => user as User
    };
    
    return builder;
}

// Fluent API usage
const user = createUserBuilder()
    .setName("Alex")
    .setEmail("alex@example.com")
    .setAge(25)
    .build();

console.log(user);
// Output: { name: "Alex", email: "alex@example.com", age: 25 }
```

### API Response Type

```typescript
// Discriminated union for API responses
type APIResponse<T> = 
    | { status: "success"; data: T; error?: never }
    | { status: "error"; data?: never; error: string };

interface User {
    id: number;
    name: string;
}

function handleResponse(response: APIResponse<User>): void {
    if (response.status === "success") {
        // TypeScript knows data exists here
        console.log(`Got user: ${response.data.name}`);
    } else {
        // TypeScript knows error exists here
        console.log(`Error: ${response.error}`);
    }
}

// Success response
handleResponse({ status: "success", data: { id: 1, name: "Alex" } });
// Output: Got user: Alex

// Error response
handleResponse({ status: "error", error: "User not found" });
// Output: Error: User not found
```

---

## Summary

| Pattern | Purpose | Example |
|---------|---------|---------|
| Conditional Types | Choose type based on condition | `T extends U ? X : Y` |
| infer | Extract type from pattern | `T extends Promise<infer R> ? R : T` |
| Template Literals | Build string types | `` `on${Capitalize<T>}` `` |
| Mapped Types | Transform all properties | `{ [K in keyof T]: T[K] }` |
| Key Remapping | Rename keys | `[K in keyof T as NewKey]: T[K]` |
| Recursive Types | Handle nested structures | `DeepReadonly<T>` |

**Key Points:**
- Use conditional types for type-level branching
- Use `infer` to extract parts of types
- Template literals enable string type manipulation
- Mapped types transform properties systematically
- Use `as` clause to filter or rename keys
- Recursive types handle deeply nested structures

---

## Cheat Sheet

### Conditional Types Quick Reference

| Pattern | What It Does | Example |
|---------|--------------|---------|
| `T extends U ? X : Y` | If T assignable to U, return X, else Y | `IsString<T> = T extends string ? true : false` |
| `T extends infer U ? ...` | Extract and capture part of a type | `Unwrap<Promise<T>>` extracts `T` |
| `[T] extends [U] ? X : Y` | Prevent distribution over unions | Non-distributed conditional |

### Template Literal Quick Reference

| Pattern | What It Does | Result |
|---------|--------------|--------|
| `` `prefix${T}` `` | Add prefix to string type | `"on" + "click"` = `"onclick"` |
| `Uppercase<T>` | Convert to uppercase | `"hello"` = `"HELLO"` |
| `Lowercase<T>` | Convert to lowercase | `"HELLO"` = `"hello"` |
| `Capitalize<T>` | Capitalize first letter | `"hello"` = `"Hello"` |
| `Uncapitalize<T>` | Lowercase first letter | `"Hello"` = `"hello"` |

### Mapped Types Quick Reference

| Pattern | What It Does | Example |
|---------|--------------|---------|
| `{ [K in keyof T]: T[K] }` | Copy all properties | Identity mapped type |
| `{ readonly [K in keyof T]: T[K] }` | Make all readonly | `Readonly<T>` |
| `{ [K in keyof T]?: T[K] }` | Make all optional | `Partial<T>` |
| `{ -readonly [K in keyof T]: T[K] }` | Remove readonly | Mutable version |
| `{ [K in keyof T]-?: T[K] }` | Remove optional | `Required<T>` |

### Key Remapping Quick Reference

| Pattern | What It Does | Example |
|---------|--------------|---------|
| `[K in keyof T as NewKey]` | Rename all keys | Transform key names |
| `[K as Capitalize<K>]` | Capitalize keys | `name` = `Name` |
| `[K as K extends X ? never : K]` | Filter out keys | Exclude specific keys |
| `` [K as `get${K}`] `` | Add prefix to keys | `name` = `getName` |

### Common Patterns

```typescript
// Extract return type of a function
type ReturnOf<T> = T extends (...args: any[]) => infer R ? R : never;

// Extract Promise inner type
type Awaited<T> = T extends Promise<infer U> ? U : T;

// Make all properties nullable
type Nullable<T> = { [K in keyof T]: T[K] | null };

// Create getters from properties
type Getters<T> = { [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K] };

// Deep readonly (recursive)
type DeepReadonly<T> = T extends object ? { readonly [K in keyof T]: DeepReadonly<T[K]> } : T;

// Deep partial (recursive)
type DeepPartial<T> = T extends object ? { [K in keyof T]?: DeepPartial<T[K]> } : T;
```

### When to Use Each Pattern

| Situation | Pattern to Use |
|-----------|----------------|
| Choose between two types based on a condition | Conditional Type |
| Extract inner type from wrapper (Promise, Array) | `infer` keyword |
| Generate string-based property names | Template Literal Types |
| Transform all properties uniformly | Mapped Types |
| Rename or filter property keys | Key Remapping (`as`) |
| Handle deeply nested structures | Recursive Types |
