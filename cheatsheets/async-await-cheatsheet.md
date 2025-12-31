# Async/Await and Promises Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Async/Await](../documentation/15-async-await.md)

Quick reference for async JavaScript/TypeScript: promises, async/await, and common patterns.

---

## What Problem Async/Await Solves

JavaScript is single-threaded, but it can start work that finishes later (network, timers, file I/O). Without good patterns, you end up with deeply nested callbacks.

- JavaScript behavior: async work finishes later; code continues immediately.
- TypeScript improvement: you can type async functions (`Promise<T>`) so you know what they resolve to.

---

## Key Terms

- Promise: a wrapper for a value that will be available later (or fail)
- async function: always returns a Promise
- await: pauses inside an async function until the Promise settles

---

## The Event Loop (Very Simplified)

Order is typically:
1. Synchronous code (call stack)
2. Microtasks (Promise callbacks)
3. Macrotasks (timers like `setTimeout`)

This explains why promises often run “before” timeouts.

---

## Callbacks (The Old Style)

```ts
// Callback-based function.
// The callback receives either an error or data.
function fetchData(callback: (error: Error | null, data?: string) => void): void {
    setTimeout(() => {
        callback(null, "Data loaded");
    }, 1000);
}

fetchData((error, data) => {
    if (error) {
        console.error(error);
        return;
    }

    console.log(data);
});

// Problem: nested callbacks become hard to read and maintain.
```

---

## Promises

### Creating a Promise

```ts
// Promise<string> means it will resolve to a string.
const promise = new Promise<string>((resolve, reject) => {
    setTimeout(() => {
        const success = true;

        if (success) {
            resolve("Operation successful");
            return;
        }

        reject(new Error("Operation failed"));
    }, 1000);
});
```

### Consuming a Promise (then/catch/finally)

```ts
promise
    .then((result) => {
        // result is string
        console.log(result);
        return "Next value";
    })
    .then((next) => {
        console.log(next);
    })
    .catch((error) => {
        // error is unknown in TS; narrow if needed.
        console.error(error);
    })
    .finally(() => {
        console.log("Cleanup");
    });
```

---

## Async/Await (Promises, but Easier to Read)

```ts
// async function: always returns Promise<T>.
async function fetchText(): Promise<string> {
    // In real apps, this could be fetch(url).
    // Here we simulate async work.
    const result = await new Promise<string>((resolve) => {
        setTimeout(() => resolve("hello"), 100);
    });

    return result;
}

async function main(): Promise<void> {
    try {
        const text = await fetchText();
        console.log(text);
    } catch (error) {
        // error is unknown; narrow before using.
        if (error instanceof Error) {
            console.error(error.message);
        }
    }
}

main();
```

### Async Arrow Function

```ts
// Arrow function can also be async.
const fetchData = async (): Promise<string> => {
    const result = await new Promise<string>((resolve) => {
        setTimeout(() => resolve("data"), 100);
    });

    return result;
};
```

---

## Error Handling Patterns

### try/catch/finally with await

```ts
async function riskyOperation(): Promise<void> {
    try {
        // Await inside try to catch rejections.
        const value = await Promise.resolve("ok");
        console.log(value);
    } catch (error) {
        if (error instanceof Error) {
            console.error(error.message);
        }
    } finally {
        console.log("Cleanup");
    }
}
```

---

## Promise Combinators (Run Multiple Promises)

| Combinator | Behavior |
|------------|----------|
| `Promise.all` | Wait for all; rejects if any rejects |
| `Promise.allSettled` | Wait for all; never rejects |
| `Promise.race` | First to settle (resolve or reject) |
| `Promise.any` | First to resolve; rejects if all reject |

### `Promise.all` (All Must Succeed)

```ts
async function loadAll(): Promise<void> {
    const p1 = Promise.resolve("users");
    const p2 = Promise.resolve("posts");

    try {
        const [users, posts] = await Promise.all([p1, p2]);
        // users and posts are both strings here.
        console.log(users, posts);
    } catch (error) {
        // Any rejection ends up here.
        console.error(error);
    }
}
```

### `Promise.allSettled` (Collect Success and Failure)

