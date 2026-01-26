# 7. Arrays in TypeScript

[<- Previous: Strings](./06-strings.md) | [Next: Collections (Map & Set) ->](./08-collections.md)

**Quick Reference:** [Arrays Cheatsheet](../cheatsheets/arrays-cheatsheet.md)

---

## Overview

Arrays are ordered collections of elements. TypeScript adds type safety to ensure all elements are of the expected type.

**Key concepts:**
- Arrays are **mutable** - methods like `push()`, `pop()` modify the original array
- Some methods return **new arrays** - `map()`, `filter()`, `slice()` don't modify the original
- Indices are **0-based** - first element is at index 0
- Use `number[]` or `Array<number>` syntax for typing (they're equivalent)

---

## Creating Arrays

Several ways to create typed arrays. Type inference works well when you initialize with values:

```typescript
// Type annotation
let numbers: number[] = [1, 2, 3, 4, 5];
let names: string[] = ["user1", "user2", "user3"];

// Generic syntax
let scores: Array<number> = [90, 85, 88];

// Empty array with type
let items: string[] = [];

// Type inference
let inferred = [1, 2, 3];  // number[]

// Mixed types with union
let mixed: (string | number)[] = [1, "two", 3];

// Array of objects
let users: { name: string; age: number }[] = [
    { name: "user1", age: 25 },
    { name: "user2", age: 30 }
];
```

---

## Array Properties

```typescript
const arr = [1, 2, 3, 4, 5];

// length - number of elements
console.log(arr.length);  // 5

// Modify length to truncate
arr.length = 3;
console.log(arr);  // [1, 2, 3]
```

---

## Accessing Elements

Access by index (0-based). The `at()` method (ES2022+) supports negative indices, which is much cleaner than `arr[arr.length - 1]` for getting the last element:

```typescript
const fruits = ["apple", "banana", "cherry"];

// By index (0-based)
console.log(fruits[0]);   // "apple"
console.log(fruits[2]);   // "cherry"

// at() - supports negative indices
console.log(fruits.at(0));   // "apple"
console.log(fruits.at(-1));  // "cherry" (last element)
console.log(fruits.at(-2));  // "banana"

// Out of bounds returns undefined
console.log(fruits[10]);  // undefined
```

---

## Adding Elements

These methods **mutate** the original array. They return the new length, not the array itself:

### push() - Add to End

Most common way to add elements. O(1) time complexity - very fast:

```typescript
const arr = [1, 2, 3];
arr.push(4);       // [1, 2, 3, 4]
arr.push(5, 6);    // [1, 2, 3, 4, 5, 6]

// Returns new length
const len = arr.push(7);  // len = 7
```

### unshift() - Add to Beginning

Adds to the start. O(n) time complexity - slower than push because all elements must shift:

```typescript
const arr = [2, 3, 4];
arr.unshift(1);      // [1, 2, 3, 4]
arr.unshift(-1, 0);  // [-1, 0, 1, 2, 3, 4]

// Returns new length
const len = arr.unshift(-2);  // len = 7
```

---

## Removing Elements

These methods also **mutate** the original array and return the removed element(s):

### pop() - Remove from End

Removes and returns the last element. O(1) - fast. Returns `undefined` if array is empty:

```typescript
const arr = [1, 2, 3];
const last = arr.pop();  // last = 3, arr = [1, 2]
```

### shift() - Remove from Beginning

Removes and returns the first element. O(n) - slower because all elements shift:

```typescript
const arr = [1, 2, 3];
const first = arr.shift();  // first = 1, arr = [2, 3]
```

### splice() - Remove/Insert at Index

The Swiss Army knife of array modification. Can remove, insert, or replace elements at any position. Syntax: `splice(start, deleteCount, ...itemsToInsert)`:

```typescript
const arr = [1, 2, 3, 4, 5];

// Remove 2 elements at index 1
const removed = arr.splice(1, 2);  // removed = [2, 3], arr = [1, 4, 5]

// Insert at index 1 (remove 0)
arr.splice(1, 0, 'a', 'b');  // arr = [1, 'a', 'b', 4, 5]

// Replace - remove 1 and insert
arr.splice(2, 1, 'x');  // arr = [1, 'a', 'x', 4, 5]
```

---

## Finding Elements

Methods to search for elements. These don't modify the array. Use `includes()` for simple existence checks, `find()` when you need the element itself, and `findIndex()` when you need the position:

### indexOf() / lastIndexOf()

Find the index of a value using strict equality (`===`). Returns `-1` if not found. Good for primitives, not for objects:

```typescript
const arr = [1, 2, 3, 2, 1];

console.log(arr.indexOf(2));      // 1 (first occurrence)
console.log(arr.lastIndexOf(2));  // 3 (last occurrence)
console.log(arr.indexOf(10));     // -1 (not found)
```

### includes()

Simple boolean check - does the array contain this value? Cleaner than `indexOf(x) !== -1`:

```typescript
const arr = [1, 2, 3];

console.log(arr.includes(2));   // true
console.log(arr.includes(10));  // false
```

### find() - Find First Match

Returns the first element that satisfies the predicate function, or `undefined` if none found. Perfect for finding objects by property:

```typescript
const users = [
    { id: 1, name: "user1" },
    { id: 2, name: "user2" },
    { id: 3, name: "user3" }
];

const user = users.find(u => u.id === 2);
console.log(user);  // { id: 2, name: "user2" }

const notFound = users.find(u => u.id === 10);
console.log(notFound);  // undefined
```

### findIndex() - Find Index of First Match

Like `find()`, but returns the index instead of the element. Returns `-1` if not found:

```typescript
const arr = [10, 20, 30, 40];

const index = arr.findIndex(n => n > 25);
console.log(index);  // 2 (value 30)
```

### findLast() / findLastIndex()

ES2023 additions - same as `find()` and `findIndex()` but search from the end. Useful when you expect the match near the end:

```typescript
const arr = [1, 2, 3, 4, 5];

const last = arr.findLast(n => n % 2 === 0);  // 4
const lastIndex = arr.findLastIndex(n => n % 2 === 0);  // 3
```

---

## Transforming Arrays

These are the core functional programming methods. They don't mutate the original array - they return new arrays. Master these three: `map`, `filter`, `reduce`:

### map() - Transform Each Element

Creates a new array by applying a function to every element. The new array has the same length. Use when you want to transform data:

```typescript
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(n => n * 2);
console.log(doubled);  // [2, 4, 6, 8, 10]

const strings = numbers.map(n => `Number: ${n}`);
console.log(strings);  // ["Number: 1", "Number: 2", ...]
```

### filter() - Keep Matching Elements

Creates a new array with only elements that pass the test. The new array may be shorter. Use when you want to select a subset:

```typescript
const numbers = [1, 2, 3, 4, 5, 6];

const evens = numbers.filter(n => n % 2 === 0);
console.log(evens);  // [2, 4, 6]

const bigNums = numbers.filter(n => n > 3);
console.log(bigNums);  // [4, 5, 6]
```

### reduce() - Accumulate to Single Value

The most powerful (and complex) array method. Reduces an array to a single value by repeatedly applying a function. The second argument is the initial value of the accumulator:

```typescript
const numbers = [1, 2, 3, 4, 5];

// Sum
const sum = numbers.reduce((acc, n) => acc + n, 0);
console.log(sum);  // 15

// Product
const product = numbers.reduce((acc, n) => acc * n, 1);
console.log(product);  // 120

// Find max
const max = numbers.reduce((acc, n) => n > acc ? n : acc, numbers[0]);
console.log(max);  // 5

// Build object from array
const users = ["user1", "user2", "user3"];
const userObj = users.reduce((acc, name, i) => {
    acc[i + 1] = name;
    return acc;
}, {} as Record<number, string>);
console.log(userObj);  // { 1: "user1", 2: "user2", 3: "user3" }
```

### reduceRight() - Reduce from Right

Same as `reduce()` but processes elements from right to left. Useful when order matters (like building a string in reverse):

```typescript
const arr = ["a", "b", "c"];
const result = arr.reduceRight((acc, val) => acc + val, "");
console.log(result);  // "cba"
```

---

## Checking Conditions

Test whether elements satisfy a condition. These return booleans and short-circuit (stop early when the answer is known):

### every() - All Match?

Returns `true` only if ALL elements pass the test. Returns `false` immediately when any element fails:

```typescript
const numbers = [2, 4, 6, 8];

const allEven = numbers.every(n => n % 2 === 0);
console.log(allEven);  // true

const allBig = numbers.every(n => n > 5);
console.log(allBig);  // false
```

### some() - Any Match?

Returns `true` if AT LEAST ONE element passes the test. Returns `true` immediately when any element passes:

```typescript
const numbers = [1, 3, 5, 6, 7];

const hasEven = numbers.some(n => n % 2 === 0);
console.log(hasEven);  // true

const hasBig = numbers.some(n => n > 10);
console.log(hasBig);  // false
```

---

## Sorting and Reversing

**Warning**: `sort()` and `reverse()` mutate the original array! Use `toSorted()` and `toReversed()` (ES2023) if you need immutability.

### sort() - Sort In-Place

**Important**: Default sort converts elements to strings and sorts alphabetically. For numbers, you MUST provide a compare function. Return negative (a before b), zero (equal), or positive (b before a):

```typescript
// Numbers (need compare function!)
const nums = [10, 5, 8, 1, 7];
nums.sort((a, b) => a - b);  // Ascending: [1, 5, 7, 8, 10]
nums.sort((a, b) => b - a);  // Descending: [10, 8, 7, 5, 1]

// Strings (default is alphabetical)
const words = ["banana", "apple", "cherry"];
words.sort();  // ["apple", "banana", "cherry"]

// Objects
const users = [
    { name: "user3", age: 30 },
    { name: "user1", age: 25 },
    { name: "user2", age: 35 }
];
users.sort((a, b) => a.age - b.age);  // Sort by age ascending
```

### toSorted() - Return New Sorted Array

ES2023 addition - returns a new sorted array without mutating the original. Prefer this when you need immutability:

```typescript
const nums = [3, 1, 2];
const sorted = nums.toSorted((a, b) => a - b);
console.log(sorted);  // [1, 2, 3]
console.log(nums);    // [3, 1, 2] (original unchanged)
```

### reverse() - Reverse In-Place

```typescript
const arr = [1, 2, 3];
arr.reverse();
console.log(arr);  // [3, 2, 1]
```

### toReversed() - Return New Reversed Array

```typescript
const arr = [1, 2, 3];
const reversed = arr.toReversed();
console.log(reversed);  // [3, 2, 1]
console.log(arr);       // [1, 2, 3] (original unchanged)
```

---

## Combining and Slicing

### concat() - Combine Arrays

```typescript
const a = [1, 2];
const b = [3, 4];
const c = [5, 6];

const combined = a.concat(b, c);
console.log(combined);  // [1, 2, 3, 4, 5, 6]

// Spread operator alternative
const combined2 = [...a, ...b, ...c];
```

### slice() - Extract Portion

```typescript
const arr = [1, 2, 3, 4, 5];

console.log(arr.slice(1, 3));   // [2, 3] (indices 1-2)
console.log(arr.slice(2));      // [3, 4, 5] (from index 2)
console.log(arr.slice(-2));     // [4, 5] (last 2)
console.log(arr.slice(1, -1));  // [2, 3, 4]
```

### flat() - Flatten Nested Arrays

```typescript
const nested = [1, [2, 3], [4, [5, 6]]];

console.log(nested.flat());     // [1, 2, 3, 4, [5, 6]]
console.log(nested.flat(2));    // [1, 2, 3, 4, 5, 6]
console.log(nested.flat(Infinity));  // [1, 2, 3, 4, 5, 6]
```

### flatMap() - Map then Flatten

```typescript
const sentences = ["Hello World", "How are you"];

const words = sentences.flatMap(s => s.split(" "));
console.log(words);  // ["Hello", "World", "How", "are", "you"]
```

---

## Iterating

### forEach()

```typescript
const fruits = ["apple", "banana", "cherry"];

fruits.forEach((fruit, index) => {
    console.log(`${index}: ${fruit}`);
});
// 0: apple
// 1: banana
// 2: cherry
```

### for...of Loop

```typescript
const fruits = ["apple", "banana", "cherry"];

for (const fruit of fruits) {
    console.log(fruit);
}
```

### entries(), keys(), values()

```typescript
const arr = ["a", "b", "c"];

// entries() - [index, value] pairs
for (const [index, value] of arr.entries()) {
    console.log(index, value);
}

// keys() - indices
for (const index of arr.keys()) {
    console.log(index);  // 0, 1, 2
}

// values() - values
for (const value of arr.values()) {
    console.log(value);  // a, b, c
}
```

---

## Joining and String Conversion

### join()

```typescript
const arr = ["Hello", "World"];

console.log(arr.join(" "));   // "Hello World"
console.log(arr.join("-"));   // "Hello-World"
console.log(arr.join(""));    // "HelloWorld"
console.log(arr.join());      // "Hello,World" (default)
```

### toString()

```typescript
const arr = [1, 2, 3];
console.log(arr.toString());  // "1,2,3"
```

---

## Copying Arrays

```typescript
const original = [1, 2, 3];

// Spread operator (shallow copy)
const copy1 = [...original];

// slice() (shallow copy)
const copy2 = original.slice();

// Array.from() (shallow copy)
const copy3 = Array.from(original);

// Modify copy without affecting original
copy1.push(4);
console.log(original);  // [1, 2, 3]
console.log(copy1);     // [1, 2, 3, 4]
```

---

## Filling and Creating

### fill()

```typescript
const arr = new Array(5).fill(0);
console.log(arr);  // [0, 0, 0, 0, 0]

const arr2 = [1, 2, 3, 4, 5];
arr2.fill(9, 1, 3);  // Fill with 9 from index 1 to 3
console.log(arr2);   // [1, 9, 9, 4, 5]
```

### Array.from()

```typescript
// From string
const chars = Array.from("hello");
console.log(chars);  // ["h", "e", "l", "l", "o"]

// With map function
const squares = Array.from({ length: 5 }, (_, i) => i * i);
console.log(squares);  // [0, 1, 4, 9, 16]

// From Set
const unique = Array.from(new Set([1, 2, 2, 3, 3, 3]));
console.log(unique);  // [1, 2, 3]
```

### Array.of()

```typescript
const arr = Array.of(1, 2, 3);
console.log(arr);  // [1, 2, 3]
```

---

## Immutable Operations (ES2023+)

```typescript
const arr = [3, 1, 2];

// toSorted() - new sorted array
const sorted = arr.toSorted((a, b) => a - b);

// toReversed() - new reversed array
const reversed = arr.toReversed();

// toSpliced() - new spliced array
const spliced = arr.toSpliced(1, 1, 'x');

// with() - new array with element changed
const changed = arr.with(0, 99);  // [99, 1, 2]
```

---

## Quick Reference

| Method | Mutates | Description |
|--------|---------|-------------|
| `push()` | Yes | Add to end |
| `pop()` | Yes | Remove from end |
| `unshift()` | Yes | Add to start |
| `shift()` | Yes | Remove from start |
| `splice()` | Yes | Add/remove at index |
| `sort()` | Yes | Sort in place |
| `reverse()` | Yes | Reverse in place |
| `fill()` | Yes | Fill with value |
| `map()` | No | Transform elements |
| `filter()` | No | Filter elements |
| `reduce()` | No | Reduce to value |
| `slice()` | No | Extract portion |
| `concat()` | No | Combine arrays |
| `find()` | No | Find first match |
| `indexOf()` | No | Find index |
| `includes()` | No | Check existence |
| `every()` | No | All match? |
| `some()` | No | Any match? |

---

[<- Previous: Strings](./06-strings.md) | [Next: Collections (Map & Set) ->](./08-collections.md)
