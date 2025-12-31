# 2. Variables in TypeScript

[<- Back to Guide](../guide.md) | [Next: Type Annotations ->](./03-type-annotations.md)

---

## Overview

TypeScript has three ways to declare variables: `var`, `let`, and `const`. Understanding the differences is crucial because they behave differently in terms of **scope**, **hoisting**, and **reassignment**.

**Key Concepts:**
- **Scope**: Where a variable is accessible in your code
- **Hoisting**: JavaScript moves declarations to the top of their scope
- **Reassignment**: Whether you can change the variable's value after declaration

---

## Variable Declarations

### var (Avoid)
- Function-scoped
- Can be redeclared
- Hoisted to top of function

```typescript
var x = 10;
var x = 20;  // Allowed (bad practice)
```

### let (Use for mutable)
- Block-scoped
- Cannot be redeclared in same scope
- Can be reassigned

```typescript
let count = 1;
count = 2;       // OK
// let count = 3; // Error: already declared
```

### const (Use for immutable)
- Block-scoped
- Cannot be redeclared
- Cannot be reassigned

```typescript
const PI = 3.14159;
// PI = 3.14;  // Error: Cannot reassign const
```

---

## Block Scope vs Function Scope

**Block scope** means a variable is only accessible within the `{}` where it's declared (if statements, loops, etc.). **Function scope** means a variable is accessible anywhere within the entire function.

This is one of the main reasons `var` causes bugs - it ignores block boundaries:

```typescript
function scopeDemo() {
    if (true) {
        var varVariable = "I'm var";
        let letVariable = "I'm let";
        const constVariable = "I'm const";
    }
    
    console.log(varVariable);   // Works (function scope)
    // console.log(letVariable);   // Error (block scope)
    // console.log(constVariable); // Error (block scope)
}
```

---

## Type Inference

TypeScript is smart enough to figure out types based on the values you assign. This is called **type inference**. You don't always need to write explicit types - TypeScript will infer them from context:

```typescript
let name = "Sanjay";      // inferred as string
let age = 25;             // inferred as number
let isActive = true;      // inferred as boolean

// TypeScript knows the types without explicit annotations
name = 42;  // Error: Type 'number' not assignable to 'string'
```

---

## Explicit Type Annotations

```typescript
let name: string = "Sanjay";
let age: number = 25;
let isStudent: boolean = true;
let data: any = "can be anything";
```

---

## const with Objects and Arrays

**Important distinction**: `const` prevents you from reassigning the variable to a new value, but it does NOT prevent you from modifying the contents of objects or arrays. The variable always points to the same object/array, but that object's properties can change.

```typescript
const person = { name: "Sanjay" };
person.name = "John";    // OK - modifying property
// person = {};          // Error - reassigning const

const numbers = [1, 2, 3];
numbers.push(4);         // OK - modifying array
// numbers = [];         // Error - reassigning const
```

---

## Best Practices

| Situation | Use |
|-----------|-----|
| Value never changes | `const` |
| Value will change | `let` |
| Legacy code only | `var` (avoid) |

### Rules of Thumb

1. **Default to `const`** - makes code predictable
2. **Use `let`** only when you need to reassign
3. **Never use `var`** in modern TypeScript

---

## Variable Naming Conventions

```typescript
// camelCase for variables and functions
let userName: string = "sanjay";
let totalAmount: number = 100;

// PascalCase for classes and interfaces
class UserAccount {}
interface UserProfile {}

// UPPER_SNAKE_CASE for constants
const MAX_RETRIES = 3;
const API_BASE_URL = "https://api.example.com";
```

---

## Quick Reference

```typescript
// Declaration examples
let mutableValue = 10;        // can change
const immutableValue = 20;    // cannot change

// Type inference
let inferred = "hello";       // TypeScript knows it's string

// Explicit types
let explicit: string = "hi";  // we specify the type

// Multiple declarations
let a = 1, b = 2, c = 3;
const x = 10, y = 20;
```

---

[Back to Guide](../guide.md) | [Next: Type Annotations ->](./03-type-annotations.md)
