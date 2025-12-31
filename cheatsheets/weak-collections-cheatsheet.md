# Weak Collections Cheat Sheet (WeakMap & WeakSet)

[<- Back to Guide](../guide.md) | **Full Documentation:** [Collections](../documentation/08-collections.md)

Quick reference for TypeScript/JavaScript WeakMap and WeakSet collections.

---

## What are Weak Collections?

**Weak collections** hold references to objects **weakly**, meaning:
- Objects can be garbage collected even if stored in the collection
- Prevent memory leaks when storing metadata about objects
- Not iterable (no keys(), values(), entries(), forEach())
- No size property

---

## WeakMap

A WeakMap is like Map but:
- Keys **must be objects** (not primitives)
- Keys are held **weakly** (can be garbage collected)
- **Not iterable**
- **No size property**

**Use cases:** Private data, caching, metadata without memory leaks

### Creating WeakMaps

```typescript
let wm = new WeakMap();

// Cannot initialize with array (unlike Map)
// Must add entries individually
```

---

## WeakMap Methods

### `set(key, value)`
Adds or updates entry. Returns the WeakMap.
- `key`: object (mandatory, primitives throw TypeError)
- `value`: any type (mandatory)

```typescript
let wm = new WeakMap();
let obj = {id: 1};

wm.set(obj, "data");                    // WeakMap {{…} => "data"}
// wm.set("string", "data");            // TypeError: Invalid value

let obj2 = {id: 2};
wm.set(obj2, 123).set({id: 3}, true);   // Chainable
```

---

### `get(key)`
Gets value for key. Returns value or `undefined`.
- `key`: object (mandatory)

```typescript
let wm = new WeakMap();
let obj = {id: 1};
wm.set(obj, "data");

wm.get(obj);                            // "data"
wm.get({id: 1});                        // undefined (different object)
```

---

### `has(key)`
Checks if key exists. Returns `boolean`.
- `key`: object (mandatory)

```typescript
let wm = new WeakMap();
let obj = {id: 1};
wm.set(obj, "data");

wm.has(obj);                            // true
wm.has({id: 1});                        // false (different object)
```

---

### `delete(key)`
Removes entry. Returns `boolean` (true if existed).
- `key`: object (mandatory)

```typescript
let wm = new WeakMap();
let obj = {id: 1};
wm.set(obj, "data");

wm.delete(obj);                         // true
wm.delete(obj);                         // false (already deleted)
```

---

## WeakMap Use Cases

```typescript
// Private data pattern
const privateData = new WeakMap();

class User {
    constructor(name: string, password: string) {
        this.name = name;
        privateData.set(this, {password});  // Store private data
    }
    
    name: string;
    
    checkPassword(input: string): boolean {
        const data = privateData.get(this);
        return data?.password === input;
    }
}

let user = new User("Alice", "secret123");
user.name;                              // "Alice" (public)
// user.password;                       // undefined (not accessible)
user.checkPassword("secret123");        // true
// When user is garbage collected, private data is too!

// Caching/memoization without memory leaks
const cache = new WeakMap();

function expensiveOperation(obj: object): number {
    if (cache.has(obj)) {
        return cache.get(obj)!;
    }
    
    const result = Math.random();       // Simulate expensive calculation
    cache.set(obj, result);
    return result;
}

// Storing metadata
const metadata = new WeakMap();

function addMetadata(obj: object, data: any) {
    metadata.set(obj, data);
}

function getMetadata(obj: object) {
    return metadata.get(obj);
}

// DOM element data (prevents memory leaks)
const elementData = new WeakMap();

function attachData(element: HTMLElement, data: any) {
    elementData.set(element, data);
}
// When element is removed from DOM and no references exist,
// its data is automatically garbage collected!
```

---

## WeakSet

A WeakSet is like Set but:
- Values **must be objects** (not primitives)
- Values are held **weakly** (can be garbage collected)
- **Not iterable**
- **No size property**

**Use cases:** Tracking objects, marking objects, preventing duplicates

### Creating WeakSets

```typescript
let ws = new WeakSet();

// Can initialize with array of objects
let obj1 = {id: 1};
let obj2 = {id: 2};
let ws2 = new WeakSet([obj1, obj2]);
```

---

## WeakSet Methods

### `add(value)`
Adds object to set. Returns the WeakSet.
- `value`: object (mandatory, primitives throw TypeError)

```typescript
let ws = new WeakSet();
let obj = {id: 1};

ws.add(obj);                            // WeakSet {{…}}
// ws.add(123);                         // TypeError: Invalid value
ws.add({id: 2}).add({id: 3});           // Chainable
```

---

### `has(value)`
Checks if object exists. Returns `boolean`.
- `value`: object (mandatory)

```typescript
let ws = new WeakSet();
let obj = {id: 1};
ws.add(obj);

ws.has(obj);                            // true
ws.has({id: 1});                        // false (different object)
```

---

### `delete(value)`
Removes object. Returns `boolean` (true if existed).
- `value`: object (mandatory)

```typescript
let ws = new WeakSet();
let obj = {id: 1};
ws.add(obj);

ws.delete(obj);                         // true
ws.delete(obj);                         // false (already deleted)
```

