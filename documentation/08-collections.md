# 8. Collections: Map and Set

[<- Previous: Arrays](./07-arrays.md) | [Next: Interfaces ->](./09-interfaces.md)

**Quick Reference:** [Map Cheatsheet](../cheatsheets/map-cheatsheet.md) | [Set Cheatsheet](../cheatsheets/set-cheatsheet.md)

---

## Overview

Map and Set are built-in collection types that provide efficient ways to store and retrieve data. They complement arrays and plain objects.

**When to use what:**
- **Array**: Ordered list, access by index, allows duplicates
- **Object**: Key-value pairs with string/symbol keys
- **Map**: Key-value pairs with ANY key type, maintains insertion order
- **Set**: Unique values only, fast membership testing

---

# Part 1: Map

A Map stores key-value pairs where keys can be ANY type (objects, functions, primitives). Unlike objects, Map maintains insertion order and has a `size` property.

**Why use Map over Object?**
- Keys can be any type (not just strings/symbols)
- Maintains insertion order when iterating
- Has `size` property (no need to count manually)
- Better performance for frequent additions/deletions
- No prototype pollution issues

---

## Creating a Map

Create empty Maps with type annotations, or initialize with an array of `[key, value]` tuples:

```typescript
// Empty map with type annotations
const userAges = new Map<string, number>();

// Initialize with values
const scores = new Map<string, number>([
    ["player1", 95],
    ["player2", 87],
    ["player3", 92]
]);

// Map with object keys
const objMap = new Map<object, string>();
const key = { id: 1 };
objMap.set(key, "value");
```

---

## Map Operations

All operations are O(1) average time complexity - very fast regardless of Map size:

### Adding/Updating - set()

Adds a new key-value pair or updates if key exists. Returns the Map itself, so you can chain calls:

```typescript
const map = new Map<string, number>();

map.set("a", 1);
map.set("b", 2);
map.set("c", 3);

// Chaining
map.set("d", 4).set("e", 5).set("f", 6);

// Update existing key
map.set("a", 100);  // Updates "a" to 100
```

### Getting Values - get()

Retrieves the value for a key. Returns `undefined` if the key doesn't exist. Always check with `has()` first if you need to distinguish between "key not found" and "value is undefined":

```typescript
const map = new Map<string, number>([
    ["x", 10],
    ["y", 20]
]);

console.log(map.get("x"));   // 10
console.log(map.get("z"));   // undefined (not found)
```

### Checking Existence - has()

```typescript
const map = new Map<string, number>([["a", 1]]);

console.log(map.has("a"));  // true
console.log(map.has("z"));  // false
```

### Deleting - delete()

```typescript
const map = new Map<string, number>([
    ["a", 1],
    ["b", 2]
]);

const deleted = map.delete("a");  // true (success)
const notFound = map.delete("z"); // false (not found)
```

### Clearing All - clear()

```typescript
const map = new Map<string, number>([["a", 1], ["b", 2]]);

map.clear();
console.log(map.size);  // 0
```

### Size Property

```typescript
const map = new Map<string, number>([
    ["a", 1],
    ["b", 2],
    ["c", 3]
]);

console.log(map.size);  // 3
```

---

## Iterating Over Map

### forEach (value, key order!)

```typescript
const map = new Map<string, number>([
    ["user1", 25],
    ["user2", 30]
]);

// Note: callback is (value, key) NOT (key, value)
map.forEach((value, key) => {
    console.log(`${key}: ${value}`);
});
```

### for...of with entries()

```typescript
const map = new Map<string, number>([
    ["a", 1],
    ["b", 2]
]);

for (const [key, value] of map.entries()) {
    console.log(`${key} = ${value}`);
}

// Or simply (entries is default iterator)
for (const [key, value] of map) {
    console.log(`${key} = ${value}`);
}
```

### keys() and values()

```typescript
const map = new Map<string, number>([
    ["a", 1],
    ["b", 2]
]);

// Just keys
for (const key of map.keys()) {
    console.log(key);  // "a", "b"
}

// Just values
for (const value of map.values()) {
    console.log(value);  // 1, 2
}
```

---

## Converting Map to Array

```typescript
const map = new Map<string, number>([
    ["a", 1],
    ["b", 2]
]);

const keysArray = [...map.keys()];      // ["a", "b"]
const valuesArray = [...map.values()];  // [1, 2]
const entriesArray = [...map.entries()]; // [["a", 1], ["b", 2]]
```

---

## Map vs Object

| Feature | Map | Object |
|---------|-----|--------|
| Key types | Any type | String/Symbol only |
| Order | Insertion order | Not guaranteed |
| Size | `.size` property | Manual count |
| Iteration | Built-in iterators | Object.keys/values |
| Performance | Better for frequent add/remove | Better for static data |
| Serialization | No native JSON | Native JSON |

---

# Part 2: Set

A Set stores unique values of any type.

---

## Creating a Set

