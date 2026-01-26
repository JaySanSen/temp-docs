# 16. Error Handling in TypeScript

[<- Previous: Async/Await](./15-async-await.md) | [Next: Testing ->](./17-testing.md)

**Quick Reference:** [Error Handling Cheatsheet](../cheatsheets/error-handling-cheatsheet.md)

---

## What Are Errors?

When a program runs, things can go wrong:
- A file might not exist
- A network request might fail
- User input might be invalid

Errors are how programs signal that something unexpected happened. Error handling is the way we deal with these problems gracefully, instead of crashing.

**Visual model of error flow:**
```
[Your Code] --> Try something risky
                    |
                    v
             +------------+
             | Success?   |
             +------------+
              /          \
           Yes            No
            |              |
            v              v
      Continue        Error thrown!
      normally             |
                           v
                    +------------+
                    | catch()    |---> Handle error
                    +------------+
                           |
                           v
                    +------------+
                    | finally{}  |---> Cleanup (always runs)
                    +------------+
```

---

## Overview

Proper error handling makes your code robust and debuggable. TypeScript helps with typed errors and exhaustive checking.

**Error Handling Strategies:**
| Strategy | How It Works | Best For |
|----------|--------------|----------|
| Try-Catch | Throw and catch exceptions | Traditional error handling |
| Result Pattern | Return success/failure objects | Explicit, no exceptions |
| Either Pattern | Functional Left/Right types | Functional programming style |

**Best Practices:**
- Do not catch errors you cannot handle meaningfully
- Add context when re-throwing errors
- Use custom error classes for specific error types
- Always handle async errors (uncaught = crash)

---

## Try-Catch-Finally

The `try` block contains code that might throw. `catch` handles errors. `finally` always runs (for cleanup like closing connections).

**General Syntax:**
```typescript
try {
    // Code that might fail
} catch (error) {
    // Handle the error
} finally {
    // Cleanup (always runs, even if error occurred)
}
```

**Example with outputs:**
```typescript
function riskyOperation(shouldFail: boolean): string {
    if (shouldFail) {
        throw new Error("Operation failed!");
    }
    return "Success!";
}

// Example 1: No error
try {
    const result = riskyOperation(false);
    console.log("Result:", result);
} catch (error) {
    console.error("Caught error:", (error as Error).message);
} finally {
    console.log("Cleanup complete");
}
// Output: Result: Success!
// Output: Cleanup complete

// Example 2: Error occurs
try {
    const result = riskyOperation(true);
    console.log("Result:", result);  // Never runs
} catch (error) {
    console.error("Caught error:", (error as Error).message);
} finally {
    console.log("Cleanup complete");
}
// Output: Caught error: Operation failed!
// Output: Cleanup complete  (finally ALWAYS runs)
```

---

## The Error Class

The built-in `Error` class has three key properties:

| Property | What It Contains |
|----------|------------------|
| `message` | Description of what went wrong |
| `name` | Type of error (e.g., "Error", "TypeError") |
| `stack` | Stack trace showing where error occurred |

Always use `instanceof` to check error types:

```typescript
// Creating and throwing an error
function doSomething(value: number): void {
    if (value < 0) {
        throw new Error("Value must be non-negative");
    }
    console.log("Value is:", value);
}

// Catching and inspecting the error
try {
    doSomething(-5);
} catch (error) {
    if (error instanceof Error) {
        console.log("Message:", error.message);
        console.log("Name:", error.name);
        console.log("Stack:", error.stack?.split("\n")[0]);
    }
}
// Output: Message: Value must be non-negative
// Output: Name: Error
// Output: Stack: Error: Value must be non-negative
```

---

## Built-in Error Types

JavaScript has several built-in error classes for specific situations:

| Error Type | When to Use |
|------------|-------------|
| `Error` | General errors |
| `TypeError` | Wrong type used |
| `RangeError` | Value out of allowed range |
| `ReferenceError` | Accessing undefined variable |
| `SyntaxError` | Invalid syntax (usually parsing) |

