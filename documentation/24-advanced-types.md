# 24. Advanced Type Patterns

[<- Previous: Decorators](./23-decorators.md) | [Next: Declaration Files ->](./25-declaration-files.md)

**Quick Reference:** [Advanced Types Cheatsheet](../cheatsheets/advanced-types-cheatsheet.md)

---

## Overview

Advanced type patterns let you create sophisticated, dynamic types that transform and manipulate other types. These patterns are used extensively in library development and complex applications.

**Topics Covered:**
- Conditional Types - Types that depend on conditions
- Template Literal Types - String manipulation at the type level
- Mapped Types - Transform properties of existing types
- Key Remapping - Rename keys during mapping
- Recursive Types - Types that reference themselves

---

## Conditional Types

Conditional types select one of two types based on a condition, similar to the ternary operator in JavaScript.

### Basic Syntax

```typescript
// Syntax: T extends U ? X : Y
// If T is assignable to U, the type is X, otherwise Y

type IsString<T> = T extends string ? true : false;

type A = IsString<string>;   // true
type B = IsString<number>;   // false
type C = IsString<"hello">;  // true (literal extends string)
```

### Practical Examples

```typescript
// Extract array element type
type ElementType<T> = T extends (infer E)[] ? E : never;

type Nums = ElementType<number[]>;     // number
type Strs = ElementType<string[]>;     // string
type None = ElementType<boolean>;      // never

// Unwrap Promise
type Awaited<T> = T extends Promise<infer R> ? R : T;

type A = Awaited<Promise<string>>;     // string
type B = Awaited<Promise<number[]>>;   // number[]
type C = Awaited<string>;              // string (not a promise)

// Get function return type
type ReturnOf<T> = T extends (...args: any[]) => infer R ? R : never;

type R1 = ReturnOf<() => string>;           // string
type R2 = ReturnOf<(x: number) => boolean>; // boolean
```

### The `infer` Keyword

The `infer` keyword declares a type variable within the condition, letting you extract and use parts of a type.

```typescript
// Extract parameter types
type Parameters<T> = T extends (...args: infer P) => any ? P : never;

type Params = Parameters<(a: string, b: number) => void>;
// [a: string, b: number]

// Extract first parameter
type FirstParam<T> = T extends (first: infer F, ...rest: any[]) => any 
    ? F 
    : never;

type First = FirstParam<(name: string, age: number) => void>;
// string

// Extract Promise inner type
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;

type Inner = UnwrapPromise<Promise<{ id: number }>>;
// { id: number }
```

### Distributive Conditional Types

When a conditional type is applied to a union, it distributes over each member:

```typescript
type ToArray<T> = T extends any ? T[] : never;

// Distributes: ToArray<string> | ToArray<number>
type Result = ToArray<string | number>;  // string[] | number[]

// Prevent distribution with brackets
type ToArrayNonDist<T> = [T] extends [any] ? T[] : never;

type Result2 = ToArrayNonDist<string | number>;  // (string | number)[]
```

### Filtering with Conditional Types

```typescript
// Remove null and undefined
type NonNullable<T> = T extends null | undefined ? never : T;

type Clean = NonNullable<string | null | undefined>;  // string

// Extract only string types
type OnlyStrings<T> = T extends string ? T : never;

type Strings = OnlyStrings<"a" | 1 | "b" | 2>;  // "a" | "b"

// Extract function types
type OnlyFunctions<T> = T extends (...args: any[]) => any ? T : never;

type Fns = OnlyFunctions<string | (() => void) | number>;
// () => void
```

---

## Template Literal Types

Template literal types build string types using template syntax, enabling string manipulation at the type level.

### Basic Syntax

```typescript
type Greeting = `Hello, ${string}`;

const a: Greeting = "Hello, World";    // OK
const b: Greeting = "Hello, TypeScript"; // OK
const c: Greeting = "Hi, World";       // Error: doesn't match pattern
```

### Combining Types

