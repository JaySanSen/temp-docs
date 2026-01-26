# 11. Enums in TypeScript

[<- Previous: Type Aliases](./10-type-aliases.md) | [Next: Generics ->](./12-generics.md)

**Quick Reference:** [Enums Cheatsheet](../cheatsheets/enums-cheatsheet.md)

---

## What Are Enums?

An enum (short for "enumeration") is a way to define a set of named constants. Instead of using magic numbers or strings scattered throughout your code, you group related values under one name.

**In Plain Words:**
Imagine you're building a traffic light system. Instead of remembering that 0 means red, 1 means yellow, and 2 means green, you create an enum where `TrafficLight.Red`, `TrafficLight.Yellow`, and `TrafficLight.Green` are self-explanatory.

**Visual Representation:**

```
    Without Enum:              With Enum:
    
    status = 0  // What is 0?   status = Status.Pending
    status = 1  // What is 1?   status = Status.Active
    status = 2  // What is 2?   status = Status.Completed
    
    Confusing!                  Self-documenting!
```

**Numeric vs String Enums:**

```
    Numeric Enum:                String Enum:
    ┌──────────┬─────┐            ┌──────────┬───────────┐
    │ Up       │  0  │            │ Up       │ "UP"      │
    ├──────────┼─────┤            ├──────────┼───────────┤
    │ Down     │  1  │            │ Down     │ "DOWN"    │
    ├──────────┼─────┤            ├──────────┼───────────┤
    │ Left     │  2  │            │ Left     │ "LEFT"    │
    ├──────────┼─────┤            ├──────────┼───────────┤
    │ Right    │  3  │            │ Right    │ "RIGHT"   │
    └──────────┴─────┘            └──────────┴───────────┘
    - Has reverse mapping          - More readable in logs
    - Auto-increments              - Must set each value
```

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

**General Syntax:**

```typescript
// Basic numeric enum (starts at 0)
enum EnumName {
    Member1,    // 0
    Member2,    // 1
    Member3     // 2
}

// With custom starting value
enum EnumName {
    Member1 = 100,  // 100
    Member2,        // 101 (auto-increments)
    Member3         // 102
}
```

**Examples:**

```typescript
// Default: starts at 0
enum Direction {
    Up,      // 0
    Down,    // 1
    Left,    // 2
    Right    // 3
}

console.log(Direction.Up);     // Output: 0
console.log(Direction.Right);  // Output: 3

// Custom starting value
enum StatusCode {
    OK = 200,
    Created = 201,
    BadRequest = 400,
    NotFound = 404,
    ServerError = 500
}

console.log(StatusCode.OK);        // Output: 200
console.log(StatusCode.NotFound);  // Output: 404
```

---

## Auto-increment

```typescript
enum Priority {
    Low = 1,
    Medium,   // 2 (auto-increments from 1)
    High,     // 3
    Critical  // 4
}

console.log(Priority.Low);      // Output: 1
console.log(Priority.Medium);   // Output: 2
console.log(Priority.Critical); // Output: 4

// Non-sequential values (no auto-increment between)
enum Ports {
    HTTP = 80,
    HTTPS = 443,
    FTP = 21
}

console.log(Ports.HTTP);   // Output: 80
console.log(Ports.HTTPS);  // Output: 443
```

---

## String Enums

String enums have more readable runtime values. Each member must be explicitly initialized. They're preferred for debugging since the values are meaningful:

**General Syntax:**

```typescript
enum EnumName {
    Member1 = "VALUE1",
    Member2 = "VALUE2",
    Member3 = "VALUE3"
}
```

**Examples:**

```typescript
enum Direction {
    Up = "UP",
    Down = "DOWN",
    Left = "LEFT",
    Right = "RIGHT"
}

console.log(Direction.Up);    // Output: UP
console.log(Direction.Down);  // Output: DOWN

enum Color {
    Red = "#FF0000",
    Green = "#00FF00",
    Blue = "#0000FF"
}

console.log(Color.Red);   // Output: #FF0000
console.log(Color.Blue);  // Output: #0000FF
```

**Why String Enums?**
- Values are human-readable in logs and debugging
- More meaningful than arbitrary numbers
- No accidental collision with other numbers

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
console.log(userStatus);  // Output: ACTIVE

// Can reassign to another enum value
userStatus = Status.Inactive;
console.log(userStatus);  // Output: INACTIVE

// Cannot assign arbitrary string - type safety!
// userStatus = "ACTIVE";  // Error: Type '"ACTIVE"' is not assignable to type 'Status'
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

console.log(checkAccess(Role.Admin));  // Output: true
console.log(checkAccess(Role.User));   // Output: false
console.log(checkAccess(Role.Guest));  // Output: false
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

handleAction(Action.Create);  // Output: Creating...
handleAction(Action.Delete);  // Output: Deleting...
```

---

## Reverse Mapping (Numeric Only)

Numeric enums create a two-way mapping: you can get the name from the value. This is unique to numeric enums - string enums don't have this feature:

**Visual: How Reverse Mapping Works:**

```
    Numeric Enum at Runtime:
    
    Direction = {
        Up: 0,      // Forward: name -> value
        Down: 1,
        Left: 2,
        Right: 3,
        0: "Up",    // Reverse: value -> name
        1: "Down",
        2: "Left",
        3: "Right"
    }
