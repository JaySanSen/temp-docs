# Collections Cheat Sheet (Map & Set)

[<- Back to Guide](../guide.md) | **Full Documentation:** [Collections](../documentation/08-collections.md)

Quick reference for TypeScript/JavaScript Map and Set collections.

---

## Map

A Map holds key-value pairs where keys can be **any type** (not just strings like objects).

### Creating Maps

```typescript
// Empty map
let map = new Map();

// From array of [key, value] pairs
let map2 = new Map([
    ["name", "Alice"],
    ["age", 30],
    [1, "one"]
]);

// TypeScript typed
let map3 = new Map<string, number>();
let map4: Map<string, number> = new Map();
```

---

## Map Methods

### `set(key, value)`
Adds or updates key-value pair. Returns the Map (chainable).
- `key`: any type (mandatory)
- `value`: any type (mandatory)

```typescript
let map = new Map();
map.set("name", "Alice");               // Map(1) {"name" => "Alice"}
map.set("age", 30);                     // Map(2) {"name" => "Alice", "age" => 30}
map.set("name", "Bob");                 // Map(2) {"name" => "Bob", "age" => 30} (updates)

// Chainable
map.set("a", 1).set("b", 2).set("c", 3);

// Any key type
map.set(1, "number key");
map.set(true, "boolean key");
map.set({id: 1}, "object key");
```

---

### `get(key)`
Gets value for key. Returns value or `undefined`.
- `key`: any type (mandatory)

```typescript
let map = new Map([["name", "Alice"], ["age", 30]]);
map.get("name");                        // "Alice"
map.get("age");                         // 30
map.get("missing");                     // undefined
```

---

### `has(key)`
Checks if key exists. Returns `boolean`.
- `key`: any type (mandatory)

```typescript
let map = new Map([["name", "Alice"]]);
map.has("name");                        // true
map.has("age");                         // false
```

---

### `delete(key)`
Removes key-value pair. Returns `boolean` (true if existed).
- `key`: any type (mandatory)

```typescript
let map = new Map([["name", "Alice"], ["age", 30]]);
map.delete("name");                     // true, map = Map(1) {"age" => 30}
map.delete("name");                     // false (already deleted)
```

---

### `clear()`
Removes all key-value pairs. Returns `undefined`.

```typescript
let map = new Map([["a", 1], ["b", 2]]);
map.clear();                            // Map(0) {}
map.size;                               // 0
```

---

### `size` (property)
Gets number of key-value pairs.

```typescript
let map = new Map([["a", 1], ["b", 2]]);
map.size;                               // 2
```

---

## Map Iteration

### `keys()`
Returns iterator of keys.

```typescript
let map = new Map([["a", 1], ["b", 2], ["c", 3]]);

for (let key of map.keys()) {
    console.log(key);                   // "a", "b", "c"
}

[...map.keys()];                        // ["a", "b", "c"]
```

---

### `values()`
Returns iterator of values.

```typescript
let map = new Map([["a", 1], ["b", 2], ["c", 3]]);

for (let value of map.values()) {
    console.log(value);                 // 1, 2, 3
}

[...map.values()];                      // [1, 2, 3]
```

---

### `entries()`
Returns iterator of [key, value] pairs.

```typescript
let map = new Map([["a", 1], ["b", 2]]);

for (let [key, value] of map.entries()) {
    console.log(key, value);            // "a" 1, "b" 2
}

[...map.entries()];                     // [["a", 1], ["b", 2]]
```

---

### `forEach(callback, thisArg?)`
Executes function for each key-value pair. Returns `undefined`.
- `callback`: function(value, key, map) (mandatory)
- `thisArg`: value for `this` in callback (optional)
- Note: callback receives (value, key) not (key, value)!

```typescript
let map = new Map([["a", 1], ["b", 2]]);

map.forEach((value, key) => {
    console.log(key, value);            // "a" 1, "b" 2
});

map.forEach((value, key, mapRef) => {
    console.log(mapRef === map);        // true (third arg is the map itself)
});
```

---

### Direct iteration (default)
Maps are iterable - default iterator is entries().

```typescript
let map = new Map([["a", 1], ["b", 2]]);

// for...of (default is entries)
for (let [key, value] of map) {
    console.log(key, value);            // "a" 1, "b" 2
}

// Spread to array
[...map];                               // [["a", 1], ["b", 2]]
```

---

## Map vs Object

**Use Map when:**
- Keys are not strings (numbers, objects, etc.)
- Need to frequently add/delete entries
- Need to iterate in insertion order
- Need size property
- Keys might collide with Object prototype

**Use Object when:**
- Keys are always strings
- Need JSON serialization (JSON.stringify works with objects, not Maps)
- Need simpler syntax

