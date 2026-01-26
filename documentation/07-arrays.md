# 7. Arrays in TypeScript

[<- Previous: Strings](./06-strings.md) | [Next: Multidimensional Arrays ->](./07b-multidimensional-arrays.md)

**Quick Reference:** [Arrays Cheatsheet](../cheatsheets/arrays-cheatsheet.md)

---

## What Is an Array?

An array is an ordered collection of items stored under a single variable name. Each item has a position (called an index) that you use to access it.

**In Plain Words:**
Think of an array like a row of numbered boxes. Each box can hold one item, and you find items by their box number. The first box is always number 0 (not 1!).

**Visual Representation:**

```
    Array: ["apple", "banana", "cherry"]
    
    Index:     0          1          2
           ┌────────┐  ┌────────┐  ┌────────┐
           │ apple  │  │ banana │  │ cherry │
           └────────┘  └────────┘  └────────┘
              ↑                           ↑
         First item                  Last item
         (index 0)                   (index 2)
    
    Length: 3 items
```

**Mutating vs Non-Mutating Methods:**

```
    Mutating Methods (change the original array):
    ┌───────────┐         ┌─────────────┐
    │ [1, 2, 3] │  push(4)  │ [1, 2, 3, 4] │  Original changed!
    └───────────┘   ───▶   └─────────────┘
    
    Non-Mutating Methods (return new array):
    ┌───────────┐         ┌─────────────┐
    │ [1, 2, 3] │  map()    │ [2, 4, 6]   │  NEW array returned
    └───────────┘   ───▶   └─────────────┘
         │                        
    [1, 2, 3] still unchanged!
```