```typescript
function testErrorTypes(): void {
    // General error
    try {
        throw new Error("Generic error");
    } catch (e) {
        console.log((e as Error).name, "-", (e as Error).message);
    }
    // Output: Error - Generic error
    
    // Type error
    try {
        throw new TypeError("Expected a string");
    } catch (e) {
        console.log((e as Error).name, "-", (e as Error).message);
    }
    // Output: TypeError - Expected a string
    
    // Range error
    try {
        throw new RangeError("Value out of range");
    } catch (e) {
        console.log((e as Error).name, "-", (e as Error).message);
    }
    // Output: RangeError - Value out of range
}

testErrorTypes();
```

---

## Custom Error Classes

Create custom errors by extending `Error`. Add properties relevant to your domain. Always set `this.name` for proper identification.

**General Syntax:**
```typescript
class MyError extends Error {
    constructor(
        message: string,
        public customProperty: string  // Add domain-specific data
    ) {
        super(message);         // Call parent constructor
        this.name = "MyError";  // Set error name for identification
    }
}
```

**Practical examples:**
```typescript
class ValidationError extends Error {
    constructor(
        message: string,
        public field: string
    ) {
        super(message);
        this.name = "ValidationError";
    }
}

class NotFoundError extends Error {
    constructor(
        public resource: string,
        public id: string | number
    ) {
        super(`${resource} with id ${id} not found`);
        this.name = "NotFoundError";
    }
}

class NetworkError extends Error {
    constructor(
        message: string,
        public statusCode: number
    ) {
        super(message);
        this.name = "NetworkError";
    }
}

// Usage and testing
try {
    throw new ValidationError("Email is required", "email");
} catch (error) {
    if (error instanceof ValidationError) {
        console.log(`${error.name}: ${error.message} (field: ${error.field})`);
    }
}
// Output: ValidationError: Email is required (field: email)

try {
    throw new NotFoundError("User", 123);
} catch (error) {
    if (error instanceof NotFoundError) {
        console.log(`${error.name}: ${error.message}`);
    }
}
// Output: NotFoundError: User with id 123 not found

try {
    throw new NetworkError("Request failed", 500);
} catch (error) {
    if (error instanceof NetworkError) {
        console.log(`${error.name} (${error.statusCode}): ${error.message}`);
    }
}
// Output: NetworkError (500): Request failed
```

---

## Typed Error Handling

In TypeScript, `catch` receives `unknown` type (since anything can be thrown). Use `instanceof` to narrow the type:

**Visual model:**
```
catch (error: unknown)  <-- TypeScript does not know what this is!
         |
         v
   [instanceof checks]
         |
    +----+----+----+
    |    |    |    |
    v    v    v    v
Validation  Network  Error  Other
  Error      Error   (base)  ???
```

```typescript
function handleError(error: unknown): void {
    // error is 'unknown' by default - we must check its type
    
    if (error instanceof ValidationError) {
        console.log(`Validation failed on field '${error.field}': ${error.message}`);
    } else if (error instanceof NetworkError) {
        console.log(`Network error (${error.statusCode}): ${error.message}`);
    } else if (error instanceof Error) {
        console.log(`General error: ${error.message}`);
    } else {
        console.log("Unknown error type:", error);
    }
}

// Test with different error types
handleError(new ValidationError("Invalid format", "email"));
// Output: Validation failed on field 'email': Invalid format

handleError(new NetworkError("Connection lost", 503));
// Output: Network error (503): Connection lost

handleError(new Error("Something went wrong"));
// Output: General error: Something went wrong

handleError("Just a string");
// Output: Unknown error type: Just a string
```

---

## Error Type Guard

Create reusable helper functions to safely extract error information:

```typescript
function isError(error: unknown): error is Error {
    return error instanceof Error;
}

function getErrorMessage(error: unknown): string {
    if (isError(error)) {
        return error.message;
    }
    if (typeof error === "string") {
        return error;
    }
    return "Unknown error";
}

// Test the helper functions
console.log(getErrorMessage(new Error("Oops!")));
// Output: Oops!

console.log(getErrorMessage("Something failed"));
// Output: Something failed

console.log(getErrorMessage(42));
// Output: Unknown error

console.log(getErrorMessage({ code: 500 }));
// Output: Unknown error

// Practical usage in try-catch
try {
    throw new Error("Database connection failed");
} catch (error) {
    console.log("Error:", getErrorMessage(error));
}
// Output: Error: Database connection failed
```

---

## Result Pattern (No Exceptions)

The Result pattern avoids exceptions entirely by returning an object that is either success or failure. This makes error handling explicit and type-safe.

**Visual model:**
```
Function returns Result<T, E>
         |
    +----+----+
    |         |
    v         v
{ success:  { success:
  true,       false,
  data: T }   error: E }
```

**General Syntax:**
```typescript
type Result<T, E = Error> = 
    | { success: true; data: T }
    | { success: false; error: E };
```

**Example with outputs:**
```typescript
type Result<T, E = Error> = 
    | { success: true; data: T }
    | { success: false; error: E };

function divide(a: number, b: number): Result<number> {
    if (b === 0) {
        return { success: false, error: new Error("Division by zero") };
    }
    return { success: true, data: a / b };
}

// Success case
const result1 = divide(10, 2);
if (result1.success) {
    console.log("Result:", result1.data);
} else {
    console.log("Error:", result1.error.message);
}
// Output: Result: 5

// Failure case
const result2 = divide(10, 0);
if (result2.success) {
    console.log("Result:", result2.data);
} else {
    console.log("Error:", result2.error.message);
}
// Output: Error: Division by zero

// Pattern: Process list and collect all errors
function processNumbers(numbers: number[]): void {
    const results = numbers.map(n => divide(100, n));
    
    const successes = results.filter(r => r.success);
    const failures = results.filter(r => !r.success);
    
    console.log(`Successes: ${successes.length}, Failures: ${failures.length}`);
}

processNumbers([5, 0, 2, 0, 10]);
// Output: Successes: 3, Failures: 2
```

---

## Either Pattern

The Either pattern comes from functional programming. By convention, `Left` represents failure and `Right` represents success (think: "right" means "correct").

**Visual model:**
```
Either<L, R>
    |
 +--+--+
 |     |
 v     v
Left  Right
(bad) (good)
```

```typescript
type Either<L, R> = 
    | { _tag: "Left"; left: L }
    | { _tag: "Right"; right: R };

const Left = <L>(left: L): Either<L, never> => ({ _tag: "Left", left });
const Right = <R>(right: R): Either<never, R> => ({ _tag: "Right", right });

function parseNumber(str: string): Either<string, number> {
    const num = parseInt(str);
    if (isNaN(num)) {
        return Left(`Invalid number: ${str}`);
    }
    return Right(num);
}

// Success case
const result1 = parseNumber("42");
if (result1._tag === "Right") {
    console.log("Parsed number:", result1.right);
} else {
    console.log("Parse error:", result1.left);
}
// Output: Parsed number: 42

// Failure case
const result2 = parseNumber("abc");
if (result2._tag === "Right") {
    console.log("Parsed number:", result2.right);
} else {
    console.log("Parse error:", result2.left);
}
// Output: Parse error: Invalid number: abc

// Chaining operations
function doubleIfValid(str: string): Either<string, number> {
    const parsed = parseNumber(str);
    if (parsed._tag === "Left") {
        return parsed;  // Pass through the error
    }
    return Right(parsed.right * 2);
}

console.log(doubleIfValid("21"));
// Output: { _tag: 'Right', right: 42 }

console.log(doubleIfValid("hello"));
// Output: { _tag: 'Left', left: 'Invalid number: hello' }
```

---

## Async Error Handling

