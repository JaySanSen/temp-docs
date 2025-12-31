# Array Methods Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Arrays](../documentation/07-arrays.md)

Quick reference for TypeScript/JavaScript array methods.

---

## What Problem Arrays Solve

Arrays store ordered lists of items. You need them when:
- Storing multiple related values (list of users, product items)
- Accessing items by position (first, last, nth element)
- Processing data in bulk (map, filter, reduce)
- Maintaining order matters (queues, stacks)

TypeScript adds type safety: `number[]` ensures only numbers, catching bugs at compile time.

---

## Array Basics

```typescript
let arr = [1, 2, 3];
let arr2 = new Array(5);              // Empty array with length 5
let arr3 = Array.of(1, 2, 3);         // [1, 2, 3]
let arr4: number[] = [];              // TypeScript typed array
let arr5: Array<string> = [];         // Alternative TypeScript syntax
```

**Mutating vs Non-Mutating:**
- **Mutating** - Modify original array
- **Non-Mutating** - Return new array, original unchanged

---

## Adding & Removing Elements

### `push(...items)` MUTATING
Adds elements to end. Returns new `length`.
- `items`: one or more elements (mandatory)

```typescript
let arr = [1, 2];
arr.push(3);                           // Returns 3, arr = [1, 2, 3]
arr.push(4, 5, 6);                     // Returns 6, arr = [1, 2, 3, 4, 5, 6]
```

---

### `pop()` MUTATING
Removes last element. Returns removed element or `undefined`.

```typescript
let arr = [1, 2, 3];
arr.pop();                             // Returns 3, arr = [1, 2]
arr.pop();                             // Returns 2, arr = [1]
[].pop();                              // Returns undefined
```

---

### `unshift(...items)` MUTATING
Adds elements to beginning. Returns new `length`.
- `items`: one or more elements (mandatory)

```typescript
let arr = [3, 4];
arr.unshift(2);                        // Returns 3, arr = [2, 3, 4]
arr.unshift(0, 1);                     // Returns 5, arr = [0, 1, 2, 3, 4]
```

---

### `shift()` MUTATING
Removes first element. Returns removed element or `undefined`.

```typescript
let arr = [1, 2, 3];
arr.shift();                           // Returns 1, arr = [2, 3]
arr.shift();                           // Returns 2, arr = [3]
[].shift();                            // Returns undefined
```

---

### `splice(start, deleteCount?, ...items)` MUTATING
Removes/adds elements at any position. Returns array of removed elements.
- `start`: index to start (mandatory, negative = from end)
- `deleteCount`: number to remove (optional, default: all from start)
- `items`: elements to insert (optional)

```typescript
let arr = [1, 2, 3, 4, 5];
arr.splice(2, 2);                      // Returns [3, 4], arr = [1, 2, 5]

arr = [1, 2, 3, 4, 5];
arr.splice(2, 1, 99);                  // Returns [3], arr = [1, 2, 99, 4, 5]

arr = [1, 2, 3];
arr.splice(1, 0, 99, 100);             // Returns [], arr = [1, 99, 100, 2, 3]

arr = [1, 2, 3, 4];
arr.splice(-2, 1);                     // Returns [3], arr = [1, 2, 4]
```

---

## Extracting & Combining

### `slice(start?, end?)` NON-MUTATING
Extracts portion of array. Returns new array.
- `start`: start index (optional, default: 0, negative = from end)
- `end`: end index (optional, exclusive, default: end, negative = from end)

```typescript
let arr = [1, 2, 3, 4, 5];
arr.slice(1, 3);                       // [2, 3] (indices 1-2)
arr.slice(2);                          // [3, 4, 5] (from index 2 to end)
arr.slice(-2);                         // [4, 5] (last 2 elements)
arr.slice(1, -1);                      // [2, 3, 4] (from 1 to before last)
arr.slice();                           // [1, 2, 3, 4, 5] (shallow copy)
```

