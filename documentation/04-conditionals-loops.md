# 4. Conditionals and Loops

[<- Previous: Type Annotations](./03-type-annotations.md) | [Next: Functions ->](./05-functions.md)

---

## Overview

Control flow statements determine which code runs and how many times. TypeScript adds type narrowing - inside conditional blocks, TypeScript knows more specific types based on your checks.

**Conditionals** (which code runs):
- `if/else` - run code based on a condition
- `switch` - compare one value against many cases
- Ternary `? :` - inline conditional expression

**Loops** (how many times code runs):
- `for` - known number of iterations
- `for...of` - iterate over array values
- `for...in` - iterate over object keys
- `while` - repeat while condition is true
- `do...while` - run at least once, then repeat

---

## If-Else Statements

The most basic conditional. The condition is evaluated as truthy/falsy, and the corresponding block runs. TypeScript narrows types inside if blocks based on your checks:

```typescript
const age: number = 25;

if (age < 18) {
    console.log("Minor");
} else if (age < 65) {
    console.log("Adult");
} else {
    console.log("Senior");
}
```

---

## Ternary Operator

A concise inline conditional: `condition ? valueIfTrue : valueIfFalse`. Use for simple assignments. Avoid nesting ternaries - it becomes unreadable:

```typescript
const age = 20;
const status = age >= 18 ? "Adult" : "Minor";

// Nested ternary (avoid for readability)
const category = age < 13 ? "Child" : age < 20 ? "Teen" : "Adult";
```

---

## Switch Statement

Use switch when comparing one value against many possible cases. It's cleaner than multiple if-else chains. Remember: without `break`, execution "falls through" to the next case (sometimes useful, often a bug):

```typescript
const day: string = "Monday";

switch (day) {
    case "Monday":
    case "Tuesday":
    case "Wednesday":
    case "Thursday":
    case "Friday":
        console.log("Weekday");
        break;
    case "Saturday":
    case "Sunday":
        console.log("Weekend");
        break;
    default:
        console.log("Invalid day");
}
```

### Switch with Return

```typescript
function getDayType(day: string): string {
    switch (day) {
        case "Saturday":
        case "Sunday":
            return "Weekend";
        default:
            return "Weekday";
    }
}
```

---

## For Loop

The traditional for loop has three parts: initialization, condition, and increment. Use when you know how many iterations you need or need access to the index:

### Traditional For Loop

```typescript
// Basic for loop
for (let i = 0; i < 5; i++) {
    console.log(i);  // 0, 1, 2, 3, 4
}

// Counting backwards
for (let i = 5; i > 0; i--) {
    console.log(i);  // 5, 4, 3, 2, 1
}

// Step by 2
for (let i = 0; i < 10; i += 2) {
    console.log(i);  // 0, 2, 4, 6, 8
}
```

### For...of Loop (Iterating Values)

The modern way to iterate over arrays, strings, Maps, Sets, and other iterables. Gives you the values directly, not indices. Use this unless you need the index:

```typescript
const fruits = ["apple", "banana", "cherry"];

for (const fruit of fruits) {
    console.log(fruit);  // apple, banana, cherry
}

// With strings
const str = "hello";
for (const char of str) {
    console.log(char);  // h, e, l, l, o
}
```

### For...in Loop (Iterating Keys)

Iterates over the enumerable property keys of an object. **Warning**: For arrays, this gives you string indices ("0", "1", "2"), not numbers. Generally prefer `for...of` for arrays:

```typescript
const person = { name: "Sanjay", age: 25 };

for (const key in person) {
    console.log(`${key}: ${person[key as keyof typeof person]}`);
}
// name: Sanjay
// age: 25

// For arrays (gets indices)
const arr = ["a", "b", "c"];
for (const index in arr) {
    console.log(index);  // "0", "1", "2" (strings!)
}
```

---

## While Loop

```typescript
let count = 0;

while (count < 5) {
    console.log(count);
    count++;
}
// 0, 1, 2, 3, 4
```

---

## Do-While Loop

Executes at least once:

```typescript
let num = 10;

do {
    console.log(num);  // Runs at least once
    num++;
} while (num < 5);
// Output: 10 (runs once even though condition is false)
```

---

## Break and Continue

### break - Exit Loop

```typescript
for (let i = 0; i < 10; i++) {
    if (i === 5) break;  // Stop at 5
    console.log(i);       // 0, 1, 2, 3, 4
}
```

### continue - Skip Iteration

```typescript
for (let i = 0; i < 5; i++) {
    if (i === 2) continue;  // Skip 2
    console.log(i);          // 0, 1, 3, 4
}
```

---

## Labeled Statements

For breaking out of nested loops:

```typescript
outer: for (let i = 0; i < 3; i++) {
    for (let j = 0; j < 3; j++) {
        if (i === 1 && j === 1) {
            break outer;  // Break outer loop
        }
        console.log(i, j);
    }
}
// Output: 0 0, 0 1, 0 2, 1 0
```

---

## Truthiness and Falsiness

Falsy values (evaluate to `false`):
- `false`
- `0`, `-0`
- `""` (empty string)
- `null`
- `undefined`
- `NaN`

```typescript
const value = "";

if (value) {
    console.log("Truthy");
} else {
    console.log("Falsy");  // This runs
}
```

---

## Nullish Coalescing (??)

Returns right side only if left is `null` or `undefined`:

```typescript
const value = null;
const result = value ?? "default";  // "default"

const zero = 0;
const result2 = zero ?? 10;  // 0 (zero is NOT null/undefined)
const result3 = zero || 10;  // 10 (zero is falsy)
```

---

## Optional Chaining (?.)

Safe property access:

```typescript
const user = {
    name: "Sanjay",
    address: null
};

// Without optional chaining (crashes)
// const city = user.address.city;  // Error

// With optional chaining
const city = user.address?.city;  // undefined (safe)

// With methods
const length = user.getName?.();  // undefined if method doesn't exist
```

---

## Type Guards in Conditionals

```typescript
function process(value: string | number) {
    if (typeof value === "string") {
        // TypeScript knows value is string here
        console.log(value.toUpperCase());
    } else {
        // TypeScript knows value is number here
        console.log(value.toFixed(2));
    }
}
```

---

## Quick Reference

| Control Flow | When to Use |
|--------------|-------------|
| `if-else` | Multiple conditions |
| `ternary` | Simple true/false assignment |
| `switch` | Comparing one value to many |
| `for` | Known number of iterations |
| `for...of` | Iterating array values |
| `for...in` | Iterating object keys |
| `while` | Unknown iterations, condition first |
| `do-while` | At least one iteration needed |

---

[<- Previous: Type Annotations](./03-type-annotations.md) | [Next: Functions ->](./05-functions.md)
