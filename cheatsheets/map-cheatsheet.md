# Map Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Collections](../documentation/08-collections.md)

Quick reference for TypeScript/JavaScript Map collection.

---

## What is a Map?

A Map holds key-value pairs where keys can be **any type** (not just strings like objects).

---

## Creating Maps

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

## Quick Tips

**Map preserves insertion order** - Iteration order matches insertion order  
**Keys can be any type** - Objects, functions, primitives all work  
**Use size property** - Don't need Object.keys(map).length  
**forEach order is (value, key)** - Different from arrays!  
**Maps are not JSON serializable** - Convert to Object or Array first  
**Better performance** for frequent add/delete operations than Objects

---

## Common Patterns

```typescript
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