---

### `concat(...arrays)` NON-MUTATING
Merges arrays. Returns new array.
- `arrays`: one or more arrays or values (mandatory)

```typescript
let arr1 = [1, 2];
let arr2 = [3, 4];
arr1.concat(arr2);                     // [1, 2, 3, 4]
arr1.concat(arr2, [5, 6]);             // [1, 2, 3, 4, 5, 6]
arr1.concat(99);                       // [1, 2, 99]
// arr1 and arr2 unchanged
```

---

### `join(separator?)` NON-MUTATING
Joins elements into string. Returns `string`.
- `separator`: string between elements (optional, default: ",")

```typescript
[1, 2, 3].join();                      // "1,2,3"
[1, 2, 3].join(" ");                   // "1 2 3"
[1, 2, 3].join("");                    // "123"
["a", "b", "c"].join("-");             // "a-b-c"
[].join();                             // ""
```

---

### `flat(depth?)` NON-MUTATING
Flattens nested arrays. Returns new array.
- `depth`: levels to flatten (optional, default: 1, Infinity = all)

```typescript
[1, [2, 3]].flat();                    // [1, 2, 3]
[1, [2, [3, 4]]].flat();               // [1, 2, [3, 4]] (1 level)
[1, [2, [3, 4]]].flat(2);              // [1, 2, 3, 4] (2 levels)
[1, [2, [3, [4]]]].flat(Infinity);     // [1, 2, 3, 4] (all levels)
```

---

## Searching & Checking

### `indexOf(searchElement, fromIndex?)` NON-MUTATING
Finds first index of element. Returns `number` (index or -1).
- `searchElement`: element to find (mandatory)
- `fromIndex`: start position (optional, default: 0)

```typescript
[1, 2, 3, 2].indexOf(2);               // 1 (first occurrence)
[1, 2, 3, 2].indexOf(2, 2);            // 3 (starts from index 2)
[1, 2, 3].indexOf(99);                 // -1 (not found)
```

---

### `lastIndexOf(searchElement, fromIndex?)` NON-MUTATING
Finds last index of element. Returns `number` (index or -1).
- `searchElement`: element to find (mandatory)
- `fromIndex`: search backwards from this (optional, default: end)

```typescript
[1, 2, 3, 2].lastIndexOf(2);           // 3 (last occurrence)
[1, 2, 3, 2].lastIndexOf(2, 2);        // 1 (searches backwards from index 2)
[1, 2, 3].lastIndexOf(99);             // -1 (not found)
```

---

### `includes(searchElement, fromIndex?)` NON-MUTATING
Checks if array contains element. Returns `boolean`.
- `searchElement`: element to find (mandatory)
- `fromIndex`: start position (optional, default: 0)

```typescript
[1, 2, 3].includes(2);                 // true
[1, 2, 3].includes(99);                // false
[1, 2, NaN].includes(NaN);             // true (works with NaN!)
[1, 2, 3].includes(2, 2);              // false (starts from index 2)
```

---

### `find(callback, thisArg?)` NON-MUTATING
Finds first element matching condition. Returns element or `undefined`.
- `callback`: function(element, index, array) (mandatory)
- `thisArg`: value for `this` in callback (optional)

```typescript
[1, 2, 3, 4].find(x => x > 2);         // 3 (first match)
[1, 2, 3].find(x => x > 10);           // undefined

let users = [{id: 1, name: "Alice"}, {id: 2, name: "Bob"}];
users.find(u => u.id === 2);           // {id: 2, name: "Bob"}
```

---

### `findIndex(callback, thisArg?)` NON-MUTATING
Finds index of first element matching condition. Returns `number` (index or -1).
- `callback`: function(element, index, array) (mandatory)
- `thisArg`: value for `this` in callback (optional)

```typescript
[1, 2, 3, 4].findIndex(x => x > 2);    // 2 (index of first match)
[1, 2, 3].findIndex(x => x > 10);      // -1 (not found)
```

