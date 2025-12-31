# 15. Async/Await and Promises

[<- Previous: Modules](./14-modules.md) | [Next: Error Handling ->](./16-error-handling.md)

**Quick Reference:** [Async/Await Cheatsheet](../cheatsheets/async-await-cheatsheet.md)

---

## Overview

JavaScript is single-threaded but handles asynchronous operations through the event loop. TypeScript adds type safety to async code.

**Async Evolution:**
1. **Callbacks** - The old way, leads to "callback hell"
2. **Promises** - Chainable, better error handling
3. **Async/Await** - Looks like sync code, easiest to read

**When code is async:**
- Network requests (fetch, API calls)
- File operations (Node.js)
- Timers (setTimeout, setInterval)
- Database queries

---

## The Event Loop

Understanding this is key to async JavaScript. The event loop manages async code execution:

```
+-------------------------------------+
|           Call Stack                |  <- Executes sync code
+-------------------------------------+
              v ^
+-------------------------------------+
|           Event Loop                |  <- Checks queues
+-------------------------------------+
              v ^
+-------------------------------------+
|     Callback/Task Queue             |  <- setTimeout, I/O
+-------------------------------------+
|     Microtask Queue                 |  <- Promises, queueMicrotask
+-------------------------------------+
```

**Order of execution:**
1. Synchronous code runs first
2. Microtasks (Promises) run next
3. Macrotasks (setTimeout, setInterval) run last

---

## Callbacks (The Old Way)

Callbacks were the original way to handle async code. A function is passed as an argument and called when the async operation completes. The problem: deeply nested callbacks become hard to read ("callback hell"):

```typescript
// Callback pattern (avoid in modern code)
function fetchData(callback: (error: Error | null, data?: string) => void) {
    setTimeout(() => {
        callback(null, "Data loaded");
    }, 1000);
}

fetchData((error, data) => {
    if (error) {
        console.error(error);
    } else {
        console.log(data);
    }
});

// Callback Hell - why we moved to Promises
getData((err, data) => {
    if (err) return;
    processData(data, (err, result) => {
        if (err) return;
        saveData(result, (err, saved) => {
            if (err) return;
            console.log("Done");
        });
    });
});
```

---

## Promises

Promises represent a value that may be available now, later, or never. They're chainable and have built-in error handling:

### Creating Promises

The Promise constructor takes an "executor" function with `resolve` and `reject` callbacks:

```typescript
const promise = new Promise<string>((resolve, reject) => {
    setTimeout(() => {
        const success = true;
        if (success) {
            resolve("Operation successful");
        } else {
            reject(new Error("Operation failed"));
        }
    }, 1000);
});
```

### Using Promises

```typescript
promise
    .then((result) => {
        console.log(result);  // "Operation successful"
        return "Next value";
    })
    .then((next) => {
        console.log(next);    // "Next value"
    })
    .catch((error) => {
        console.error(error);
    })
    .finally(() => {
        console.log("Cleanup");  // Always runs
    });
```

### Promise States

A promise is always in one of three states (and can only transition once):

- **Pending**: Initial state, not settled
- **Fulfilled**: Operation completed successfully
- **Rejected**: Operation failed

---

## Async/Await

Async/await makes async code look synchronous. An `async` function always returns a Promise. `await` pauses execution until the Promise settles:

Syntactic sugar over Promises:

```typescript
async function fetchUser(id: number): Promise<User> {
    const response = await fetch(`/api/users/${id}`);
    const user = await response.json();
    return user;
}

// Usage
async function main() {
    try {
        const user = await fetchUser(1);
        console.log(user);
    } catch (error) {
        console.error("Failed to fetch user:", error);
    }
}

main();
```

### Arrow Function Async

```typescript
const fetchData = async (): Promise<string> => {
    const response = await fetch("/api/data");
    return response.text();
};
```

---

## Error Handling

### Try-Catch with Async/Await

