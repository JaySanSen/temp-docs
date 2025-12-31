# 20. keyof and typeof Operators

[<- Previous: Type Assertions](./19-type-assertions.md) | [Next: Utility Types ->](./21-utility-types.md)

---

## Overview

TypeScript provides operators that work at the type level to create new types from existing ones.

**keyof** - Gets a union of all property keys of a type
**typeof** - Gets the type of a runtime value

These operators enable powerful patterns for type-safe code without repeating type definitions.

---

## keyof Operator

The `keyof` operator takes an object type and produces a union of its keys (as string or number literal types).

### Basic Usage

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type UserKeys = keyof User;
// Result: "id" | "name" | "email"

// Use as parameter type
function getProperty(user: User, key: keyof User) {
    return user[key];
}

const user: User = { id: 1, name: "Alice", email: "alice@example.com" };
getProperty(user, "name");   // OK
getProperty(user, "email");  // OK
// getProperty(user, "age"); // Error: "age" is not in keyof User
```

### With Generic Constraints

```typescript
// Type-safe property access
function getValue<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

const user = { id: 1, name: "Alice", active: true };

const name = getValue(user, "name");     // type: string
const id = getValue(user, "id");         // type: number
const active = getValue(user, "active"); // type: boolean
// getValue(user, "missing");            // Error: "missing" not in keyof
```

### keyof with Index Signatures

```typescript
interface StringMap {
    [key: string]: string;
}

type StringMapKeys = keyof StringMap;
// Result: string | number
// (number because obj[0] is same as obj["0"])

interface NumberMap {
    [key: number]: string;
}

type NumberMapKeys = keyof NumberMap;
// Result: number
```

### keyof with Arrays

```typescript
type ArrayKeys = keyof string[];
// Result: number | "length" | "push" | "pop" | "concat" | ... (all array methods)

// Get just numeric indices
type NumericKeys = keyof [string, number, boolean];
// Result: 0 | 1 | 2 | "length" | array methods...
```

---

## typeof Operator

The `typeof` operator gets the TypeScript type of a runtime value. It works differently than JavaScript's runtime `typeof`.

### Basic Usage

```typescript
const user = {
    id: 1,
    name: "Alice",
    email: "alice@example.com"
};

// Get the type of the user object
type User = typeof user;
// Result: { id: number; name: string; email: string; }

// Now you can use this type elsewhere
function processUser(u: typeof user) {
    console.log(u.name);
}

// Or with a type alias
type UserType = typeof user;
const anotherUser: UserType = { id: 2, name: "Bob", email: "bob@example.com" };
```

### With Functions

```typescript
function createUser(name: string, age: number) {
    return { name, age, createdAt: new Date() };
}

// Get the return type
type CreatedUser = ReturnType<typeof createUser>;
// Result: { name: string; age: number; createdAt: Date; }

// Get the parameter types
type CreateUserParams = Parameters<typeof createUser>;
// Result: [name: string, age: number]
```

### With Constants

```typescript
const COLORS = {
    red: "#ff0000",
    green: "#00ff00",
    blue: "#0000ff"
};

type Colors = typeof COLORS;
// Result: { red: string; green: string; blue: string; }

// Combine with keyof
type ColorName = keyof typeof COLORS;
// Result: "red" | "green" | "blue"

function setColor(name: ColorName) {
    return COLORS[name];
}

setColor("red");     // OK
// setColor("purple"); // Error: not a valid color name
```

### With as const

```typescript
const STATUS = {
    Pending: "PENDING",
    Active: "ACTIVE",
    Done: "DONE"
} as const;

type StatusObject = typeof STATUS;
// Result: { readonly Pending: "PENDING"; readonly Active: "ACTIVE"; readonly Done: "DONE"; }

type StatusKey = keyof typeof STATUS;
// Result: "Pending" | "Active" | "Done"

type StatusValue = typeof STATUS[keyof typeof STATUS];
// Result: "PENDING" | "ACTIVE" | "DONE"

// This is an enum alternative with no runtime overhead
function setStatus(status: StatusValue) { }
setStatus(STATUS.Active);  // OK
setStatus("PENDING");      // OK
```

---

## Indexed Access Types

Use bracket notation to access the type of a specific property.

### Basic Indexed Access

```typescript
interface User {
    id: number;
    name: string;
    address: {
        city: string;
        zip: string;
    };
}

type UserId = User["id"];           // number
type UserName = User["name"];       // string
type UserAddress = User["address"]; // { city: string; zip: string; }
type City = User["address"]["city"]; // string
```

### With Union of Keys

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type IdOrName = User["id" | "name"];
// Result: number | string

type AllValues = User[keyof User];
// Result: number | string (union of all value types)
```

### With Arrays

```typescript
const users = [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" }
];

type Users = typeof users;          // { id: number; name: string; }[]
type User = typeof users[number];   // { id: number; name: string; }
type UserId = typeof users[number]["id"];  // number
```

### Extracting Array Element Type

