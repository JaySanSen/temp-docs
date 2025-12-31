# Error Handling Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Error Handling](../documentation/16-error-handling.md)

Quick reference for error handling in TypeScript: try-catch, custom errors, async errors, and patterns.

---

## What Problem Error Handling Solves

Without proper error handling:
- Programs crash unexpectedly
- Users see cryptic error messages
- Bugs are hard to diagnose
- Resources (files, connections) may not be cleaned up

TypeScript adds type safety to error handling, helping you handle errors consistently.

---

## Try-Catch-Finally

```typescript
try {
    // Code that might throw
    const data = riskyOperation();
} catch (error) {
    // Handle the error
    console.error("Failed:", error);
} finally {
    // Always runs (cleanup)
    closeConnection();
}
```

**Key Points:**
- `catch` runs only if an error is thrown
- `finally` always runs (even after return/throw in try/catch)
- Use `finally` for cleanup (close files, release resources)

---

## The Error Object

```typescript
// Built-in Error properties
const error = new Error("Something went wrong");
error.message;  // "Something went wrong"
error.name;     // "Error"
error.stack;    // Stack trace (where error occurred)

// Built-in error types
new Error("Generic error");
new TypeError("Wrong type");
new RangeError("Value out of range");
new ReferenceError("Variable not defined");
new SyntaxError("Invalid syntax");
```

---

## Custom Error Classes

```typescript
// Create custom error class
class ValidationError extends Error {
    constructor(
        message: string,
        public field: string,
        public value: unknown
    ) {
        super(message);
        this.name = "ValidationError";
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
throw new ValidationError("Invalid email", "email", "not-an-email");
throw new NetworkError("Not found", 404);
```

---

## Checking Error Types

```typescript
try {
    doSomething();
} catch (error) {
    // Check specific error types
    if (error instanceof ValidationError) {
        console.log(`Field ${error.field} is invalid`);
    } else if (error instanceof NetworkError) {
        console.log(`HTTP ${error.statusCode}`);
    } else if (error instanceof Error) {
        console.log(error.message);
    } else {
        // Unknown error type
        console.log("Unknown error:", error);
    }
}
```

---

## Type-Safe Error Handling

```typescript
// TypeScript catches 'error' as 'unknown' by default
try {
    throw new Error("Oops");
} catch (error) {
    // Must narrow the type before using
    if (error instanceof Error) {
        console.log(error.message);  // Safe
    }
}

// Type assertion (use when you're certain)
try {
    throw new Error("Oops");
} catch (error) {
    const err = error as Error;
    console.log(err.message);
}
```

---

## Async Error Handling

### With async/await

```typescript
// Use try-catch with async/await
async function fetchData(): Promise<string> {
    try {
        const response = await fetch("/api/data");
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        return await response.json();
    } catch (error) {
        console.error("Fetch failed:", error);
        throw error;  // Re-throw if caller should handle it
    }
}
```

### With Promises

```typescript
// Use .catch() with promises
fetch("/api/data")
    .then(response => response.json())
    .catch(error => {
        console.error("Fetch failed:", error);
    });

// Handle specific steps
fetch("/api/data")
    .then(response => {
        if (!response.ok) throw new Error("Network error");
        return response.json();
    })
    .then(data => processData(data))
    .catch(error => console.error(error));
```

---

## Re-throwing with Context

```typescript
// Add context when re-throwing
async function loadUser(id: string): Promise<User> {
    try {
        return await fetchUser(id);
    } catch (error) {
        // Add context about what operation failed
        throw new Error(`Failed to load user ${id}: ${error}`);
    }
}
```

---

## Result Pattern (No Exceptions)

```typescript
// Define result type
type Result<T, E = Error> = 
    | { success: true; value: T }
    | { success: false; error: E };

// Function returns result instead of throwing
function divide(a: number, b: number): Result<number, string> {
    if (b === 0) {
        return { success: false, error: "Division by zero" };
    }
    return { success: true, value: a / b };
}

// Usage - caller must handle both cases
const result = divide(10, 2);
if (result.success) {
    console.log(result.value);  // 5
} else {
    console.error(result.error);
}
```

---

## Error Handling Patterns

### Guard Clause Pattern

```typescript
function processUser(user: User | null): void {
    // Handle error case first, return early
    if (!user) {
        throw new Error("User is required");
    }
    
    // Happy path continues
    console.log(user.name);
}
```

### Wrapper Function Pattern

```typescript
// Wrap async function to always return [error, result]
async function tryCatch<T>(
    promise: Promise<T>
): Promise<[Error, null] | [null, T]> {
    try {
        const result = await promise;
        return [null, result];
    } catch (error) {
        return [error as Error, null];
    }
}

// Usage
const [error, data] = await tryCatch(fetchData());
if (error) {
    console.error(error);
} else {
    console.log(data);
}
```

---

## Global Error Handlers

### Browser

```typescript
// Catch unhandled errors
window.onerror = (message, source, line, col, error) => {
    console.error("Unhandled error:", error);
};

// Catch unhandled promise rejections
window.onunhandledrejection = (event) => {
    console.error("Unhandled rejection:", event.reason);
};
```

### Node.js

```typescript
// Catch unhandled errors
process.on("uncaughtException", (error) => {
    console.error("Uncaught exception:", error);
    process.exit(1);
});

// Catch unhandled promise rejections
process.on("unhandledRejection", (reason) => {
    console.error("Unhandled rejection:", reason);
});
```

---

## Quick Reference Table

| Scenario | Approach |
|----------|----------|
| Sync code might throw | `try-catch` |
| Async/await | `try-catch` around `await` |
| Promise chain | `.catch()` at the end |
| Cleanup required | `finally` block |
| Need error details | Custom error class |
| Prefer no exceptions | Result pattern |
| Validate input early | Guard clauses |

---

## Common Mistakes

```typescript
// WRONG: Empty catch (swallows errors silently)
try {
    riskyOperation();
} catch (error) {
    // Nothing here - bug!
}

// WRONG: Catching too broadly
try {
    // 100 lines of code
} catch (error) {
    console.log("Something failed");  // Which thing?
}

// WRONG: Not awaiting async in try
try {
    fetchData();  // Missing await!
} catch (error) {
    // Never catches - promise rejection is unhandled
}

// RIGHT: Await async operations
try {
    await fetchData();
} catch (error) {
    // This catches the error
}
```

---

## Best Practices

1. **Only catch what you can handle** - let others bubble up
2. **Add context when re-throwing** - include what operation failed
3. **Use custom errors** - for domain-specific error types
4. **Always handle async errors** - unhandled rejections can crash
5. **Use finally for cleanup** - close connections, release resources
6. **Fail fast** - validate early with guard clauses
7. **Log with stack traces** - aids debugging