---

### `findLast(callback, thisArg?)` NON-MUTATING
Finds last element matching condition. Returns element or `undefined`.
- `callback`: function(element, index, array) (mandatory)
- `thisArg`: value for `this` in callback (optional)

```typescript
[1, 2, 3, 4].findLast(x => x > 2);     // 4 (last match)
[1, 2, 3].findLast(x => x > 10);       // undefined
```

---

### `findLastIndex(callback, thisArg?)` NON-MUTATING
Finds index of last element matching condition. Returns `number` (index or -1).
- `callback`: function(element, index, array) (mandatory)
- `thisArg`: value for `this` in callback (optional)

```typescript
[1, 2, 3, 4].findLastIndex(x => x > 2); // 3 (index of last match)
[1, 2, 3].findLastIndex(x => x > 10);   // -1 (not found)
```

---

## Testing Arrays

### `every(callback, thisArg?)` NON-MUTATING
Tests if all elements pass condition. Returns `boolean`.
- `callback`: function(element, index, array) (mandatory)
- `thisArg`: value for `this` in callback (optional)

```typescript
[2, 4, 6].every(x => x % 2 === 0);     // true (all even)
[2, 3, 6].every(x => x % 2 === 0);     // false (3 is odd)
[].every(x => false);                  // true (empty array = vacuously true)
```

---

### `some(callback, thisArg?)` NON-MUTATING
Tests if at least one element passes condition. Returns `boolean`.
- `callback`: function(element, index, array) (mandatory)
- `thisArg`: value for `this` in callback (optional)

```typescript
[1, 3, 5].some(x => x % 2 === 0);      // false (no even numbers)
[1, 2, 3].some(x => x % 2 === 0);      // true (2 is even)
[].some(x => true);                    // false (empty array)
```

---

### `Array.isArray(value)` STATIC
Checks if value is an array. Returns `boolean`.
- `value`: any value (mandatory)

```typescript
Array.isArray([1, 2, 3]);              // true
Array.isArray("hello");                // false
Array.isArray({length: 5});            // false (array-like but not array)
Array.isArray(null);                   // false
```

---

## Transforming Arrays

### `map(callback, thisArg?)` NON-MUTATING
Transforms each element. Returns new array with same length.
- `callback`: function(element, index, array) (mandatory)
- `thisArg`: value for `this` in callback (optional)

```typescript
[1, 2, 3].map(x => x * 2);             // [2, 4, 6]
[1, 2, 3].map((x, i) => x + i);        // [1, 3, 5] (element + index)
["a", "b"].map(x => x.toUpperCase());  // ["A", "B"]
```

---

### `filter(callback, thisArg?)` NON-MUTATING
Keeps elements that pass condition. Returns new array (possibly shorter).
- `callback`: function(element, index, array) (mandatory)
- `thisArg`: value for `this` in callback (optional)

```typescript
[1, 2, 3, 4].filter(x => x > 2);       // [3, 4]
[1, 2, 3, 4].filter(x => x % 2 === 0); // [2, 4] (even numbers)
["a", "", "b"].filter(x => x);         // ["a", "b"] (remove empty strings)
```

---

### `reduce(callback, initialValue?)` NON-MUTATING
Reduces array to single value (left to right). Returns any type.
- `callback`: function(accumulator, element, index, array) (mandatory)
- `initialValue`: starting value (optional, default: first element)

```typescript
// Sum all numbers
[1, 2, 3, 4].reduce((sum, x) => sum + x, 0);        // 10

// Find max
[5, 2, 8, 1].reduce((max, x) => x > max ? x : max); // 8

// Count occurrences
["a", "b", "a"].reduce((acc, x) => {
    acc[x] = (acc[x] || 0) + 1;
    return acc;
}, {});                                 // {a: 2, b: 1}

// Flatten array
[[1, 2], [3, 4]].reduce((flat, arr) => flat.concat(arr), []); // [1, 2, 3, 4]
```

