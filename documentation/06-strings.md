# 6. Strings in TypeScript

[<- Previous: Functions](./05-functions.md) | [Next: Arrays ->](./07-arrays.md)

**Quick Reference:** [Strings Cheatsheet](../cheatsheets/strings-cheatsheet.md)

---

## What Is a String?

A string is a sequence of characters - letters, numbers, symbols, or spaces - stored as text. In programming, we use strings to represent words, sentences, names, messages, and any other textual data.

**In Plain Words:**
Think of a string like a necklace of beads, where each bead is a character. The characters are arranged in order, and you can access any bead by counting from the start (starting at 0, not 1).

**Visual Representation:**

```
String: "Hello"

         Index:    0     1     2     3     4
                 ┌─────┬─────┬─────┬─────┬─────┐
    Characters:  │  H  │  e  │  l  │  l  │  o  │
                 └─────┴─────┴─────┴─────┴─────┘
                   ↑                         ↑
              First char                Last char
              (index 0)                 (index 4)

    Length: 5 characters
```

**Strings Are Immutable:**

```
    Original string: "Hello"
                       ↓
    str.toUpperCase()  →  Returns NEW string: "HELLO"
                       ↓
    Original unchanged: "Hello" (still lowercase!)

    Key insight: String methods never modify the original.
                 They always return a NEW string.
```

**Key things to know:**
- Strings are **immutable** - methods return new strings, never modify the original
- Use template literals (backticks) for interpolation and multi-line strings
- String indices are 0-based (first character is at index 0)
- The `length` property gives character count
- There's no separate `char` type - single characters are just strings of length 1

---

## String Creation

Three ways to create strings. Template literals (backticks) are the most powerful, allowing embedded expressions and multi-line content:

**General Syntax:**

```typescript
// Three string quote styles
const single: string = 'text';      // Single quotes
const double: string = "text";      // Double quotes
const template: string = `text`;    // Template literal (backticks)
```

**Examples:**

```typescript
// Single quotes
const single: string = 'Hello';
console.log(single);  // Output: Hello

// Double quotes
const double: string = "World";
console.log(double);  // Output: World

// Template literals (backticks)
const template: string = `Hello, World!`;
console.log(template);  // Output: Hello, World!

// String constructor (rarely used)
const fromConstructor: String = new String("Hello");
console.log(fromConstructor);  // Output: [String: 'Hello']
```

**Which Quote Style to Use?**

| Style | Use When |
|-------|----------|
| `'single'` | Simple strings, no interpolation needed |
| `"double"` | Simple strings, or when string contains single quotes |
| `` `backticks` `` | Need interpolation `${expr}` or multi-line strings |

---

## Template Literals

Template literals (backticks) are the modern way to work with strings. They support **interpolation** (embedding expressions with `${}`) and preserve line breaks for multi-line strings:

**Visual: How Interpolation Works:**

```
    `Hello, ${name}!`
             ↓
    ┌────────────────────┐
    │ ${...} gets        │
    │ replaced with the  │
    │ value of name      │
    └────────────────────┘
             ↓
    "Hello, Alex!"
```

**Examples:**

```typescript
const name = "Alex";
const age = 25;

// String interpolation
const greeting = `Hello, ${name}! You are ${age} years old.`;
console.log(greeting);  // Output: Hello, Alex! You are 25 years old.

// Expressions in templates (any JavaScript expression works!)
const math = `2 + 3 = ${2 + 3}`;
console.log(math);  // Output: 2 + 3 = 5

const upper = `Name: ${name.toUpperCase()}`;
console.log(upper);  // Output: Name: ALEX

// Multi-line strings (line breaks are preserved)
const multiLine = `
    Line 1
    Line 2
    Line 3
`;
console.log(multiLine);
// Output:
//     Line 1
//     Line 2
//     Line 3
```

---

## String Properties

```typescript
const str = "Hello, World!";

// length - number of characters (includes spaces and punctuation)
console.log(str.length);  // Output: 13

// Empty string has length 0
const empty = "";
console.log(empty.length);  // Output: 0

// Spaces count as characters
const spaced = "a b c";
console.log(spaced.length);  // Output: 5 (3 letters + 2 spaces)
```

---

## Accessing Characters

You can access individual characters by index. The `at()` method (ES2022+) supports negative indices to count from the end, which is handy for getting the last character:

**Visual: String Indexing**

```
    String: "Hello"
    
    Positive indices:  0   1   2   3   4
                      ┌───┬───┬───┬───┬───┐
                      │ H │ e │ l │ l │ o │
                      └───┴───┴───┴───┴───┘
    Negative indices: -5  -4  -3  -2  -1
    
    str[0]   = "H"     str.at(-1) = "o"
    str[4]   = "o"     str.at(-2) = "l"
```

**Examples:**

```typescript
const str = "Hello";

// Using bracket notation
console.log(str[0]);      // Output: H
console.log(str[4]);      // Output: o

// Using charAt()
console.log(str.charAt(0));   // Output: H
console.log(str.charAt(4));   // Output: o

// Using charCodeAt() - gets ASCII/Unicode code
console.log(str.charCodeAt(0));  // Output: 72 (ASCII code for 'H')
console.log(str.charCodeAt(4));  // Output: 111 (ASCII code for 'o')

// at() - supports negative indices (ES2022+)
console.log(str.at(0));   // Output: H
console.log(str.at(-1));  // Output: o (last character)
console.log(str.at(-2));  // Output: l (second to last)

// Out of bounds returns undefined
console.log(str[10]);     // Output: undefined
console.log(str.at(10));  // Output: undefined
```

---

## Case Conversion

Convert strings to uppercase or lowercase. These are commonly used for case-insensitive comparisons (convert both strings to lowercase before comparing):

```typescript
const str = "Hello, World!";

console.log(str.toUpperCase());  // Output: HELLO, WORLD!
console.log(str.toLowerCase());  // Output: hello, world!

// Case-insensitive comparison example
const input = "HELLO";
const expected = "hello";
console.log(input.toLowerCase() === expected.toLowerCase());  // Output: true
```

---

## Searching in Strings

Multiple ways to find substrings. Use `includes()` for simple existence checks, `indexOf()` when you need the position, and `startsWith()`/`endsWith()` for prefix/suffix checks:

**Method Comparison:**

| Method | Returns | Use When |
|--------|---------|----------|
| `indexOf()` | Position (number) or -1 | Need to know WHERE substring is |
| `includes()` | true/false | Just need to know IF substring exists |
| `startsWith()` | true/false | Checking prefix |
| `endsWith()` | true/false | Checking suffix |
| `search()` | Position or -1 | Need regex pattern matching |

**Examples:**

```typescript
const str = "Hello, World!";

// indexOf - first occurrence (returns -1 if not found)
console.log(str.indexOf("o"));      // Output: 4
console.log(str.indexOf("World"));  // Output: 7
console.log(str.indexOf("xyz"));    // Output: -1 (not found)

// lastIndexOf - last occurrence
console.log(str.lastIndexOf("o"));  // Output: 8 (the 'o' in "World")

// includes - returns boolean
console.log(str.includes("World"));  // Output: true
console.log(str.includes("xyz"));    // Output: false

// startsWith / endsWith
console.log(str.startsWith("Hello"));  // Output: true
console.log(str.startsWith("World"));  // Output: false
console.log(str.endsWith("!"));        // Output: true
console.log(str.endsWith("World"));    // Output: false

// search - returns index (supports regex)
console.log(str.search(/World/));  // Output: 7
console.log(str.search(/\d/));     // Output: -1 (no digits found)
```

---

## Extracting Substrings

Use `slice()` to extract parts of a string. It supports negative indices (count from end). `substring()` is similar but doesn't support negative indices. Avoid `substr()` - it's deprecated:

**Visual: How slice() Works:**

```
    str = "Hello, World!"
    Index: 0123456789...
    
    slice(0, 5)   → "Hello"      (index 0 to 4)
    slice(7)      → "World!"     (index 7 to end)
    slice(-6)     → "World!"     (-6 = 6 chars from end)
    slice(-6, -1) → "World"      (-6 to -2, exclusive of -1)
    
    Negative indices count from end:
    "Hello, World!"
             └──────┘
             -6    -1
```

**Examples:**

