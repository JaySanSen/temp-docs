# 8. Collections: Map and Set

[<- Previous: Multidimensional Arrays](./07b-multidimensional-arrays.md) | [Next: Interfaces ->](./09-interfaces.md)

**Quick Reference:** [Map Cheatsheet](../cheatsheets/map-cheatsheet.md) | [Set Cheatsheet](../cheatsheets/set-cheatsheet.md)

---

## What Are Collections?

Collections are data structures that store multiple values. TypeScript provides two powerful collection types beyond arrays: **Map** and **Set**.

**In Plain Words:**
- A **Map** is like a dictionary - you look up a word (key) to find its definition (value)
- A **Set** is like a guest list - each name appears only once, no duplicates allowed

**Visual Overview:**

```
    Array - Ordered list, access by index
    ┌───┬───┬───┬───┬───┐
    │ 0 │ 1 │ 2 │ 3 │ 4 │  Index-based access
    └───┴───┴───┴───┴───┘
    
    Map - Key-value pairs, any key type
    ┌────────┐   ┌────────┐
    │  key1  │──▶│ value1 │
    ├────────┤   ├────────┤
    │  key2  │──▶│ value2 │
    ├────────┤   ├────────┤
    │  key3  │──▶│ value3 │
    └────────┘   └────────┘
    
    Set - Unique values only
    ┌───────┐
    │ apple │  Each value
    ├───────┤  appears
    │ banana│  only
    ├───────┤  ONCE
    │ cherry│
    └───────┘
```

**When to use what:**

| Collection | Use When | Example |
|------------|----------|---------|
| **Array** | Ordered list, access by index, duplicates OK | `[1, 2, 2, 3]` |
| **Object** | String/symbol keys only | `{ name: "Alex" }` |
| **Map** | Any key type, need order, frequent add/delete | User ID -> User object |
| **Set** | Unique values, fast "exists?" check | Tracking visited pages |

---

# Part 1: Map

A Map stores key-value pairs where keys can be ANY type (objects, functions, primitives). Unlike objects, Map maintains insertion order and has a `size` property.

**Visual: How Map Works:**

```
    map.set("name", "Alex")     map.get("name")
           │                          │
           ▼                          ▼
    ┌──────────────────────────────┐
    │  Map                           │
    │  ┌────────┐   ┌──────────┐   │
    │  │ "name" │──▶│ "Alex"   │   │
    │  └────────┘   └──────────┘   │
    │  ┌────────┐   ┌──────────┐   │
    │  │ "age"  │──▶│  25      │   │
    │  └────────┘   └──────────┘   │
    └──────────────────────────────┘
           │
           ▼
    Returns: "Alex"
```

**Why use Map over Object?**
- Keys can be any type (not just strings/symbols)
- Maintains insertion order when iterating
- Has `size` property (no need to count manually)
- Better performance for frequent additions/deletions
- No prototype pollution issues

---

## Creating a Map

Create empty Maps with type annotations, or initialize with an array of `[key, value]` tuples:

**General Syntax:**

```typescript
// Empty Map with types
const map = new Map<KeyType, ValueType>();

// Initialize with array of [key, value] tuples
const map = new Map<KeyType, ValueType>([
    [key1, value1],
    [key2, value2]
]);
```

**Examples:**

```typescript
// Empty map with type annotations
const userAges = new Map<string, number>();
console.log(userAges.size);  // Output: 0

// Initialize with values
const scores = new Map<string, number>([
    ["player1", 95],
    ["player2", 87],
    ["player3", 92]
]);
console.log(scores.size);  // Output: 3
console.log(scores.get("player1"));  // Output: 95

// Map with object keys (powerful feature!)
const objMap = new Map<object, string>();
const key = { id: 1 };
objMap.set(key, "value for object");
console.log(objMap.get(key));  // Output: value for object
```

---

## Map Operations

All operations are O(1) average time complexity - very fast regardless of Map size:

**Method Overview:**

| Method | Description | Returns |
|--------|-------------|------|
| `set(k, v)` | Add or update | The Map (chainable) |
| `get(k)` | Get value | Value or undefined |
| `has(k)` | Key exists? | boolean |
| `delete(k)` | Remove key | true if existed |
| `clear()` | Remove all | undefined |

### Adding/Updating - set()

Adds a new key-value pair or updates if key exists. Returns the Map itself, so you can chain calls:

```typescript
const map = new Map<string, number>();

map.set("a", 1);
map.set("b", 2);
map.set("c", 3);
console.log(map.size);  // Output: 3

// Chaining - set() returns the Map
map.set("d", 4).set("e", 5).set("f", 6);
console.log(map.size);  // Output: 6

// Update existing key (overwrites value)
map.set("a", 100);
console.log(map.get("a"));  // Output: 100
```

### Getting Values - get()