---

### `reduceRight(callback, initialValue?)` NON-MUTATING
Reduces array to single value (right to left). Returns any type.
- `callback`: function(accumulator, element, index, array) (mandatory)
- `initialValue`: starting value (optional, default: last element)

```typescript
[1, 2, 3].reduceRight((acc, x) => acc + x, 0);  // 6 (same as reduce for sum)
["a", "b", "c"].reduceRight((acc, x) => acc + x, ""); // "cba" (reversed string)
```

---

### `flatMap(callback, thisArg?)` NON-MUTATING
Maps then flattens one level. Returns new array.
- `callback`: function(element, index, array) (mandatory)
- `thisArg`: value for `this` in callback (optional)
- Equivalent to map().flat() but more efficient

```typescript
[1, 2, 3].flatMap(x => [x, x * 2]);    // [1, 2, 2, 4, 3, 6]
["hello", "world"].flatMap(x => x.split("")); // ["h","e","l","l","o","w","o","r","l","d"]
[1, 2, 3].flatMap(x => [[x]]);         // [[1], [2], [3]] (only flattens 1 level)
```

---

## Sorting & Reversing

### `sort(compareFunction?)` MUTATING
Sorts array in place. Returns sorted array.
- `compareFunction`: function(a, b) (optional)
- Without function: sorts as strings!
- Return negative (a before b), 0 (equal), positive (b before a)

```typescript
// Strings (default)
["c", "a", "b"].sort();                // ["a", "b", "c"]

// Numbers (MUST provide compare function!)
[10, 5, 40, 25].sort();                // [10, 25, 40, 5] - WRONG (string sort)
[10, 5, 40, 25].sort((a, b) => a - b); // [5, 10, 25, 40] - CORRECT

// Descending
[1, 3, 2].sort((a, b) => b - a);       // [3, 2, 1]

// Objects
let users = [{age: 30}, {age: 20}, {age: 25}];
users.sort((a, b) => a.age - b.age);   // [{age: 20}, {age: 25}, {age: 30}]
```

---

### `reverse()` MUTATING
Reverses array in place. Returns reversed array.

```typescript
let arr = [1, 2, 3];
arr.reverse();                         // [3, 2, 1], arr is modified
```

---

### `toSorted(compareFunction?)` NON-MUTATING
Sorts without modifying original. Returns new sorted array.
- `compareFunction`: function(a, b) (optional)
- Same behavior as sort() but doesn't mutate

```typescript
let arr = [3, 1, 2];
arr.toSorted((a, b) => a - b);         // [1, 2, 3]
// arr unchanged: [3, 1, 2]
```

---

### `toReversed()` NON-MUTATING
Reverses without modifying original. Returns new reversed array.

```typescript
let arr = [1, 2, 3];
arr.toReversed();                      // [3, 2, 1]
// arr unchanged: [1, 2, 3]
```

---

## Iteration Methods

### `forEach(callback, thisArg?)` NON-MUTATING
Executes function for each element. Returns `undefined`.
- `callback`: function(element, index, array) (mandatory)
- `thisArg`: value for `this` in callback (optional)
- Cannot break out early (use for...of instead)

```typescript
[1, 2, 3].forEach(x => console.log(x)); // Logs: 1, 2, 3
[1, 2, 3].forEach((x, i) => {
    console.log(`Index ${i}: ${x}`);
});
// No return value (returns undefined)
```

---

### `entries()` NON-MUTATING
Returns iterator of [index, value] pairs.

```typescript
for (let [i, val] of [10, 20, 30].entries()) {
    console.log(i, val);                // 0 10, 1 20, 2 30
}

// Convert to array
[...["a", "b"].entries()];              // [[0, "a"], [1, "b"]]
```

---

### `keys()` NON-MUTATING
Returns iterator of indices.