```

**Examples:**

```typescript
enum Direction {
    Up,
    Down,
    Left,
    Right
}

// Forward mapping (name -> value)
console.log(Direction.Up);    // Output: 0
console.log(Direction.Right); // Output: 3

// Reverse mapping (value -> name)
console.log(Direction[0]);    // Output: Up
console.log(Direction[1]);    // Output: Down
console.log(Direction[3]);    // Output: Right

// String enums do NOT have reverse mapping
enum Color {
    Red = "RED"
}
console.log(Color.Red);      // Output: RED
// console.log(Color["RED"]);  // undefined - no reverse mapping!
```

---

## Const Enums

Const enums are completely removed during compilation - values are inlined. This results in smaller, faster code but you lose reverse mapping:

**Visual: Regular Enum vs Const Enum:**

```
    Regular Enum:                     Const Enum:
    
    // TypeScript                     // TypeScript
    enum Direction {                  const enum Direction {
        Up, Down                          Up, Down
    }                                 }
    let d = Direction.Up;             let d = Direction.Up;
    
    // Compiled JavaScript            // Compiled JavaScript
    var Direction;                    var d = 0;  // Inlined!
    (function(Direction) {            
        Direction[0] = "Up";          No enum object created
        Direction[1] = "Down";        Smaller, faster code
        Direction["Up"] = 0;
        Direction["Down"] = 1;
    })(Direction || {});
    var d = Direction.Up;
```

**Examples:**

```typescript
const enum Direction {
    Up,
    Down,
    Left,
    Right
}

let d = Direction.Up;
console.log(d);  // Output: 0

// At compile time, this becomes:
// let d = 0;

// Cannot access const enum at runtime
// console.log(Direction);  // Error: 'const' enums can only be used in property access
```

---

## Computed Members

```typescript
enum FileAccess {
    None,
    Read = 1 << 1,     // 2  (binary: 10)
    Write = 1 << 2,    // 4  (binary: 100)
    ReadWrite = Read | Write,  // 6  (binary: 110)
    Admin = ReadWrite | 1 << 3  // 14 (binary: 1110)
}

console.log(FileAccess.Read);       // Output: 2
console.log(FileAccess.Write);      // Output: 4
console.log(FileAccess.ReadWrite);  // Output: 6
console.log(FileAccess.Admin);      // Output: 14

// Bit flags are useful for permissions
function hasPermission(access: FileAccess, flag: FileAccess): boolean {
    return (access & flag) === flag;
}

console.log(hasPermission(FileAccess.ReadWrite, FileAccess.Read));   // Output: true
console.log(hasPermission(FileAccess.Read, FileAccess.Write));       // Output: false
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
    type: UserType;  // Can only be Admin or Regular
}

const admin: User = {
    name: "Alex",
    type: UserType.Admin
};

console.log(admin.name);  // Output: Alex
console.log(admin.type);  // Output: ADMIN

// Type safety - this would error:
// const invalid: User = { name: "Bob", type: "ADMIN" };  // Error!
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

// Get all names (filter out reverse mapping numbers)
const names = Object.keys(Color).filter(k => isNaN(Number(k)));
console.log(names);  // Output: ["Red", "Green", "Blue"]

// Get all values
const values = Object.values(Color).filter(v => typeof v === "number");
console.log(values);  // Output: [0, 1, 2]

// Why filter? Because numeric enums have both:
// { "Red": 0, "Green": 1, "Blue": 2, 0: "Red", 1: "Green", 2: "Blue" }
```

### String Enum

```typescript
enum Status {
    Active = "ACTIVE",
    Inactive = "INACTIVE"
}

// String enums are simpler - no reverse mapping to filter
const entries = Object.entries(Status);
console.log(entries);  // Output: [["Active", "ACTIVE"], ["Inactive", "INACTIVE"]]

for (const [key, value] of Object.entries(Status)) {
    console.log(`${key}: ${value}`);
}
// Output:
// Active: ACTIVE
// Inactive: INACTIVE
```

---

## Enum Alternatives

### Union of Literal Types (Preferred for Zero Runtime Cost)

```typescript
// Instead of enum, use union type
type Direction = "up" | "down" | "left" | "right";

let dir: Direction = "up";
console.log(dir);  // Output: up

// More type-safe, no runtime overhead!
// dir = "diagonal";  // Error: Type '"diagonal"' is not assignable

// With const object for values (if you need an object)
const Directions = {
    Up: "up",
    Down: "down",
    Left: "left",
    Right: "right"
} as const;

type Direction2 = typeof Directions[keyof typeof Directions];
// Direction2 = "up" | "down" | "left" | "right"

let dir2: Direction2 = Directions.Up;
console.log(dir2);  // Output: up
```

### Const Object

```typescript
const Status = {
    Active: "ACTIVE",
    Inactive: "INACTIVE",
    Pending: "PENDING"
} as const;

type StatusType = typeof Status[keyof typeof Status];
// StatusType = "ACTIVE" | "INACTIVE" | "PENDING"

let status: StatusType = Status.Active;
console.log(status);  // Output: ACTIVE

// Benefits over enum:
// - No runtime code generated
// - Can extend with spread operator
// - Works with JSON directly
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
