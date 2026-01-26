# 5. Functions in TypeScript

[<- Previous: Conditionals & Loops](./04-conditionals-loops.md) | [Next: Strings ->](./06-strings.md)

**Quick Reference:** [Functions Cheatsheet](../cheatsheets/functions-cheatsheet.md)

---

## What Is a Function?

A function is a reusable block of code that performs a specific task. Instead of writing the same code repeatedly, you write it once in a function and call that function whenever you need it.

**Visual model:**
```
              +-------------------+
  Input  -->  |     Function      |  -->  Output
 (parameters) |   (does work)     |     (return value)
              +-------------------+

Example:
  add(2, 3)   -->  [adds numbers]  -->  5
```

---

## Overview

Functions are the building blocks of any application. TypeScript adds type safety to parameters and return values, catching errors at compile time.

**Three ways to define functions:**
| Style | Syntax | Hoisted? | Best For |
|-------|--------|----------|----------|
| Function Declaration | `function name() {}` | Yes | Named, reusable functions |
| Function Expression | `const fn = function() {}` | No | Assigning to variables |
| Arrow Function | `const fn = () => {}` | No | Callbacks, short functions |

**TypeScript adds:**
- Parameter type annotations (required - TypeScript cannot infer these)
- Return type annotations (optional - TypeScript can usually infer these)
- Function overloading for multiple signatures

---

## Function Declaration

The classic way to define a function. Function declarations are "hoisted" - you can call them before they appear in code.

**General Syntax:**
```typescript
function functionName(param1: Type1, param2: Type2): ReturnType {
    // function body
    return value;
}
```

**Example with output:**
```typescript
function greet(name: string): string {
    return `Hello, ${name}!`;
}

console.log(greet("World"));
// Output: Hello, World!

console.log(greet("TypeScript"));
// Output: Hello, TypeScript!

// Hoisting works - can call before definition
console.log(add(2, 3));
// Output: 5

function add(a: number, b: number): number {
    return a + b;
}
```

---

## Arrow Functions

Arrow functions are concise and handle `this` differently (lexically bound to enclosing scope). They are preferred for callbacks and short functions.

**General Syntax:**
```typescript
// Full syntax
const functionName = (param1: Type1, param2: Type2): ReturnType => {
    // function body
    return value;
};

// Implicit return (single expression - no braces, no return keyword)
const functionName = (param1: Type1, param2: Type2): ReturnType => expression;

// Single parameter (parentheses optional)
const functionName = (param: Type): ReturnType => expression;
```

**All syntax variations with outputs:**
```typescript
// Full syntax with braces and return
const add = (a: number, b: number): number => {
    return a + b;
};
console.log(add(2, 3));
// Output: 5

// Implicit return (single expression)
const multiply = (a: number, b: number): number => a * b;
console.log(multiply(4, 5));
// Output: 20

// Single parameter (parentheses optional but recommended with types)
const double = (n: number): number => n * 2;
console.log(double(7));
// Output: 14

// No parameters
const getTimestamp = (): number => Date.now();
console.log(typeof getTimestamp());
// Output: number

// Returning an object (wrap in parentheses)
const createUser = (name: string): { name: string; id: number } => ({
    name: name,
    id: Math.random()
});
console.log(createUser("Alice").name);
// Output: Alice
```

---

## Function Expression

A function assigned to a variable. Unlike declarations, these are not hoisted - you must define them before use.

**General Syntax:**
```typescript
const functionName = function(param1: Type1, param2: Type2): ReturnType {
    // function body
    return value;
};
```

**Example with output:**
```typescript
const divide = function(a: number, b: number): number {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }
    return a / b;
};

console.log(divide(10, 2));
// Output: 5

console.log(divide(15, 3));
// Output: 5

// Named function expression (useful for recursion and stack traces)
const factorial = function fact(n: number): number {
    if (n <= 1) return 1;
    return n * fact(n - 1);
};

console.log(factorial(5));
// Output: 120
```

---

## Parameter Types

TypeScript cannot infer parameter types (how would it know what you intend?), so you must annotate them. Parameters can be required, optional, have defaults, or accept variable arguments.

