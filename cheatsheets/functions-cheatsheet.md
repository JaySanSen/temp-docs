# Functions Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Functions](../documentation/05-functions.md)

Quick reference for TypeScript functions: syntax styles, typing rules, and common patterns.

---

## What Problem TypeScript Solves Here

In JavaScript, functions accept **any** arguments unless you manually validate them.
- JavaScript behavior: `add("1", "2")` is valid and results in string concatenation (`"12"`) if your function uses `+`.
- TypeScript improvement: you add parameter and return types, so incorrect calls are caught **before runtime**.

Think of types like **labels on boxes**. A function says: “I only accept boxes labeled `number`.”

---

## 3 Main Ways to Define Functions

### 1) Function Declaration (Hoisted)

```ts
// Function declaration: can be called before it appears in the file (hoisted).
function greet(name: string): string {
    // name is guaranteed to be a string.
    return `Hello, ${name}!`;
}

// This works even if greet is declared later (because declarations are hoisted).
const message = greet("John");
```

### 2) Function Expression (Not Hoisted)

```ts
// Function expression: stored in a variable.
// Not hoisted like a declaration (the variable exists, but not initialized yet).
const divide = function (a: number, b: number): number {
    // Without types, you might pass "0" and cause weird results.
    return a / b;
};

const result = divide(10, 2);
```

### 3) Arrow Function (Concise + Lexical `this`)

```ts
// Arrow function: shorter syntax and it captures `this` from the surrounding scope.
const multiply = (a: number, b: number): number => {
    return a * b;
};

// Implicit return (single expression):
const double = (n: number): number => n * 2;
```

---

## Parameter Types (Required, Optional, Default, Rest)

### Required Parameters

```ts
function add(a: number, b: number): number {
    return a + b;
}

add(1, 2); // OK
// add(1); // Error: Expected 2 arguments
```

### Optional Parameters (`?`)

```ts
// Optional parameter means it can be omitted.
// If omitted, its value is `undefined`.
function greet(name: string, greeting?: string): string {
    // We handle the optional value by providing a fallback.
    const prefix = greeting ?? "Hello";
    return `${prefix}, ${name}!`;
}

greet("John");
// greet("John", 123); // Error: greeting must be a string
```

### Default Parameters

```ts
// Default parameter gives a real value when the argument is omitted.
function greetWithDefault(name: string, greeting: string = "Hello"): string {
    return `${greeting}, ${name}!`;
}

greetWithDefault("John");
greetWithDefault("John", "Hi");
```

### Rest Parameters (`...`)

```ts
// Rest parameters collect many arguments into an array.
function sum(...numbers: number[]): number {
    // Without types, numbers could contain strings and break reduce.
    return numbers.reduce((total, n) => total + n, 0);
}

const total = sum(1, 2, 3, 4);
```

---

## Return Types (`number`, `void`, `never`)

### Explicit Return Type (Good for Public APIs)

```ts
function getMeaningOfLife(): number {
    return 42;
}
```

### Inferred Return Type (Often Fine Internally)

```ts
function getMeaningOfLifeInferred() {
    // TypeScript infers the return type as number.
    return 42;
}
```

### `void` (Return Value Is Ignored)

```ts
function logMessage(message: string): void {
    console.log(message);
    // No return needed.
}
```

### `never` (Function Never Successfully Finishes)

```ts
function fail(message: string): never {
    // This function always throws, so it never returns.
    throw new Error(message);
}

function forever(): never {
    // Infinite loop also never returns.
    while (true) {
        // Intentionally empty.
    }
}
```

---

## Function Types (Typing a Variable as “A Function”) 

```ts
// This describes the function shape: two numbers in, one number out.
let mathOp: (a: number, b: number) => number;

mathOp = (a, b) => a + b;
mathOp = (a, b) => a * b;

// mathOp = (a, b) => "hello";
// Error: string is not assignable to number.
```

---

## Callbacks (Functions as Arguments)

```ts
function processArray(arr: number[], callback: (item: number) => void): void {
    // callback must accept a number.
    for (const item of arr) {
        callback(item);
    }
}

processArray([1, 2, 3], (n) => {
    // n is known to be a number.
    console.log(n * 2);
});
```

---

## Function Overloading (One Name, Multiple Valid Call Signatures)