```typescript
for (let key of ["a", "b", "c"].keys()) {
    console.log(key);                   // 0, 1, 2
}

[...["a", "b", "c"].keys()];            // [0, 1, 2]
```

---

### `values()` NON-MUTATING
Returns iterator of values.

```typescript
for (let val of ["a", "b", "c"].values()) {
    console.log(val);                   // "a", "b", "c"
}

[...["a", "b", "c"].values()];          // ["a", "b", "c"]
```

---

## Filling & Modifying

### `fill(value, start?, end?)` MUTATING
Fills elements with static value. Returns modified array.
- `value`: value to fill (mandatory)
- `start`: start index (optional, default: 0)
- `end`: end index (optional, exclusive, default: end)

```typescript
[1, 2, 3, 4].fill(0);                  // [0, 0, 0, 0]
[1, 2, 3, 4].fill(9, 1, 3);            // [1, 9, 9, 4]
Array(5).fill(0);                      // [0, 0, 0, 0, 0]
```

---

### `copyWithin(target, start?, end?)` MUTATING
Copies part of array to another location in same array. Returns modified array.
- `target`: index to copy to (mandatory)
- `start`: start copying from (optional, default: 0)
- `end`: stop copying at (optional, exclusive, default: end)

```typescript
[1, 2, 3, 4, 5].copyWithin(0, 3);      // [4, 5, 3, 4, 5] (copy from 3 to 0)
[1, 2, 3, 4, 5].copyWithin(1, 3, 4);   // [1, 4, 3, 4, 5] (copy index 3 to index 1)
```

---

### `with(index, value)` NON-MUTATING
Returns new array with element at index replaced. Original unchanged.
- `index`: position to change (mandatory, negative = from end)
- `value`: new value (mandatory)

```typescript
let arr = [1, 2, 3, 4];
arr.with(2, 99);                       // [1, 2, 99, 4]
arr.with(-1, 99);                      // [1, 2, 3, 99] (last element)
// arr unchanged: [1, 2, 3, 4]
```

---

### `toSpliced(start, deleteCount?, ...items)` NON-MUTATING
Like splice() but returns new array. Original unchanged.
- `start`: index to start (mandatory)
- `deleteCount`: number to remove (optional)
- `items`: elements to insert (optional)

```typescript
let arr = [1, 2, 3, 4, 5];
arr.toSpliced(2, 2);                   // [1, 2, 5]
arr.toSpliced(2, 1, 99);               // [1, 2, 99, 4, 5]
// arr unchanged: [1, 2, 3, 4, 5]
```

---

## Other Methods

### `at(index)` NON-MUTATING
Gets element at index (supports negative). Returns element or `undefined`.
- `index`: position (mandatory, negative = from end)

```typescript
[1, 2, 3].at(0);                       // 1
[1, 2, 3].at(-1);                      // 3 (last element)
[1, 2, 3].at(-2);                      // 2 (second from end)
[1, 2, 3].at(10);                      // undefined
```

---

### `toString()` NON-MUTATING
Converts to comma-separated string. Returns `string`.

```typescript
[1, 2, 3].toString();                  // "1,2,3"
[["a", "b"], ["c"]].toString();        // "a,b,c" (flattens)
```

---

### `toLocaleString(locales?, options?)` NON-MUTATING
Converts to locale-specific string. Returns `string`.
- `locales`: locale string (optional, e.g., "en-US")
- `options`: formatting options (optional)

```typescript
[1000, 2000].toLocaleString("en-US");  // "1,000, 2,000"
[new Date()].toLocaleString("en-US");  // Locale-formatted date
```

---

### `length` (property, not method)
Gets or sets array length.

```typescript
[1, 2, 3].length;                      // 3
let arr = [1, 2, 3];
arr.length = 2;                        // Truncates to [1, 2]
arr.length = 5;                        // Extends to [1, 2, empty × 3]
```

---

## Static Methods (Array.method)