**Visual model:**
```
function example(required, optional?, withDefault = value, ...rest)
                    |          |            |              |
                    v          v            v              v
                 Must pass   Can omit    Can omit      Any number
                             (undefined) (uses default) (as array)
```

### Required Parameters

By default, all parameters are required. Calling with wrong number of arguments is a compile error:

```typescript
function add(a: number, b: number): number {
    return a + b;
}

console.log(add(1, 2));
// Output: 3

console.log(add(10, 20));
// Output: 30

// add(1);        // Error: Expected 2 arguments, but got 1
// add(1, 2, 3);  // Error: Expected 2 arguments, but got 3
```

### Optional Parameters

Mark with `?` after the name. Optional parameters must come after required ones. The value is `undefined` if not provided:

**Syntax:** `paramName?: Type`

```typescript
function greet(name: string, greeting?: string): string {
    return `${greeting || "Hello"}, ${name}!`;
}

console.log(greet("World"));
// Output: Hello, World!

console.log(greet("World", "Hi"));
// Output: Hi, World!

console.log(greet("World", "Good morning"));
// Output: Good morning, World!

// Multiple optional parameters
function createMessage(text: string, prefix?: string, suffix?: string): string {
    let result = text;
    if (prefix) result = prefix + " " + result;
    if (suffix) result = result + " " + suffix;
    return result;
}

console.log(createMessage("Hello"));
// Output: Hello

console.log(createMessage("Hello", ">>>"));
// Output: >>> Hello

console.log(createMessage("Hello", ">>>", "<<<"));
// Output: >>> Hello <<<
```

### Default Parameters

Provide a default value with `=`. Unlike optional parameters, you get a real value even when the argument is omitted. Prefer defaults over optionals when you have a sensible fallback.

**Syntax:** `paramName: Type = defaultValue`

```typescript
function greet(name: string, greeting: string = "Hello"): string {
    return `${greeting}, ${name}!`;
}

console.log(greet("World"));
// Output: Hello, World!

console.log(greet("World", "Hi"));
// Output: Hi, World!

// Default can be an expression
function createId(prefix: string = "id", timestamp: number = Date.now()): string {
    return `${prefix}_${timestamp}`;
}

console.log(createId());
// Output: id_1706284800000 (example timestamp)

console.log(createId("user"));
// Output: user_1706284800000

// Default with object destructuring
function configure(options: { timeout?: number; retries?: number } = {}): void {
    const timeout = options.timeout ?? 5000;
    const retries = options.retries ?? 3;
    console.log(`Timeout: ${timeout}, Retries: ${retries}`);
}

configure();
// Output: Timeout: 5000, Retries: 3

configure({ timeout: 10000 });
// Output: Timeout: 10000, Retries: 3
```

### Rest Parameters

Use `...` to accept any number of arguments as an array. Must be the last parameter. This replaces the old `arguments` object with proper typing.

**Syntax:** `...paramName: Type[]`

```typescript
function sum(...numbers: number[]): number {
    return numbers.reduce((total, n) => total + n, 0);
}

console.log(sum(1, 2, 3, 4, 5));
// Output: 15

console.log(sum(10, 20));
// Output: 30

console.log(sum());
// Output: 0

// Rest with other parameters
function logMessages(prefix: string, ...messages: string[]): void {
    messages.forEach(msg => console.log(`${prefix}: ${msg}`));
}

logMessages("INFO", "Started", "Processing", "Done");
// Output: INFO: Started
// Output: INFO: Processing
// Output: INFO: Done

// Typed tuple rest parameters
function padLeft(padding: number, ...strings: string[]): string[] {
    const pad = " ".repeat(padding);
    return strings.map(s => pad + s);
}

console.log(padLeft(4, "Hello", "World"));
// Output: ["    Hello", "    World"]
```

---

## Return Types

TypeScript can usually infer return types from your code, but explicit annotations help with documentation and catch accidental return type changes.

**Visual model:**
```
function example(): ReturnType {
                    ^^^^^^^^^^^
                    Explicit return type annotation
}

function example() {
    return value;   // TypeScript infers type from this
}
```

### Explicit Return Type

Specify after the parameter list with `: type`. Good practice for public APIs:

```typescript
function getNumber(): number {
    return 42;
}

console.log(getNumber());
// Output: 42

// Multiple return statements - all must match the declared type
function getStatus(code: number): string {
    if (code === 200) return "OK";
    if (code === 404) return "Not Found";
    return "Unknown";
}

console.log(getStatus(200));
// Output: OK

console.log(getStatus(500));
// Output: Unknown
```

### Inferred Return Type

TypeScript analyzes all return statements and infers the type. Works well for internal functions:

```typescript
function getNumber() {
    return 42;  // TypeScript infers: number
}

function getMessage(success: boolean) {
    if (success) {
        return "Success";   // string
    }
    return "Failed";        // string
}   // Inferred: string

// Multiple return types get unified
function getValue(useNumber: boolean) {
    if (useNumber) return 42;
    return "forty-two";
}   // Inferred: number | string
```

### void - No Return Value

Use `void` when a function performs an action but does not return anything. Different from `undefined` - void means "ignore any return value":

```typescript
function logMessage(message: string): void {
    console.log(message);
}

logMessage("Hello!");
// Output: Hello!

const result = logMessage("Test");
console.log(result);
// Output: undefined

// void functions can have early returns (but no value)
function logIfPositive(n: number): void {
    if (n <= 0) return;  // Early return, no value
    console.log(n);
}

logIfPositive(5);
// Output: 5

logIfPositive(-3);
// (no output)
```

### never - Never Returns

Use `never` for functions that never complete normally - they either throw an error or run forever:

```typescript
function throwError(message: string): never {
    throw new Error(message);
}

// This function never returns normally
try {
    throwError("Something went wrong");
} catch (e) {
    console.log((e as Error).message);
}
// Output: Something went wrong

function infiniteLoop(): never {
    while (true) {
        // Never exits
    }
}

// never is useful for exhaustive checks
type Color = "red" | "green" | "blue";

function getColorCode(color: Color): string {
    switch (color) {
        case "red": return "#FF0000";
        case "green": return "#00FF00";
        case "blue": return "#0000FF";
        default:
            const _exhaustive: never = color;
            throw new Error(`Unknown color: ${_exhaustive}`);
    }
}

console.log(getColorCode("red"));
// Output: #FF0000
```

---

## Function Type Annotations

You can describe the shape of a function as a type. This is useful for callbacks, higher-order functions, and variables that will hold functions.

**All syntax variations:**
```typescript
// 1. Inline function type
let fn: (a: number, b: number) => number;

// 2. Type alias for function
type MathOperation = (a: number, b: number) => number;

// 3. Interface with call signature
interface MathFunc {
    (a: number, b: number): number;
}

// 4. Interface with call signature + properties
interface FunctionWithProps {
    (x: number): number;
    description: string;
}

// 5. Object type with method
interface Calculator {
    add(a: number, b: number): number;       // Method shorthand
    subtract: (a: number, b: number) => number;  // Property with function type
}
```

**Examples with outputs:**
```typescript
// Type alias approach (most common)
type MathOperation = (a: number, b: number) => number;

let mathOp: MathOperation;

mathOp = (a, b) => a + b;  // No need to re-annotate params
console.log(mathOp(5, 3));
// Output: 8

mathOp = (a, b) => a * b;
console.log(mathOp(5, 3));
// Output: 15

// mathOp = (a, b) => "hello";  // Error: string not assignable to number

// Interface approach
interface StringTransform {
    (input: string): string;
}

const toUpper: StringTransform = (s) => s.toUpperCase();
const toLower: StringTransform = (s) => s.toLowerCase();

console.log(toUpper("hello"));
// Output: HELLO

console.log(toLower("WORLD"));
// Output: world

// Function as parameter
function calculate(
    a: number,
    b: number,
    operation: (x: number, y: number) => number
): number {
    return operation(a, b);
}

console.log(calculate(10, 5, (a, b) => a + b));
// Output: 15

console.log(calculate(10, 5, (a, b) => a - b));
// Output: 5

console.log(calculate(10, 5, (a, b) => a / b));
// Output: 2
```

---

## Callback Functions

Callbacks are functions passed to other functions to be called later. TypeScript ensures the callback signature matches what is expected.

**Common callback patterns:**
```typescript
// Simple callback
type Callback = () => void;

// Callback with data
type DataCallback<T> = (data: T) => void;

// Node.js style error-first callback
type NodeCallback<T> = (error: Error | null, data?: T) => void;

// Event handler callback
type EventHandler = (event: { type: string; target: unknown }) => void;
```