Async functions work with try-catch just like synchronous code:

```typescript
// Simulated async fetch
const mockFetch = (shouldFail: boolean): Promise<{ ok: boolean; status: number; text: () => Promise<string> }> => {
    return new Promise((resolve) => {
        setTimeout(() => {
            if (shouldFail) {
                resolve({ ok: false, status: 500, text: async () => "Server Error" });
            } else {
                resolve({ ok: true, status: 200, text: async () => "Success data" });
            }
        }, 100);
    });
};

async function fetchData(shouldFail: boolean): Promise<string> {
    try {
        const response = await mockFetch(shouldFail);
        
        if (!response.ok) {
            throw new NetworkError(
                `HTTP ${response.status}`,
                response.status
            );
        }
        
        return await response.text();
    } catch (error) {
        if (error instanceof NetworkError) {
            throw error;  // Re-throw known errors
        }
        // Wrap unknown errors
        throw new NetworkError("Fetch failed", 0);
    }
}

// Success case
try {
    const data = await fetchData(false);
    console.log("Data:", data);
} catch (error) {
    if (error instanceof NetworkError) {
        console.log(`Network error (${error.statusCode}): ${error.message}`);
    }
}
// Output: Data: Success data

// Failure case
try {
    const data = await fetchData(true);
    console.log("Data:", data);
} catch (error) {
    if (error instanceof NetworkError) {
        console.log(`Network error (${error.statusCode}): ${error.message}`);
    }
}
// Output: Network error (500): HTTP 500
```

---

## Promise Error Handling

When using Promises without async/await, use `.catch()` for error handling:

```typescript
function asyncOperation(shouldFail: boolean): Promise<string> {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (shouldFail) {
                reject(new Error("Operation failed"));
            } else {
                resolve("Success!");
            }
        }, 100);
    });
}

// Using .catch() method
asyncOperation(false)
    .then(data => console.log("Data:", data))
    .catch(error => console.log("Error:", error.message))
    .finally(() => console.log("Done"));
// Output: Data: Success!
// Output: Done

asyncOperation(true)
    .then(data => console.log("Data:", data))
    .catch(error => console.log("Error:", error.message))
    .finally(() => console.log("Done"));
// Output: Error: Operation failed
// Output: Done

// Handle errors in specific then (second argument)
asyncOperation(true)
    .then(
        data => console.log("Success:", data),
        error => console.log("Failed:", error.message)
    );
// Output: Failed: Operation failed
```

---

## Assertion Functions

Assertion functions throw if a condition is not met, and tell TypeScript to narrow the type after the check:

**General Syntax:**
```typescript
function assertCondition(value: unknown): asserts value is SomeType {
    if (/* condition not met */) {
        throw new Error("Assertion failed");
    }
    // After this, TypeScript knows value is SomeType
}
```

**Example with outputs:**
```typescript
function assertIsString(value: unknown): asserts value is string {
    if (typeof value !== "string") {
        throw new TypeError(`Expected string, got ${typeof value}`);
    }
}

function assertIsDefined<T>(value: T): asserts value is NonNullable<T> {
    if (value === null || value === undefined) {
        throw new Error("Value is not defined");
    }
}

function processValue(value: unknown): void {
    assertIsString(value);
    // TypeScript now knows value is string
    console.log("Uppercase:", value.toUpperCase());
}

// Success case
try {
    processValue("hello");
} catch (error) {
    console.log("Error:", (error as Error).message);
}
// Output: Uppercase: HELLO

// Failure case
try {
    processValue(42);
} catch (error) {
    console.log("Error:", (error as Error).message);
}
// Output: Error: Expected string, got number

// Testing assertIsDefined
function greet(name: string | null): void {
    assertIsDefined(name);
    // TypeScript now knows name is string (not null)
    console.log(`Hello, ${name}!`);
}

try {
    greet("Alice");
} catch (error) {
    console.log("Error:", (error as Error).message);
}
// Output: Hello, Alice!

try {
    greet(null);
} catch (error) {
    console.log("Error:", (error as Error).message);
}
// Output: Error: Value is not defined
```

