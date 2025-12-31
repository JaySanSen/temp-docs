# Advanced Type Patterns Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Advanced Types](../documentation/24-advanced-types.md)

Quick reference for conditional types, template literal types, and mapped types.

---

## What Problem These Patterns Solve

- **Conditional Types**: Choose types based on conditions (type-level if/else)
- **Template Literal Types**: Manipulate and build string types
- **Mapped Types**: Transform all properties of a type systematically

These patterns reduce code duplication and enable powerful type transformations.

---

## Conditional Types

Syntax: `T extends U ? X : Y`

```typescript
// Basic conditional
type IsString<T> = T extends string ? true : false;

type A = IsString<"hello">;  // true
type B = IsString<42>;       // false
```

### Common Patterns

```typescript
// Unwrap Promise
type Awaited<T> = T extends Promise<infer R> ? R : T;
type Result = Awaited<Promise<string>>;  // string

// Get array element type
type ElementOf<T> = T extends (infer E)[] ? E : never;
type Item = ElementOf<number[]>;  // number

// Get function return type
type ReturnOf<T> = T extends (...args: any[]) => infer R ? R : never;
type Ret = ReturnOf<() => string>;  // string

// Get function parameters
type ParamsOf<T> = T extends (...args: infer P) => any ? P : never;
type Params = ParamsOf<(a: string, b: number) => void>;
// [a: string, b: number]
```

### The `infer` Keyword

Extract parts of types:

```typescript
// Extract first param
type First<T> = T extends (first: infer F, ...rest: any[]) => any 
    ? F : never;

// Extract Promise inner type
type Inner<T> = T extends Promise<infer U> ? U : T;

// Extract array item type
type Item<T> = T extends (infer I)[] ? I : never;
```

### Distributive Conditionals

Unions distribute automatically:

```typescript
type ToArray<T> = T extends any ? T[] : never;

type Result = ToArray<string | number>;
// string[] | number[]  (distributed)

// Prevent distribution with brackets
type ToArraySingle<T> = [T] extends [any] ? T[] : never;
type Result2 = ToArraySingle<string | number>;
// (string | number)[]  (not distributed)
```

### Filtering Types

```typescript
// Remove null/undefined
type NonNull<T> = T extends null | undefined ? never : T;
type Clean = NonNull<string | null>;  // string

// Extract specific types
type OnlyStrings<T> = T extends string ? T : never;
type Strs = OnlyStrings<"a" | 1 | "b">;  // "a" | "b"
```

---

## Template Literal Types

Build string types with template syntax:

```typescript
type Greeting = `Hello, ${string}`;
type Event = `on${Capitalize<string>}`;
```

### Combining Types

```typescript
type Direction = "left" | "right" | "up" | "down";
type Move = `move-${Direction}`;
// "move-left" | "move-right" | "move-up" | "move-down"

type Size = "sm" | "md" | "lg";
type Color = "red" | "blue";
type Class = `${Size}-${Color}`;
// "sm-red" | "sm-blue" | "md-red" | "md-blue" | "lg-red" | "lg-blue"
```

### Built-in String Types

```typescript
Uppercase<"hello">     // "HELLO"
Lowercase<"HELLO">     // "hello"
Capitalize<"hello">    // "Hello"
Uncapitalize<"Hello">  // "hello"
```

### Event Handler Names

```typescript
type EventName<T extends string> = `on${Capitalize<T>}`;

type Click = EventName<"click">;    // "onClick"
type Change = EventName<"change">;  // "onChange"
```

### Extracting from Strings

```typescript
type GetEntity<T> = T extends `${infer E}:${string}` ? E : never;
type Entity = GetEntity<"user:created">;  // "user"

type GetAction<T> = T extends `${string}:${infer A}` ? A : never;
type Action = GetAction<"user:created">;  // "created"
```

---

## Mapped Types

Transform all properties:

```typescript
// Basic syntax
type Mapped<T> = {
    [K in keyof T]: NewType;
};
```

### Common Transforms

```typescript
// Make all readonly
type Readonly<T> = {
    readonly [K in keyof T]: T[K];
};

// Make all optional
type Partial<T> = {
    [K in keyof T]?: T[K];
};

// Make all required
type Required<T> = {
    [K in keyof T]-?: T[K];
};

// Make all mutable
type Mutable<T> = {
    -readonly [K in keyof T]: T[K];
};
```

### Transform Property Types

