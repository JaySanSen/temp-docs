# 16. Error Handling in TypeScript

[<- Previous: Async/Await](./15-async-await.md) | [Next: Testing ->](./17-testing.md)

**Quick Reference:** [Error Handling Cheatsheet](../cheatsheets/error-handling-cheatsheet.md)

---

## Overview

Proper error handling makes your code robust and debuggable. TypeScript helps with typed errors and exhaustive checking.

**Error Handling Strategies:**
1. **Try-Catch**: Traditional exception handling
2. **Result Pattern**: Return success/failure objects (no exceptions)
3. **Either Pattern**: Functional programming style

**Best Practices:**
- Don't catch errors you can't handle meaningfully
- Add context when re-throwing errors
- Use custom error classes for specific error types
- Always handle async errors (uncaught = crash)

---

## Try-Catch-Finally

The `try` block contains code that might throw. `catch` handles errors. `finally` always runs (for cleanup like closing connections):

```typescript
try {
    // Code that might throw
    const result = riskyOperation();
    console.log(result);
} catch (error) {
    // Handle the error
    console.error("Something went wrong:", error);
} finally {
    // Always runs (cleanup)
    console.log("Cleanup complete");
}
```

---

## The Error Class

The built-in `Error` class has three key properties: `message`, `name`, and `stack` (stack trace). Always use `instanceof` to check error types:

```typescript
// Basic error
throw new Error("Something went wrong");

// Error properties
try {
    throw new Error("Oops!");
} catch (error) {
    if (error instanceof Error) {
        console.log(error.message);  // "Oops!"
        console.log(error.name);     // "Error"
        console.log(error.stack);    // Stack trace
    }
}
```

---

## Built-in Error Types

JavaScript has several built-in error classes for specific situations:

```typescript
// General error
throw new Error("Generic error");

// Type error
throw new TypeError("Expected a string");

// Range error
throw new RangeError("Value out of range");

// Reference error
throw new ReferenceError("Variable not defined");

// Syntax error
throw new SyntaxError("Invalid syntax");
```

---

## Custom Error Classes

Create custom errors by extending `Error`. Add properties relevant to your domain. Always set `this.name` for proper identification:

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

// Usage
throw new ValidationError("Email is required", "email");
throw new NotFoundError("User", 123);
throw new NetworkError("Request failed", 500);
```

---

## Typed Error Handling

In TypeScript, `catch` receives `unknown` type (since anything can be thrown). Use `instanceof` to narrow the type:

```typescript
function processData(data: unknown): void {
    try {
        // risky operation
    } catch (error) {
        // error is 'unknown' by default in TypeScript
        
        if (error instanceof ValidationError) {
            console.error(`Validation failed on ${error.field}: ${error.message}`);
        } else if (error instanceof NetworkError) {
            console.error(`Network error ${error.statusCode}: ${error.message}`);
        } else if (error instanceof Error) {
            console.error(`Error: ${error.message}`);
        } else {
            console.error("Unknown error:", error);
        }
    }
}
```

---

## Error Type Guard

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

try {
    riskyOperation();
} catch (error) {
    console.error(getErrorMessage(error));
}
```

---

## Result Pattern (No Exceptions)

The Result pattern avoids exceptions entirely by returning an object that's either success or failure. This makes error handling explicit and type-safe:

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

const result = divide(10, 2);

if (result.success) {
    console.log(result.data);  // 5
} else {
    console.error(result.error.message);
}

// More specific error types
type ApiResult<T> = Result<T, NetworkError | ValidationError>;

function fetchUser(id: number): ApiResult<User> {
    // Implementation
}
```

---

## Either Pattern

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

const result = parseNumber("42");

if (result._tag === "Right") {
    console.log(result.right);  // 42
} else {
    console.error(result.left);
}
```

---

## Async Error Handling

```typescript
async function fetchData(): Promise<string> {
    try {
        const response = await fetch("/api/data");
        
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

// Using async error handling
async function main(): Promise<void> {
    try {
        const data = await fetchData();
        console.log(data);
    } catch (error) {
        if (error instanceof NetworkError) {
            console.error(`Network error ${error.statusCode}`);
        }
    }
}
```

---

## Promise Error Handling

```typescript
// .catch() method
fetchData()
    .then(data => console.log(data))
    .catch(error => console.error(error))
    .finally(() => console.log("Done"));

// Handle errors in specific then
fetchData()
    .then(
        data => console.log(data),
        error => console.error("Fetch failed:", error)
    );
```

---

## Assertion Functions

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
    console.log(value.toUpperCase());
}
```

---

## Never Type for Exhaustive Checks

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
            const _exhaustive: never = shape;
            throw new Error(`Unhandled shape: ${_exhaustive}`);
    }
}
```

---

## Error Boundaries Pattern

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
}

const boundary = new ErrorBoundary();
const result1 = boundary.wrap(() => JSON.parse(invalidJson));
const result2 = await boundary.wrapAsync(() => fetchData());

if (boundary.hasErrors()) {
    console.log("Errors occurred:", boundary.getErrors());
}
```

---

## Graceful Degradation

```typescript
async function getUserData(id: number): Promise<UserData> {
    const user = await fetchUser(id).catch(() => null);
    const posts = await fetchPosts(id).catch(() => []);
    const friends = await fetchFriends(id).catch(() => []);
    
    return {
        user: user ?? { id, name: "Unknown" },
        posts,
        friends
    };
}
```

---

## Logging Errors

```typescript
interface ErrorLogger {
    log(error: Error, context?: Record<string, unknown>): void;
}

class ConsoleErrorLogger implements ErrorLogger {
    log(error: Error, context?: Record<string, unknown>): void {
        console.error({
            name: error.name,
            message: error.message,
            stack: error.stack,
            timestamp: new Date().toISOString(),
            ...context
        });
    }
}

const logger = new ConsoleErrorLogger();

try {
    riskyOperation();
} catch (error) {
    if (error instanceof Error) {
        logger.log(error, { userId: 123, action: "riskyOperation" });
    }
    throw error;  // Re-throw after logging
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

```typescript
// Try-catch-finally
try { } catch (error) { } finally { }

// Custom error
class CustomError extends Error {
    constructor(message: string) {
        super(message);
        this.name = "CustomError";
    }
}

// Type check error
if (error instanceof Error) { }

// Assertion function
function assert(value: unknown): asserts value is T { }

// Result type
type Result<T, E> = { success: true; data: T } | { success: false; error: E };

// Re-throw
catch (error) { throw error; }

// Error message helper
function getErrorMessage(e: unknown): string {
    return e instanceof Error ? e.message : String(e);
}
```

---

[<- Previous: Async/Await](./15-async-await.md) | [Next: Testing ->](./17-testing.md)
