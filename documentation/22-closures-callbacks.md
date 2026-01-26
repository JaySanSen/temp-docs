# 22. Closures and Callbacks

[<- Previous: Utility Types](./21-utility-types.md) | [Next: Decorators ->](./23-decorators.md)

**Quick Reference:** [Closures and Callbacks Cheatsheet](../cheatsheets/closures-callbacks-cheatsheet.md)

---

## What Are Closures and Callbacks?

Closures and callbacks are fundamental JavaScript patterns that TypeScript fully supports with type safety.

- **Closure**: A function that "remembers" variables from its outer scope
- **Callback**: A function passed to another function to be called later

**Visual explanation:**
```
[Closure]

  function outer() {           <-- Outer function
      let count = 0;           <-- Variable in outer scope
      
      return function inner() {     <-- Inner function
          count++;             <-- Accesses outer variable
          return count;
      };
  }
  
  The inner function "closes over" count.
  Even after outer() returns, count stays alive.


[Callback]

  function doSomething(callback) {
      // ... do work ...
      callback();   <-- Call the passed function
  }
  
  doSomething(() => console.log("Done!"));
  //          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  //          This function is a "callback"
```

These concepts are essential for:
- Asynchronous programming
- Event handling
- Data encapsulation
- Functional programming patterns

---

## What is a Closure?

A closure is created when a function accesses variables from its outer (enclosing) scope. The inner function "closes over" these variables, keeping them alive even after the outer function returns.

**General Pattern:**
```typescript
function outerFunction(): () => ReturnType {
    let closedVariable = initialValue;  // This variable is "closed over"
    
    return function innerFunction(): ReturnType {
        // Access and/or modify closedVariable
        return closedVariable;
    };
}
```

```typescript
function createCounter(): () => number {
    let count = 0;  // This variable is "closed over"
    
    return function(): number {
        count++;  // Inner function accesses outer variable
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

// Each call to createCounter creates a new closure with its own 'count'
const counter2 = createCounter();
console.log(counter2());
// Output: 1  (separate count, starts fresh)

// Original counter still has its own count
console.log(counter());
// Output: 4  (continued from before)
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
                console.log(`Deposited $${amount}. New balance: $${balance}`);
            }
        },
        withdraw(amount: number): boolean {
            if (amount > 0 && amount <= balance) {
                balance -= amount;
                console.log(`Withdrew $${amount}. New balance: $${balance}`);
                return true;
            }
            console.log(`Cannot withdraw $${amount}. Balance: $${balance}`);
            return false;
        },
        getBalance(): number {
            return balance;
        }
    };
}

const account = createBankAccount(100);

account.deposit(50);
// Output: Deposited $50. New balance: $150

console.log(`Balance: $${account.getBalance()}`);
// Output: Balance: $150

account.withdraw(30);
// Output: Withdrew $30. New balance: $120

account.withdraw(200);
// Output: Cannot withdraw $200. Balance: $120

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

console.log(double(5));
// Output: 10

console.log(triple(5));
// Output: 15

console.log(toPercent(0.5));
// Output: 50

console.log(double(triple(2)));  // double(6) = 12
// Output: 12
```

### 3. Memoization (Caching)

Remember previous results to avoid recalculation:

```typescript
function createMemoizedFunction<T, R>(
    fn: (arg: T) => R
): (arg: T) => R {
    const cache = new Map<T, R>();  // Closed over - persists between calls
    
    return function(arg: T): R {
        if (cache.has(arg)) {
            console.log(`Cache hit for ${arg}`);
            return cache.get(arg)!;
        }
        
        console.log(`Computing for ${arg}...`);
        const result = fn(arg);
        cache.set(arg, result);
        return result;
    };
}

// Simple expensive calculation
function expensiveSquare(n: number): number {
    // Simulate expensive work
    return n * n;
}

const memoSquare = createMemoizedFunction(expensiveSquare);

console.log(memoSquare(5));
// Output: Computing for 5...
// Output: 25

console.log(memoSquare(5));
// Output: Cache hit for 5
// Output: 25

console.log(memoSquare(10));
// Output: Computing for 10...
// Output: 100

console.log(memoSquare(5));
// Output: Cache hit for 5
// Output: 25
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

// When user clicks the button:
// Output (1st click): Clicked 1 times
// Output (2nd click): Clicked 2 times
// Output (3rd click): Clicked 3 times
// ... clickCount persists between clicks
```