```typescript
async function riskyOperation(): Promise<void> {
    try {
        const result = await mightFail();
        console.log(result);
    } catch (error) {
        if (error instanceof Error) {
            console.error(error.message);
        }
    } finally {
        console.log("Cleanup");
    }
}
```

### Catching Multiple Errors

```typescript
async function complexOperation(): Promise<void> {
    try {
        await step1();
        await step2();
        await step3();
    } catch (error) {
        if (error instanceof NetworkError) {
            // Handle network errors
        } else if (error instanceof ValidationError) {
            // Handle validation errors
        } else {
            throw error;  // Re-throw unknown errors
        }
    }
}
```

---

## Promise Combinators

Promise combinators run multiple promises together. Choose based on your needs:

| Combinator | Behavior |
|------------|----------|
| `Promise.all` | Wait for all, fail if any fails |
| `Promise.allSettled` | Wait for all, never fails |
| `Promise.race` | First to settle (success or fail) |
| `Promise.any` | First to succeed |

### Promise.all - All Must Succeed

Resolves when ALL promises resolve. Rejects immediately if ANY promise rejects:

```typescript
const promise1 = fetch("/api/users");
const promise2 = fetch("/api/posts");
const promise3 = fetch("/api/comments");

try {
    const [users, posts, comments] = await Promise.all([
        promise1.then(r => r.json()),
        promise2.then(r => r.json()),
        promise3.then(r => r.json())
    ]);
    console.log(users, posts, comments);
} catch (error) {
    // If ANY promise fails, all fail
    console.error("One request failed:", error);
}
```

### Promise.allSettled - Get All Results

```typescript
const results = await Promise.allSettled([
    fetch("/api/users"),
    fetch("/api/broken"),  // This might fail
    fetch("/api/posts")
]);

results.forEach((result, index) => {
    if (result.status === "fulfilled") {
        console.log(`Promise ${index} succeeded:`, result.value);
    } else {
        console.log(`Promise ${index} failed:`, result.reason);
    }
});
```

### Promise.race - First to Complete

```typescript
const result = await Promise.race([
    fetch("/api/fast"),
    fetch("/api/slow")
]);
// Returns first to complete (success or failure)
```

### Promise.any - First to Succeed

```typescript
try {
    const result = await Promise.any([
        fetch("/api/server1"),
        fetch("/api/server2"),
        fetch("/api/server3")
    ]);
    // Returns first successful result
} catch (error) {
    // All promises failed
    console.error("All servers failed");
}
```

---

## Sequential vs Parallel

### Sequential (One at a Time)

```typescript
async function sequential(): Promise<void> {
    const user = await fetchUser(1);      // Wait
    const posts = await fetchPosts(1);    // Then wait
    const comments = await fetchComments(1); // Then wait
    
    // Total time: sum of all operations
}
```

### Parallel (All at Once)

```typescript
async function parallel(): Promise<void> {
    const [user, posts, comments] = await Promise.all([
        fetchUser(1),
        fetchPosts(1),
        fetchComments(1)
    ]);
    
    // Total time: max of all operations
}
```

### Start Parallel, Await Later

```typescript
async function optimized(): Promise<void> {
    // Start all at once
    const userPromise = fetchUser(1);
    const postsPromise = fetchPosts(1);
    
    // Do something else...
    
    // Await when needed
    const user = await userPromise;
    const posts = await postsPromise;
}
```

---

## Async Iteration

### for-await-of

```typescript
async function* asyncGenerator(): AsyncGenerator<number> {
    for (let i = 0; i < 5; i++) {
        await sleep(100);
        yield i;
    }
}

async function consumeGenerator(): Promise<void> {
    for await (const value of asyncGenerator()) {
        console.log(value);  // 0, 1, 2, 3, 4
    }
}
```

### Async Iterator for Streams

```typescript
async function processStream(stream: AsyncIterable<string>): Promise<void> {
    for await (const chunk of stream) {
        console.log("Received:", chunk);
    }
}
```

