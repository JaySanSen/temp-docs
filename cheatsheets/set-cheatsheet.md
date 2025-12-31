# Set Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Collections](../documentation/08-collections.md)

Quick reference for TypeScript/JavaScript Set collection.

---

## What is a Set?

A Set holds **unique values** of any type. No duplicates allowed.

---

## Creating Sets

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

## Set vs Array

**Use Set when:**
- Need unique values only
- Need fast lookup/add/delete (O(1) vs O(n))
- Checking membership frequently
- Don't need indexing

**Use Array when:**
- Need duplicates
- Need indexing (array[0])
- Need order manipulation (sort, reverse)
- Need array methods (map, filter, reduce)

```typescript
// Set advantages
let set = new Set([1, 2, 3]);
set.has(2);                             // O(1) - Fast!
set.add(4);                             // O(1) - Fast!
set.delete(2);                          // O(1) - Fast!

// Array disadvantages
let arr = [1, 2, 3];
arr.includes(2);                        // O(n) - Slower
arr.push(4);                            // O(1) - Same
arr.splice(arr.indexOf(2), 1);          // O(n) - Slower
```

---

## Quick Tips

**Set automatically prevents duplicates** - Perfect for unique values  
**O(1) performance** for has(), add(), delete() operations  
**No indexing** - Can't do set[0], must convert to array  
**Preserves insertion order** - Iteration order matches insertion order  
**Convert to Array** with [...set] or Array.from(set)  
**forEach receives value twice** - For Map compatibility

---

## Common Patterns

```typescript
// Remove duplicates from array
function unique<T>(array: T[]): T[] {
    return [...new Set(array)];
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

// Check if set is superset of another
function isSuperset<T>(superset: Set<T>, subset: Set<T>): boolean {
    return isSubset(subset, superset);
}

// Symmetric difference (in either set but not both)
function symmetricDifference<T>(set1: Set<T>, set2: Set<T>): Set<T> {
    const diff1 = difference(set1, set2);
    const diff2 = difference(set2, set1);
    return union(diff1, diff2);
}

// Check if sets are equal
function setsEqual<T>(set1: Set<T>, set2: Set<T>): boolean {
    if (set1.size !== set2.size) return false;
    return [...set1].every(item => set2.has(item));
}

// Find common elements in multiple arrays
function commonElements<T>(...arrays: T[][]): T[] {
    if (arrays.length === 0) return [];
    
    let result = new Set(arrays[0]);
    for (let i = 1; i < arrays.length; i++) {
        result = intersection(result, new Set(arrays[i]));
    }
    return [...result];
}

// Remove items from array using Set
function removeItems<T>(array: T[], itemsToRemove: T[]): T[] {
    const removeSet = new Set(itemsToRemove);
    return array.filter(item => !removeSet.has(item));
}
```
