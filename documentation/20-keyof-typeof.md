# 20. keyof and typeof Operators

[<- Previous: Type Assertions](./19-type-assertions.md) | [Next: Utility Types ->](./21-utility-types.md)

---

## What Are keyof and typeof?

TypeScript provides special operators that work at the **type level** (not at runtime). They help you create new types from existing ones.

| Operator | What It Does | Result |
|----------|--------------|--------|
| `keyof` | Gets all property names of a type | Union of string literal types |
| `typeof` | Gets the type of a value | The TypeScript type of that value |

**Visual Representation:**

```
keyof User:                          typeof user:
┌──────────────────┐                   ┌──────────────────┐
│ interface User {│                   │ const user = {  │
│   id: number;  │  ─► "id"           │   id: 1,        │  ─► { id: number;
│   name: string;│  ─► "name"         │   name: "Alex", │       name: string;
│   email: string;│ ─► "email"        │   email: "..."  │       email: string; }
└──────────────────┘                   └──────────────────┘

Result: "id" | "name" | "email"      Result: The shape/structure of user
```

**Why These Operators?**
- Avoid repeating type definitions
- Keep types in sync with values
- Create type-safe utility functions
- Build dynamic types from existing code

---

## keyof Operator

The `keyof` operator takes an object type and produces a **union of its keys** (as string or number literal types).

### What keyof Produces

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type UserKeys = keyof User;
// Result: "id" | "name" | "email"

// You can only use values that match these keys
const key1: UserKeys = "id";     // OK
const key2: UserKeys = "name";   // OK
const key3: UserKeys = "email";  // OK
// const key4: UserKeys = "age"; // Error: "age" is not assignable

console.log(`Valid keys: ${key1}, ${key2}, ${key3}`);
// Output: Valid keys: id, name, email
```

### Basic Usage: Type-Safe Property Access

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

// Only allow valid property names
function getProperty(user: User, key: keyof User): string | number {
    return user[key];
}

const user: User = { id: 1, name: "Alex", email: "alex@example.com" };

console.log(getProperty(user, "name"));
// Output: Alex

console.log(getProperty(user, "email"));
// Output: alex@example.com

console.log(getProperty(user, "id"));
// Output: 1

// This would cause a TypeScript error:
// getProperty(user, "age");  // Error: "age" is not in keyof User
```

### With Generic Constraints (Powerful Pattern)

Combining `keyof` with generics creates truly type-safe property access:

```typescript
// T[K] means "the type of property K in object T"
function getValue<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

const user = { id: 1, name: "Alex", active: true };

// TypeScript knows the exact return type!
const name = getValue(user, "name");
console.log(name);             // Output: Alex
console.log(typeof name);      // Output: string (TypeScript knows it's string)

const id = getValue(user, "id");
console.log(id);               // Output: 1
console.log(typeof id);        // Output: number (TypeScript knows it's number)

const active = getValue(user, "active");
console.log(active);           // Output: true
console.log(typeof active);    // Output: boolean (TypeScript knows it's boolean)

// This would cause a TypeScript error:
// getValue(user, "missing");  // Error: "missing" not in keyof typeof user
```

**Why This Is Powerful:**
- The return type changes based on which key you access
- TypeScript prevents accessing non-existent properties
- Works with any object type

### keyof with Index Signatures

When a type has an index signature (allowing any string or number key), keyof gives you the key type:

```typescript
interface StringMap {
    [key: string]: string;
}

type StringMapKeys = keyof StringMap;
// Result: string | number
// Why number? Because obj[0] is the same as obj["0"] in JavaScript

// Usage
const map: StringMap = { hello: "world", foo: "bar" };
const key: StringMapKeys = "hello";  // OK (string)
const key2: StringMapKeys = 42;      // OK (number)

console.log(map[key]);
// Output: world
```