---

## What is a Callback?

A callback is a function passed as an argument to another function, to be executed later. Callbacks are fundamental to JavaScript's asynchronous nature.

**General Pattern:**
```typescript
function doWork(callback: (result: Type) => void): void {
    // ... do some work ...
    callback(result);  // Call the passed function when ready
}

// Usage:
doWork((result) => {
    // Handle the result
});
```

```typescript
// Simple callback example
function greet(name: string, callback: (message: string) => void): void {
    const message = `Hello, ${name}!`;
    callback(message);  // Execute the callback
}

greet("World", (msg) => {
    console.log(msg);
});
// Output: Hello, World!

greet("TypeScript", (msg) => {
    console.log(msg.toUpperCase());
});
// Output: HELLO, TYPESCRIPT!
```

---

## Typing Callbacks in TypeScript

TypeScript lets you precisely define callback signatures for type safety:

```typescript
// Callback with no parameters, no return
type SimpleCallback = () => void;

// Callback with parameters
type DataCallback = (data: string, index: number) => void;

// Callback with return value
type FilterCallback = (item: number) => boolean;

// Callback with optional parameters
type OptionalCallback = (value: string, index?: number) => void;

// Generic callback - works with any type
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
console.log(evens);
// Output: [2, 4]

// map callback transforms values
const doubled = numbers.map((n: number): number => n * 2);
console.log(doubled);
// Output: [2, 4, 6, 8, 10]

// forEach callback returns nothing (void)
numbers.forEach((n: number): void => {
    console.log(`Number: ${n}`);
});
// Output: Number: 1
// Output: Number: 2
// Output: Number: 3
// Output: Number: 4
// Output: Number: 5

// reduce callback accumulates values
const sum = numbers.reduce(
    (acc: number, n: number): number => acc + n,
    0
);
console.log(sum);
// Output: 15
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

processItems(["apple", "banana", "cherry"], (item, index) => {
    console.log(`${index}: ${item}`);
});
// Output: 0: apple
// Output: 1: banana
// Output: 2: cherry

console.log("Done processing");
// Output: Done processing
// Note: "Done processing" prints AFTER all items (synchronous)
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

// Register callbacks
emitter.on("message", (event) => {
    console.log("Listener 1 received:", event.data);
});

emitter.on("message", (event) => {
    console.log("Listener 2 received:", event.data);
});

// Emit events
emitter.emit("message", "Hello!");
// Output: Listener 1 received: Hello!
// Output: Listener 2 received: Hello!

emitter.emit("message", { text: "World" });
// Output: Listener 1 received: { text: "World" }
// Output: Listener 2 received: { text: "World" }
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

// If image loads successfully:
// Output: Loaded: 800x600

// If image fails to load:
// Output: Failed to load photo.jpg
```

---

## Callback Hell and Solutions

When callbacks nest deeply, code becomes hard to read ("callback hell" or "pyramid of doom"):

**Visual: The Pyramid of Doom**
```
getData((data) => {
    processData(data, (processed) => {
        saveData(processed, (saved) => {
            notifyUser(saved, (notified) => {
                console.log("Done!");
            });     <-- Hard to track matching braces
        });         <-- Indentation keeps growing
    });             <-- Error handling is scattered
});                 <-- Difficult to maintain
```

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

**The Problem:** With `var`, all closures share the same variable:

```typescript
// WRONG: All callbacks share the same 'i'
for (var i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i);
    }, 100);
}
// Output (after 100ms): 3
// Output (after 100ms): 3
// Output (after 100ms): 3
// Why? By the time callbacks run, the loop finished and i === 3

// RIGHT: Use let (block-scoped) - each iteration gets its own 'i'
for (let i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i);
    }, 100);
}
// Output (after 100ms): 0
// Output (after 100ms): 1
// Output (after 100ms): 2

// RIGHT: Create new scope with IIFE (Immediately Invoked Function Expression)
for (var i = 0; i < 3; i++) {
    ((index) => {
        setTimeout(() => {
            console.log(index);
        }, 100);
    })(i);  // Pass current value of i
}
// Output (after 100ms): 0
// Output (after 100ms): 1
// Output (after 100ms): 2
```