```typescript
// Empty set
const numbers = new Set<number>();

// Initialize with values (duplicates removed)
const unique = new Set<number>([1, 2, 2, 3, 3, 3]);
console.log(unique);  // Set { 1, 2, 3 }

// From string (unique characters)
const chars = new Set("hello");
console.log(chars);  // Set { "h", "e", "l", "o" }
```

---

## Set Operations

### Adding Values - add()

```typescript
const set = new Set<string>();

set.add("apple");
set.add("banana");
set.add("apple");  // Ignored (duplicate)

console.log(set.size);  // 2

// Chaining
set.add("cherry").add("date").add("elderberry");
```

### Checking Existence - has()

```typescript
const set = new Set<number>([1, 2, 3]);

console.log(set.has(2));   // true
console.log(set.has(10));  // false
```

**Important**: Set has NO `get()` method! Use `has()` instead.

### Deleting Values - delete()

```typescript
const set = new Set<number>([1, 2, 3]);

set.delete(2);       // true (success)
set.delete(10);      // false (not found)
console.log(set);    // Set { 1, 3 }
```

### Clearing All - clear()

```typescript
const set = new Set<number>([1, 2, 3]);

set.clear();
console.log(set.size);  // 0
```

---

## Iterating Over Set

### forEach

```typescript
const set = new Set<string>(["a", "b", "c"]);

set.forEach(value => {
    console.log(value);
});
```

### for...of

```typescript
const set = new Set<number>([1, 2, 3]);

for (const value of set) {
    console.log(value);
}
```

### values() and keys()

```typescript
const set = new Set<string>(["a", "b", "c"]);

// values()
for (const value of set.values()) {
    console.log(value);
}

// keys() - same as values() for Set
for (const key of set.keys()) {
    console.log(key);
}

// entries() - returns [value, value] pairs
for (const [v1, v2] of set.entries()) {
    console.log(v1, v2);  // "a" "a", "b" "b", etc.
}
```

---

## Set Operations (Mathematical)

```typescript
const setA = new Set([1, 2, 3, 4]);
const setB = new Set([3, 4, 5, 6]);

// Union (A ∪ B) - all elements from both
const union = new Set([...setA, ...setB]);
console.log(union);  // Set { 1, 2, 3, 4, 5, 6 }

// Intersection (A ∩ B) - common elements
const intersection = new Set([...setA].filter(x => setB.has(x)));
console.log(intersection);  // Set { 3, 4 }

// Difference (A - B) - elements in A but not in B
const difference = new Set([...setA].filter(x => !setB.has(x)));
console.log(difference);  // Set { 1, 2 }

// Symmetric Difference - elements in either but not both
const symDiff = new Set([
    ...[...setA].filter(x => !setB.has(x)),
    ...[...setB].filter(x => !setA.has(x))
]);
console.log(symDiff);  // Set { 1, 2, 5, 6 }

// Subset check - is A ⊆ B?
const isSubset = [...setA].every(x => setB.has(x));
console.log(isSubset);  // false
```

---

## Converting Set to Array

```typescript
const set = new Set<number>([1, 2, 3]);

// Spread operator
const arr1 = [...set];  // [1, 2, 3]

// Array.from
const arr2 = Array.from(set);  // [1, 2, 3]
```

---

## Common Use Cases

### Remove Duplicates from Array

```typescript
const arr = [1, 2, 2, 3, 3, 3, 4];
const unique = [...new Set(arr)];
console.log(unique);  // [1, 2, 3, 4]
```

### Track Unique Items

```typescript
const visited = new Set<string>();

function visit(page: string) {
    if (visited.has(page)) {
        console.log(`Already visited: ${page}`);
    } else {
        visited.add(page);
        console.log(`First visit: ${page}`);
    }
}

visit("home");    // First visit: home
visit("about");   // First visit: about
visit("home");    // Already visited: home
```

### Fast Lookup

```typescript
// O(1) lookup vs O(n) for array
const allowedUsers = new Set(["admin", "user1", "user2"]);

function isAllowed(user: string): boolean {
    return allowedUsers.has(user);
}
```

---

## Quick Reference

### Map Methods

| Method | Description |
|--------|-------------|
| `set(k, v)` | Add/update key-value |
| `get(k)` | Get value by key |
| `has(k)` | Check if key exists |
| `delete(k)` | Remove by key |
| `clear()` | Remove all |
| `size` | Number of pairs |
| `keys()` | Iterator of keys |
| `values()` | Iterator of values |
| `entries()` | Iterator of [k, v] |
| `forEach()` | Iterate (value, key) |

### Set Methods

| Method | Description |
|--------|-------------|
| `add(v)` | Add value |
| `has(v)` | Check if exists |
| `delete(v)` | Remove value |
| `clear()` | Remove all |
| `size` | Number of elements |
| `values()` | Iterator of values |
| `keys()` | Same as values() |
| `entries()` | Iterator of [v, v] |
| `forEach()` | Iterate values |

---

[<- Previous: Arrays](./07-arrays.md) | [Next: Interfaces ->](./09-interfaces.md)