```typescript
const str = "Hello, World!";

// slice(start, end) - end is exclusive
console.log(str.slice(0, 5));    // Output: Hello
console.log(str.slice(7));       // Output: World!
console.log(str.slice(-6));      // Output: World!
console.log(str.slice(-6, -1));  // Output: World

// substring(start, end) - similar but no negative indices
console.log(str.substring(0, 5));  // Output: Hello
console.log(str.substring(7));     // Output: World!

// substr(start, length) - DEPRECATED, avoid using
console.log(str.substr(7, 5));     // Output: World
```

**slice() vs substring():**

| Feature | `slice()` | `substring()` |
|---------|-----------|---------------|
| Negative indices | Supported | Not supported |
| Recommended | Yes | Yes (but slice is more versatile) |

---

## Modifying Strings

**Remember: Strings are immutable!** These methods return NEW strings - they never modify the original. Always capture the return value:

**Visual: Immutability in Action:**

```
    const str = "Hello";
    str.toUpperCase();      // Returns "HELLO" but...
    console.log(str);       // Still "Hello"! Original unchanged.
    
    // Correct approach: capture the return value
    const upper = str.toUpperCase();
    console.log(upper);     // "HELLO"
```

**Examples:**

```typescript
const str = "Hello, World!";

// replace - first occurrence only
console.log(str.replace("World", "TypeScript"));  // Output: Hello, TypeScript!
console.log(str);  // Output: Hello, World! (original unchanged!)

// replaceAll - all occurrences
const text = "cat cat cat";
console.log(text.replaceAll("cat", "dog"));  // Output: dog dog dog

// With regex (g flag for global replacement)
console.log(str.replace(/o/g, "0"));  // Output: Hell0, W0rld!

// trim - remove whitespace from both ends
const padded = "   Hello   ";
console.log(padded.trim());       // Output: Hello
console.log(padded.trimStart());  // Output: Hello   (only leading spaces removed)
console.log(padded.trimEnd());    // Output:    Hello (only trailing spaces removed)

// padStart / padEnd - pad to specified length
console.log("5".padStart(3, "0"));   // Output: 005
console.log("5".padEnd(3, "0"));     // Output: 500
console.log("Hi".padStart(5, "*"));  // Output: ***Hi
console.log("Hi".padEnd(5, "-"));    // Output: Hi---
```

---

## Splitting and Joining

Convert between strings and arrays. `split()` breaks a string into an array by a delimiter. `join()` does the opposite - combines array elements into a string:

**Visual: split() and join():**

```
    split() - String to Array
    ┌───────────────────────┐      ┌──────────────────────┐
    │ "apple,banana,cherry" │ ──▶ │ ["apple","banana",   │
    └───────────────────────┘      │  "cherry"]           │
                                  └──────────────────────┘
    
    join() - Array to String
    ┌──────────────────────┐      ┌───────────────────────┐
    │ ["Hello", "World"]   │ ──▶ │ "Hello World"         │
    └──────────────────────┘      └───────────────────────┘
```

**Examples:**

```typescript
// split - string to array
const csv = "apple,banana,cherry";
const fruits = csv.split(",");
console.log(fruits);  // Output: ["apple", "banana", "cherry"]

// Split into characters (empty string delimiter)
const chars = "Hello".split("");
console.log(chars);  // Output: ["H", "e", "l", "l", "o"]

// Split with limit
const limited = csv.split(",", 2);
console.log(limited);  // Output: ["apple", "banana"]

// join - array to string
const words = ["Hello", "World"];
console.log(words.join(" "));   // Output: Hello World
console.log(words.join("-"));   // Output: Hello-World
console.log(words.join(""));    // Output: HelloWorld
console.log(words.join());      // Output: Hello,World (default separator is comma)
```

---

## Repeating Strings

```typescript
console.log("Ha".repeat(3));     // Output: HaHaHa
console.log("-".repeat(10));     // Output: ----------
console.log("abc".repeat(0));    // Output: (empty string)

// Practical use: creating separators
const separator = "=".repeat(40);
console.log(separator);  // Output: ========================================
```

---

## String Concatenation

```typescript
const a = "Hello";
const b = "World";

// Using + operator
const result1 = a + ", " + b + "!";
console.log(result1);  // Output: Hello, World!

// Using concat()
const result2 = a.concat(", ", b, "!");
console.log(result2);  // Output: Hello, World!

// Using template literals (preferred - most readable)
const result3 = `${a}, ${b}!`;
console.log(result3);  // Output: Hello, World!
```