---

## Common Patterns

### Delay/Sleep

```typescript
function sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
}

async function demo(): Promise<void> {
    console.log("Start");
    await sleep(2000);
    console.log("2 seconds later");
}
```

### Timeout Wrapper

```typescript
function withTimeout<T>(promise: Promise<T>, ms: number): Promise<T> {
    const timeout = new Promise<never>((_, reject) => {
        setTimeout(() => reject(new Error("Timeout")), ms);
    });
    
    return Promise.race([promise, timeout]);
}

try {
    const result = await withTimeout(fetch("/api/slow"), 5000);
} catch (error) {
    console.error("Request timed out");
}
```

### Retry Pattern

```typescript
async function retry<T>(
    fn: () => Promise<T>,
    retries: number = 3,
    delay: number = 1000
): Promise<T> {
    for (let i = 0; i < retries; i++) {
        try {
            return await fn();
        } catch (error) {
            if (i === retries - 1) throw error;
            await sleep(delay);
        }
    }
    throw new Error("Should not reach here");
}

const data = await retry(() => fetch("/api/flaky").then(r => r.json()));
```

### Queue Pattern

```typescript
class AsyncQueue<T> {
    private queue: (() => Promise<T>)[] = [];
    private running = false;
    
    add(task: () => Promise<T>): void {
        this.queue.push(task);
        this.process();
    }
    
    private async process(): Promise<void> {
        if (this.running) return;
        this.running = true;
        
        while (this.queue.length > 0) {
            const task = this.queue.shift()!;
            await task();
        }
        
        this.running = false;
    }
}
```

---

## Typing Async Functions

```typescript
// Function returning Promise
function fetchData(): Promise<string> {
    return fetch("/api").then(r => r.text());
}

// Async function (automatically returns Promise)
async function fetchDataAsync(): Promise<string> {
    const response = await fetch("/api");
    return response.text();
}

// Void async (no return value)
async function logData(): Promise<void> {
    const data = await fetchData();
    console.log(data);
}

// Generic async
async function fetchJSON<T>(url: string): Promise<T> {
    const response = await fetch(url);
    return response.json();
}

interface User {
    id: number;
    name: string;
}

const user = await fetchJSON<User>("/api/user/1");
```

---

## Common Mistakes

### Forgetting await

```typescript
// Wrong - returns Promise, not resolved value
async function bad(): Promise<void> {
    const data = fetch("/api");  // Missing await!
    console.log(data);  // Promise { <pending> }
}

// Correct
async function good(): Promise<void> {
    const data = await fetch("/api");
    console.log(data);
}
```

### Unnecessary async

```typescript
// Unnecessary async
async function unnecessary(): Promise<number> {
    return 42;  // Just returns a value
}

// Just return directly
function better(): number {
    return 42;
}

// Unless you need await inside
async function needsAsync(): Promise<number> {
    await someAsyncOp();
    return 42;
}
```

### Sequential when Parallel is Better

```typescript
// Slow - waits for each
const user = await fetchUser(1);
const posts = await fetchPosts(1);
const comments = await fetchComments(1);

// Fast - runs in parallel
const [user, posts, comments] = await Promise.all([
    fetchUser(1),
    fetchPosts(1),
    fetchComments(1)
]);
```

---

## Quick Reference

```typescript
// Create Promise
new Promise<T>((resolve, reject) => { })

// Async function
async function fn(): Promise<T> { }

// Await
const result = await promise;

// Error handling
try { await fn(); } catch (e) { }

// Combinators
Promise.all([])        // All succeed
Promise.allSettled([]) // Get all results
Promise.race([])       // First to complete
Promise.any([])        // First to succeed

// Static methods
Promise.resolve(value) // Create resolved
Promise.reject(error)  // Create rejected

// Async iteration
for await (const x of asyncIterable) { }
```

---

[<- Previous: Modules](./14-modules.md) | [Next: Error Handling ->](./16-error-handling.md)