**Key concepts:**
- Arrays are **mutable** - methods like `push()`, `pop()` modify the original array
- Some methods return **new arrays** - `map()`, `filter()`, `slice()` don't modify the original
- Indices are **0-based** - first element is at index 0
- Use `number[]` or `Array<number>` syntax for typing (they're equivalent)

---

## Creating Arrays

Several ways to create typed arrays. Type inference works well when you initialize with values:

**General Syntax:**

```typescript
// Two equivalent ways to type an array
let arr1: type[] = [...];
let arr2: Array<type> = [...];
```

**Examples:**

```typescript
// Type annotation
let numbers: number[] = [1, 2, 3, 4, 5];
console.log(numbers);  // Output: [1, 2, 3, 4, 5]

let names: string[] = ["user1", "user2", "user3"];
console.log(names);  // Output: ["user1", "user2", "user3"]

// Generic syntax (equivalent to above)
let scores: Array<number> = [90, 85, 88];
console.log(scores);  // Output: [90, 85, 88]

// Empty array with type (must specify type for empty arrays)
let items: string[] = [];
console.log(items);  // Output: []

// Type inference (TypeScript figures out the type)
let inferred = [1, 2, 3];  // TypeScript infers: number[]
console.log(inferred);  // Output: [1, 2, 3]

// Mixed types with union
let mixed: (string | number)[] = [1, "two", 3];
console.log(mixed);  // Output: [1, "two", 3]

// Array of objects
let users: { name: string; age: number }[] = [
    { name: "user1", age: 25 },
    { name: "user2", age: 30 }
];
console.log(users);  // Output: [{ name: "user1", age: 25 }, { name: "user2", age: 30 }]
```

**Syntax Comparison:**

| Syntax | Example | When to Use |
|--------|---------|-------------|
| `type[]` | `number[]` | Most common, shorter |
| `Array<type>` | `Array<number>` | When type is complex |
| `(type1 \| type2)[]` | `(string \| number)[]` | Mixed type arrays |

---

## Array Properties

```typescript
const arr = [1, 2, 3, 4, 5];

// length - number of elements
console.log(arr.length);  // Output: 5

// Modify length to truncate array
arr.length = 3;
console.log(arr);  // Output: [1, 2, 3]

// Extending length fills with undefined
arr.length = 5;
console.log(arr);  // Output: [1, 2, 3, undefined, undefined]
```

---

## Accessing Elements

Access by index (0-based). The `at()` method (ES2022+) supports negative indices, which is much cleaner than `arr[arr.length - 1]` for getting the last element:

**Visual: Array Indexing:**

```
    Array: ["apple", "banana", "cherry"]
    
    Positive:   0         1          2
    Negative:  -3        -2         -1
              ┌────────┬─────────┬────────┐
              │ apple  │ banana  │ cherry │
              └────────┴─────────┴────────┘
    
    arr[0]    = "apple"      arr.at(-1)  = "cherry"
    arr[2]    = "cherry"     arr.at(-2)  = "banana"
```

**Examples:**

```typescript
const fruits = ["apple", "banana", "cherry"];

// By index (0-based)
console.log(fruits[0]);   // Output: apple
console.log(fruits[2]);   // Output: cherry

// at() - supports negative indices (ES2022+)
console.log(fruits.at(0));   // Output: apple
console.log(fruits.at(-1));  // Output: cherry (last element)
console.log(fruits.at(-2));  // Output: banana (second to last)

// Out of bounds returns undefined (no error!)
console.log(fruits[10]);  // Output: undefined
console.log(fruits.at(10));  // Output: undefined
```

---

## Adding Elements

These methods **mutate** the original array. They return the new length, not the array itself:

**Visual: push() and unshift():**

```
    push() - Add to END (fast)
    [1, 2, 3].push(4)
    
    Before: ┌───┬───┬───┐
            │ 1 │ 2 │ 3 │
            └───┴───┴───┘
                           ◀── 4 added here
    After:  ┌───┬───┬───┬───┐
            │ 1 │ 2 │ 3 │ 4 │
            └───┴───┴───┴───┘
    
    unshift() - Add to START (slower - all elements shift)
    [2, 3, 4].unshift(1)
    
    Before:     ┌───┬───┬───┐
                │ 2 │ 3 │ 4 │
                └───┴───┴───┘
        1 added here ▶
    After:  ┌───┬───┬───┬───┐
            │ 1 │ 2 │ 3 │ 4 │
            └───┴───┴───┴───┘
```

### push() - Add to End

Most common way to add elements. O(1) time complexity - very fast:

```typescript
const arr = [1, 2, 3];

arr.push(4);
console.log(arr);  // Output: [1, 2, 3, 4]

arr.push(5, 6);  // Can add multiple items
console.log(arr);  // Output: [1, 2, 3, 4, 5, 6]

// Returns new length (not the array!)
const len = arr.push(7);
console.log(len);  // Output: 7
console.log(arr);  // Output: [1, 2, 3, 4, 5, 6, 7]
```

### unshift() - Add to Beginning

Adds to the start. O(n) time complexity - slower than push because all elements must shift:

```typescript
const arr = [2, 3, 4];

arr.unshift(1);
console.log(arr);  // Output: [1, 2, 3, 4]

arr.unshift(-1, 0);  // Can add multiple items
console.log(arr);  // Output: [-1, 0, 1, 2, 3, 4]

// Returns new length
const len = arr.unshift(-2);
console.log(len);  // Output: 7
console.log(arr);  // Output: [-2, -1, 0, 1, 2, 3, 4]
```

---

## Removing Elements

These methods also **mutate** the original array and return the removed element(s):

**Visual: pop() and shift():**

```
    pop() - Remove from END (fast)
    
    Before: ┌───┬───┬───┐
            │ 1 │ 2 │ 3 │  ──▶ Returns 3
            └───┴───┴───┘
    After:  ┌───┬───┐
            │ 1 │ 2 │
            └───┴───┘
    
    shift() - Remove from START (slower - all elements shift)
    
    Before: ┌───┬───┬───┐
            │ 1 │ 2 │ 3 │  ──▶ Returns 1
            └───┴───┴───┘
    After:      ┌───┬───┐
                │ 2 │ 3 │
                └───┴───┘
```

### pop() - Remove from End

Removes and returns the last element. O(1) - fast. Returns `undefined` if array is empty:

```typescript
const arr = [1, 2, 3];

const last = arr.pop();
console.log(last);  // Output: 3
console.log(arr);   // Output: [1, 2]

// Empty array returns undefined
const empty: number[] = [];
console.log(empty.pop());  // Output: undefined
```

### shift() - Remove from Beginning

Removes and returns the first element. O(n) - slower because all elements shift:

```typescript
const arr = [1, 2, 3];

const first = arr.shift();
console.log(first);  // Output: 1
console.log(arr);    // Output: [2, 3]
```

### splice() - Remove/Insert at Index

The Swiss Army knife of array modification. Can remove, insert, or replace elements at any position. Syntax: `splice(start, deleteCount, ...itemsToInsert)`:

**Visual: How splice() Works:**

```
    splice(start, deleteCount, ...items)
           │        │           │
           │        │           └── Items to insert (optional)
           │        └── How many to delete
           └── Starting index
    
    Example: arr.splice(1, 2, 'x', 'y')
    
    Before: [a, b, c, d, e]
                └───┘
               Remove 2 items starting at index 1
    
    After:  [a, x, y, d, e]
                └───┘
               Insert 'x' and 'y' at index 1
```

```typescript
const arr = [1, 2, 3, 4, 5];

// Remove 2 elements starting at index 1
const removed = arr.splice(1, 2);
console.log(removed);  // Output: [2, 3] (the removed elements)
console.log(arr);      // Output: [1, 4, 5]

// Insert at index 1 (delete 0 elements)
arr.splice(1, 0, 'a', 'b');
console.log(arr);  // Output: [1, 'a', 'b', 4, 5]

// Replace - remove 1 and insert 1
arr.splice(2, 1, 'x');
console.log(arr);  // Output: [1, 'a', 'x', 4, 5]
```

---

## Finding Elements

Methods to search for elements. These don't modify the array. Use `includes()` for simple existence checks, `find()` when you need the element itself, and `findIndex()` when you need the position:

**Method Comparison:**

| Method | Returns | Use When |
|--------|---------|----------|
| `includes(x)` | true/false | Just check if value exists |
| `indexOf(x)` | Index or -1 | Need position of primitive value |
| `find(fn)` | Element or undefined | Find object by property |
| `findIndex(fn)` | Index or -1 | Need position, using condition |

### indexOf() / lastIndexOf()

Find the index of a value using strict equality (`===`). Returns `-1` if not found. Good for primitives, not for objects:

```typescript
const arr = [1, 2, 3, 2, 1];

console.log(arr.indexOf(2));      // Output: 1 (first occurrence)
console.log(arr.lastIndexOf(2));  // Output: 3 (last occurrence)
console.log(arr.indexOf(10));     // Output: -1 (not found)

// Check if element exists
if (arr.indexOf(3) !== -1) {
    console.log("Found!");  // Output: Found!
}
```

### includes()

Simple boolean check - does the array contain this value? Cleaner than `indexOf(x) !== -1`:

```typescript
const arr = [1, 2, 3];

console.log(arr.includes(2));   // Output: true
console.log(arr.includes(10));  // Output: false

// Commonly used in conditionals
if (arr.includes(2)) {
    console.log("Array contains 2");  // Output: Array contains 2
}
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
console.log(user);  // Output: { id: 2, name: "user2" }

const notFound = users.find(u => u.id === 10);
console.log(notFound);  // Output: undefined

// With nullish check
const result = users.find(u => u.id === 2);
if (result) {
    console.log(result.name);  // Output: user2
}
```

### findIndex() - Find Index of First Match

Like `find()`, but returns the index instead of the element. Returns `-1` if not found:

```typescript
const arr = [10, 20, 30, 40];

const index = arr.findIndex(n => n > 25);
console.log(index);  // Output: 2 (value 30 is at index 2)

const notFound = arr.findIndex(n => n > 100);
console.log(notFound);  // Output: -1
```

### findLast() / findLastIndex()

ES2023 additions - same as `find()` and `findIndex()` but search from the end. Useful when you expect the match near the end:

```typescript
const arr = [1, 2, 3, 4, 5];

const last = arr.findLast(n => n % 2 === 0);
console.log(last);  // Output: 4 (last even number)

const lastIndex = arr.findLastIndex(n => n % 2 === 0);
console.log(lastIndex);  // Output: 3 (index of 4)
```

---

## Transforming Arrays

These are the core functional programming methods. They don't mutate the original array - they return new arrays. Master these three: `map`, `filter`, `reduce`:

**Visual: The Big Three:**

```
    map() - Transform each element (same length)
    [1, 2, 3]  ──▶  n => n * 2  ──▶  [2, 4, 6]
     3 items                        3 items
    
    filter() - Keep matching elements (may be shorter)
    [1, 2, 3, 4]  ──▶  n => n > 2  ──▶  [3, 4]
       4 items                         2 items
    
    reduce() - Accumulate to single value
    [1, 2, 3, 4]  ──▶  (sum, n) => sum + n  ──▶  10
       4 items                                  1 value
```

### map() - Transform Each Element

Creates a new array by applying a function to every element. The new array has the same length. Use when you want to transform data:

```typescript
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(n => n * 2);
console.log(doubled);   // Output: [2, 4, 6, 8, 10]
console.log(numbers);   // Output: [1, 2, 3, 4, 5] (original unchanged!)

const strings = numbers.map(n => `Number: ${n}`);
console.log(strings);  // Output: ["Number: 1", "Number: 2", "Number: 3", "Number: 4", "Number: 5"]

// Transform objects
const users = [{ name: "Alice" }, { name: "Bob" }];
const names = users.map(u => u.name);
console.log(names);  // Output: ["Alice", "Bob"]
```

### filter() - Keep Matching Elements

Creates a new array with only elements that pass the test. The new array may be shorter. Use when you want to select a subset:

```typescript
const numbers = [1, 2, 3, 4, 5, 6];

const evens = numbers.filter(n => n % 2 === 0);
console.log(evens);  // Output: [2, 4, 6]

const bigNums = numbers.filter(n => n > 3);
console.log(bigNums);  // Output: [4, 5, 6]

// Filter objects
const users = [
    { name: "Alice", age: 25 },
    { name: "Bob", age: 17 },
    { name: "Charlie", age: 30 }
];
const adults = users.filter(u => u.age >= 18);
console.log(adults);  // Output: [{ name: "Alice", age: 25 }, { name: "Charlie", age: 30 }]
```

### reduce() - Accumulate to Single Value

The most powerful (and complex) array method. Reduces an array to a single value by repeatedly applying a function. The second argument is the initial value of the accumulator:

**Visual: How reduce() Works:**

```
    [1, 2, 3, 4].reduce((acc, n) => acc + n, 0)
    
    Initial:  acc = 0
    Step 1:   acc = 0 + 1 = 1
    Step 2:   acc = 1 + 2 = 3
    Step 3:   acc = 3 + 3 = 6
    Step 4:   acc = 6 + 4 = 10
    Result:   10
```

```typescript
const numbers = [1, 2, 3, 4, 5];

// Sum all numbers
const sum = numbers.reduce((acc, n) => acc + n, 0);
console.log(sum);  // Output: 15

// Product of all numbers
const product = numbers.reduce((acc, n) => acc * n, 1);
console.log(product);  // Output: 120

// Find maximum
const max = numbers.reduce((acc, n) => n > acc ? n : acc, numbers[0]);
console.log(max);  // Output: 5

// Build object from array
const users = ["user1", "user2", "user3"];
const userObj = users.reduce((acc, name, i) => {
    acc[i + 1] = name;
    return acc;
}, {} as Record<number, string>);
console.log(userObj);  // Output: { 1: "user1", 2: "user2", 3: "user3" }
```

### reduceRight() - Reduce from Right

Same as `reduce()` but processes elements from right to left. Useful when order matters (like building a string in reverse):

```typescript
const arr = ["a", "b", "c"];

const result = arr.reduceRight((acc, val) => acc + val, "");
console.log(result);  // Output: cba

const resultLeft = arr.reduce((acc, val) => acc + val, "");
console.log(resultLeft);  // Output: abc (compare with reduce)
```

---

## Checking Conditions

Test whether elements satisfy a condition. These return booleans and short-circuit (stop early when the answer is known):

**Visual: every() vs some():**

```
    every() - Do ALL elements pass?
    [2, 4, 6, 8]  ──▶  n => n % 2 === 0  ──▶  true  (all are even)
    [2, 4, 5, 8]  ──▶  n => n % 2 === 0  ──▶  false (5 is odd, stops here)
    
    some() - Does ANY element pass?
    [1, 3, 5, 6]  ──▶  n => n % 2 === 0  ──▶  true  (6 is even, stops here)
    [1, 3, 5, 7]  ──▶  n => n % 2 === 0  ──▶  false (none are even)
```

### every() - All Match?

Returns `true` only if ALL elements pass the test. Returns `false` immediately when any element fails:

```typescript
const numbers = [2, 4, 6, 8];

const allEven = numbers.every(n => n % 2 === 0);
console.log(allEven);  // Output: true

const allBig = numbers.every(n => n > 5);
console.log(allBig);  // Output: false (2 and 4 fail)

// Empty array returns true (vacuous truth)
console.log([].every(n => n > 0));  // Output: true
```

### some() - Any Match?

Returns `true` if AT LEAST ONE element passes the test. Returns `true` immediately when any element passes:

```typescript
const numbers = [1, 3, 5, 6, 7];

const hasEven = numbers.some(n => n % 2 === 0);
console.log(hasEven);  // Output: true (6 is even)

const hasBig = numbers.some(n => n > 10);
console.log(hasBig);  // Output: false (none > 10)

// Empty array returns false
console.log([].some(n => n > 0));  // Output: false
```

---

## Sorting and Reversing

**Warning**: `sort()` and `reverse()` mutate the original array! Use `toSorted()` and `toReversed()` (ES2023) if you need immutability.

### sort() - Sort In-Place

**Important**: Default sort converts elements to strings and sorts alphabetically. For numbers, you MUST provide a compare function. Return negative (a before b), zero (equal), or positive (b before a):

**Visual: The Compare Function:**

```
    sort((a, b) => a - b)   // Ascending
    
    If a - b < 0:  a comes BEFORE b
    If a - b = 0:  order unchanged
    If a - b > 0:  a comes AFTER b
    
    Example: sort [3, 1, 2]
    Compare 3, 1:  3 - 1 = 2 (positive) → 1 before 3
    Compare 3, 2:  3 - 2 = 1 (positive) → 2 before 3
    Compare 1, 2:  1 - 2 = -1 (negative) → 1 before 2
    Result: [1, 2, 3]
```

```typescript
// WRONG: Default sort treats numbers as strings!
const wrong = [10, 5, 8, 1, 7];
wrong.sort();
console.log(wrong);  // Output: [1, 10, 5, 7, 8] ("10" < "5" alphabetically!)

// CORRECT: Use compare function for numbers
const nums = [10, 5, 8, 1, 7];
nums.sort((a, b) => a - b);
console.log(nums);  // Output: [1, 5, 7, 8, 10] (ascending)

nums.sort((a, b) => b - a);
console.log(nums);  // Output: [10, 8, 7, 5, 1] (descending)

// Strings (default is alphabetical)
const words = ["banana", "apple", "cherry"];
words.sort();
console.log(words);  // Output: ["apple", "banana", "cherry"]

// Sort objects by property
const users = [
    { name: "user3", age: 30 },
    { name: "user1", age: 25 },
    { name: "user2", age: 35 }
];
users.sort((a, b) => a.age - b.age);
console.log(users);
// Output: [{ name: "user1", age: 25 }, { name: "user3", age: 30 }, { name: "user2", age: 35 }]
```

### toSorted() - Return New Sorted Array

ES2023 addition - returns a new sorted array without mutating the original. Prefer this when you need immutability:

```typescript
const nums = [3, 1, 2];

const sorted = nums.toSorted((a, b) => a - b);
console.log(sorted);  // Output: [1, 2, 3]
console.log(nums);    // Output: [3, 1, 2] (original unchanged!)
```

### reverse() - Reverse In-Place

```typescript
const arr = [1, 2, 3];

arr.reverse();
console.log(arr);  // Output: [3, 2, 1]
```

### toReversed() - Return New Reversed Array

```typescript
const arr = [1, 2, 3];

const reversed = arr.toReversed();
console.log(reversed);  // Output: [3, 2, 1]
console.log(arr);       // Output: [1, 2, 3] (original unchanged!)
```

---

## Combining and Slicing

### concat() - Combine Arrays

```typescript
const a = [1, 2];
const b = [3, 4];
const c = [5, 6];

const combined = a.concat(b, c);
console.log(combined);  // Output: [1, 2, 3, 4, 5, 6]
console.log(a);         // Output: [1, 2] (original unchanged)

// Spread operator alternative (more common nowadays)
const combined2 = [...a, ...b, ...c];
console.log(combined2);  // Output: [1, 2, 3, 4, 5, 6]
```

### slice() - Extract Portion

**Visual: How slice() Works:**

```
    arr = [1, 2, 3, 4, 5]
    Index: 0  1  2  3  4
    
    slice(1, 3)  → [2, 3]     (index 1 to 2, end is exclusive)
    slice(2)     → [3, 4, 5]  (index 2 to end)
    slice(-2)    → [4, 5]     (last 2 elements)
    slice(1, -1) → [2, 3, 4]  (index 1 to second-to-last)
```

```typescript
const arr = [1, 2, 3, 4, 5];

console.log(arr.slice(1, 3));   // Output: [2, 3] (indices 1-2)
console.log(arr.slice(2));      // Output: [3, 4, 5] (from index 2)
console.log(arr.slice(-2));     // Output: [4, 5] (last 2)
console.log(arr.slice(1, -1));  // Output: [2, 3, 4]
console.log(arr);               // Output: [1, 2, 3, 4, 5] (original unchanged)
```

### flat() - Flatten Nested Arrays

```typescript
const nested = [1, [2, 3], [4, [5, 6]]];

console.log(nested.flat());     // Output: [1, 2, 3, 4, [5, 6]] (1 level deep)
console.log(nested.flat(2));    // Output: [1, 2, 3, 4, 5, 6] (2 levels deep)
console.log(nested.flat(Infinity));  // Output: [1, 2, 3, 4, 5, 6] (all levels)
```

### flatMap() - Map then Flatten

```typescript
const sentences = ["Hello World", "How are you"];

const words = sentences.flatMap(s => s.split(" "));
console.log(words);  // Output: ["Hello", "World", "How", "are", "you"]

// Equivalent to: sentences.map(s => s.split(" ")).flat()
```

---

## Iterating

### forEach()

```typescript
const fruits = ["apple", "banana", "cherry"];

fruits.forEach((fruit, index) => {
    console.log(`${index}: ${fruit}`);
});
// Output:
// 0: apple
// 1: banana
// 2: cherry

// Note: forEach doesn't return anything (returns undefined)
// Use map() if you need to transform and get a new array
```

### for...of Loop

```typescript
const fruits = ["apple", "banana", "cherry"];

for (const fruit of fruits) {
    console.log(fruit);
}
// Output:
// apple
// banana
// cherry

// Use for...of when you need break/continue
for (const fruit of fruits) {
    if (fruit === "banana") break;
    console.log(fruit);
}
// Output: apple
```

### entries(), keys(), values()

```typescript
const arr = ["a", "b", "c"];

// entries() - [index, value] pairs
for (const [index, value] of arr.entries()) {
    console.log(index, value);
}
// Output:
// 0 a
// 1 b
// 2 c

// keys() - indices only
for (const index of arr.keys()) {
    console.log(index);
}
// Output: 0, 1, 2

// values() - values only
for (const value of arr.values()) {
    console.log(value);
}
// Output: a, b, c
```

---

## Joining and String Conversion

### join()

```typescript
const arr = ["Hello", "World"];

console.log(arr.join(" "));   // Output: Hello World
console.log(arr.join("-"));   // Output: Hello-World
console.log(arr.join(""));    // Output: HelloWorld
console.log(arr.join());      // Output: Hello,World (default is comma)

// Practical use: building paths
const pathParts = ["home", "user", "documents"];
console.log(pathParts.join("/"));  // Output: home/user/documents
```

### toString()

```typescript
const arr = [1, 2, 3];

console.log(arr.toString());  // Output: 1,2,3

// Nested arrays are flattened
const nested = [1, [2, 3], 4];
console.log(nested.toString());  // Output: 1,2,3,4
```

---

## Copying Arrays

**Visual: Shallow Copy vs Reference:**

```
    Reference (NOT a copy):
    const ref = original;     // Both point to SAME array
    ref.push(4);              // original is also modified!
    
    Shallow Copy (what you usually want):
    const copy = [...original]; // NEW array with same values
    copy.push(4);               // original is NOT modified
```

**Examples:**

```typescript
const original = [1, 2, 3];

// Spread operator (most common - shallow copy)
const copy1 = [...original];
copy1.push(4);
console.log(original);  // Output: [1, 2, 3] (unchanged!)
console.log(copy1);     // Output: [1, 2, 3, 4]

// slice() (shallow copy)
const copy2 = original.slice();
console.log(copy2);  // Output: [1, 2, 3]

// Array.from() (shallow copy)
const copy3 = Array.from(original);
console.log(copy3);  // Output: [1, 2, 3]

// WARNING: These are SHALLOW copies!
// Nested objects/arrays are still shared
const nested = [{ a: 1 }, { b: 2 }];
const shallowCopy = [...nested];
shallowCopy[0].a = 999;
console.log(nested[0].a);  // Output: 999 (original affected!)

// For deep copy, use structuredClone() (modern) or JSON.parse(JSON.stringify())
const deepCopy = structuredClone(nested);
```

---

## Filling and Creating

### fill()

```typescript
// Create array of repeated values
const arr = new Array(5).fill(0);
console.log(arr);  // Output: [0, 0, 0, 0, 0]

const bools = new Array(3).fill(true);
console.log(bools);  // Output: [true, true, true]

// Fill specific range: fill(value, start, end)
const arr2 = [1, 2, 3, 4, 5];
arr2.fill(9, 1, 3);  // Fill indices 1-2 with 9
console.log(arr2);   // Output: [1, 9, 9, 4, 5]

// WARNING: fill() with objects shares the SAME reference!
const bad = new Array(3).fill([]);
bad[0].push(1);
console.log(bad);  // Output: [[1], [1], [1]] (all same array!)
```

### Array.from()

```typescript
// From string
const chars = Array.from("hello");
console.log(chars);  // Output: ["h", "e", "l", "l", "o"]

// With map function (second argument)
const squares = Array.from({ length: 5 }, (_, i) => i * i);
console.log(squares);  // Output: [0, 1, 4, 9, 16]

// Create range of numbers
const range = Array.from({ length: 5 }, (_, i) => i + 1);
console.log(range);  // Output: [1, 2, 3, 4, 5]

// From Set (removes duplicates)
const unique = Array.from(new Set([1, 2, 2, 3, 3, 3]));
console.log(unique);  // Output: [1, 2, 3]
```

### Array.of()

```typescript
const arr = Array.of(1, 2, 3);
console.log(arr);  // Output: [1, 2, 3]

// Unlike Array(), handles single number correctly
console.log(Array.of(5));  // Output: [5] (array with element 5)
console.log(Array(5));     // Output: [empty x 5] (array with 5 empty slots)
```

---

## Immutable Operations (ES2023+)

These methods return NEW arrays without modifying the original. Use these when you need immutability (common in React and functional programming):

```typescript
const arr = [3, 1, 2];

// toSorted() - new sorted array
const sorted = arr.toSorted((a, b) => a - b);
console.log(sorted);  // Output: [1, 2, 3]
console.log(arr);     // Output: [3, 1, 2] (unchanged)

// toReversed() - new reversed array
const reversed = arr.toReversed();
console.log(reversed);  // Output: [2, 1, 3]
console.log(arr);       // Output: [3, 1, 2] (unchanged)

// toSpliced() - new spliced array
const spliced = arr.toSpliced(1, 1, 'x');
console.log(spliced);  // Output: [3, 'x', 2]
console.log(arr);      // Output: [3, 1, 2] (unchanged)

// with() - new array with element changed at index
const changed = arr.with(0, 99);
console.log(changed);  // Output: [99, 1, 2]
console.log(arr);      // Output: [3, 1, 2] (unchanged)
```

**Mutating vs Immutable Comparison:**

| Mutating | Immutable | Description |
|----------|-----------|-------------|
| `sort()` | `toSorted()` | Sort array |
| `reverse()` | `toReversed()` | Reverse array |
| `splice()` | `toSpliced()` | Insert/remove at index |
| `arr[i] = x` | `with(i, x)` | Change element at index |

---

## Quick Reference

**Adding / Removing (Mutate Original):**

| Method | Description | Returns |
|--------|-------------|------|
| `push(x)` | Add to end | New length |
| `pop()` | Remove from end | Removed element |
| `unshift(x)` | Add to start | New length |
| `shift()` | Remove from start | Removed element |
| `splice(i, n, ...items)` | Insert/remove at index | Removed elements |

**Transforming (Return New Array):**

| Method | Description | Example |
|--------|-------------|------|
| `map(fn)` | Transform each element | `[1,2].map(n => n*2)` -> `[2,4]` |
| `filter(fn)` | Keep matching elements | `[1,2,3].filter(n => n>1)` -> `[2,3]` |
| `reduce(fn, init)` | Accumulate to value | `[1,2,3].reduce((a,n) => a+n, 0)` -> `6` |
| `slice(a, b)` | Extract portion | `[1,2,3].slice(1)` -> `[2,3]` |
| `concat(arr)` | Combine arrays | `[1].concat([2])` -> `[1,2]` |

**Searching:**

| Method | Description | Returns |
|--------|-------------|------|
| `indexOf(x)` | Find index of value | Index or -1 |
| `includes(x)` | Check if exists | true/false |
| `find(fn)` | Find first match | Element or undefined |
| `findIndex(fn)` | Find index of match | Index or -1 |

**Checking:**

| Method | Description | Returns |
|--------|-------------|------|
| `every(fn)` | All match? | true/false |
| `some(fn)` | Any match? | true/false |

**Sorting (Mutate Original):**

| Method | Description |
|--------|-------------|
| `sort(fn)` | Sort in place |
| `reverse()` | Reverse in place |

---

[<- Previous: Strings](./06-strings.md) | [Next: Multidimensional Arrays ->](./07b-multidimensional-arrays.md)
