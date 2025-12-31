# Enums Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Enums](../documentation/11-enums.md)

Quick reference for TypeScript enums: what they are, how they compile, and when to use alternatives.

---

## What Problem Enums Solve

In JavaScript, you often represent a fixed set of options using “magic strings” or “magic numbers”.

- JavaScript behavior: any string is allowed, so typos slip through ("ACTVE" vs "ACTIVE").
- TypeScript improvement: enums give you a **named set of allowed values** and autocomplete.

Important: Most enums generate JavaScript code at runtime (they are not “type-only”).

---

## Types of Enums

- Numeric enums: values are numbers (with optional auto-increment)
- String enums: values are strings (must be explicitly assigned)
- Const enums: inlined at compile time (no runtime object)

---

## Numeric Enums

```ts
// Numeric enum: values start at 0 and auto-increment.
// TypeScript also creates reverse mapping at runtime.
enum Direction {
    Up,    // 0
    Down,  // 1
    Left,  // 2
    Right  // 3
}

// You can use the enum values as numbers.
const d1: Direction = Direction.Up;

// Forward mapping: name -> value
const upValue = Direction.Up; // 0

// Reverse mapping (numeric enums only): value -> name
const upName = Direction[0]; // "Up"

// Without enums, you might pass 99 and nobody stops you.
// With enums, only Direction values are allowed.
```

### Custom Starting Values

```ts
// You can assign explicit numbers.
enum StatusCode {
    OK = 200,
    Created = 201,
    BadRequest = 400,
    NotFound = 404
}

const code: StatusCode = StatusCode.OK;
```

---

## Auto-Increment Details

```ts
// Auto-increment continues from the previous value.
enum Priority {
    Low = 1,
    Medium,   // 2
    High,     // 3
    Critical  // 4
}
```

---

## String Enums

String enums are usually easier to read in logs and debugging.

```ts
// String enum: each member must be initialized.
enum Role {
    Admin = "ADMIN",
    User = "USER",
    Guest = "GUEST"
}

const r: Role = Role.Admin;

// Unlike numeric enums, there is no reverse mapping for string enums.
// Role["ADMIN"] would be undefined.
```

---

## Heterogeneous Enums (Avoid)

Mixing strings and numbers is confusing and rarely worth it.

```ts
// Not recommended: mixing number + string.
enum Mixed {
    No = 0,
    Yes = "YES"
}
```

---

## Enums in Variables, Functions, and Switch

```ts
enum Status {
    Active = "ACTIVE",
    Inactive = "INACTIVE",
    Pending = "PENDING"
}

// Variable typed as the enum.
let userStatus: Status = Status.Active;
userStatus = Status.Inactive;

// userStatus = "ACTIVE";
// Error: "ACTIVE" is a string, not a Status enum value.

function canAccessAdminArea(status: Status): boolean {
    // Only enum values are accepted.
    return status === Status.Active;
}

function handleStatus(status: Status): void {
    // switch is a common way to handle enum branches.
    switch (status) {
        case Status.Active:
            console.log("User is active");
            break;
        case Status.Inactive:
            console.log("User is inactive");
            break;
        case Status.Pending:
            console.log("User is pending");
            break;
    }
}
```

---

## Const Enums

Const enums are erased during compilation (values are inlined).

```ts
// const enum: removed at compile time.
// Good for performance and bundle size.
const enum SmallDirection {
    Up,
    Down,
    Left,
    Right
}

const d: SmallDirection = SmallDirection.Up;

// There is no runtime SmallDirection object, so you cannot iterate it.
// This is the tradeoff.
```

---

## Computed Members (Advanced)

```ts
// Computed numeric values (bit flags).
enum FileAccess {
    None = 0,
    Read = 1 << 1,        // 2
    Write = 1 << 2,       // 4
    ReadWrite = Read | Write // 6
}

const access: FileAccess = FileAccess.ReadWrite;
```

---

## Iterating Over Enums

### Numeric Enum Iteration

```ts
enum Color {
    Red,
    Green,
    Blue
}

// Numeric enums have both numeric and string keys because of reverse mapping.
const names = Object.keys(Color).filter((k) => Number.isNaN(Number(k)));
// names is something like ["Red", "Green", "Blue"]

const values = Object.values(Color).filter((v) => typeof v === "number");
// values is something like [0, 1, 2]
```

### String Enum Iteration

```ts
enum Action {
    Create = "CREATE",
    Read = "READ"
}

const entries = Object.entries(Action);
// entries is [ ["Create", "CREATE"], ["Read", "READ"] ]
```

---

## Alternatives to Enums (Often Preferred)

Enums generate runtime code. If you want “type-only” behavior, consider these.

### 1) String Literal Union (No Runtime Cost)

```ts
// This is only a type; it does not generate JavaScript.
type Direction = "up" | "down" | "left" | "right";

let dir: Direction = "up";
// dir = "UP"; // Error: not allowed
```

### 2) `as const` Object + Derived Union

```ts
// This creates a runtime object and a precise type.
const StatusValues = {
    Active: "ACTIVE",
    Inactive: "INACTIVE",
    Pending: "PENDING"
} as const;

// typeof StatusValues gives the object type.
// keyof typeof StatusValues gives "Active" | "Inactive" | "Pending".
// Indexing gives the values union: "ACTIVE" | "INACTIVE" | "PENDING".
type StatusValue = typeof StatusValues[keyof typeof StatusValues];

let s: StatusValue = StatusValues.Active;
```

---

## When to Use What (Rule of Thumb)

| Scenario | Prefer |
|----------|--------|
| Need reverse mapping value -> name | Numeric enum |
| Want readable runtime values | String enum |
| Want no runtime enum object | `const enum` (careful) |
| Want no runtime cost + maximum type flexibility | String literal union |
| Want values object at runtime + union type from it | `as const` object |

---

## Quick Reference

```ts
// Numeric enum
enum E1 { A, B }

// String enum
enum E2 { A = "A", B = "B" }

// Const enum
const enum E3 { A, B }

// Alternative (type-only)
type E4 = "A" | "B";

// Alternative (runtime object + derived union)
const E5 = { A: "A", B: "B" } as const;
type E5Value = typeof E5[keyof typeof E5];
```