**Which Method to Use?**

| Method | Readability | Best For |
|--------|-------------|----------|
| `` `${a} ${b}` `` | Best | Most cases (recommended) |
| `a + b` | Good | Simple concatenation |
| `a.concat(b)` | Moderate | Rarely used |

---

## Character Checking Functions

TypeScript doesn't have built-in character type checking like some languages, but you can create helper functions:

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
console.log(isLetter("A"));       // Output: true
console.log(isLetter("5"));       // Output: false
console.log(isDigit("5"));        // Output: true
console.log(isDigit("A"));        // Output: false
console.log(isAlphanumeric("A")); // Output: true
console.log(isAlphanumeric("5")); // Output: true
console.log(isAlphanumeric("_")); // Output: false
console.log(isWhitespace(" "));   // Output: true
console.log(isWhitespace("A"));   // Output: false
```

---

## String Comparison

```typescript
const a = "apple";
const b = "banana";

// Direct comparison (lexicographic - dictionary order)
console.log(a < b);   // Output: true ("apple" comes before "banana")
console.log(a > b);   // Output: false
console.log(a === b); // Output: false

// localeCompare - proper internationalized sorting
console.log(a.localeCompare(b));  // Output: -1 (a comes before b)
console.log(b.localeCompare(a));  // Output: 1 (b comes after a)
console.log(a.localeCompare(a));  // Output: 0 (equal)

// Case-insensitive comparison
const s1 = "Hello";
const s2 = "hello";
console.log(s1 === s2);  // Output: false (case-sensitive)
console.log(s1.toLowerCase() === s2.toLowerCase());  // Output: true
```

**localeCompare() Return Values:**

| Return | Meaning |
|--------|---------|
| -1 (negative) | First string comes BEFORE second |
| 0 | Strings are EQUAL |
| 1 (positive) | First string comes AFTER second |

---

## Regular Expressions with Strings

```typescript
const str = "Hello, World!";

// match - find matches (returns array or null)
const matches = str.match(/o/g);
console.log(matches);  // Output: ["o", "o"] (found two 'o' characters)

// match without 'g' flag returns more detail
const detailed = str.match(/World/);
console.log(detailed);  // Output: ["World", index: 7, input: "Hello, World!", ...]

// matchAll - iterator of all matches (must use 'g' flag)
const allMatches = [...str.matchAll(/o/g)];
console.log(allMatches.length);  // Output: 2

// test - check if pattern exists (called on regex, not string)
console.log(/World/.test(str));  // Output: true
console.log(/xyz/.test(str));    // Output: false

// replace with regex
console.log(str.replace(/[aeiou]/gi, "*"));  // Output: H*ll*, W*rld!
// [aeiou] = any vowel, g = global (all occurrences), i = case-insensitive
```

**Common Regex Flags:**

| Flag | Meaning |
|------|---------|
| `g` | Global - find ALL matches, not just first |
| `i` | Case-insensitive matching |
| `m` | Multiline - ^ and $ match line starts/ends |

---

## Converting to/from Strings

**Number to String:**

```typescript
const num = 42;

console.log(String(num));      // Output: "42"
console.log(num.toString());   // Output: "42"
console.log(num.toFixed(2));   // Output: "42.00" (2 decimal places)
console.log(`${num}`);         // Output: "42" (template literal)

// Different number bases
console.log((255).toString(16));  // Output: "ff" (hexadecimal)
console.log((255).toString(2));   // Output: "11111111" (binary)
```

**String to Number:**

```typescript
const str = "42";

console.log(Number(str));        // Output: 42
console.log(parseInt(str));      // Output: 42 (integer)
console.log(parseFloat("3.14")); // Output: 3.14 (decimal)
console.log(+str);               // Output: 42 (unary plus operator)

// Be careful with invalid strings
console.log(Number("hello"));    // Output: NaN
console.log(parseInt("42abc"));  // Output: 42 (parses until non-digit)
console.log(parseInt("abc42"));  // Output: NaN (can't start with non-digit)
```

**Conversion Summary:**

| From | To | Method |
|------|----|---------|
| number | string | `String(n)`, `n.toString()`, `` `${n}` `` |
| string | number | `Number(s)`, `parseInt(s)`, `parseFloat(s)`, `+s` |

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
