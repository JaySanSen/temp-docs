# 22. Closures and Callbacks

[<- Previous: Utility Types](./21-utility-types.md) | [Next: Decorators ->](./23-decorators.md)

**Quick Reference:** [Closures and Callbacks Cheatsheet](../cheatsheets/closures-callbacks-cheatsheet.md)

---

## Overview

Closures and callbacks are fundamental JavaScript patterns that TypeScript fully supports with type safety.

- **Closure**: A function that "remembers" variables from its outer scope
- **Callback**: A function passed to another function to be called later

These concepts are essential for:
- Asynchronous programming
- Event handling
- Data encapsulation
- Functional programming patterns

---

## What is a Closure?

A closure is created when a function accesses variables from its outer (enclosing) scope. The inner function "closes over" these variables, keeping them alive even after the outer function returns.

```typescript
function createCounter(): () => number {
    let count = 0;  // This variable is "closed over"
    
    return function(): number {
        count++;  // Inner function accesses outer variable
        return count;
    };
}

const counter = createCounter();
console.log(counter());  // 1
console.log(counter());  // 2
console.log(counter());  // 3

// Each call creates a new closure with its own 'count'
const counter2 = createCounter();
console.log(counter2());  // 1 (separate count)
```

**Why does this work?**

When `createCounter` returns, normally `count` would be garbage collected. But because the returned function references `count`, JavaScript keeps it alive. The function and its referenced variables form a "closure".

---

## Closure Use Cases

### 1. Data Privacy (Encapsulation)

Closures can create private variables that can't be accessed from outside:

```typescript
function createBankAccount(initialBalance: number) {
    let balance = initialBalance;  // Private - not accessible outside
    
    return {
        deposit(amount: number): void {
            if (amount > 0) {
                balance += amount;
            }
        },
        withdraw(amount: number): boolean {
            if (amount > 0 && amount <= balance) {
                balance -= amount;
                return true;
            }
            return false;
        },
        getBalance(): number {
            return balance;
        }
    };
}

const account = createBankAccount(100);
account.deposit(50);
console.log(account.getBalance());  // 150

// Cannot access balance directly
// account.balance is undefined - it's truly private
```

### 2. Function Factories

Create specialized functions from a template:

```typescript
function createMultiplier(factor: number): (n: number) => number {
    return function(n: number): number {
        return n * factor;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);
const toPercent = createMultiplier(100);

console.log(double(5));     // 10
console.log(triple(5));     // 15
console.log(toPercent(0.5)); // 50
```

### 3. Memoization (Caching)

Remember previous results to avoid recalculation:

```typescript
function createMemoizedFunction<T, R>(
    fn: (arg: T) => R
): (arg: T) => R {
    const cache = new Map<T, R>();  // Closed over
    
    return function(arg: T): R {
        if (cache.has(arg)) {
            console.log("Cache hit");
            return cache.get(arg)!;
        }
        
        console.log("Computing...");
        const result = fn(arg);
        cache.set(arg, result);
        return result;
    };
}

// Expensive calculation
function fibonacci(n: number): number {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

const memoFib = createMemoizedFunction(fibonacci);
console.log(memoFib(10));  // Computing... 55
console.log(memoFib(10));  // Cache hit 55
```

### 4. Event Handlers with State

Maintain state across multiple event handler calls:

```typescript
function createClickTracker(elementId: string): void {
    let clickCount = 0;  // Maintained across clicks
    
    const element = document.getElementById(elementId);
    if (element) {
        element.addEventListener("click", function(): void {
            clickCount++;
            console.log(`Clicked ${clickCount} times`);
        });
    }
}

createClickTracker("myButton");
// Each click logs: "Clicked 1 times", "Clicked 2 times", etc.
```

---

## What is a Callback?

A callback is a function passed as an argument to another function, to be executed later. Callbacks are fundamental to JavaScript's asynchronous nature.

```typescript
// Simple callback example
function greet(name: string, callback: (message: string) => void): void {
    const message = `Hello, ${name}!`;
    callback(message);  // Execute the callback
}

greet("Alice", (msg) => {
    console.log(msg);  // "Hello, Alice!"
});
```

---

## Typing Callbacks in TypeScript

TypeScript lets you precisely define callback signatures:

```typescript
// Callback with no parameters, no return
type SimpleCallback = () => void;

// Callback with parameters
type DataCallback = (data: string, index: number) => void;

// Callback with return value
type FilterCallback = (item: number) => boolean;

// Callback with optional parameters
type OptionalCallback = (value: string, index?: number) => void;

// Generic callback
type GenericCallback<T> = (item: T) => void;

// Error-first callback (Node.js style)
type ErrorFirstCallback<T> = (error: Error | null, result?: T) => void;
```

### Using Typed Callbacks

```typescript
// Array methods use callbacks
const numbers = [1, 2, 3, 4, 5];

// filter callback returns boolean
const evens = numbers.filter((n: number): boolean => n % 2 === 0);

// map callback transforms values
const doubled = numbers.map((n: number): number => n * 2);

// forEach callback returns nothing
numbers.forEach((n: number): void => {
    console.log(n);
});

// reduce callback accumulates
const sum = numbers.reduce(
    (acc: number, n: number): number => acc + n,
    0
);
```

---

## Callback Patterns

### 1. Synchronous Callbacks

Execute immediately, before the function returns:

```typescript
function processItems<T>(
    items: T[],
    callback: (item: T, index: number) => void
): void {
    for (let i = 0; i < items.length; i++) {
        callback(items[i], i);
    }
}

processItems(["a", "b", "c"], (item, index) => {
    console.log(`${index}: ${item}`);
});
// 0: a
// 1: b
// 2: c
```

### 2. Asynchronous Callbacks

Execute later, after some operation completes:

```typescript
function fetchData(
    url: string,
    callback: (error: Error | null, data?: string) => void
): void {
    // Simulate async operation
    setTimeout(() => {
        if (url.startsWith("http")) {
            callback(null, `Data from ${url}`);
        } else {
            callback(new Error("Invalid URL"));
        }
    }, 1000);
}

fetchData("https://api.example.com", (error, data) => {
    if (error) {
        console.error(error.message);
    } else {
        console.log(data);
    }
});
console.log("Fetching...");  // This prints first!

// Output:
// Fetching...
// (after 1 second) Data from https://api.example.com
```

### 3. Event Callbacks

Handle events when they occur:

```typescript
type EventCallback = (event: { type: string; data: unknown }) => void;

class EventEmitter {
    private listeners: Map<string, EventCallback[]> = new Map();
    
    on(event: string, callback: EventCallback): void {
        if (!this.listeners.has(event)) {
            this.listeners.set(event, []);
        }
        this.listeners.get(event)!.push(callback);
    }
    
    emit(event: string, data: unknown): void {
        const callbacks = this.listeners.get(event);
        if (callbacks) {
            callbacks.forEach(cb => cb({ type: event, data }));
        }
    }
}

const emitter = new EventEmitter();
emitter.on("message", (event) => {
    console.log("Received:", event.data);
});
emitter.emit("message", "Hello!");  // Received: Hello!
```

### 4. Completion Callbacks

Signal when an operation is done:

```typescript
function loadImage(
    url: string,
    onSuccess: (img: HTMLImageElement) => void,
    onError: (error: Error) => void
): void {
    const img = new Image();
    img.onload = () => onSuccess(img);
    img.onerror = () => onError(new Error(`Failed to load ${url}`));
    img.src = url;
}

loadImage(
    "photo.jpg",
    (img) => console.log(`Loaded: ${img.width}x${img.height}`),
    (err) => console.error(err.message)
);
```

---

## Callback Hell and Solutions

When callbacks nest deeply, code becomes hard to read ("callback hell" or "pyramid of doom"):

```typescript
// Callback Hell - hard to read and maintain
getData((data) => {
    processData(data, (processed) => {
        saveData(processed, (saved) => {
            notifyUser(saved, (notified) => {
                console.log("Done!");
            });
        });
    });
});
```

### Solution 1: Named Functions

```typescript
function onDataReceived(data: string): void {
    processData(data, onDataProcessed);
}

function onDataProcessed(processed: string): void {
    saveData(processed, onDataSaved);
}

function onDataSaved(saved: string): void {
    notifyUser(saved, onUserNotified);
}

function onUserNotified(notified: boolean): void {
    console.log("Done!");
}

getData(onDataReceived);
```

### Solution 2: Promises (Recommended)