**Examples with outputs:**
```typescript
function processArray(
    arr: number[],
    callback: (item: number, index: number) => void
): void {
    for (let i = 0; i < arr.length; i++) {
        callback(arr[i], i);
    }
}

processArray([10, 20, 30], (num, idx) => {
    console.log(`Index ${idx}: ${num * 2}`);
});
// Output: Index 0: 20
// Output: Index 1: 40
// Output: Index 2: 60

// Callback that returns a value
function mapArray<T, U>(
    arr: T[],
    transform: (item: T) => U
): U[] {
    return arr.map(transform);
}

const doubled = mapArray([1, 2, 3], n => n * 2);
console.log(doubled);
// Output: [2, 4, 6]

const lengths = mapArray(["hello", "world"], s => s.length);
console.log(lengths);
// Output: [5, 5]

// Async callback
function fetchData(callback: (data: string) => void): void {
    setTimeout(() => {
        callback("Data loaded!");
    }, 100);
}

fetchData((data) => {
    console.log(data);
});
// Output (after 100ms): Data loaded!
```

---

## Function Overloading

Overloading lets you define multiple function signatures for one function. TypeScript picks the correct signature based on the arguments.

**General Syntax:**
```typescript
// Overload signatures (what callers see)
function name(param: Type1): ReturnType1;
function name(param: Type2): ReturnType2;

// Implementation signature (must handle all cases)
function name(param: Type1 | Type2): ReturnType1 | ReturnType2 {
    // Implementation
}
```

**Example with outputs:**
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
        return value.toISOString().split("T")[0];
    }
}

console.log(format("hello"));
// Output: HELLO

console.log(format(3.14159));
// Output: 3.14

console.log(format(new Date("2024-01-15")));
// Output: 2024-01-15

// Overloading with different param counts
function createElement(tag: string): HTMLElement;
function createElement(tag: string, content: string): HTMLElement;
function createElement(tag: string, content?: string): HTMLElement {
    const element = document.createElement(tag);
    if (content) {
        element.textContent = content;
    }
    return element;
}

// Overloading with different return types based on input
function getValue(key: "name"): string;
function getValue(key: "age"): number;
function getValue(key: "active"): boolean;
function getValue(key: string): string | number | boolean {
    const data: Record<string, string | number | boolean> = {
        name: "Alice",
        age: 30,
        active: true
    };
    return data[key];
}

const name = getValue("name");   // TypeScript knows: string
const age = getValue("age");     // TypeScript knows: number
console.log(name, age);
// Output: Alice 30
```

---

## Generic Functions

Generics let you write functions that work with multiple types while preserving type information.

**General Syntax:**
```typescript
// Basic generic function
function name<T>(param: T): T { }

// Multiple type parameters
function name<T, U>(a: T, b: U): [T, U] { }

// Generic with constraint
function name<T extends SomeType>(param: T): T { }

// Generic arrow function
const name = <T>(param: T): T => param;

// Generic in interface
interface GenericFunc<T> {
    (param: T): T;
}
```

**Examples with outputs:**
```typescript
// Basic generic - type is inferred or specified
function identity<T>(value: T): T {
    return value;
}

const str = identity("hello");  // T inferred as string
console.log(str.toUpperCase());
// Output: HELLO

const num = identity<number>(42);  // T explicitly set
console.log(num * 2);
// Output: 84

// Generic with arrays
function first<T>(arr: T[]): T | undefined {
    return arr[0];
}

console.log(first([1, 2, 3]));
// Output: 1

console.log(first(["a", "b", "c"]));
// Output: a

console.log(first([]));
// Output: undefined

// Multiple type parameters
function pair<T, U>(first: T, second: U): [T, U] {
    return [first, second];
}

const result = pair("age", 30);
console.log(result);
// Output: ["age", 30]

// Generic with constraint
function getLength<T extends { length: number }>(item: T): number {
    return item.length;
}

console.log(getLength("hello"));
// Output: 5

console.log(getLength([1, 2, 3]));
// Output: 3

// getLength(123);  // Error: number doesn't have length