Why it exists:
- JavaScript can accept different kinds of inputs.
- TypeScript lets you describe those valid inputs precisely.

```ts
// Overload signatures (what callers are allowed to do):
function format(value: string): string;
function format(value: number): string;
function format(value: Date): string;

// Implementation signature (must handle ALL overload cases):
function format(value: string | number | Date): string {
    // We narrow at runtime using typeof / instanceof.
    if (typeof value === "string") {
        return value.toUpperCase();
    }

    if (typeof value === "number") {
        return value.toFixed(2);
    }

    // If not string or number, it must be Date here.
    return value.toISOString();
}

const a = format("hello");
const b = format(3.14159);
const c = format(new Date());

// format(true);
// Error: no overload matches this call.
```

Key idea:
- Callers see overloads.
- The implementation must be compatible with all overloads.

---

## Generic Functions (Preview)

Generics let the function “remember” the type you passed in.

```ts
// T is a placeholder type.
// TypeScript infers T from the argument.
function identity<T>(value: T): T {
    return value;
}

const s = identity("hello");
// s is string (not unknown, not any)

const n = identity(42);
// n is number
```

### Generic Arrow Functions (Same Idea, Arrow Syntax)

```ts
// Generic arrow function: T is inferred from the input.
// This is the arrow-function version of identity<T>.
const identityArrow = <T>(value: T): T => {
    return value;
};

const a1 = identityArrow("hello");
// a1 is string

const a2 = identityArrow(42);
// a2 is number
```

```ts
// Another useful generic arrow function: get the first element.
// The array element type becomes T.
const first = <T>(arr: T[]): T | undefined => {
    return arr[0];
};

const firstNumber = first([10, 20, 30]);
// firstNumber is number | undefined

const firstString = first(["a", "b"]);
// firstString is string | undefined
```

```ts
// TSX note (React): in .tsx files, `<T>` can be confused with JSX.
// Use a trailing comma: `<T,>`.
const identityTsxSafe = <T,>(value: T): T => {
    return value;
};
```

---

## Higher-Order Functions (Take/Return Functions)

```ts
// Returns a function.
function createMultiplier(factor: number): (n: number) => number {
    // The returned function "remembers" factor.
    return (n: number) => n * factor;
}

const times2 = createMultiplier(2);
const result = times2(5); // 10
```

---

## Closures (Functions That Remember State)

```ts
function createCounter(): () => number {
    let count = 0;

    // This inner function closes over the variable count.
    return () => {
        count++;
        return count;
    };
}

const counter = createCounter();
counter(); // 1
counter(); // 2
```

---

## `this` in Functions (Arrow vs Regular)

JavaScript rule of thumb:
- Regular function: `this` depends on *how it is called*.
- Arrow function: `this` is taken from the surrounding scope.

### Arrow Method (Stable `this`)

```ts
class Button {
    label: string = "Click";

    // Arrow property: captures `this` from the instance.
    handleClick = (): void => {
        console.log(this.label);
    };
}

const btn = new Button();
const handler = btn.handleClick;
handler(); // Works because arrow kept the instance `this`.
```

### Regular Method (May Lose `this` When Passed Around)

```ts
class Button {
    label: string = "Click";

    // Regular method: `this` depends on call site.
    handleClick(): void {
        console.log(this.label);
    }
}

const btn = new Button();
const handler = btn.handleClick;

// In strict mode, calling handler() makes `this` undefined.
// handler(); // Runtime error in JS: cannot read properties of undefined

// Fix: bind the method to the instance.
const boundHandler = btn.handleClick.bind(btn);
boundHandler();
```

---

## IIFE (Immediately Invoked Function Expression)

```ts
// IIFE runs immediately and can hide variables in a private scope.
const length = (() => {
    const secret = "hidden";
    return secret.length;
})();

// length is number.
```

---

## Quick Reference

```ts
// Declaration
function named(x: number): number {
    return x;
}

// Expression
const expr = function (x: number): number {
    return x;
};

// Arrow
const arrow = (x: number): number => x;

// Optional
function optional(x?: number): void {
    // x is number | undefined
}

// Default
function defaultVal(x: number = 10): number {
    return x;
}

// Rest
function rest(...nums: number[]): number {
    return nums.length;
}
```
