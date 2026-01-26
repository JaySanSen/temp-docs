# 15. Async/Await and Promises

[<- Previous: Modules](./14-modules.md) | [Next: Error Handling ->](./16-error-handling.md)

**Quick Reference:** [Async/Await Cheatsheet](../cheatsheets/async-await-cheatsheet.md)

---

## What Is Asynchronous Programming?

JavaScript is single-threaded but handles asynchronous operations through the event loop. TypeScript adds type safety to async code.

**Visual explanation:**
```
[Synchronous Code]

  Task 1  -->  Task 2  -->  Task 3
  (wait)       (wait)       (done)
  
  Each task blocks the next. Total time = sum of all tasks.


[Asynchronous Code]

  Task 1  ----\
  Task 2  -----}-->  All complete
  Task 3  ----/
  
  Tasks run in parallel. Total time = longest task.
```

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

```typescript
console.log("1. Sync");

setTimeout(() => {
    console.log("4. Timeout (macrotask)");
}, 0);

Promise.resolve().then(() => {
    console.log("3. Promise (microtask)");
});

console.log("2. Sync");

// Output:
// 1. Sync
// 2. Sync
// 3. Promise (microtask)
// 4. Timeout (macrotask)
```

---

## Callbacks (The Old Way)

Callbacks were the original way to handle async code. A function is passed as an argument and called when the async operation completes. The problem: deeply nested callbacks become hard to read ("callback hell"):

```typescript
// Callback pattern (avoid in modern code)
function fetchData(callback: (error: Error | null, data?: string) => void): void {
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
// Output (after 1 second): Data loaded

// Callback Hell - why we moved to Promises
getData((err, data) => {
    if (err) return;
    processData(data, (err, result) => {
        if (err) return;
        saveData(result, (err, saved) => {
            if (err) return;
            console.log("Done");
            // More nesting = harder to read and maintain
        });
    });
});
```

---

## Promises

Promises represent a value that may be available now, later, or never. They're chainable and have built-in error handling.

### Creating Promises

The Promise constructor takes an "executor" function with `resolve` and `reject` callbacks:

**General Syntax:**
```typescript
const promise = new Promise<ResultType>((resolve, reject) => {
    // Async operation
    if (success) {
        resolve(result);    // Success path
    } else {
        reject(error);      // Failure path
    }
});
```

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

promise.then(result => console.log(result));
// Output (after 1 second): Operation successful
```

### Using Promises

```typescript
const promise = new Promise<string>((resolve) => {
    setTimeout(() => resolve("First value"), 1000);
});

promise
    .then((result) => {
        console.log(result);
        return "Next value";  // Pass to next .then()
    })
    .then((next) => {
        console.log(next);
        return "Final value";
    })
    .then((final) => {
        console.log(final);
    })
    .catch((error) => {
        console.error("Error:", error);
    })
    .finally(() => {
        console.log("Cleanup - always runs");
    });

// Output (after 1 second):
// First value
// Next value
// Final value
// Cleanup - always runs
```

### Promise States

A promise is always in one of three states (and can only transition once):

- **Pending**: Initial state, not settled
- **Fulfilled**: Operation completed successfully
- **Rejected**: Operation failed

---

## Async/Await

Async/await makes async code look synchronous. An `async` function always returns a Promise. `await` pauses execution until the Promise settles.

**General Syntax:**
```typescript
async function functionName(): Promise<ReturnType> {
    const result = await someAsyncOperation();
    return result;
}
```

Syntactic sugar over Promises:

```typescript
// Simulated API function
function fetchUser(id: number): Promise<{ id: number; name: string }> {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve({ id, name: "Alice" });
        }, 1000);
    });
}

async function main(): Promise<void> {
    console.log("Fetching user...");
    
    try {
        const user = await fetchUser(1);
        console.log("User:", user);
    } catch (error) {
        console.error("Failed to fetch user:", error);
    }
}

main();
// Output: Fetching user...
// Output (after 1 second): User: { id: 1, name: "Alice" }
```

### Arrow Function Async

```typescript
const fetchData = async (): Promise<string> => {
    const response = await fetch("/api/data");
    return response.text();
};

const result = await fetchData();
console.log(result);
// Output: (response text from API)
```

---

## Error Handling

### Try-Catch with Async/Await

```typescript
async function riskyOperation(): Promise<void> {
    try {
        const result = await mightFail();
        console.log("Success:", result);
    } catch (error) {
        if (error instanceof Error) {
            console.error("Error:", error.message);
        }
    } finally {
        console.log("Cleanup - always runs");
    }
}