```typescript
// Map advantages
let map = new Map();
map.set(1, "number key");               // OK
map.set({id: 1}, "object key");         // OK
map.size;                               // Built-in size

// Object limitations
let obj: any = {};
obj[1] = "number key";                  // Converted to string "1"
obj[{id: 1}] = "object key";            // Converted to "[object Object]"
Object.keys(obj).length;                // Manual size calculation
```

---

## Set

A Set holds **unique values** of any type. No duplicates allowed.

### Creating Sets

```typescript
// Empty set
let set = new Set();

// From array (removes duplicates)
let set2 = new Set([1, 2, 3, 2, 1]);    // Set(3) {1, 2, 3}

// From string (unique characters)
let set3 = new Set("hello");            // Set(4) {"h", "e", "l", "o"}

// TypeScript typed
let set4 = new Set<number>();
let set5: Set<string> = new Set();
```

---

## Set Methods

### `add(value)`
Adds value to set. Returns the Set (chainable).
- `value`: any type (mandatory)
- Does nothing if value already exists

```typescript
let set = new Set();
set.add(1);                             // Set(1) {1}
set.add(2);                             // Set(2) {1, 2}
set.add(1);                             // Set(2) {1, 2} (no duplicate)

// Chainable
set.add(3).add(4).add(5);               // Set(5) {1, 2, 3, 4, 5}
```

---

### `has(value)`
Checks if value exists. Returns `boolean`.
- `value`: any type (mandatory)

```typescript
let set = new Set([1, 2, 3]);
set.has(2);                             // true
set.has(99);                            // false
```

---

### `delete(value)`
Removes value. Returns `boolean` (true if existed).
- `value`: any type (mandatory)

```typescript
let set = new Set([1, 2, 3]);
set.delete(2);                          // true, set = Set(2) {1, 3}
set.delete(2);                          // false (already deleted)
```

---

### `clear()`
Removes all values. Returns `undefined`.

```typescript
let set = new Set([1, 2, 3]);
set.clear();                            // Set(0) {}
set.size;                               // 0
```

---

### `size` (property)
Gets number of values.

```typescript
let set = new Set([1, 2, 3]);
set.size;                               // 3
```

---

## Set Iteration

### `values()`
Returns iterator of values.

```typescript
let set = new Set([1, 2, 3]);

for (let value of set.values()) {
    console.log(value);                 // 1, 2, 3
}

[...set.values()];                      // [1, 2, 3]
```

---

### `keys()`
Returns iterator of values (same as values() for Sets).

```typescript
let set = new Set([1, 2, 3]);

for (let value of set.keys()) {
    console.log(value);                 // 1, 2, 3
}

// keys() and values() are identical for Sets
set.keys() === set.values();            // false (different iterators)
[...set.keys()];                        // [1, 2, 3]
```

---

### `entries()`
Returns iterator of [value, value] pairs.
- For compatibility with Map - both values are the same!

```typescript
let set = new Set([1, 2, 3]);

for (let [key, value] of set.entries()) {
    console.log(key, value);            // 1 1, 2 2, 3 3
}

[...set.entries()];                     // [[1, 1], [2, 2], [3, 3]]
```

---

### `forEach(callback, thisArg?)`
Executes function for each value. Returns `undefined`.
- `callback`: function(value, value2, set) (mandatory)
- `thisArg`: value for `this` in callback (optional)
- Note: callback receives value twice for Map compatibility!

```typescript
let set = new Set([1, 2, 3]);

set.forEach((value) => {
    console.log(value);                 // 1, 2, 3
});

// Both parameters are same value
set.forEach((value1, value2) => {
    console.log(value1 === value2);     // true, true, true
});
```

---

### Direct iteration (default)
Sets are iterable - default iterator is values().

```typescript
let set = new Set([1, 2, 3]);

// for...of (default is values)
for (let value of set) {
    console.log(value);                 // 1, 2, 3
}

// Spread to array
[...set];                               // [1, 2, 3]
```

---

## WeakMap

A WeakMap is like Map but:
- Keys **must be objects** (not primitives)
- Keys are held **weakly** (can be garbage collected)
- **Not iterable** (no keys(), values(), entries(), forEach())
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
```

---

## WeakSet

A WeakSet is like Set but:
- Values **must be objects** (not primitives)
- Values are held **weakly** (can be garbage collected)
- **Not iterable** (no values(), keys(), entries(), forEach())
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

function attachListener(element: HTMLElement) {
    if (attachedListeners.has(element)) {
        return;  // Already attached
    }
    
    element.addEventListener("click", handler);
    attachedListeners.add(element);
}
```

---

## Quick Tips

**Map vs Object:**
- Map preserves insertion order, Object doesn't (pre-ES2015)
- Map keys can be any type, Object keys are always strings/symbols
- Map has size property, Object needs Object.keys(obj).length
- Map is better for frequent add/delete operations

**Set vs Array:**
- Set has O(1) lookup/add/delete, Array is O(n)
- Set automatically prevents duplicates
- Set has no indexing (no set[0])
- Convert Set to Array with [...set]