```typescript
type Direction = "left" | "right" | "up" | "down";
type Action = `move-${Direction}`;
// "move-left" | "move-right" | "move-up" | "move-down"

type Color = "red" | "blue";
type Size = "small" | "large";
type Variant = `${Size}-${Color}`;
// "small-red" | "small-blue" | "large-red" | "large-blue"
```

### Building Event Names

```typescript
type EventName<T extends string> = `on${Capitalize<T>}`;

type ClickEvent = EventName<"click">;    // "onClick"
type ChangeEvent = EventName<"change">;  // "onChange"

// Full event handler types
type Entity = "user" | "post" | "comment";
type Action = "create" | "update" | "delete";
type EventType = `${Entity}:${Action}`;
// "user:create" | "user:update" | "user:delete" | 
// "post:create" | "post:update" | "post:delete" |
// "comment:create" | "comment:update" | "comment:delete"
```

### String Manipulation Types

TypeScript provides built-in string manipulation types:

```typescript
// Uppercase<T> - Convert to uppercase
type Upper = Uppercase<"hello">;  // "HELLO"

// Lowercase<T> - Convert to lowercase
type Lower = Lowercase<"HELLO">;  // "hello"

// Capitalize<T> - Capitalize first letter
type Cap = Capitalize<"hello">;   // "Hello"

// Uncapitalize<T> - Lowercase first letter
type Uncap = Uncapitalize<"Hello">;  // "hello"
```

### Practical Examples

```typescript
// CSS property to camelCase
type CSSProperty = "background-color" | "font-size" | "margin-top";

// Getter method names
type Getters<T> = {
    [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface Person {
    name: string;
    age: number;
}

type PersonGetters = Getters<Person>;
// {
//     getName: () => string;
//     getAge: () => number;
// }

// API endpoints
type Resource = "users" | "posts" | "comments";
type Method = "get" | "create" | "update" | "delete";
type Endpoint = `/${Resource}` | `/${Resource}/:id`;
// "/users" | "/users/:id" | "/posts" | "/posts/:id" | ...
```

### Inferring from Template Literals

```typescript
// Extract parts of a string pattern
type ExtractRouteParams<T extends string> = 
    T extends `${infer Start}:${infer Param}/${infer Rest}`
        ? Param | ExtractRouteParams<`${Start}${Rest}`>
        : T extends `${infer Start}:${infer Param}`
            ? Param
            : never;

type Params = ExtractRouteParams<"/users/:userId/posts/:postId">;
// "userId" | "postId"

// Parse event strings
type ParseEvent<T extends string> = 
    T extends `${infer Entity}:${infer Action}`
        ? { entity: Entity; action: Action }
        : never;

type Event = ParseEvent<"user:created">;
// { entity: "user"; action: "created" }
```

---

## Mapped Types

Mapped types create new types by transforming properties of an existing type.

### Basic Syntax

```typescript
// Syntax: { [K in keyof T]: NewType }

type Readonly<T> = {
    readonly [K in keyof T]: T[K];
};

type Optional<T> = {
    [K in keyof T]?: T[K];
};

interface User {
    id: number;
    name: string;
}

type ReadonlyUser = Readonly<User>;
// { readonly id: number; readonly name: string; }

type OptionalUser = Optional<User>;
// { id?: number; name?: string; }
```

### Modifying Property Modifiers

```typescript
// Add readonly
type AddReadonly<T> = {
    readonly [K in keyof T]: T[K];
};

// Remove readonly (with -)
type RemoveReadonly<T> = {
    -readonly [K in keyof T]: T[K];
};

// Add optional
type AddOptional<T> = {
    [K in keyof T]?: T[K];
};

// Remove optional (with -)
type RemoveOptional<T> = {
    [K in keyof T]-?: T[K];
};

interface Config {
    readonly host: string;
    readonly port?: number;
}

type MutableConfig = RemoveReadonly<Config>;
// { host: string; port?: number; }

type RequiredConfig = RemoveOptional<Config>;
// { readonly host: string; readonly port: number; }
```

### Transforming Property Types