// If mightFail() succeeds:
// Output: Success: (result)
// Output: Cleanup - always runs

// If mightFail() throws:
// Output: Error: (error message)
// Output: Cleanup - always runs
```

### Catching Multiple Errors

```typescript
class NetworkError extends Error {
    constructor(message: string) {
        super(message);
        this.name = "NetworkError";
    }
}

class ValidationError extends Error {
    constructor(message: string) {
        super(message);
        this.name = "ValidationError";
    }
}

async function complexOperation(): Promise<void> {
    try {
        await step1();
        await step2();
        await step3();
        console.log("All steps completed!");
    } catch (error) {
        if (error instanceof NetworkError) {
            console.error("Network issue:", error.message);
        } else if (error instanceof ValidationError) {
            console.error("Validation issue:", error.message);
        } else {
            throw error;  // Re-throw unknown errors
        }
    }
}

// Output depends on which step fails and what type of error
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
// Simulated async functions
const fetchUsers = (): Promise<string[]> => 
    new Promise(r => setTimeout(() => r(["Alice", "Bob"]), 100));
const fetchPosts = (): Promise<string[]> => 
    new Promise(r => setTimeout(() => r(["Post 1", "Post 2"]), 200));
const fetchComments = (): Promise<string[]> => 
    new Promise(r => setTimeout(() => r(["Comment 1"]), 150));

try {
    console.log("Fetching all data...");
    const startTime = Date.now();
    
    const [users, posts, comments] = await Promise.all([
        fetchUsers(),
        fetchPosts(),
        fetchComments()
    ]);
    
    console.log("Users:", users);
    console.log("Posts:", posts);
    console.log("Comments:", comments);
    console.log(`Total time: ${Date.now() - startTime}ms`);
} catch (error) {
    console.error("One request failed:", error);
}
// Output: Fetching all data...
// Output: Users: ["Alice", "Bob"]
// Output: Posts: ["Post 1", "Post 2"]
// Output: Comments: ["Comment 1"]
// Output: Total time: ~200ms (not 450ms - runs in parallel!)
```

### Promise.allSettled - Get All Results

Waits for all promises to complete and returns their results (never rejects):

```typescript
const fetchGood = (): Promise<string> => 
    new Promise(r => setTimeout(() => r("Good data"), 100));
const fetchBad = (): Promise<string> => 
    new Promise((_, reject) => setTimeout(() => reject(new Error("Failed")), 100));

const results = await Promise.allSettled([
    fetchGood(),
    fetchBad(),
    fetchGood()
]);

results.forEach((result, index) => {
    if (result.status === "fulfilled") {
        console.log(`Promise ${index} succeeded:`, result.value);
    } else {
        console.log(`Promise ${index} failed:`, result.reason.message);
    }
});
// Output: Promise 0 succeeded: Good data
// Output: Promise 1 failed: Failed
// Output: Promise 2 succeeded: Good data
```

### Promise.race - First to Complete

Returns the first promise to settle (whether success or failure):

```typescript
const fast = new Promise<string>(r => setTimeout(() => r("Fast!"), 100));
const slow = new Promise<string>(r => setTimeout(() => r("Slow..."), 500));

const result = await Promise.race([fast, slow]);
console.log(result);
// Output: Fast!  (slow promise is ignored)
```

### Promise.any - First to Succeed

Returns the first promise to succeed (ignores failures unless all fail):

```typescript
const fail1 = new Promise<string>((_, reject) => 
    setTimeout(() => reject(new Error("Fail 1")), 100));
const fail2 = new Promise<string>((_, reject) => 
    setTimeout(() => reject(new Error("Fail 2")), 200));
const succeed = new Promise<string>(resolve => 
    setTimeout(() => resolve("Success!"), 300));

try {
    const result = await Promise.any([fail1, fail2, succeed]);
    console.log(result);
} catch (error) {
    console.error("All promises failed");
}
// Output: Success!  (failures are ignored since one succeeded)

// If ALL fail:
const allFail = await Promise.any([fail1, fail2]).catch(() => "All failed");
console.log(allFail);
// Output: All failed
```

---

## Sequential vs Parallel

**Visual comparison:**
```
[Sequential]
  Task1 -----> Task2 -----> Task3 -----> Done
  (1s)        (1s)         (1s)         = 3s total

[Parallel]
  Task1 -----\
  Task2 ------}-----> Done
  Task3 -----/        = 1s total (max of all)
```

### Sequential (One at a Time)

```typescript
const delay = (ms: number, value: string): Promise<string> =>
    new Promise(r => setTimeout(() => r(value), ms));