// Generic arrow function (note the comma in TSX files)
const map = <T, U>(arr: T[], fn: (item: T) => U): U[] => arr.map(fn);

console.log(map([1, 2, 3], n => n * 2));
// Output: [2, 4, 6]

console.log(map(["a", "b"], s => s.toUpperCase()));
// Output: ["A", "B"]
```

---

## Higher-Order Functions

Higher-order functions either take functions as parameters or return functions. They are fundamental to functional programming patterns.

**Visual model:**
```
[Higher-Order Function]
        |
   +----+----+
   |         |
   v         v
Takes      Returns
function   function
as input   as output
```

**Examples with outputs:**
```typescript
// Returns a function (factory pattern)
function createMultiplier(factor: number): (n: number) => number {
    return (n: number) => n * factor;
}

const double = createMultiplier(2);
const triple = createMultiplier(3);
const tenTimes = createMultiplier(10);

console.log(double(5));
// Output: 10

console.log(triple(5));
// Output: 15

console.log(tenTimes(5));
// Output: 50

// Takes a function (decorator pattern)
function withLogging<T extends (...args: any[]) => any>(
    fn: T
): (...args: Parameters<T>) => ReturnType<T> {
    return (...args) => {
        console.log(`Calling with args: ${JSON.stringify(args)}`);
        const result = fn(...args);
        console.log(`Result: ${result}`);
        return result;
    };
}

const add = (a: number, b: number): number => a + b;
const loggedAdd = withLogging(add);

loggedAdd(3, 4);
// Output: Calling with args: [3,4]
// Output: Result: 7

// Compose functions
function compose<A, B, C>(
    f: (b: B) => C,
    g: (a: A) => B
): (a: A) => C {
    return (a: A) => f(g(a));
}

const addOne = (n: number): number => n + 1;
const doubleIt = (n: number): number => n * 2;

const addOneThenDouble = compose(doubleIt, addOne);
console.log(addOneThenDouble(5));
// Output: 12  ((5 + 1) * 2)
```

---

## Closures

A closure is a function that "remembers" variables from the scope where it was created, even after that scope has finished executing.

**Visual model:**
```
+-- createCounter() scope --+
|  let count = 0            |  <-- Variable lives here
|                           |
|  return () => {           |
|      count++;  -----------+-- Inner function "closes over" count
|      return count;        |
|  }                        |
+---------------------------+
```

**Examples with outputs:**
```typescript
function createCounter(): () => number {
    let count = 0;  // This variable is "captured" by the closure
    
    return () => {
        count++;
        return count;
    };
}

const counter = createCounter();
console.log(counter());
// Output: 1

console.log(counter());
// Output: 2

console.log(counter());
// Output: 3

// Each call creates a new closure with its own state
const anotherCounter = createCounter();
console.log(anotherCounter());
// Output: 1  (independent from first counter)

// Practical example: private state
function createBankAccount(initialBalance: number) {
    let balance = initialBalance;  // Private - not accessible outside
    
    return {
        deposit(amount: number): void {
            balance += amount;
            console.log(`Deposited: $${amount}. Balance: $${balance}`);
        },
        withdraw(amount: number): boolean {
            if (amount > balance) {
                console.log("Insufficient funds");
                return false;
            }
            balance -= amount;
            console.log(`Withdrew: $${amount}. Balance: $${balance}`);
            return true;
        },
        getBalance(): number {
            return balance;
        }
    };
}

const account = createBankAccount(100);
account.deposit(50);
// Output: Deposited: $50. Balance: $150

account.withdraw(30);
// Output: Withdrew: $30. Balance: $120

console.log(account.getBalance());
// Output: 120
```

---

## this in Functions

The value of `this` depends on how a function is called. Arrow functions and regular functions handle `this` differently.

**Key difference:**
| Function Type | `this` Binding |
|---------------|----------------|
| Regular function | Determined by caller (dynamic) |
| Arrow function | Captured from enclosing scope (lexical) |

### Arrow Functions (Lexical this)

Arrow functions capture `this` from where they are defined, not where they are called:

```typescript
class Button {
    label: string = "Click me";
    
    // Arrow function preserves 'this'
    handleClick = (): void => {
        console.log(`Button clicked: ${this.label}`);
    };
}

const btn = new Button();
btn.handleClick();
// Output: Button clicked: Click me