---

## Never Type for Exhaustive Checks

The `never` type helps ensure you handle all cases in a switch statement. If you add a new case later but forget to handle it, TypeScript will show a compile error.

```typescript
type Shape = "circle" | "square" | "triangle";

function getArea(shape: Shape): number {
    switch (shape) {
        case "circle":
            return Math.PI * 5 * 5;
        case "square":
            return 10 * 10;
        case "triangle":
            return (10 * 5) / 2;
        default:
            // Ensures all cases are handled
            // If you add a new shape but forget to handle it,
            // TypeScript will error here at compile time
            const _exhaustive: never = shape;
            throw new Error(`Unhandled shape: ${_exhaustive}`);
    }
}

console.log("Circle area:", getArea("circle").toFixed(2));
// Output: Circle area: 78.54

console.log("Square area:", getArea("square"));
// Output: Square area: 100

console.log("Triangle area:", getArea("triangle"));
// Output: Triangle area: 25

// If you later add "rectangle" to Shape but forget to add a case,
// TypeScript will error: Type '"rectangle"' is not assignable to type 'never'
```

---

## Error Boundaries Pattern

An error boundary collects errors from multiple operations without stopping execution. Useful when you want to continue processing even if some operations fail.

```typescript
class ErrorBoundary {
    private errors: Error[] = [];
    
    wrap<T>(fn: () => T): T | null {
        try {
            return fn();
        } catch (error) {
            if (error instanceof Error) {
                this.errors.push(error);
            }
            return null;
        }
    }
    
    async wrapAsync<T>(fn: () => Promise<T>): Promise<T | null> {
        try {
            return await fn();
        } catch (error) {
            if (error instanceof Error) {
                this.errors.push(error);
            }
            return null;
        }
    }
    
    hasErrors(): boolean {
        return this.errors.length > 0;
    }
    
    getErrors(): Error[] {
        return [...this.errors];
    }
    
    clear(): void {
        this.errors = [];
    }
}

// Example usage
const boundary = new ErrorBoundary();

// Try parsing valid JSON
const result1 = boundary.wrap(() => JSON.parse('{"name": "Alice"}'));
console.log("Result 1:", result1);
// Output: Result 1: { name: 'Alice' }

// Try parsing invalid JSON (will fail)
const result2 = boundary.wrap(() => JSON.parse("not valid json"));
console.log("Result 2:", result2);
// Output: Result 2: null

// Try another valid operation
const result3 = boundary.wrap(() => JSON.parse('[1, 2, 3]'));
console.log("Result 3:", result3);
// Output: Result 3: [ 1, 2, 3 ]

// Check for errors at the end
if (boundary.hasErrors()) {
    console.log("Errors collected:", boundary.getErrors().length);
    boundary.getErrors().forEach((e, i) => {
        console.log(`  Error ${i + 1}: ${e.message.substring(0, 30)}...`);
    });
}
// Output: Errors collected: 1
// Output:   Error 1: Unexpected token 'o', "not v...
```

---

## Graceful Degradation

Graceful degradation means continuing with default values when some operations fail, instead of crashing entirely.

```typescript
interface UserData {
    user: { id: number; name: string };
    posts: string[];
    friends: string[];
}

// Simulated API calls (some may fail)
const fetchUser = (id: number): Promise<{ id: number; name: string }> => {
    return Promise.resolve({ id, name: "Alice" });
};

const fetchPosts = (id: number): Promise<string[]> => {
    return Promise.reject(new Error("Posts service unavailable"));
};

const fetchFriends = (id: number): Promise<string[]> => {
    return Promise.resolve(["Bob", "Charlie"]);
};

async function getUserData(id: number): Promise<UserData> {
    // Use .catch() to provide defaults when operations fail
    const user = await fetchUser(id).catch(() => null);
    const posts = await fetchPosts(id).catch(() => []);
    const friends = await fetchFriends(id).catch(() => []);
    
    return {
        user: user ?? { id, name: "Unknown" },
        posts,
        friends
    };
}

const data = await getUserData(1);
console.log("User:", data.user.name);
// Output: User: Alice

console.log("Posts:", data.posts.length, "posts");
// Output: Posts: 0 posts  (failed, got empty array as default)

console.log("Friends:", data.friends.join(", "));
// Output: Friends: Bob, Charlie
```