```ts
async function loadAllSettled(): Promise<void> {
    const results = await Promise.allSettled([
        Promise.resolve("ok"),
        Promise.reject(new Error("broken"))
    ]);

    // Each result is either fulfilled or rejected.
    for (const result of results) {
        if (result.status === "fulfilled") {
            console.log("fulfilled:", result.value);
        } else {
            console.log("rejected:", result.reason);
        }
    }
}
```

### `Promise.race` (First to Finish)

```ts
async function firstWins(): Promise<void> {
    const fast = new Promise<string>((resolve) => setTimeout(() => resolve("fast"), 50));
    const slow = new Promise<string>((resolve) => setTimeout(() => resolve("slow"), 200));

    const winner = await Promise.race([fast, slow]);
    console.log(winner);
}
```

### `Promise.any` (First Success)

```ts
async function firstSuccess(): Promise<void> {
    try {
        const result = await Promise.any([
            Promise.reject(new Error("server1")),
            Promise.resolve("server2")
        ]);

        console.log(result);
    } catch (error) {
        // If all promises reject, you end up here.
        console.error(error);
    }
}
```

---

## Sequential vs Parallel

### Sequential (Slower when tasks are independent)

```ts
async function sequential(): Promise<void> {
    const a = await Promise.resolve("A");
    const b = await Promise.resolve("B");
    console.log(a, b);
}
```

### Parallel (Faster when tasks are independent)

```ts
async function parallel(): Promise<void> {
    const [a, b] = await Promise.all([
        Promise.resolve("A"),
        Promise.resolve("B")
    ]);

    console.log(a, b);
}
```

---

## Common Patterns

### Sleep / Delay

```ts
function sleep(ms: number): Promise<void> {
    return new Promise((resolve) => setTimeout(resolve, ms));
}

async function demo(): Promise<void> {
    console.log("Start");
    await sleep(200);
    console.log("Later");
}
```

### Timeout Wrapper

```ts
// Wrap a promise so it fails if it takes too long.
function withTimeout<T>(promise: Promise<T>, ms: number): Promise<T> {
    const timeout = new Promise<never>((_, reject) => {
        setTimeout(() => reject(new Error("Timeout")), ms);
    });

    // race returns the first promise that settles.
    return Promise.race([promise, timeout]);
}
```

### Retry

```ts
async function retry<T>(
    fn: () => Promise<T>,
    retries: number = 3,
    delayMs: number = 100
): Promise<T> {
    for (let attempt = 0; attempt < retries; attempt++) {
        try {
            return await fn();
        } catch (error) {
            // On last attempt, rethrow.
            if (attempt === retries - 1) {
                throw error;
            }
            await sleep(delayMs);
        }
    }

    // This line is unreachable, but keeps the function total.
    throw new Error("Unreachable");
}
```

---

## Typing Async Functions

```ts
// Promise-returning function (manual).
function fetchData(): Promise<string> {
    return Promise.resolve("data");
}

// async function (automatic Promise).
async function fetchDataAsync(): Promise<string> {
    return "data";
}

// Generic async: result type is T.
async function fetchJSON<T>(value: T): Promise<T> {
    // In real usage, you'd parse JSON and return it as T.
    return value;
}

interface UserSummary {
    id: number;
    name: string;
}

async function example(): Promise<void> {
    const user = await fetchJSON<UserSummary>({ id: 1, name: "John" });
    console.log(user.name);
}
```

---

## Common Mistakes

### Forgetting `await`

```ts
async function bad(): Promise<void> {
    // Missing await: data is a Promise, not the resolved value.
    const data = Promise.resolve("data");
    console.log(data);
}

async function good(): Promise<void> {
    const data = await Promise.resolve("data");
    console.log(data);
}
```

### Unnecessary async

```ts
// If you don't use await inside, you might not need async.
function better(): number {
    return 42;
}
```

---

## Quick Reference

```ts
// Create a promise
new Promise<T>((resolve, reject) => {
    // resolve(value) or reject(error)
});

// async function
async function fn(): Promise<string> {
    return "text";
}

// await inside async
async function useIt(): Promise<void> {
    const result = await Promise.resolve(123);
    console.log(result);
}

// combinators
Promise.all([]);
Promise.allSettled([]);
Promise.race([]);
Promise.any([]);
``` 
