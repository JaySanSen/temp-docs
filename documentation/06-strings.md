# 6. Strings in TypeScript

[<- Previous: Functions](./05-functions.md) | [Next: Arrays ->](./07-arrays.md)

**Quick Reference:** [Strings Cheatsheet](../cheatsheets/strings-cheatsheet.md)

---

## Overview

Strings in TypeScript are sequences of characters. There's no separate `char` type - single characters are just strings of length 1.

**Key things to know:**
- Strings are **immutable** - methods return new strings, never modify the original
- Use template literals (backticks) for interpolation and multi-line strings
- String indices are 0-based
- The `length` property gives character count

---

## String Creation

Three ways to create strings. Template literals (backticks) are the most powerful, allowing embedded expressions and multi-line content:

```typescript
// Single quotes
const single: string = 'Hello';

// Double quotes
const double: string = "World";

// Template literals (backticks)
const template: string = `Hello, World!`;

// String constructor (rarely used)
const fromConstructor: String = new String("Hello");
```

---

## Template Literals

Template literals (backticks) are the modern way to work with strings. They support **interpolation** (embedding expressions with `${}`) and preserve line breaks for multi-line strings:

```typescript
const name = "Sanjay";
const age = 25;

// String interpolation
const greeting = `Hello, ${name}! You are ${age} years old.`;

// Expressions in templates
const math = `2 + 3 = ${2 + 3}`;

// Multi-line strings
const multiLine = `
    Line 1
    Line 2
    Line 3
`;
```

---

## String Properties

```typescript
const str = "Hello, World!";

// length - number of characters
console.log(str.length);  // 13
```

---

## Accessing Characters

You can access individual characters by index. The `at()` method (ES2022+) supports negative indices to count from the end, which is handy for getting the last character:

```typescript
const str = "Hello";

// Using bracket notation
console.log(str[0]);      // "H"
console.log(str[4]);      // "o"

// Using charAt()
console.log(str.charAt(0));   // "H"
console.log(str.charAt(4));   // "o"

// Using charCodeAt() - gets ASCII/Unicode code
console.log(str.charCodeAt(0));  // 72 (H)
console.log(str.charCodeAt(4));  // 111 (o)

// at() - supports negative indices
console.log(str.at(0));   // "H"
console.log(str.at(-1));  // "o" (last character)
```

---

## Case Conversion

Convert strings to uppercase or lowercase. These are commonly used for case-insensitive comparisons (convert both strings to lowercase before comparing):

```typescript
const str = "Hello, World!";

console.log(str.toUpperCase());  // "HELLO, WORLD!"
console.log(str.toLowerCase());  // "hello, world!"
```

---

## Searching in Strings

Multiple ways to find substrings. Use `includes()` for simple existence checks, `indexOf()` when you need the position, and `startsWith()`/`endsWith()` for prefix/suffix checks:

```typescript
const str = "Hello, World!";

// indexOf - first occurrence (returns -1 if not found)
console.log(str.indexOf("o"));      // 4
console.log(str.indexOf("World"));  // 7
console.log(str.indexOf("xyz"));    // -1

// lastIndexOf - last occurrence
console.log(str.lastIndexOf("o"));  // 8

// includes - returns boolean
console.log(str.includes("World"));  // true
console.log(str.includes("xyz"));    // false

// startsWith / endsWith
console.log(str.startsWith("Hello"));  // true
console.log(str.endsWith("!"));        // true

// search - returns index (supports regex)
console.log(str.search(/World/));  // 7
```

---

## Extracting Substrings

Use `slice()` to extract parts of a string. It supports negative indices (count from end). `substring()` is similar but doesn't support negative indices. Avoid `substr()` - it's deprecated:

```typescript
const str = "Hello, World!";

// slice(start, end) - end is exclusive
console.log(str.slice(0, 5));    // "Hello"
console.log(str.slice(7));       // "World!"
console.log(str.slice(-6));      // "World!"
console.log(str.slice(-6, -1));  // "World"

// substring(start, end) - similar but no negative indices
console.log(str.substring(0, 5));  // "Hello"
console.log(str.substring(7));     // "World!"

// substr(start, length) - DEPRECATED, avoid
console.log(str.substr(7, 5));     // "World"
```

---

## Modifying Strings

**Remember: Strings are immutable!** These methods return NEW strings - they never modify the original. Always capture the return value:

```typescript
const str = "Hello, World!";

// replace - first occurrence
console.log(str.replace("World", "TypeScript"));  // "Hello, TypeScript!"

// replaceAll - all occurrences
const text = "cat cat cat";
console.log(text.replaceAll("cat", "dog"));  // "dog dog dog"

// With regex
console.log(str.replace(/o/g, "0"));  // "Hell0, W0rld!"

// trim - remove whitespace from both ends
const padded = "   Hello   ";
console.log(padded.trim());       // "Hello"
console.log(padded.trimStart());  // "Hello   "
console.log(padded.trimEnd());    // "   Hello"

// padStart / padEnd - pad to length
console.log("5".padStart(3, "0"));   // "005"
console.log("5".padEnd(3, "0"));     // "500"
console.log("Hi".padStart(5, "*"));  // "***Hi"
```