---

## Logging Errors

A structured error logger helps you track errors with context for debugging:

```typescript
interface ErrorLogger {
    log(error: Error, context?: Record<string, unknown>): void;
}

class ConsoleErrorLogger implements ErrorLogger {
    log(error: Error, context?: Record<string, unknown>): void {
        console.error({
            name: error.name,
            message: error.message,
            timestamp: new Date().toISOString(),
            ...context
        });
    }
}

const logger = new ConsoleErrorLogger();

// Example: Log an error with context
const testError = new Error("Database connection failed");
logger.log(testError, { 
    userId: 123, 
    action: "fetchUserProfile",
    retryCount: 3
});
// Output: {
//   name: 'Error',
//   message: 'Database connection failed',
//   timestamp: '2024-01-15T10:30:00.000Z',
//   userId: 123,
//   action: 'fetchUserProfile',
//   retryCount: 3
// }

// Usage pattern: Log then re-throw
function riskyOperation(): void {
    throw new Error("Something went wrong");
}

try {
    riskyOperation();
} catch (error) {
    if (error instanceof Error) {
        logger.log(error, { operation: "riskyOperation" });
        throw error;  // Re-throw after logging
    }
}
```

---

## Best Practices

### Do

```typescript
// Use specific error types
throw new ValidationError("Invalid email", "email");

// Always catch unknown as unknown
try { } catch (error: unknown) {
    if (error instanceof Error) { }
}

// Clean up in finally
try {
    resource = acquire();
} finally {
    resource?.release();
}

// Fail fast - validate early
function processUser(user: unknown): void {
    assertIsUser(user);  // Throws if invalid
    // Safe to use user
}
```

### Don't

```typescript
// Don't catch and ignore
try {
    riskyOperation();
} catch {
    // Silent fail - BAD!
}

// Don't throw strings
throw "Something went wrong";  // Use Error

// Don't catch too broadly
try {
    // Many operations
} catch {
    // Can't tell what failed
}
```

---

## Quick Reference

| Pattern | Syntax | Use Case |
|---------|--------|----------|
| Try-catch | `try { } catch (e) { } finally { }` | Handle exceptions |
| Custom error | `class MyError extends Error` | Domain-specific errors |
| Type check | `if (e instanceof Error)` | Safely access error properties |
| Assertion | `asserts value is T` | Validate and narrow types |
| Result type | `{ success: true; data: T }` | Explicit error handling |
| Re-throw | `catch (e) { throw e; }` | Pass error up the chain |

**Common patterns:**
```typescript
// Safe error message extraction
function getErrorMessage(e: unknown): string {
    return e instanceof Error ? e.message : String(e);
}

// Try-catch with cleanup
try {
    const resource = acquire();
    doWork(resource);
} catch (error) {
    handleError(error);
} finally {
    cleanup();  // Always runs
}

// Custom error class
class ApiError extends Error {
    constructor(message: string, public statusCode: number) {
        super(message);
        this.name = "ApiError";
    }
}

// Result pattern
type Result<T> = { success: true; data: T } | { success: false; error: Error };
```

**Key rules:**
- Use `unknown` for catch parameters (TypeScript default)
- Always check error type with `instanceof` before accessing properties
- Use custom errors for domain-specific failure modes
- Never silently swallow errors
- Clean up resources in `finally`

---

[<- Previous: Async/Await](./15-async-await.md) | [Next: Testing ->](./17-testing.md)