Retrieves the value for a key. Returns `undefined` if the key doesn't exist. Always check with `has()` first if you need to distinguish between "key not found" and "value is undefined":

```typescript
const map = new Map<string, number>([
    ["x", 10],
    ["y", 20]
]);

console.log(map.get("x"));   // Output: 10
console.log(map.get("y"));   // Output: 20
console.log(map.get("z"));   // Output: undefined (not found)
```

### Checking Existence - has()

```typescript
const map = new Map<string, number>([["a", 1]]);

console.log(map.has("a"));  // Output: true
console.log(map.has("z"));  // Output: false

// Common pattern: check then get
if (map.has("a")) {
    console.log(map.get("a"));  // Output: 1
}
```

### Deleting - delete()

```typescript
const map = new Map<string, number>([
    ["a", 1],
    ["b", 2]
]);

const deleted = map.delete("a");
console.log(deleted);     // Output: true (key existed)
console.log(map.size);    // Output: 1

const notFound = map.delete("z");
console.log(notFound);    // Output: false (key didn't exist)
```

### Clearing All - clear()

```typescript
const map = new Map<string, number>([["a", 1], ["b", 2]]);
console.log(map.size);  // Output: 2

map.clear();
console.log(map.size);  // Output: 0
```

### Size Property

```typescript
const map = new Map<string, number>([
    ["a", 1],
    ["b", 2],
    ["c", 3]
]);

console.log(map.size);  // Output: 3

// Unlike Object, no need to count manually!
// Object way: Object.keys(obj).length
```

---

## Iterating Over Map

### forEach (value, key order!)

```typescript
const map = new Map<string, number>([
    ["user1", 25],
    ["user2", 30]
]);

// Note: callback is (value, key) NOT (key, value)!
map.forEach((value, key) => {
    console.log(`${key}: ${value}`);
});
// Output:
// user1: 25
// user2: 30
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
// Output:
// a = 1
// b = 2

// Or simply (entries is default iterator)
for (const [key, value] of map) {
    console.log(`${key} = ${value}`);
}
// Output:
// a = 1
// b = 2
```

### keys() and values()

```typescript
const map = new Map<string, number>([
    ["a", 1],
    ["b", 2]
]);

// Just keys
for (const key of map.keys()) {
    console.log(key);
}
// Output:
// a
// b

// Just values
for (const value of map.values()) {
    console.log(value);
}
// Output:
// 1
// 2
```

---

## Converting Map to Array

```typescript
const map = new Map<string, number>([
    ["a", 1],
    ["b", 2]
]);

// Convert keys to array
const keysArray = [...map.keys()];
console.log(keysArray);  // Output: ["a", "b"]

// Convert values to array
const valuesArray = [...map.values()];
console.log(valuesArray);  // Output: [1, 2]

// Convert entries to array of tuples
const entriesArray = [...map.entries()];
console.log(entriesArray);  // Output: [["a", 1], ["b", 2]]

// Or use Array.from()
const arr = Array.from(map);
console.log(arr);  // Output: [["a", 1], ["b", 2]]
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

A Set stores unique values of any type. Duplicates are automatically ignored.

**Visual: How Set Works:**

```
    set.add("apple")     set.add("apple")  (duplicate - ignored!)
           │                   │
           ▼                   ▼
    ┌───────────────┐   ┌───────────────┐
    │ Set           │   │ Set           │
    │ ┌─────────┐  │   │ ┌─────────┐  │
    │ │ "apple" │  │   │ │ "apple" │  │  Still just one!
    │ └─────────┘  │   │ └─────────┘  │
    └───────────────┘   └───────────────┘
    
    Key insight: Each value can only appear ONCE in a Set
```

---

## Creating a Set

**General Syntax:**

```typescript
// Empty Set with type
const set = new Set<Type>();

// Initialize with values (duplicates automatically removed)
const set = new Set<Type>([value1, value2, value3]);
```

**Examples:**

```typescript
// Empty set
const numbers = new Set<number>();
console.log(numbers.size);  // Output: 0

// Initialize with values (duplicates removed automatically!)
const unique = new Set<number>([1, 2, 2, 3, 3, 3]);
console.log(unique);       // Output: Set { 1, 2, 3 }
console.log(unique.size);  // Output: 3 (not 6!)

// From string (unique characters)
const chars = new Set("hello");
console.log(chars);  // Output: Set { "h", "e", "l", "o" }
console.log(chars.size);  // Output: 4 (only one "l"!)
```

---

## Set Operations

**Method Overview:**

| Method | Description | Returns |
|--------|-------------|------|
| `add(v)` | Add value | The Set (chainable) |
| `has(v)` | Value exists? | boolean |
| `delete(v)` | Remove value | true if existed |
| `clear()` | Remove all | undefined |

### Adding Values - add()

```typescript
const set = new Set<string>();

set.add("apple");
set.add("banana");
set.add("apple");  // Ignored (duplicate)

