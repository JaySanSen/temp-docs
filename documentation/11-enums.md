# 11. Enums in TypeScript

[<- Previous: Type Aliases](./10-type-aliases.md) | [Next: Generics ->](./12-generics.md)

**Quick Reference:** [Enums Cheatsheet](../cheatsheets/enums-cheatsheet.md)

---

## Overview

Enums allow you to define a set of named constants. TypeScript supports both numeric and string enums.

**When to use Enums:**
- Fixed set of related values (directions, statuses, roles)
- Need reverse mapping (value -> name) with numeric enums
- Want IDE autocomplete for valid values

**Enum Alternatives:**
- String literal unions: `type Status = "active" | "inactive"` (no runtime cost)
- Object as const: `const Status = { Active: "active" } as const` (flexible)

> **Note:** Enums generate JavaScript code at runtime. If you want zero runtime cost, use string literal unions instead.

---

## Numeric Enums

By default, enum values start at 0 and auto-increment. You can customize the starting value:

```typescript
// Default: starts at 0
enum Direction {
    Up,      // 0
    Down,    // 1
    Left,    // 2
    Right    // 3
}

console.log(Direction.Up);     // 0
console.log(Direction.Right);  // 3

// Custom starting value
enum StatusCode {
    OK = 200,
    Created = 201,
    BadRequest = 400,
    NotFound = 404,
    ServerError = 500
}

console.log(StatusCode.OK);        // 200
console.log(StatusCode.NotFound);  // 404
```

---

## Auto-increment

```typescript
enum Priority {
    Low = 1,
    Medium,   // 2
    High,     // 3
    Critical  // 4
}

// Non-sequential
enum Ports {
    HTTP = 80,
    HTTPS = 443,
    FTP = 21
}
```

---

## String Enums

String enums have more readable runtime values. Each member must be explicitly initialized. They're preferred for debugging since the values are meaningful:

```typescript
enum Direction {
    Up = "UP",
    Down = "DOWN",
    Left = "LEFT",
    Right = "RIGHT"
}

console.log(Direction.Up);  // "UP"

enum Color {
    Red = "#FF0000",
    Green = "#00FF00",
    Blue = "#0000FF"
}

console.log(Color.Red);  // "#FF0000"
```

---

## Heterogeneous Enums (Avoid)

Mixing string and numeric values is technically possible but confusing. Stick to one type:

```typescript
// Mixing string and numeric (not recommended)
enum Mixed {
    No = 0,
    Yes = "YES"
}
```

---

## Using Enums

### In Variables

```typescript
enum Status {
    Active = "ACTIVE",
    Inactive = "INACTIVE",
    Pending = "PENDING"
}

let userStatus: Status = Status.Active;

// Can reassign to another enum value
userStatus = Status.Inactive;

// Cannot assign arbitrary string
// userStatus = "ACTIVE";  // Error
```

### In Functions

```typescript
enum Role {
    Admin = "ADMIN",
    User = "USER",
    Guest = "GUEST"
}

function checkAccess(role: Role): boolean {
    return role === Role.Admin;
}

checkAccess(Role.Admin);  // true
checkAccess(Role.User);   // false
```

### In Switch

```typescript
enum Action {
    Create = "CREATE",
    Read = "READ",
    Update = "UPDATE",
    Delete = "DELETE"
}

function handleAction(action: Action): void {
    switch (action) {
        case Action.Create:
            console.log("Creating...");
            break;
        case Action.Read:
            console.log("Reading...");
            break;
        case Action.Update:
            console.log("Updating...");
            break;
        case Action.Delete:
            console.log("Deleting...");
            break;
    }
}
```

---

## Reverse Mapping (Numeric Only)

Numeric enums create a two-way mapping: you can get the name from the value. This is unique to numeric enums - string enums don't have this feature:

```typescript
enum Direction {
    Up,
    Down,
    Left,
    Right
}

// Forward mapping
console.log(Direction.Up);    // 0

// Reverse mapping
console.log(Direction[0]);    // "Up"
console.log(Direction[1]);    // "Down"

// String enums do NOT have reverse mapping
enum Color {
    Red = "RED"
}
// console.log(Color["RED"]);  // undefined
```

---