**Weak collections:**
- Keys/values must be objects (not primitives)
- Not iterable (can't loop through)
- No size property
- Prevent memory leaks (garbage collected when no other references)

**When to use WeakMap/WeakSet:**
- Storing metadata about objects without preventing garbage collection
- Private data in classes
- Caching results for objects
- Tracking object state without memory leaks

---

## Common Patterns

```typescript
// Remove duplicates from array
function unique<T>(array: T[]): T[] {
    return [...new Set(array)];
}

// Count occurrences in array
function countOccurrences<T>(array: T[]): Map<T, number> {
    const map = new Map<T, number>();
    for (const item of array) {
        map.set(item, (map.get(item) || 0) + 1);
    }
    return map;
}

// Group array by property
function groupBy<T>(array: T[], key: keyof T): Map<any, T[]> {
    const map = new Map<any, T[]>();
    for (const item of array) {
        const groupKey = item[key];
        if (!map.has(groupKey)) {
            map.set(groupKey, []);
        }
        map.get(groupKey)!.push(item);
    }
    return map;
}

// Convert Map to Object
function mapToObject<K extends string | number | symbol, V>(
    map: Map<K, V>
): Record<K, V> {
    return Object.fromEntries(map) as Record<K, V>;
}

// Convert Object to Map
function objectToMap<V>(obj: Record<string, V>): Map<string, V> {
    return new Map(Object.entries(obj));
}

// Intersection of two sets
function intersection<T>(set1: Set<T>, set2: Set<T>): Set<T> {
    return new Set([...set1].filter(x => set2.has(x)));
}

// Union of two sets
function union<T>(set1: Set<T>, set2: Set<T>): Set<T> {
    return new Set([...set1, ...set2]);
}

// Difference of two sets (in set1 but not set2)
function difference<T>(set1: Set<T>, set2: Set<T>): Set<T> {
    return new Set([...set1].filter(x => !set2.has(x)));
}

// Check if set is subset of another
function isSubset<T>(subset: Set<T>, superset: Set<T>): boolean {
    return [...subset].every(item => superset.has(item));
}

// Filter Map
function filterMap<K, V>(
    map: Map<K, V>, 
    predicate: (value: V, key: K) => boolean
): Map<K, V> {
    const result = new Map<K, V>();
    for (const [key, value] of map) {
        if (predicate(value, key)) {
            result.set(key, value);
        }
    }
    return result;
}

// Map transformation (like Array.map but for Map)
function mapMap<K, V, R>(
    map: Map<K, V>, 
    transformer: (value: V, key: K) => R
): Map<K, R> {
    const result = new Map<K, R>();
    for (const [key, value] of map) {
        result.set(key, transformer(value, key));
    }
    return result;
}

// LRU Cache using Map (maintains insertion order)
class LRUCache<K, V> {
    private cache: Map<K, V>;
    private maxSize: number;
    
    constructor(maxSize: number) {
        this.cache = new Map();
        this.maxSize = maxSize;
    }
    
    get(key: K): V | undefined {
        if (!this.cache.has(key)) return undefined;
        
        // Move to end (most recently used)
        const value = this.cache.get(key)!;
        this.cache.delete(key);
        this.cache.set(key, value);
        return value;
    }
    
    set(key: K, value: V): void {
        // Delete if exists (to re-insert at end)
        if (this.cache.has(key)) {
            this.cache.delete(key);
        }
        
        this.cache.set(key, value);
        
        // Remove oldest if over capacity
        if (this.cache.size > this.maxSize) {
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
    }
}

// Bidirectional Map (both key->value and value->key)
class BiMap<K, V> {
    private keyToValue: Map<K, V>;
    private valueToKey: Map<V, K>;
    
    constructor() {
        this.keyToValue = new Map();
        this.valueToKey = new Map();
    }
    
    set(key: K, value: V): void {
        // Remove old mappings if they exist
        if (this.keyToValue.has(key)) {
            const oldValue = this.keyToValue.get(key)!;
            this.valueToKey.delete(oldValue);
        }
        if (this.valueToKey.has(value)) {
            const oldKey = this.valueToKey.get(value)!;
            this.keyToValue.delete(oldKey);
        }
        
        this.keyToValue.set(key, value);
        this.valueToKey.set(value, key);
    }
    
    getByKey(key: K): V | undefined {
        return this.keyToValue.get(key);
    }
    
    getByValue(value: V): K | undefined {
        return this.valueToKey.get(value);
    }
    
    deleteByKey(key: K): boolean {
        const value = this.keyToValue.get(key);
        if (value === undefined) return false;
        this.keyToValue.delete(key);
        this.valueToKey.delete(value);
        return true;
    }
    
    deleteByValue(value: V): boolean {
        const key = this.valueToKey.get(value);
        if (key === undefined) return false;
        this.valueToKey.delete(value);
        this.keyToValue.delete(key);
        return true;
    }
}
```