---

## WeakSet Use Cases

```typescript
// Track which objects have been processed
const processedItems = new WeakSet();

function processItem(item: object) {
    if (processedItems.has(item)) {
        console.log("Already processed");
        return;
    }
    
    console.log("Processing...");
    // Do work...
    processedItems.add(item);
}

// Mark objects as special
const premiumUsers = new WeakSet();

class User {
    constructor(public name: string) {}
    
    upgradeToPremium() {
        premiumUsers.add(this);
    }
    
    isPremium(): boolean {
        return premiumUsers.has(this);
    }
}

// Prevent duplicate DOM event listeners
const attachedListeners = new WeakSet();

function attachListener(element: HTMLElement, handler: Function) {
    if (attachedListeners.has(element)) {
        return;  // Already attached
    }
    
    element.addEventListener("click", handler as EventListener);
    attachedListeners.add(element);
}

// Track visited objects (prevent infinite loops)
const visited = new WeakSet();

function processNestedObjects(obj: any) {
    if (visited.has(obj)) {
        return;  // Already processed, avoid circular reference
    }
    
    visited.add(obj);
    
    // Process object...
    for (const key in obj) {
        if (typeof obj[key] === "object" && obj[key] !== null) {
            processNestedObjects(obj[key]);
        }
    }
}

// Mark objects as dirty/needs update
const dirtyObjects = new WeakSet();

function markDirty(obj: object) {
    dirtyObjects.add(obj);
}

function isDirty(obj: object): boolean {
    return dirtyObjects.has(obj);
}

function cleanObject(obj: object) {
    dirtyObjects.delete(obj);
}
```

---

## Weak Collections vs Regular Collections

```typescript
// Regular Map - prevents garbage collection
let map = new Map();
let obj = {data: "important"};
map.set(obj, "value");
obj = null;  // Object NOT garbage collected (still in map)

// WeakMap - allows garbage collection
let wm = new WeakMap();
let obj2 = {data: "important"};
wm.set(obj2, "value");
obj2 = null;  // Object CAN be garbage collected

// Regular Set - prevents garbage collection
let set = new Set();
let obj3 = {data: "important"};
set.add(obj3);
obj3 = null;  // Object NOT garbage collected (still in set)

// WeakSet - allows garbage collection
let ws = new WeakSet();
let obj4 = {data: "important"};
ws.add(obj4);
obj4 = null;  // Object CAN be garbage collected
```

---

## Quick Tips

**Keys/values must be objects** - Primitives throw TypeError  
**Not iterable** - Cannot use for...of, forEach, or get all entries  
**No size property** - Cannot check how many entries exist  
**Prevent memory leaks** - Objects garbage collected when no other references  
**Use for metadata** - Store extra info about objects without polluting them  
**Use for private data** - Store class private data externally  
**Use for tracking state** - Mark objects without modifying them

---

## When to Use Weak Collections

**Use WeakMap when:**
- Storing private data for class instances
- Caching results based on objects
- Storing metadata about DOM elements
- Associating data with objects without preventing garbage collection

**Use WeakSet when:**
- Tracking which objects have been processed
- Marking objects with a boolean property (e.g., "premium", "visited")
- Preventing duplicate operations on objects
- Detecting circular references in object graphs

**Don't use Weak Collections when:**
- Need to iterate over entries
- Need to know collection size
- Keys/values are primitives
- Need to serialize/export data

---

## Common Patterns

```typescript
// Singleton pattern with WeakMap
const instances = new WeakMap();

class Singleton {
    constructor(key: object) {
        if (instances.has(key)) {
            return instances.get(key)!;
        }
        instances.set(key, this);
    }
}

// Observer pattern with WeakSet
class Observable {
    private observers = new WeakSet<object>();
    
    addObserver(observer: object) {
        this.observers.add(observer);
    }
    
    removeObserver(observer: object) {
        this.observers.delete(observer);
    }
    
    hasObserver(observer: object): boolean {
        return this.observers.has(observer);
    }
}

// Circular reference detection
function hasCircularReference(obj: any): boolean {
    const seen = new WeakSet();
    
    function detect(current: any): boolean {
        if (typeof current !== "object" || current === null) {
            return false;
        }
        
        if (seen.has(current)) {
            return true;  // Circular reference found!
        }
        
        seen.add(current);
        
        for (const key in current) {
            if (detect(current[key])) {
                return true;
            }
        }
        
        return false;
    }
    
    return detect(obj);
}

// Memoization for object arguments
function memoize<T extends object, R>(fn: (arg: T) => R): (arg: T) => R {
    const cache = new WeakMap<T, R>();
    
    return (arg: T): R => {
        if (cache.has(arg)) {
            return cache.get(arg)!;
        }
        
        const result = fn(arg);
        cache.set(arg, result);
        return result;
    };
}

// Private properties using WeakMap
const privateProps = new WeakMap();

class SecureClass {
    constructor(secret: string) {
        privateProps.set(this, {secret});
    }
    
    getSecret(): string {
        return privateProps.get(this)!.secret;
    }
    
    updateSecret(newSecret: string) {
        privateProps.get(this)!.secret = newSecret;
    }
}
```