// Even when passed as callback, 'this' is preserved
const handler = btn.handleClick;
handler();
// Output: Button clicked: Click me
```

### Regular Functions

Regular functions get `this` from the caller, which can cause issues:

```typescript
class Timer {
    seconds: number = 0;
    
    // Regular method - 'this' can be lost
    tick(): void {
        this.seconds++;
        console.log(`Seconds: ${this.seconds}`);
    }
}

const timer = new Timer();
timer.tick();
// Output: Seconds: 1

// Problem: 'this' is lost when method is detached
const tickFn = timer.tick;
// tickFn();  // Error: Cannot read property 'seconds' of undefined

// Fix 1: Use bind()
const boundTick = timer.tick.bind(timer);
boundTick();
// Output: Seconds: 2

// Fix 2: Use arrow function wrapper
const wrappedTick = () => timer.tick();
wrappedTick();
// Output: Seconds: 3
```

### Explicit this Parameter

TypeScript lets you declare what `this` should be:

```typescript
function greet(this: { name: string }, greeting: string): void {
    console.log(`${greeting}, ${this.name}!`);
}

const person = { name: "Alice", greet };
person.greet("Hello");
// Output: Hello, Alice!

// greet("Hi");  // Error: 'this' must be { name: string }
```

---

## IIFE (Immediately Invoked Function Expression)

An IIFE is a function that runs immediately when defined. Useful for creating a private scope or one-time initialization.

**General Syntax:**
```typescript
// Arrow function IIFE
const result = (() => {
    // Private scope
    return value;
})();

// Regular function IIFE
const result = (function() {
    // Private scope
    return value;
})();

// Async IIFE
(async () => {
    await someAsyncWork();
})();
```

**Examples with outputs:**
```typescript
// Create private scope
const result = (() => {
    const secret = "hidden value";
    const processed = secret.toUpperCase();
    return processed.length;
})();

console.log(result);
// Output: 12

// console.log(secret);  // Error: secret is not defined (private)

// Initialize with complex logic
const config = (() => {
    const env = "production";
    const baseUrl = env === "production" 
        ? "https://api.example.com"
        : "http://localhost:3000";
    
    return {
        env,
        baseUrl,
        timeout: 5000
    };
})();

console.log(config.baseUrl);
// Output: https://api.example.com

// IIFE with parameters
const greeting = ((name: string, age: number) => {
    return `Hello, ${name}! You are ${age} years old.`;
})("Alice", 30);

console.log(greeting);
// Output: Hello, Alice! You are 30 years old.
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

### Declaration Styles

| Style | Syntax | Hoisted? |
|-------|--------|----------|
| Declaration | `function name(x: T): R {}` | Yes |
| Arrow | `const name = (x: T): R => {}` | No |
| Expression | `const name = function(x: T): R {}` | No |

### Parameter Types

| Type | Syntax | Behavior |
|------|--------|----------|
| Required | `(x: number)` | Must be provided |
| Optional | `(x?: number)` | Can be omitted (undefined) |
| Default | `(x: number = 10)` | Uses default if omitted |
| Rest | `(...x: number[])` | Collects remaining args |

### Return Types

| Type | Meaning |
|------|---------||
| `: number` | Returns a number |
| `: void` | No return value |
| `: never` | Never returns (throws/infinite) |
| Omit | TypeScript infers from code |

### Function Type Syntax

```typescript
// Inline type
let fn: (a: number) => number;

// Type alias
type Fn = (a: number) => number;

// Interface with call signature
interface Fn {
    (a: number): number;
}

// Method in object/interface
interface Obj {
    method(a: number): number;        // Method shorthand
    method: (a: number) => number;    // Property syntax
}

// Generic function
function identity<T>(x: T): T { return x; }
const identity = <T>(x: T): T => x;
```

### Common Patterns

```typescript
// Higher-order function
const createFn = (x: number) => (y: number) => x + y;

// Callback parameter
function process(cb: (data: string) => void): void {}

// Overloading
function fn(x: string): string;
function fn(x: number): number;
function fn(x: any): any { return x; }
```

---

[<- Previous: Conditionals & Loops](./04-conditionals-loops.md) | [Next: Strings ->](./06-strings.md)
