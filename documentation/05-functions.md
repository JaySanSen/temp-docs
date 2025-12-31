# 5. Functions in TypeScript

[<- Previous: Conditionals & Loops](./04-conditionals-loops.md) | [Next: Strings ->](./06-strings.md)

**Quick Reference:** [Functions Cheatsheet](../cheatsheets/functions-cheatsheet.md)

---

## Overview

Functions are the building blocks of any application. TypeScript adds type safety to parameters and return values, catching errors at compile time.

**Three ways to define functions:**
1. **Function Declaration** - hoisted, can be called before definition
2. **Function Expression** - assigned to a variable, not hoisted
3. **Arrow Function** - concise syntax, lexical `this` binding

**TypeScript adds:**
- Parameter type annotations (required - TypeScript can't infer these)
- Return type annotations (optional - TypeScript can usually infer these)
- Function overloading for multiple signatures

---

## Function Declaration

The classic way to define a function. Function declarations are "hoisted" - you can call them before they appear in code:

```typescript
function greet(name: string): string {
    return `Hello, ${name}!`;
}

console.log(greet("Sanjay"));  // "Hello, Sanjay!"
```

---

## Arrow Functions

Arrow functions are concise and handle `this` differently (lexically bound to enclosing scope). They're preferred for callbacks and short functions. If the body is a single expression, you can omit braces and `return`:

```typescript
// Full syntax
const add = (a: number, b: number): number => {
    return a + b;
};

// Implicit return (single expression)
const multiply = (a: number, b: number): number => a * b;

// Single parameter (parentheses optional)
const double = (n: number): number => n * 2;
```

---

## Function Expression

A function assigned to a variable. Unlike declarations, these are not hoisted - you must define them before use:

```typescript
const divide = function(a: number, b: number): number {
    return a / b;
};
```

---

## Parameter Types

TypeScript cannot infer parameter types (how would it know what you intend?), so you must annotate them. Parameters can be required, optional, have defaults, or accept variable arguments:

### Required Parameters

By default, all parameters are required. Calling with wrong number of arguments is a compile error:

```typescript
function add(a: number, b: number): number {
    return a + b;
}

add(1, 2);     // OK
// add(1);     // Error: Expected 2 arguments
```

### Optional Parameters

Mark with `?` after the name. Optional parameters must come after required ones. The value is `undefined` if not provided:

```typescript
function greet(name: string, greeting?: string): string {
    return `${greeting || "Hello"}, ${name}!`;
}

greet("Sanjay");           // "Hello, Sanjay!"
greet("Sanjay", "Hi");     // "Hi, Sanjay!"
```

### Default Parameters

Provide a default value with `=`. Unlike optional parameters, you get a real value even when the argument is omitted. Prefer defaults over optionals when you have a sensible fallback:

```typescript
function greet(name: string, greeting: string = "Hello"): string {
    return `${greeting}, ${name}!`;
}

greet("Sanjay");           // "Hello, Sanjay!"
greet("Sanjay", "Hi");     // "Hi, Sanjay!"
```

### Rest Parameters

Use `...` to accept any number of arguments as an array. Must be the last parameter. This replaces the old `arguments` object with proper typing:

```typescript
function sum(...numbers: number[]): number {
    return numbers.reduce((total, n) => total + n, 0);
}

console.log(sum(1, 2, 3, 4, 5));  // 15
```

---

## Return Types

TypeScript can usually infer return types from your code, but explicit annotations help with documentation and catch accidental return type changes:

### Explicit Return Type

Specify after the parameter list with `: type`. Good practice for public APIs:

```typescript
function getNumber(): number {
    return 42;
}
```

### Inferred Return Type

TypeScript analyzes all return statements and infers the type. Works well for internal functions:

```typescript
function getNumber() {
    return 42;  // TypeScript infers: number
}
```

### void - No Return Value

Use `void` when a function performs an action but doesn't return anything. Different from `undefined` - void means "ignore any return value":

```typescript
function logMessage(message: string): void {
    console.log(message);
}
```

### never - Never Returns

```typescript
function throwError(message: string): never {
    throw new Error(message);
}

function infiniteLoop(): never {
    while (true) {}
}
```

---

## Function Type Annotations

You can describe the shape of a function as a type. This is useful for callbacks, higher-order functions, and variables that will hold functions. The syntax is `(params) => returnType`:

```typescript
// Type for the entire function
let mathOp: (a: number, b: number) => number;

mathOp = (a, b) => a + b;
mathOp = (a, b) => a * b;
// mathOp = (a, b) => "hello";  // Error: string not assignable

// As parameter
function calculate(
    a: number,
    b: number,
    operation: (x: number, y: number) => number
): number {
    return operation(a, b);
}

calculate(10, 5, (a, b) => a + b);  // 15
calculate(10, 5, (a, b) => a - b);  // 5
```

---

## Callback Functions

```typescript
function processArray(
    arr: number[],
    callback: (item: number) => void
): void {
    for (const item of arr) {
        callback(item);
    }
}

processArray([1, 2, 3], (num) => console.log(num * 2));
// 2, 4, 6
```

---

## Function Overloading

Define multiple signatures for one function:

```typescript
// Overload signatures
function format(value: string): string;
function format(value: number): string;
function format(value: Date): string;

// Implementation signature
function format(value: string | number | Date): string {
    if (typeof value === "string") {
        return value.toUpperCase();
    } else if (typeof value === "number") {
        return value.toFixed(2);
    } else {
        return value.toISOString();
    }
}

console.log(format("hello"));        // "HELLO"
console.log(format(3.14159));        // "3.14"
console.log(format(new Date()));     // ISO date string
```

---

## Generic Functions

Functions that work with multiple types:

```typescript
function identity<T>(value: T): T {
    return value;
}

const str = identity("hello");  // string
const num = identity(42);       // number

// With arrays
function first<T>(arr: T[]): T | undefined {
    return arr[0];
}

const firstNum = first([1, 2, 3]);     // number | undefined
const firstStr = first(["a", "b"]);    // string | undefined
```

---

## Higher-Order Functions

Functions that take or return functions:

```typescript
// Returns a function
function createMultiplier(factor: number): (n: number) => number {
    return (n: number) => n * factor;
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5));  // 10
console.log(triple(5));  // 15
```

---

## Closures

Functions that remember their scope:

```typescript
function createCounter(): () => number {
    let count = 0;
    return () => {
        count++;
        return count;
    };
}

const counter = createCounter();
console.log(counter());  // 1
console.log(counter());  // 2
console.log(counter());  // 3
```

---

## this in Functions

### Arrow Functions (Lexical this)

```typescript
class Button {
    label: string = "Click me";
    
    // Arrow function preserves 'this'
    handleClick = () => {
        console.log(this.label);  // Works
    }
}
```

### Regular Functions

```typescript
class Button {
    label: string = "Click me";
    
    handleClick() {
        console.log(this.label);  // ⚠️ 'this' may be undefined
    }
}

// Fix with bind
const btn = new Button();
const handler = btn.handleClick.bind(btn);
```

---

## IIFE (Immediately Invoked Function Expression)

```typescript
const result = (() => {
    const secret = "hidden";
    return secret.length;
})();

console.log(result);  // 6
```

---

## Best Practices

1. **Always type parameters** - return types can be inferred
2. **Use arrow functions** for callbacks and methods
3. **Prefer default over optional** when you have a sensible default
4. **Use rest parameters** instead of `arguments` object
5. **Keep functions small** - single responsibility

---

## Quick Reference

```typescript
// Declaration styles
function named(x: number): number { return x; }
const arrow = (x: number): number => x;
const expression = function(x: number): number { return x; };

// Parameter types
function required(x: number) {}
function optional(x?: number) {}
function defaultVal(x: number = 10) {}
function rest(...nums: number[]) {}

// Return types
function returnsValue(): number { return 1; }
function returnsNothing(): void { }
function neverReturns(): never { throw new Error(); }
```

---

[<- Previous: Conditionals & Loops](./04-conditionals-loops.md) | [Next: Strings ->](./06-strings.md)