---

## Splitting and Joining

Convert between strings and arrays. `split()` breaks a string into an array by a delimiter. `join()` does the opposite - combines array elements into a string:

```typescript
// split - string to array
const csv = "apple,banana,cherry";
const fruits = csv.split(",");  // ["apple", "banana", "cherry"]

// Split into characters
const chars = "Hello".split("");  // ["H", "e", "l", "l", "o"]

// Split with limit
const limited = csv.split(",", 2);  // ["apple", "banana"]

// join - array to string
const words = ["Hello", "World"];
console.log(words.join(" "));   // "Hello World"
console.log(words.join("-"));   // "Hello-World"
console.log(words.join(""));    // "HelloWorld"
```

---

## Repeating Strings

```typescript
console.log("Ha".repeat(3));     // "HaHaHa"
console.log("-".repeat(10));     // "----------"
console.log("abc".repeat(0));    // ""
```

---

## String Concatenation

```typescript
const a = "Hello";
const b = "World";

// Using + operator
const result1 = a + ", " + b + "!";  // "Hello, World!"

// Using concat()
const result2 = a.concat(", ", b, "!");  // "Hello, World!"

// Using template literals (preferred)
const result3 = `${a}, ${b}!`;  // "Hello, World!"
```

---

## Character Checking Functions

```typescript
// Check if character is a letter
function isLetter(char: string): boolean {
    return char.length === 1 && char.toLowerCase() !== char.toUpperCase();
}

// Check if character is a digit
function isDigit(char: string): boolean {
    return char >= '0' && char <= '9';
}

// Check if character is alphanumeric
function isAlphanumeric(char: string): boolean {
    return isLetter(char) || isDigit(char);
}

// Check if character is whitespace
function isWhitespace(char: string): boolean {
    return /\s/.test(char);
}

// Examples
console.log(isLetter("A"));       // true
console.log(isDigit("5"));        // true
console.log(isAlphanumeric("_")); // false
console.log(isWhitespace(" "));   // true
```

---

## String Comparison

```typescript
const a = "apple";
const b = "banana";

// Direct comparison
console.log(a < b);   // true (lexicographic)
console.log(a === b); // false

// localeCompare - proper sorting
console.log(a.localeCompare(b));  // -1 (a comes before b)
console.log(b.localeCompare(a));  // 1  (b comes after a)
console.log(a.localeCompare(a));  // 0  (equal)

// Case-insensitive comparison
const s1 = "Hello";
const s2 = "hello";
console.log(s1.toLowerCase() === s2.toLowerCase());  // true
```

---

## Regular Expressions with Strings

```typescript
const str = "Hello, World!";

// match - find matches
const matches = str.match(/o/g);  // ["o", "o"]

// matchAll - iterator of all matches
const allMatches = [...str.matchAll(/o/g)];

// test - check if pattern exists (on regex)
console.log(/World/.test(str));  // true

// replace with regex
console.log(str.replace(/[aeiou]/gi, "*"));  // "H*ll*, W*rld!"
```

---

## Converting to/from Strings

```typescript
// Number to String
const num = 42;
console.log(String(num));      // "42"
console.log(num.toString());   // "42"
console.log(num.toFixed(2));   // "42.00"
console.log(`${num}`);         // "42"

// String to Number
const str = "42";
console.log(Number(str));      // 42
console.log(parseInt(str));    // 42
console.log(parseFloat("3.14")); // 3.14
console.log(+str);             // 42
```

---

## Quick Reference

| Method | Purpose | Example |
|--------|---------|---------|
| `length` | Get length | `"Hi".length` -> 2 |
| `charAt(i)` | Get character | `"Hi".charAt(0)` -> "H" |
| `at(i)` | Get char (neg OK) | `"Hi".at(-1)` -> "i" |
| `toUpperCase()` | Uppercase | `"hi".toUpperCase()` -> "HI" |
| `toLowerCase()` | Lowercase | `"HI".toLowerCase()` -> "hi" |
| `indexOf(s)` | Find first | `"hello".indexOf("l")` -> 2 |
| `includes(s)` | Contains? | `"hello".includes("ell")` -> true |
| `startsWith(s)` | Starts with? | `"hello".startsWith("he")` -> true |
| `slice(a,b)` | Extract | `"hello".slice(1,4)` -> "ell" |
| `split(s)` | To array | `"a,b".split(",")` -> ["a","b"] |
| `replace(a,b)` | Replace | `"cat".replace("c","b")` -> "bat" |
| `trim()` | Remove space | `" hi ".trim()` -> "hi" |
| `repeat(n)` | Repeat | `"ab".repeat(2)` -> "abab" |
| `padStart(n,s)` | Pad left | `"5".padStart(3,"0")` -> "005" |

---

[<- Previous: Functions](./05-functions.md) | [Next: Arrays ->](./07-arrays.md)