```typescript
interface NumberMap {
    [key: number]: string;
}

type NumberMapKeys = keyof NumberMap;
// Result: number (only number keys allowed)

const numMap: NumberMap = { 0: "first", 1: "second", 2: "third" };
console.log(numMap[0]);
// Output: first
```

### keyof with Arrays

```typescript
// keyof an array type gives you indices plus all array methods
type ArrayKeys = keyof string[];
// Result: number | "length" | "push" | "pop" | "concat" | ... (all array methods)

// For tuples, you get the specific indices
type TupleType = [string, number, boolean];
type TupleKeys = keyof TupleType;
// Result: 0 | 1 | 2 | "length" | array methods...

const tuple: TupleType = ["hello", 42, true];

console.log(tuple[0]);  // Output: hello
console.log(tuple[1]);  // Output: 42
console.log(tuple[2]);  // Output: true
```

---

## typeof Operator

The `typeof` operator gets the TypeScript type of a runtime value. This is different from JavaScript's runtime `typeof` which returns strings like "string" or "object".

### TypeScript typeof vs JavaScript typeof

```typescript
const message = "hello";

// JavaScript typeof (runtime) - returns a string
console.log(typeof message);  
// Output: string

// TypeScript typeof (compile-time) - used in type positions
type MessageType = typeof message;  // string literal type
```

### Basic Usage: Get Type from Value

```typescript
const user = {
    id: 1,
    name: "Alex",
    email: "alex@example.com"
};

// Get the type of the user object
type User = typeof user;
// Result: { id: number; name: string; email: string; }

// Now you can use this type elsewhere
function processUser(u: typeof user): void {
    console.log(`Processing: ${u.name}`);
}

processUser(user);
// Output: Processing: Alex

// Create another variable with the same type
const anotherUser: User = { 
    id: 2, 
    name: "Sam", 
    email: "sam@example.com" 
};

console.log(anotherUser);
// Output: { id: 2, name: "Sam", email: "sam@example.com" }
```

### With Functions

```typescript
function createUser(name: string, age: number) {
    return { 
        name, 
        age, 
        createdAt: new Date() 
    };
}

// Get the return type of the function
type CreatedUser = ReturnType<typeof createUser>;
// Result: { name: string; age: number; createdAt: Date; }

// Get the parameter types as a tuple
type CreateUserParams = Parameters<typeof createUser>;
// Result: [name: string, age: number]

// Use the extracted types
const user: CreatedUser = {
    name: "Alex",
    age: 25,
    createdAt: new Date()
};

console.log(`${user.name} is ${user.age} years old`);
// Output: Alex is 25 years old

// Spread parameters
const params: CreateUserParams = ["Sam", 30];
const newUser = createUser(...params);

console.log(`Created: ${newUser.name}`);
// Output: Created: Sam
```

### With Constants (Common Pattern)

```typescript
const COLORS = {
    red: "#ff0000",
    green: "#00ff00",
    blue: "#0000ff"
};

type Colors = typeof COLORS;
// Result: { red: string; green: string; blue: string; }

// Combine with keyof to get the color names
type ColorName = keyof typeof COLORS;
// Result: "red" | "green" | "blue"

function setColor(name: ColorName): string {
    const hex = COLORS[name];
    console.log(`Setting color ${name} to ${hex}`);
    return hex;
}

setColor("red");
// Output: Setting color red to #ff0000

setColor("blue");
// Output: Setting color blue to #0000ff

// This would cause a TypeScript error:
// setColor("purple");  // Error: "purple" is not in keyof typeof COLORS
```

### With as const (Enum Alternative)

Using `as const` makes all values readonly and literal types. This is a powerful alternative to enums:

```typescript
// Without as const:
const STATUS_NORMAL = {
    Pending: "PENDING",
    Active: "ACTIVE",
    Done: "DONE"
};
type NormalValue = typeof STATUS_NORMAL[keyof typeof STATUS_NORMAL];
// Result: string (too broad!)

// With as const:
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
// Result: "PENDING" | "ACTIVE" | "DONE" (exact literal types!)

// Use as an enum alternative
function setStatus(status: StatusValue): void {
    console.log(`Status set to: ${status}`);
}

setStatus(STATUS.Active);
// Output: Status set to: ACTIVE

setStatus("PENDING");
// Output: Status set to: PENDING

// This would cause an error:
// setStatus("UNKNOWN");  // Error: not in StatusValue
```

---

## Indexed Access Types

Use **bracket notation** to access the type of a specific property. This is like accessing a property on an object, but for types.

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

// Access individual property types
type UserId = User["id"];            // number
type UserName = User["name"];        // string
type UserAddress = User["address"];  // { city: string; zip: string; }

// Access nested properties
type City = User["address"]["city"]; // string

// Use the types
const userId: UserId = 42;
const city: City = "New York";

console.log(`User ${userId} lives in ${city}`);
// Output: User 42 lives in New York
```

### With Union of Keys

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

// Get type of id OR name
type IdOrName = User["id" | "name"];
// Result: number | string

// Get type of ALL values in User
type AllValues = User[keyof User];
// Result: number | string (union of all value types)

const value1: IdOrName = 42;        // number - OK
const value2: IdOrName = "Alex";    // string - OK

console.log(`Values: ${value1}, ${value2}`);
// Output: Values: 42, Alex
```

### With Arrays

You can use `[number]` as an index to get the type of array elements:

```typescript
const users = [
    { id: 1, name: "Alex" },
    { id: 2, name: "Sam" }
];

type Users = typeof users;           // { id: number; name: string; }[]
type User = typeof users[number];    // { id: number; name: string; }
type UserId = typeof users[number]["id"];  // number

// Use the extracted User type
const newUser: User = { id: 3, name: "Jordan" };

console.log(newUser);
// Output: { id: 3, name: "Jordan" }

const userId: UserId = 42;
console.log(`User ID: ${userId}`);
// Output: User ID: 42
```

### Extracting Array Element Type

```typescript
// Use [number] to extract element type from any array
type StringArrayElement = string[][number];  // string
type NumberArrayElement = number[][number];  // number

const element1: StringArrayElement = "hello";
const element2: NumberArrayElement = 42;

console.log(element1, element2);
// Output: hello 42

// With tuple - access specific positions
type Tuple = [string, number, boolean];

type First = Tuple[0];    // string
type Second = Tuple[1];   // number
type Third = Tuple[2];    // boolean
type Any = Tuple[number]; // string | number | boolean (any element)

const first: First = "hello";
const second: Second = 42;
const third: Third = true;

console.log(`Tuple values: ${first}, ${second}, ${third}`);
// Output: Tuple values: hello, 42, true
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

// Type-safe getter with correct return types
function getConfig<K extends keyof typeof config>(key: K): typeof config[K] {
    return config[key];
}

const host = getConfig("host");  // type: string
console.log(`Host: ${host}`);
// Output: Host: localhost

const port = getConfig("port");  // type: number
console.log(`Port: ${port}`);
// Output: Port: 3000

const ssl = getConfig("ssl");    // type: boolean
console.log(`SSL: ${ssl}`);
// Output: SSL: true

// TypeScript error:
// getConfig("unknown");  // Error: "unknown" not in keyof typeof config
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
    console.log(`Updating ${key} to ${value}`);
    settings[key] = value;
}

updateSetting("theme", "light");
// Output: Updating theme to light

updateSetting("fontSize", 16);
// Output: Updating fontSize to 16

updateSetting("showSidebar", false);
// Output: Updating showSidebar to false

console.log(settings);
// Output: { theme: "light", fontSize: 16, showSidebar: false }

// These would cause TypeScript errors:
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

function handleStatus(code: HttpStatusCode): string {
    switch (code) {
        case HttpStatus.OK:
            return "Success";
        case HttpStatus.Created:
            return "Resource created";
        case HttpStatus.NotFound:
            return "Not found";
        case HttpStatus.BadRequest:
            return "Bad request";
        case HttpStatus.ServerError:
            return "Server error";
    }
}

console.log(handleStatus(200));
// Output: Success

console.log(handleStatus(HttpStatus.NotFound));
// Output: Not found

console.log(handleStatus(HttpStatus.Created));
// Output: Resource created

// This would cause a TypeScript error:
// handleStatus(999);  // Error: 999 is not a valid status code
```