```typescript
// Make all properties nullable
type Nullable<T> = {
    [K in keyof T]: T[K] | null;
};

// Wrap all properties in Promise
type Async<T> = {
    [K in keyof T]: Promise<T[K]>;
};

// Convert all properties to getters
type Getters<T> = {
    [K in keyof T]: () => T[K];
};

interface Data {
    id: number;
    name: string;
}

type NullableData = Nullable<Data>;
// { id: number | null; name: string | null; }

type AsyncData = Async<Data>;
// { id: Promise<number>; name: Promise<string>; }

type DataGetters = Getters<Data>;
// { id: () => number; name: () => string; }
```

### Filtering Properties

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
// { name: string; email: string; }

// Only include properties of a specific type
type PropsOfType<T, U> = {
    [K in keyof T as T[K] extends U ? K : never]: T[K];
};

type NumberProps = PropsOfType<Mixed, number>;
// { id: number; }
```

---

## Key Remapping (as clause)

The `as` clause lets you rename keys during mapping.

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
// { HOST: string; PORT: number; }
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
// {
//     getName: () => string;
//     getAge: () => number;
// }

type PersonSetters = Setters<Person>;
// {
//     setName: (value: string) => void;
//     setAge: (value: number) => void;
// }

// Combine both
type PersonAccessors = Getters<Person> & Setters<Person>;
```

### Filtering Keys with as

```typescript
// Exclude specific keys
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
// { id: number; name: string; email: string; }

// Only include keys starting with specific prefix
type StartsWith<T, Prefix extends string> = {
    [K in keyof T as K extends `${Prefix}${string}` ? K : never]: T[K];
};

interface API {
    getUsers: () => void;
    getUser: () => void;
    createUser: () => void;
    deleteUser: () => void;
}

type GetMethods = StartsWith<API, "get">;
// { getUsers: () => void; getUser: () => void; }
```

### Transforming Keys

```typescript
// Remove prefix from keys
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
// {
//     clickHandler: () => void;
//     changeHandler: () => void;
//     submitHandler: () => void;
// }
```

---

## Recursive Types

Recursive types reference themselves, useful for nested data structures.

### Basic Recursive Types

```typescript
// JSON type (can nest arbitrarily deep)
type JSONValue = 
    | string 
    | number 
    | boolean 
    | null 
    | JSONValue[] 
    | { [key: string]: JSONValue };

const data: JSONValue = {
    name: "John",
    age: 30,
    address: {
        city: "NYC",
        zip: 10001
    },
    hobbies: ["reading", "gaming"]
};
```

### Deep Readonly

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
```

### Deep Partial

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
```

### Flatten Nested Object

```typescript
type FlattenObject<T, Prefix extends string = ""> = {
    [K in keyof T as T[K] extends object
        ? keyof FlattenObject<T[K], `${Prefix}${string & K}.`>
        : `${Prefix}${string & K}`
    ]: T[K] extends object ? never : T[K];
};
```

---

## Combining Patterns

### Event Emitter Type

```typescript
type EventMap = {
    click: { x: number; y: number };
    change: { value: string };
    submit: { data: FormData };
};

type EventHandlers<T> = {
    [K in keyof T as `on${Capitalize<string & K>}`]: (event: T[K]) => void;
};

type Handlers = EventHandlers<EventMap>;
// {
//     onClick: (event: { x: number; y: number }) => void;
//     onChange: (event: { value: string }) => void;
//     onSubmit: (event: { data: FormData }) => void;
// }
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
// {
//     setName: (value: string) => Builder<User>;
//     setEmail: (value: string) => Builder<User>;
//     setAge: (value: number) => Builder<User>;
//     build: () => User;
// }
```

### API Response Type

```typescript
type APIResponse<T> = 
    | { status: "success"; data: T; error: never }
    | { status: "error"; data: never; error: string };

type UserResponse = APIResponse<{ id: number; name: string }>;

function handleResponse(response: UserResponse): void {
    if (response.status === "success") {
        console.log(response.data.name);  // Type-safe access
    } else {
        console.error(response.error);
    }
}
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