```typescript
type StringArrayElement = string[][number];  // string
type NumberArrayElement = number[][number];  // number

// With tuple
type Tuple = [string, number, boolean];
type First = Tuple[0];   // string
type Second = Tuple[1];  // number
type Third = Tuple[2];   // boolean
type Any = Tuple[number]; // string | number | boolean
```

---

## Combining keyof and typeof

These operators are frequently used together for powerful patterns.

### Type-Safe Object Access

```typescript
const config = {
    host: "localhost",
    port: 3000,
    ssl: true
};

// Get keys of the actual object
type ConfigKey = keyof typeof config;
// Result: "host" | "port" | "ssl"

function getConfig<K extends keyof typeof config>(key: K): typeof config[K] {
    return config[key];
}

const host = getConfig("host");  // type: string
const port = getConfig("port");  // type: number
const ssl = getConfig("ssl");    // type: boolean
```

### Dynamic Property Setter

```typescript
const settings = {
    theme: "dark",
    fontSize: 14,
    showSidebar: true
};

function updateSetting<K extends keyof typeof settings>(
    key: K,
    value: typeof settings[K]
): void {
    settings[key] = value;
}

updateSetting("theme", "light");     // OK
updateSetting("fontSize", 16);       // OK
updateSetting("showSidebar", false); // OK
// updateSetting("theme", 123);      // Error: number not assignable to string
// updateSetting("unknown", "x");    // Error: "unknown" not in keyof
```

### Enum-Like Pattern

```typescript
const HttpStatus = {
    OK: 200,
    Created: 201,
    BadRequest: 400,
    NotFound: 404,
    ServerError: 500
} as const;

type HttpStatusCode = typeof HttpStatus[keyof typeof HttpStatus];
// Result: 200 | 201 | 400 | 404 | 500

function handleStatus(code: HttpStatusCode) {
    switch (code) {
        case HttpStatus.OK:
            return "Success";
        case HttpStatus.NotFound:
            return "Not found";
        // ... handle other cases
    }
}

handleStatus(200);             // OK
handleStatus(HttpStatus.OK);   // OK
// handleStatus(999);          // Error: not a valid status code
```

---

## Mapped Types with keyof

Create new types by iterating over keys:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

// Make all properties optional (like Partial<T>)
type Optional<T> = {
    [K in keyof T]?: T[K];
};

type OptionalUser = Optional<User>;
// Result: { id?: number; name?: string; email?: string; }

// Make all properties readonly (like Readonly<T>)
type Immutable<T> = {
    readonly [K in keyof T]: T[K];
};

type ImmutableUser = Immutable<User>;
// Result: { readonly id: number; readonly name: string; readonly email: string; }

// Make all properties nullable
type Nullable<T> = {
    [K in keyof T]: T[K] | null;
};

type NullableUser = Nullable<User>;
// Result: { id: number | null; name: string | null; email: string | null; }
```

---

## Practical Examples

### Form Field Types

```typescript
interface FormData {
    username: string;
    password: string;
    rememberMe: boolean;
}

// Validation errors for each field
type FormErrors = {
    [K in keyof FormData]?: string;
};

const errors: FormErrors = {
    username: "Username is required",
    // password is optional
    // rememberMe is optional
};

// Form touched state
type FormTouched = {
    [K in keyof FormData]: boolean;
};

const touched: FormTouched = {
    username: true,
    password: false,
    rememberMe: false
};
```

### API Response Wrapper

```typescript
interface User {
    id: number;
    name: string;
}

// Wrap each property in a loading/error state
type AsyncState<T> = {
    [K in keyof T]: {
        value: T[K] | null;
        loading: boolean;
        error: string | null;
    };
};

type AsyncUser = AsyncState<User>;
// Result: {
//   id: { value: number | null; loading: boolean; error: string | null; };
//   name: { value: string | null; loading: boolean; error: string | null; };
// }
```

### Event Handler Types

```typescript
const eventHandlers = {
    onClick: (x: number, y: number) => { },
    onKeyPress: (key: string) => { },
    onSubmit: (data: FormData) => { }
};

type EventName = keyof typeof eventHandlers;
// Result: "onClick" | "onKeyPress" | "onSubmit"

type ClickHandler = typeof eventHandlers["onClick"];
// Result: (x: number, y: number) => void

// Get parameters for any handler
type ClickParams = Parameters<typeof eventHandlers["onClick"]>;
// Result: [x: number, y: number]
```

---

## Summary

| Operator | Purpose | Example |
|----------|---------|---------|
| `keyof T` | Get union of property keys | `keyof User` -> `"id" \| "name"` |
| `typeof value` | Get type of runtime value | `typeof config` -> type of config |
| `T[K]` | Access property type | `User["id"]` -> `number` |
| `T[keyof T]` | Union of all value types | `User[keyof User]` -> all value types |
| `typeof arr[number]` | Array element type | `typeof users[number]` -> element type |

### Common Patterns

```typescript
// Get object keys as union
type Keys = keyof typeof obj;

// Get object values as union
type Values = typeof obj[keyof typeof obj];

// Create enum-like constant
const Status = { A: "a", B: "b" } as const;
type StatusValue = typeof Status[keyof typeof Status];

// Type-safe property access
function get<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}
```