console.log(set.size);  // Output: 2 (not 3!)
console.log(set);       // Output: Set { "apple", "banana" }

// Chaining
set.add("cherry").add("date").add("elderberry");
console.log(set.size);  // Output: 5
```

### Checking Existence - has()

```typescript
const set = new Set<number>([1, 2, 3]);

console.log(set.has(2));   // Output: true
console.log(set.has(10));  // Output: false

// Fast O(1) lookup - much faster than array.includes() for large datasets
```

**Important**: Set has NO `get()` method! Use `has()` to check existence.

### Deleting Values - delete()

```typescript
const set = new Set<number>([1, 2, 3]);

const deleted = set.delete(2);
console.log(deleted);  // Output: true (value existed)
console.log(set);      // Output: Set { 1, 3 }

const notFound = set.delete(10);
console.log(notFound);  // Output: false (value didn't exist)
```

### Clearing All - clear()

```typescript
const set = new Set<number>([1, 2, 3]);
console.log(set.size);  // Output: 3

set.clear();
console.log(set.size);  // Output: 0
```

---

## Iterating Over Set

### forEach

```typescript
const set = new Set<string>(["a", "b", "c"]);

set.forEach(value => {
    console.log(value);
});
// Output:
// a
// b
// c
```

### for...of

```typescript
const set = new Set<number>([1, 2, 3]);

for (const value of set) {
    console.log(value);
}
// Output:
// 1
// 2
// 3
```

### values() and keys()

```typescript
const set = new Set<string>(["a", "b", "c"]);

// values()
for (const value of set.values()) {
    console.log(value);
}
// Output: a, b, c

// keys() - same as values() for Set (for compatibility with Map)
for (const key of set.keys()) {
    console.log(key);
}
// Output: a, b, c

// entries() - returns [value, value] pairs (for Map compatibility)
for (const [v1, v2] of set.entries()) {
    console.log(v1, v2);
}
// Output:
// a a
// b b
// c c
```

---

## Set Operations (Mathematical)

**Visual: Set Operations:**

```
    Set A: {1, 2, 3, 4}      Set B: {3, 4, 5, 6}
    
    Union (A ∪ B): All elements from both
    {1, 2, 3, 4, 5, 6}
    
    Intersection (A ∩ B): Common elements
    {3, 4}
    
    Difference (A - B): In A but not in B
    {1, 2}
    
    Symmetric Difference: In either but not both
    {1, 2, 5, 6}
```

**Examples:**

```typescript
const setA = new Set([1, 2, 3, 4]);
const setB = new Set([3, 4, 5, 6]);

// Union (A ∪ B) - all elements from both
const union = new Set([...setA, ...setB]);
console.log(union);  // Output: Set { 1, 2, 3, 4, 5, 6 }

// Intersection (A ∩ B) - common elements
const intersection = new Set([...setA].filter(x => setB.has(x)));
console.log(intersection);  // Output: Set { 3, 4 }

// Difference (A - B) - elements in A but not in B
const difference = new Set([...setA].filter(x => !setB.has(x)));
console.log(difference);  // Output: Set { 1, 2 }

// Symmetric Difference - elements in either but not both
const symDiff = new Set([
    ...[...setA].filter(x => !setB.has(x)),
    ...[...setB].filter(x => !setA.has(x))
]);
console.log(symDiff);  // Output: Set { 1, 2, 5, 6 }

// Subset check - is A ⊆ B?
const isSubset = [...setA].every(x => setB.has(x));
console.log(isSubset);  // Output: false
```

---

## Converting Set to Array

```typescript
const set = new Set<number>([1, 2, 3]);

// Spread operator
const arr1 = [...set];
console.log(arr1);  // Output: [1, 2, 3]

// Array.from
const arr2 = Array.from(set);
console.log(arr2);  // Output: [1, 2, 3]
```

---

## Common Use Cases

### Remove Duplicates from Array

```typescript
const arr = [1, 2, 2, 3, 3, 3, 4];

// One-liner to remove duplicates!
const unique = [...new Set(arr)];
console.log(unique);  // Output: [1, 2, 3, 4]
```

### Track Unique Items

```typescript
const visited = new Set<string>();

function visit(page: string): void {
    if (visited.has(page)) {
        console.log(`Already visited: ${page}`);
    } else {
        visited.add(page);
        console.log(`First visit: ${page}`);
    }
}

visit("home");   // Output: First visit: home
visit("about");  // Output: First visit: about
visit("home");   // Output: Already visited: home
```

### Fast Lookup

```typescript
// O(1) lookup vs O(n) for array.includes()
const allowedUsers = new Set(["admin", "user1", "user2"]);

function isAllowed(user: string): boolean {
    return allowedUsers.has(user);  // Very fast, even with millions of users
}

console.log(isAllowed("admin"));  // Output: true
console.log(isAllowed("hacker")); // Output: false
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