---

## Mapped Types with keyof

Create new types by iterating over keys. This is how TypeScript's built-in utility types like `Partial` and `Readonly` work!

### Custom Utility Types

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

const partialUser: OptionalUser = { name: "Alex" };  // id and email are optional
console.log(partialUser);
// Output: { name: "Alex" }
```

```typescript
// Make all properties readonly (like Readonly<T>)
type Immutable<T> = {
    readonly [K in keyof T]: T[K];
};

type ImmutableUser = Immutable<User>;
// Result: { readonly id: number; readonly name: string; readonly email: string; }

const frozen: ImmutableUser = { id: 1, name: "Alex", email: "alex@example.com" };
console.log(frozen.name);
// Output: Alex

// frozen.name = "Sam";  // Error: Cannot assign to 'name' because it is read-only
```

```typescript
// Make all properties nullable
type Nullable<T> = {
    [K in keyof T]: T[K] | null;
};

type NullableUser = Nullable<User>;
// Result: { id: number | null; name: string | null; email: string | null; }

const maybeUser: NullableUser = { id: null, name: "Alex", email: null };
console.log(maybeUser);
// Output: { id: null, name: "Alex", email: null }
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

// Validation errors for each field (all optional)
type FormErrors = {
    [K in keyof FormData]?: string;
};

const errors: FormErrors = {
    username: "Username is required"
    // password and rememberMe errors are optional
};

console.log(errors);
// Output: { username: "Username is required" }

if (errors.username) {
    console.log(`Error: ${errors.username}`);
}
// Output: Error: Username is required

// Form touched state (all required)
type FormTouched = {
    [K in keyof FormData]: boolean;
};

const touched: FormTouched = {
    username: true,
    password: false,
    rememberMe: false
};

console.log(`Username touched: ${touched.username}`);
// Output: Username touched: true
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

// Example usage
const userState: AsyncUser = {
    id: { value: 1, loading: false, error: null },
    name: { value: null, loading: true, error: null }
};

console.log(`ID loaded: ${userState.id.value}`);
// Output: ID loaded: 1

console.log(`Name loading: ${userState.name.loading}`);
// Output: Name loading: true
```

### Event Handler Types

```typescript
const eventHandlers = {
    onClick: (x: number, y: number) => {
        console.log(`Clicked at (${x}, ${y})`);
    },
    onKeyPress: (key: string) => {
        console.log(`Key pressed: ${key}`);
    },
    onSubmit: (data: { field: string }) => {
        console.log(`Submitted: ${data.field}`);
    }
};

type EventName = keyof typeof eventHandlers;
// Result: "onClick" | "onKeyPress" | "onSubmit"

type ClickHandler = typeof eventHandlers["onClick"];
// Result: (x: number, y: number) => void

// Get parameters for any handler
type ClickParams = Parameters<typeof eventHandlers["onClick"]>;
// Result: [x: number, y: number]

// Call handlers with type safety
function triggerEvent<K extends EventName>(
    name: K,
    ...args: Parameters<typeof eventHandlers[K]>
): void {
    const handler = eventHandlers[name] as (...args: unknown[]) => void;
    handler(...args);
}

triggerEvent("onClick", 100, 200);
// Output: Clicked at (100, 200)

triggerEvent("onKeyPress", "Enter");
// Output: Key pressed: Enter

triggerEvent("onSubmit", { field: "test" });
// Output: Submitted: test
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