async function sequential(): Promise<void> {
    console.log("Starting sequential...");
    const start = Date.now();
    
    const a = await delay(1000, "A");  // Wait 1s
    const b = await delay(1000, "B");  // Then wait 1s
    const c = await delay(1000, "C");  // Then wait 1s
    
    console.log("Results:", a, b, c);
    console.log(`Time: ${Date.now() - start}ms`);
}

await sequential();
// Output: Starting sequential...
// Output (after 3s): Results: A B C
// Output: Time: ~3000ms
```

### Parallel (All at Once)

```typescript
async function parallel(): Promise<void> {
    console.log("Starting parallel...");
    const start = Date.now();
    
    const [a, b, c] = await Promise.all([
        delay(1000, "A"),
        delay(1000, "B"),
        delay(1000, "C")
    ]);
    
    console.log("Results:", a, b, c);
    console.log(`Time: ${Date.now() - start}ms`);
}

await parallel();
// Output: Starting parallel...
// Output (after 1s): Results: A B C
// Output: Time: ~1000ms  (3x faster!)
```

### Start Parallel, Await Later

```typescript
async function optimized(): Promise<void> {
    console.log("Starting optimized...");
    const start = Date.now();
    
    // Start all at once (no await yet)
    const aPromise = delay(1000, "A");
    const bPromise = delay(1000, "B");
    
    console.log("Doing other work...");
    
    // Await when needed
    const a = await aPromise;
    const b = await bPromise;
    
    console.log("Results:", a, b);
    console.log(`Time: ${Date.now() - start}ms`);
}

await optimized();
// Output: Starting optimized...
// Output: Doing other work...
// Output (after 1s): Results: A B
// Output: Time: ~1000ms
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

Process chunks of data as they arrive:

```typescript
// Simulated stream that yields chunks over time
async function* createStream(): AsyncGenerator<string> {
    const chunks = ["Hello", "World", "!"];
    for (const chunk of chunks) {
        await new Promise(r => setTimeout(r, 100));
        yield chunk;
    }
}

async function processStream(): Promise<void> {
    console.log("Processing stream...");
    for await (const chunk of createStream()) {
        console.log("Received:", chunk);
    }
    console.log("Stream complete");
}

await processStream();
// Output: Processing stream...
// Output (after 100ms): Received: Hello
// Output (after 200ms): Received: World
// Output (after 300ms): Received: !
// Output: Stream complete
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
    await sleep(1000);
    console.log("3 seconds total");
}

await demo();
// Output: Start
// Output (after 2s): 2 seconds later
// Output (after 3s): 3 seconds total
```

### Timeout Wrapper

```typescript
function withTimeout<T>(promise: Promise<T>, ms: number): Promise<T> {
    const timeout = new Promise<never>((_, reject) => {
        setTimeout(() => reject(new Error(`Timeout after ${ms}ms`)), ms);
    });
    
    return Promise.race([promise, timeout]);
}

// Fast operation - succeeds
const fast = new Promise<string>(r => setTimeout(() => r("Done!"), 100));
try {
    const result = await withTimeout(fast, 5000);
    console.log(result);
} catch (error) {
    console.error((error as Error).message);
}
// Output: Done!

// Slow operation - times out
const slow = new Promise<string>(r => setTimeout(() => r("Done!"), 10000));
try {
    const result = await withTimeout(slow, 1000);
    console.log(result);
} catch (error) {
    console.error((error as Error).message);
}
// Output: Timeout after 1000ms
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
            console.log(`Attempt ${i + 1} failed`);
            if (i === retries - 1) throw error;
            await sleep(delay);
        }
    }
    throw new Error("Should not reach here");
}

// Simulated flaky operation (fails twice, then succeeds)
let attempts = 0;
const flakyOperation = async (): Promise<string> => {
    attempts++;
    if (attempts < 3) {
        throw new Error("Temporary failure");
    }
    return "Success!";
};

try {
    const result = await retry(flakyOperation, 3, 500);
    console.log("Result:", result);
} catch (error) {
    console.error("All retries failed");
}
// Output: Attempt 1 failed
// Output (after 500ms): Attempt 2 failed
// Output (after 500ms): Result: Success!
```

### Queue Pattern

Process tasks one at a time in order:

```typescript
class AsyncQueue {
    private queue: (() => Promise<void>)[] = [];
    private running = false;
    
    add(name: string, task: () => Promise<void>): void {
        this.queue.push(async () => {
            console.log(`Starting: ${name}`);
            await task();
            console.log(`Completed: ${name}`);
        });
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

const queue = new AsyncQueue();
const delay = (ms: number) => new Promise(r => setTimeout(r, ms));

queue.add("Task A", () => delay(200));
queue.add("Task B", () => delay(100));
queue.add("Task C", () => delay(150));
// Output: Starting: Task A
// Output (after 200ms): Completed: Task A
// Output: Starting: Task B
// Output (after 100ms): Completed: Task B
// Output: Starting: Task C
// Output (after 150ms): Completed: Task C
```

---

## Typing Async Functions

Async functions always return a Promise. TypeScript helps you specify what the Promise will resolve to:

```typescript
// Function returning Promise explicitly
function getData(): Promise<string> {
    return Promise.resolve("Hello");
}

// Async function (automatically returns Promise)
async function getDataAsync(): Promise<string> {
    return "Hello";  // Wrapped in Promise automatically
}

console.log(await getData());
// Output: Hello

console.log(await getDataAsync());
// Output: Hello

// Void async (no return value)
async function logMessage(): Promise<void> {
    await new Promise(r => setTimeout(r, 100));
    console.log("Message logged");
}

await logMessage();
// Output: Message logged

// Generic async function
async function fetchJSON<T>(data: T): Promise<T> {
    await new Promise(r => setTimeout(r, 50));
    return data;
}

interface User {
    id: number;
    name: string;
}

const user = await fetchJSON<User>({ id: 1, name: "Alice" });
console.log("User:", user.name);
// Output: User: Alice
```

---

## Common Mistakes

### Forgetting await

```typescript
// WRONG - returns Promise, not resolved value
async function bad(): Promise<void> {
    const promise = fetch("/api");  // Missing await!
    console.log(promise);
}

await bad();
// Output: Promise { <pending> }  (not the actual data!)

// CORRECT
async function good(): Promise<void> {
    const response = await fetch("/api");
    console.log(response.status);
}

await good();
// Output: 200  (or actual status code)
```

### Unnecessary async

```typescript
// Unnecessary async - just wraps value in Promise
async function unnecessary(): Promise<number> {
    return 42;  // Just returns a value
}

// Better - no async needed if no await
function better(): number {
    return 42;
}

// BUT async IS needed if you use await inside
async function needsAsync(): Promise<number> {
    await someAsyncOp();
    return 42;
}
```

### Sequential when Parallel is Better

```typescript
const delay = (ms: number, val: string): Promise<string> =>
    new Promise(r => setTimeout(() => r(val), ms));

// SLOW - waits for each one sequentially
async function slow(): Promise<void> {
    const start = Date.now();
    const a = await delay(1000, "A");
    const b = await delay(1000, "B");
    const c = await delay(1000, "C");
    console.log(`Slow: ${Date.now() - start}ms`);
}

await slow();
// Output: Slow: ~3000ms

// FAST - runs in parallel
async function fast(): Promise<void> {
    const start = Date.now();
    const [a, b, c] = await Promise.all([
        delay(1000, "A"),
        delay(1000, "B"),
        delay(1000, "C")
    ]);
    console.log(`Fast: ${Date.now() - start}ms`);
}

await fast();
// Output: Fast: ~1000ms
```

---

## Quick Reference

| Pattern | Syntax | What It Does |
|---------|--------|-------------|
| Create Promise | `new Promise<T>((resolve, reject) => { })` | Create a new Promise |
| Async function | `async function fn(): Promise<T> { }` | Function that returns Promise |
| Await | `const result = await promise;` | Wait for Promise to resolve |
| Error handling | `try { await fn(); } catch (e) { }` | Catch async errors |
| All succeed | `Promise.all([p1, p2])` | Wait for all, fail if any fails |
| All results | `Promise.allSettled([p1, p2])` | Get all results (never rejects) |
| First done | `Promise.race([p1, p2])` | First to complete (success or fail) |
| First success | `Promise.any([p1, p2])` | First to succeed |
| Async for | `for await (const x of iter) { }` | Iterate over async values |

**Common patterns:**
```typescript
// Sleep/delay
const sleep = (ms: number) => new Promise(r => setTimeout(r, ms));

// Timeout wrapper
const withTimeout = <T>(p: Promise<T>, ms: number) =>
    Promise.race([p, sleep(ms).then(() => { throw new Error("Timeout"); })]);

// Retry pattern
async function retry<T>(fn: () => Promise<T>, n: number): Promise<T> {
    for (let i = 0; i < n; i++) {
        try { return await fn(); } catch { if (i === n - 1) throw e; }
    }
    throw new Error("Unreachable");
}
```

---

[<- Previous: Modules](./14-modules.md) | [Next: Error Handling ->](./16-error-handling.md)