### `Array.from(arrayLike, mapFn?, thisArg?)` STATIC
Creates array from iterable or array-like. Returns new array.
- `arrayLike`: iterable or array-like (mandatory)
- `mapFn`: mapping function (optional)
- `thisArg`: value for `this` in mapFn (optional)

```typescript
Array.from("hello");                   // ["h", "e", "l", "l", "o"]
Array.from([1, 2, 3], x => x * 2);     // [2, 4, 6]
Array.from({length: 5}, (_, i) => i);  // [0, 1, 2, 3, 4]
Array.from(new Set([1, 2, 2, 3]));     // [1, 2, 3]
```

---

### `Array.of(...elements)` STATIC
Creates array from arguments. Returns new array.
- `elements`: values for array (mandatory)

```typescript
Array.of(1, 2, 3);                     // [1, 2, 3]
Array.of(5);                           // [5] (not empty array of length 5!)
// Compare:
Array(5);                              // [empty × 5]
Array.of(5);                           // [5]
```

---

### `Array.isArray(value)` STATIC
See "Testing Arrays" section above.

---

## Quick Tips

**Mutating methods** - Modify original: push, pop, shift, unshift, splice, sort, reverse, fill, copyWithin  
**Non-mutating methods** - Return new array: slice, concat, map, filter, reduce, flat, flatMap, toSorted, toReversed, with, toSpliced  
**Always use compare function** with sort() for numbers  
**Use at(-1)** for last element instead of arr[arr.length - 1]  
**Prefer modern immutable** methods (toSorted, toReversed, with) over mutating ones  
**forEach can't break early** - use for...of or some()/every() if you need to break  
**includes() works with NaN** - indexOf() doesn't  
**reduce() is powerful** - can replace many map/filter chains

---

## Common Patterns

```typescript
// Create array of numbers 0 to n-1
Array.from({length: n}, (_, i) => i)
// or
[...Array(n).keys()]

// Create array of n items with same value
Array(n).fill(value)
// or
Array.from({length: n}, () => value)

// Remove duplicates
[...new Set(array)]

// Flatten array completely
array.flat(Infinity)

// Shuffle array (Fisher-Yates)
array.sort(() => Math.random() - 0.5)  // Simple but biased
// Better: implement proper Fisher-Yates

// Remove item by index (immutable)
arr.filter((_, i) => i !== index)
// or
[...arr.slice(0, index), ...arr.slice(index + 1)]

// Remove item by value (immutable)
arr.filter(x => x !== value)

// Insert at index (immutable)
[...arr.slice(0, index), item, ...arr.slice(index)]

// Update at index (immutable)
arr.map((x, i) => i === index ? newValue : x)
// or (modern)
arr.with(index, newValue)

// Group by property
array.reduce((groups, item) => {
    const key = item.category;
    groups[key] = groups[key] || [];
    groups[key].push(item);
    return groups;
}, {})

// Sum array
array.reduce((sum, x) => sum + x, 0)

// Find min/max
Math.min(...array)
Math.max(...array)

// Chunk array into groups
array.reduce((chunks, item, i) => {
    const chunkIndex = Math.floor(i / chunkSize);
    chunks[chunkIndex] = chunks[chunkIndex] || [];
    chunks[chunkIndex].push(item);
    return chunks;
}, [])

// Get last n elements
array.slice(-n)

// Get first n elements
array.slice(0, n)

// Check if array is empty
array.length === 0

// Clone array (shallow)
[...array]
// or
array.slice()
// or
Array.from(array)

// Merge multiple arrays
[...arr1, ...arr2, ...arr3]
// or
arr1.concat(arr2, arr3)

// Remove falsy values
array.filter(Boolean)

// Zip arrays (pair up elements)
arr1.map((x, i) => [x, arr2[i]])

// Partition array (split by condition)
[
    array.filter(condition),
    array.filter(x => !condition(x))
]
```
