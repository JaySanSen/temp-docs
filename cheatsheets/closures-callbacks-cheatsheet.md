# Closures and Callbacks Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Closures and Callbacks](../documentation/22-closures-callbacks.md)

Quick reference for closures and callbacks in TypeScript.

---

## What Problem These Patterns Solve

**Closures:**
- Create private variables (data encapsulation)
- Remember state between function calls
- Build function factories

**Callbacks:**
- Handle asynchronous operations
- Respond to events
- Customize behavior of functions

---

## Closures

A closure is a function that "remembers" variables from its outer scope.

### Basic Closure

```typescript
function outer(): () => number {
    let count = 0;  // Closed over
    
    return function inner(): number {
        count++;
        return count;
    };
}

const counter = outer();
counter();  // 1
counter();  // 2
counter();  // 3
```

### Private Variables

```typescript
function createWallet(initial: number) {
    let balance = initial;  // Private
    
    return {
        add: (n: number) => { balance += n; },
        spend: (n: number) => { 
            if (n <= balance) balance -= n; 
        },
        check: () => balance
    };
}

const wallet = createWallet(100);
wallet.spend(30);
wallet.check();  // 70
// wallet.balance is undefined - truly private
```

### Function Factory

```typescript
function createMultiplier(factor: number) {
    return (n: number) => n * factor;
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

double(5);  // 10
triple(5);  // 15
```

### Memoization

```typescript
function memoize<T, R>(fn: (arg: T) => R) {
    const cache = new Map<T, R>();
    
    return (arg: T): R => {
        if (cache.has(arg)) return cache.get(arg)!;
        const result = fn(arg);
        cache.set(arg, result);
        return result;
    };
}

const slowFn = (n: number) => { /* expensive */ return n * 2; };
const fastFn = memoize(slowFn);
```

---

## Callbacks

A callback is a function passed to another function to be called later.

### Basic Callback

```typescript
function greet(name: string, callback: (msg: string) => void) {
    callback(`Hello, ${name}!`);
}

greet("Alice", (msg) => console.log(msg));
```

### Typing Callbacks

```typescript
// No params, no return
type VoidCallback = () => void;

// With params
type DataCallback = (data: string) => void;

// With return
type FilterCallback = (item: number) => boolean;

// Error-first (Node.js style)
type NodeCallback<T> = (err: Error | null, data?: T) => void;
```

### Array Method Callbacks

```typescript
const nums = [1, 2, 3, 4, 5];

// filter: returns boolean
nums.filter((n) => n > 2);  // [3, 4, 5]

// map: transforms each item
nums.map((n) => n * 2);  // [2, 4, 6, 8, 10]

// reduce: accumulates
nums.reduce((sum, n) => sum + n, 0);  // 15

// find: returns first match
nums.find((n) => n > 3);  // 4

// some: any match?
nums.some((n) => n > 4);  // true

// every: all match?
nums.every((n) => n > 0);  // true

// forEach: side effects
nums.forEach((n) => console.log(n));
```

### Async Callback

```typescript
function fetchData(
    url: string,
    callback: (err: Error | null, data?: string) => void
) {
    setTimeout(() => {
        if (url.startsWith("http")) {
            callback(null, "data");
        } else {
            callback(new Error("Invalid URL"));
        }
    }, 1000);
}

fetchData("https://api.example.com", (err, data) => {
    if (err) console.error(err);
    else console.log(data);
});
```

---

## Common Patterns

### Debounce

Wait for pause before executing:

```typescript
function debounce<T extends (...args: any[]) => void>(
    fn: T,
    delay: number
) {
    let timeoutId: ReturnType<typeof setTimeout>;
    
    return (...args: Parameters<T>) => {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => fn(...args), delay);
    };
}

const search = debounce((q: string) => console.log(q), 300);
search("h");
search("he");
search("hello");  // Only this executes
```

### Throttle

Limit execution frequency:

```typescript
function throttle<T extends (...args: any[]) => void>(
    fn: T,
    limit: number
) {
    let inThrottle = false;
    
    return (...args: Parameters<T>) => {
        if (!inThrottle) {
            fn(...args);
            inThrottle = true;
            setTimeout(() => (inThrottle = false), limit);
        }
    };
}

const log = throttle(() => console.log("scroll"), 100);
window.addEventListener("scroll", log);
```

### Once

Run only once:

```typescript
function once<T extends (...args: any[]) => any>(fn: T) {
    let called = false;
    let result: ReturnType<T>;
    
    return (...args: Parameters<T>) => {
        if (!called) {
            called = true;
            result = fn(...args);
        }
        return result;
    };
}

const init = once(() => console.log("Init!"));
init();  // "Init!"
init();  // (nothing)
```

---

## Loop Pitfall

```typescript
// WRONG: var is function-scoped
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100);
}
// Prints: 3, 3, 3

// RIGHT: let is block-scoped
for (let i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100);
}
// Prints: 0, 1, 2
```

---

## Callback Hell vs Promises

```typescript
// Callback Hell (avoid)
getData((data) => {
    process(data, (result) => {
        save(result, (saved) => {
            notify(saved, () => {
                console.log("Done");
            });
        });
    });
});

// Promise Chain (better)
getData()
    .then(process)
    .then(save)
    .then(notify)
    .then(() => console.log("Done"));

// Async/Await (best)
async function run() {
    const data = await getData();
    const result = await process(data);
    const saved = await save(result);
    await notify(saved);
    console.log("Done");
}
```

---

## Quick Reference

| Pattern | Purpose | Example |
|---------|---------|---------|
| Closure | Private state | Counter, wallet |
| Factory | Create functions | Multiplier |
| Memoize | Cache results | Expensive calculations |
| Callback | Pass behavior | Array methods |
| Debounce | Wait for pause | Search input |
| Throttle | Limit frequency | Scroll handler |
| Once | Run one time | Initialization |

---

## Key Points

- Closures remember outer scope variables
- Use `let` in loops to avoid capture bugs
- Callbacks enable async and event handling
- Prefer async/await over nested callbacks
- Watch for memory leaks with closures