```typescript
getData()
    .then(data => processData(data))
    .then(processed => saveData(processed))
    .then(saved => notifyUser(saved))
    .then(() => console.log("Done!"))
    .catch(error => console.error(error));
```

### Solution 3: Async/Await (Recommended)

```typescript
async function handleData(): Promise<void> {
    try {
        const data = await getData();
        const processed = await processData(data);
        const saved = await saveData(processed);
        await notifyUser(saved);
        console.log("Done!");
    } catch (error) {
        console.error(error);
    }
}
```

---

## Common Closure Pitfalls

### 1. Loop Variable Capture

```typescript
// WRONG: All callbacks share the same 'i'
for (var i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i);  // Prints 3, 3, 3
    }, 100);
}

// RIGHT: Use let (block-scoped)
for (let i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i);  // Prints 0, 1, 2
    }, 100);
}

// RIGHT: Create new scope with IIFE
for (var i = 0; i < 3; i++) {
    ((index) => {
        setTimeout(() => {
            console.log(index);  // Prints 0, 1, 2
        }, 100);
    })(i);
}
```

### 2. Memory Leaks

Closures keep references alive, which can cause memory leaks:

```typescript
function createHandler(): () => void {
    const largeData = new Array(1000000).fill("data");
    
    return function(): void {
        // Even if we don't use largeData,
        // some engines may keep it in memory
        console.log("Handler called");
    };
}

// To avoid leaks, null out references when done
function createSafeHandler(): () => void {
    let largeData: string[] | null = new Array(1000000).fill("data");
    
    return function(): void {
        if (largeData) {
            console.log("Using data:", largeData.length);
            largeData = null;  // Release reference
        }
    };
}
```

---

## Practical Examples

### Debounce Function

Delays execution until after a pause:

```typescript
function debounce<T extends (...args: unknown[]) => void>(
    fn: T,
    delay: number
): (...args: Parameters<T>) => void {
    let timeoutId: ReturnType<typeof setTimeout> | null = null;
    
    return function(...args: Parameters<T>): void {
        if (timeoutId) {
            clearTimeout(timeoutId);
        }
        timeoutId = setTimeout(() => fn(...args), delay);
    };
}

const debouncedSearch = debounce((query: string) => {
    console.log("Searching for:", query);
}, 300);

// Only the last call executes (after 300ms pause)
debouncedSearch("h");
debouncedSearch("he");
debouncedSearch("hel");
debouncedSearch("hello");  // Only this runs
```

### Throttle Function

Limits execution frequency:

```typescript
function throttle<T extends (...args: unknown[]) => void>(
    fn: T,
    limit: number
): (...args: Parameters<T>) => void {
    let inThrottle = false;
    
    return function(...args: Parameters<T>): void {
        if (!inThrottle) {
            fn(...args);
            inThrottle = true;
            setTimeout(() => (inThrottle = false), limit);
        }
    };
}

const throttledScroll = throttle(() => {
    console.log("Scroll position:", window.scrollY);
}, 100);

window.addEventListener("scroll", throttledScroll);
```

### Once Function

Ensures function runs only once:

```typescript
function once<T extends (...args: unknown[]) => unknown>(
    fn: T
): (...args: Parameters<T>) => ReturnType<T> | undefined {
    let called = false;
    let result: ReturnType<T>;
    
    return function(...args: Parameters<T>): ReturnType<T> | undefined {
        if (!called) {
            called = true;
            result = fn(...args) as ReturnType<T>;
            return result;
        }
        return result;  // Return cached result
    };
}

const initOnce = once(() => {
    console.log("Initializing...");
    return { initialized: true };
});

initOnce();  // "Initializing..." { initialized: true }
initOnce();  // { initialized: true } (no log, returns cached)
initOnce();  // { initialized: true } (no log, returns cached)
```

---

## Summary

| Concept | Description | Use Case |
|---------|-------------|----------|
| Closure | Function + its outer variables | Data privacy, factories, memoization |
| Callback | Function passed to another function | Async operations, events, array methods |
| Synchronous callback | Executes immediately | Array methods (map, filter, forEach) |
| Asynchronous callback | Executes later | Timers, network requests, events |

**Key Points:**
- Closures "remember" variables from their creation scope
- Callbacks enable async programming and event handling
- TypeScript adds type safety to both patterns
- Prefer Promises/async-await over deeply nested callbacks
- Watch for loop variable capture and memory leak pitfalls