### 2. Memory Leaks

Closures keep references alive, which can cause memory leaks if not careful:

```typescript
function createHandler(): () => void {
    const largeData = new Array(1000000).fill("data");
    
    return function(): void {
        // Even if we don't use largeData,
        // some engines may keep it in memory
        console.log("Handler called");
    };
}

const handler = createHandler();
handler();
// Output: Handler called
// Problem: largeData (1 million items) may still be in memory!

// To avoid leaks, null out references when done
function createSafeHandler(): () => void {
    let largeData: string[] | null = new Array(1000000).fill("data");
    
    return function(): void {
        if (largeData) {
            console.log("Using data:", largeData.length);
            largeData = null;  // Release reference
        } else {
            console.log("Data already released");
        }
    };
}

const safeHandler = createSafeHandler();
safeHandler();
// Output: Using data: 1000000
// Memory is now freed!

safeHandler();
// Output: Data already released
```

---

## Practical Examples

### Debounce Function

Delays execution until after a pause. Useful for search inputs, window resizing, etc.

```
[How Debounce Works]

  Call 1  Call 2  Call 3  Call 4         Execute!
    |       |       |       |               |
    v       v       v       v               v
  --x-------x-------x-------x---[300ms]---->
            
  Each call resets the timer. Only executes after 300ms of silence.
```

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

// Rapid calls - only the last one executes
debouncedSearch("h");
debouncedSearch("he");
debouncedSearch("hel");
debouncedSearch("hello");

// Output (after 300ms pause): Searching for: hello
// Only "hello" triggers the search - previous calls were cancelled
```

### Throttle Function

Limits execution frequency. Useful for scroll handlers, mousemove events, etc.

```
[How Throttle Works]

  Call  Call  Call  Call  Call  Call  Call
    |     |     |     |     |     |     |
    v     v     v     v     v     v     v
  --E-----x-----x-----E-----x-----x-----E-->
    
  E = Executes, x = Ignored
  Executes at most once per time period (e.g., 100ms)
```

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

const throttledLog = throttle((message: string) => {
    console.log("Throttled:", message);
}, 1000);

throttledLog("first");   // Executes immediately
throttledLog("second");  // Ignored (within 1000ms)
throttledLog("third");   // Ignored (within 1000ms)

// Output: Throttled: first
// (after 1 second, calls are allowed again)

// Real-world usage:
const throttledScroll = throttle(() => {
    console.log("Scroll position:", window.scrollY);
}, 100);

window.addEventListener("scroll", throttledScroll);
// Logs at most every 100ms during scrolling
```

### Once Function

Ensures a function runs only once, returning the cached result on subsequent calls:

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

console.log(initOnce());
// Output: Initializing...
// Output: { initialized: true }

console.log(initOnce());
// Output: { initialized: true }  (no "Initializing..." - uses cached result)

console.log(initOnce());
// Output: { initialized: true }  (still cached)
```

---

## Summary

| Concept | Description | Use Case | Example |
|---------|-------------|----------|----------|
| Closure | Function + its outer variables | Data privacy, factories, memoization | `createCounter()` |
| Callback | Function passed to another function | Async operations, events | `array.map(fn)` |
| Synchronous callback | Executes immediately | Array methods (map, filter) | `[1,2].forEach(x => ...)` |
| Asynchronous callback | Executes later | Timers, network, events | `setTimeout(fn, 1000)` |
| Debounce | Wait for pause before executing | Search input, resize | `debounce(fn, 300)` |
| Throttle | Limit execution frequency | Scroll, mousemove | `throttle(fn, 100)` |

**Key Points:**
- Closures "remember" variables from their creation scope
- Callbacks enable async programming and event handling
- TypeScript adds type safety to both patterns
- Prefer Promises/async-await over deeply nested callbacks
- Watch for loop variable capture (`var` vs `let`) and memory leak pitfalls
- Use `debounce` for "wait until done typing", `throttle` for "at most once per X ms"