## Const Enums

Const enums are completely removed during compilation - values are inlined. This results in smaller, faster code but you lose reverse mapping:

More efficient - inlined at compile time:

```typescript
const enum Direction {
    Up,
    Down,
    Left,
    Right
}

let d = Direction.Up;
// Compiles to: let d = 0;

// No runtime object is created
// console.log(Direction);  // Error
```

---

## Computed Members

```typescript
enum FileAccess {
    None,
    Read = 1 << 1,     // 2
    Write = 1 << 2,    // 4
    ReadWrite = Read | Write,  // 6
    Admin = ReadWrite | 1 << 3  // 14
}

// String length (computed)
enum StringLength {
    Hello = "HELLO".length,  // 5
    World = "WORLD".length   // 5
}
```

---

## Enum as Type

```typescript
enum UserType {
    Admin = "ADMIN",
    Regular = "REGULAR"
}

interface User {
    name: string;
    type: UserType;
}

const admin: User = {
    name: "Sanjay",
    type: UserType.Admin
};
```

---

## Iterating Over Enums

### Numeric Enum

```typescript
enum Color {
    Red,
    Green,
    Blue
}

// Get all names
const names = Object.keys(Color).filter(k => isNaN(Number(k)));
console.log(names);  // ["Red", "Green", "Blue"]

// Get all values
const values = Object.values(Color).filter(v => typeof v === "number");
console.log(values);  // [0, 1, 2]
```

### String Enum

```typescript
enum Status {
    Active = "ACTIVE",
    Inactive = "INACTIVE"
}

const entries = Object.entries(Status);
console.log(entries);  // [["Active", "ACTIVE"], ["Inactive", "INACTIVE"]]

for (const [key, value] of Object.entries(Status)) {
    console.log(`${key}: ${value}`);
}
```

---

## Enum Alternatives

### Union of Literal Types (Preferred)

```typescript
// Instead of enum
type Direction = "up" | "down" | "left" | "right";

let dir: Direction = "up";
// More type-safe, no runtime overhead

// With const object for values
const Directions = {
    Up: "up",
    Down: "down",
    Left: "left",
    Right: "right"
} as const;

type Direction2 = typeof Directions[keyof typeof Directions];
```

### Const Object

```typescript
const Status = {
    Active: "ACTIVE",
    Inactive: "INACTIVE",
    Pending: "PENDING"
} as const;

type StatusType = typeof Status[keyof typeof Status];
// "ACTIVE" | "INACTIVE" | "PENDING"

let status: StatusType = Status.Active;
```

---

## Enum Best Practices

### Do

```typescript
// Use string enums for readability
enum Status {
    Active = "ACTIVE",
    Inactive = "INACTIVE"
}

// Use PascalCase for enum names
enum UserRole {
    Admin,
    User
}

// Use const enum for performance
const enum Direction {
    Up, Down, Left, Right
}
```

### Don't

```typescript
// Don't mix string and number
enum Mixed {
    A = 0,
    B = "B"  // Avoid
}

// Don't use magic numbers
function check(status: number) {
    if (status === 1) { }  // What is 1?
}

// Do use enum
function checkBetter(status: Status) {
    if (status === Status.Active) { }
}
```

---

## When to Use What

| Scenario | Use |
|----------|-----|
| Fixed set of values | Enum |
| Type-safe constants | const enum |
| Need reverse mapping | Numeric enum |
| Readability in logs | String enum |
| No runtime overhead | Union types |
| Need object methods | const object |

---

## Quick Reference

```typescript
// Numeric enum (auto-increment)
enum Direction {
    Up,      // 0
    Down,    // 1
    Left,    // 2
    Right    // 3
}

// String enum
enum Status {
    Active = "ACTIVE",
    Inactive = "INACTIVE"
}

// Const enum (inlined)
const enum Color {
    Red, Green, Blue
}

// Custom values
enum HTTP {
    OK = 200,
    NotFound = 404
}

// Usage
let d: Direction = Direction.Up;
let s: Status = Status.Active;

// Reverse mapping (numeric only)
Direction[0]  // "Up"
```

---

[<- Previous: Type Aliases](./10-type-aliases.md) | [Next: Generics ->](./12-generics.md)