```typescript
// Make nullable
type Nullable<T> = {
    [K in keyof T]: T[K] | null;
};

// Wrap in Promise
type Async<T> = {
    [K in keyof T]: Promise<T[K]>;
};

// Convert to getters
type Getters<T> = {
    [K in keyof T]: () => T[K];
};

interface User {
    name: string;
    age: number;
}

type NullUser = Nullable<User>;
// { name: string | null; age: number | null }

type AsyncUser = Async<User>;
// { name: Promise<string>; age: Promise<number> }
```

---

## Key Remapping (as clause)

Rename keys during mapping:

```typescript
// Uppercase all keys
type UpperKeys<T> = {
    [K in keyof T as Uppercase<string & K>]: T[K];
};

interface Config {
    host: string;
    port: number;
}

type Upper = UpperKeys<Config>;
// { HOST: string; PORT: number }
```

### Create Getters/Setters

```typescript
type Getters<T> = {
    [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type Setters<T> = {
    [K in keyof T as `set${Capitalize<string & K>}`]: (v: T[K]) => void;
};

interface Person {
    name: string;
    age: number;
}

type PersonGetters = Getters<Person>;
// { getName: () => string; getAge: () => number }
```

### Filter Keys

```typescript
// Remove keys returning never
type OnlyStrings<T> = {
    [K in keyof T as T[K] extends string ? K : never]: T[K];
};

interface Mixed {
    id: number;
    name: string;
    email: string;
}

type StringProps = OnlyStrings<Mixed>;
// { name: string; email: string }
```

### Exclude Specific Keys

```typescript
type OmitKey<T, K> = {
    [P in keyof T as P extends K ? never : P]: T[P];
};

type NoPassword = OmitKey<User, "password">;
```

---

## Recursive Types

For nested structures:

```typescript
// Deep readonly
type DeepReadonly<T> = T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
    : T;

// Deep partial
type DeepPartial<T> = T extends object
    ? { [K in keyof T]?: DeepPartial<T[K]> }
    : T;

// JSON value type
type JSONValue = 
    | string 
    | number 
    | boolean 
    | null 
    | JSONValue[] 
    | { [k: string]: JSONValue };
```

---

## Built-in Utility Types

| Type | Description |
|------|-------------|
| `Partial<T>` | All properties optional |
| `Required<T>` | All properties required |
| `Readonly<T>` | All properties readonly |
| `Record<K, V>` | Object with keys K, values V |
| `Pick<T, K>` | Only include keys K |
| `Omit<T, K>` | Exclude keys K |
| `Exclude<T, U>` | Remove U from union T |
| `Extract<T, U>` | Keep only U from union T |
| `NonNullable<T>` | Remove null/undefined |
| `ReturnType<T>` | Function return type |
| `Parameters<T>` | Function parameter types |
| `Awaited<T>` | Unwrap Promise type |

---

## Common Recipes

### Event Handler Map

```typescript
type Events = {
    click: { x: number; y: number };
    change: { value: string };
};

type Handlers<T> = {
    [K in keyof T as `on${Capitalize<string & K>}`]: (e: T[K]) => void;
};

type EventHandlers = Handlers<Events>;
// { onClick: (e: {...}) => void; onChange: (e: {...}) => void }
```

### API Endpoints

```typescript
type Resource = "users" | "posts";
type Method = "get" | "post" | "put" | "delete";

type Endpoint = `/${Resource}` | `/${Resource}/:id`;
type APIMethod = `${Uppercase<Method>} ${Endpoint}`;
```

### Form Field Names

```typescript
type FormFields<T> = {
    [K in keyof T as `${string & K}Field`]: {
        value: T[K];
        error?: string;
    };
};
```

---

## Quick Reference

```typescript
// Conditional
T extends U ? X : Y

// Infer
T extends Promise<infer R> ? R : T

// Template literal
`prefix${Type}suffix`

// Mapped type
{ [K in keyof T]: T[K] }

// Key remapping
{ [K in keyof T as NewKey]: T[K] }

// Modifiers
{ readonly [K in keyof T]: T[K] }   // Add readonly
{ -readonly [K in keyof T]: T[K] }  // Remove readonly
{ [K in keyof T]?: T[K] }           // Add optional
{ [K in keyof T]-?: T[K] }          // Remove optional
```

---

## Key Points

- Conditional types enable type-level logic
- `infer` extracts types from patterns
- Template literals build string types
- Mapped types transform all properties
- Use `as` to rename or filter keys
- Combine patterns for powerful transformations
