# String Methods Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Strings](../documentation/06-strings.md)

Quick reference for TypeScript/JavaScript string methods.

---

## What Problem String Methods Solve

Strings are text data. String methods help you:
- Search within text (finding substrings, patterns)
- Transform text (uppercase, trimming, replacing)
- Extract portions (slicing, splitting)
- Validate input (checking starts/ends, includes)

Without these methods, you would manually iterate character by character.

---

## String Basics

```typescript
let str = "Hello World";
let str2 = 'Single quotes';
let str3 = `Template literal ${str}`;
```

**Strings are immutable** - all methods return NEW strings, original unchanged.

---

## Searching & Checking

### `includes(searchString, position?)`
Checks if string contains substring. Returns `boolean`.
- `searchString`: string to search for (mandatory)
- `position`: start position (optional, default: 0)

```typescript
"Hello World".includes("World");        // true
"Hello World".includes("world");        // false (case-sensitive)
"Hello World".includes("o", 5);         // true (starts search at index 5)
```

---

### `startsWith(searchString, position?)`
Checks if string starts with substring. Returns `boolean`.
- `searchString`: string to check (mandatory)
- `position`: start position (optional, default: 0)

```typescript
"Hello World".startsWith("Hello");      // true
"Hello World".startsWith("World");      // false
"Hello World".startsWith("World", 6);   // true (checks from index 6)
```

---

### `endsWith(searchString, length?)`
Checks if string ends with substring. Returns `boolean`.
- `searchString`: string to check (mandatory)
- `length`: length to consider (optional, default: string length)

```typescript
"Hello World".endsWith("World");        // true
"Hello World".endsWith("Hello");        // false
"Hello World".endsWith("Hello", 5);     // true (checks first 5 chars only)
```

---

### `indexOf(searchString, position?)`
Finds first occurrence of substring. Returns `number` (index or -1).
- `searchString`: string to find (mandatory)
- `position`: start position (optional, default: 0)

```typescript
"Hello World".indexOf("o");             // 4
"Hello World".indexOf("o", 5);          // 7 (starts from index 5)
"Hello World".indexOf("xyz");           // -1 (not found)
```

---

### `lastIndexOf(searchString, position?)`
Finds last occurrence of substring. Returns `number` (index or -1).
- `searchString`: string to find (mandatory)
- `position`: search backwards from this position (optional, default: end)

```typescript
"Hello World".lastIndexOf("o");         // 7
"Hello World".lastIndexOf("o", 5);      // 4 (searches backwards from index 5)
```

---

### `search(regexp)`
Searches using regex. Returns `number` (index or -1).
- `regexp`: regular expression (mandatory)

```typescript
"Hello World".search(/world/i);         // 6 (case-insensitive with /i)
"Hello World".search(/[0-9]/);          // -1 (no numbers found)
```

---

### `match(regexp)`
Matches against regex. Returns `array` or `null`.
- `regexp`: regular expression (mandatory)

```typescript
"Hello World".match(/o/g);              // ["o", "o"] (all matches with /g)
"Hello World".match(/o/);               // ["o", index: 4, ...] (first match)
"Hello World".match(/xyz/);             // null
```

---

### `matchAll(regexp)`
Returns iterator of all regex matches. Returns `iterator`.
- `regexp`: regular expression with /g flag (mandatory)

```typescript
const matches = "Hello World".matchAll(/o/g);
for (const match of matches) {
    console.log(match[0], match.index);  // "o" 4, then "o" 7
}

// Convert to array
[..."test1 test2".matchAll(/test(\d)/g)];  // Full match info for each
```

---

## Extracting Substrings

### `slice(start, end?)`
Extracts substring between indices. Returns `string`.
- `start`: start index (mandatory, **inclusive**)
- `end`: end index (optional, **exclusive**, default: end of string)
- Supports negative indices (count from end)

```typescript
"Hello World".slice(0, 5);              // "Hello" (indices 0-4)
"Hello World".slice(6);                 // "World" (from 6 to end)
"Hello World".slice(-5);                // "World" (last 5 chars)
"Hello World".slice(0, -6);             // "Hello" (up to 6 from end)
```

---

### `substring(start, end?)`
Extracts substring between indices. Returns `string`.
- `start`: start index (mandatory, **inclusive**)
- `end`: end index (optional, **exclusive**, default: end of string)
- Does NOT support negative indices (treats as 0)
- Swaps start/end if start > end

```typescript
"Hello World".substring(0, 5);          // "Hello"
"Hello World".substring(6);             // "World"
"Hello World".substring(5, 0);          // "Hello" (swaps to 0, 5)
"Hello World".substring(-3);            // "Hello World" (treats -3 as 0)
```

---

### `substr(start, length?)` DEPRECATED
Extracts substring starting at index. Returns `string`.
- Use `slice()` instead!

```typescript
"Hello World".substr(6, 5);             // "World"
```

---

### `charAt(index)`
Gets character at index. Returns `string` (single char or empty).
- `index`: position (mandatory)

```typescript
"Hello".charAt(0);                      // "H"
"Hello".charAt(10);                     // "" (out of bounds)
```

---

### `at(index)`
Gets character at index (supports negative indices). Returns `string` or `undefined`.
- `index`: position (mandatory, negative = from end)
- Modern alternative to charAt()

```typescript
"Hello".at(0);                          // "H"
"Hello".at(-1);                         // "o" (last character)
"Hello".at(-2);                         // "l" (second from end)
"Hello".at(10);                         // undefined
```

---

### `charCodeAt(index)`
Gets UTF-16 code unit at index. Returns `number` (or NaN).
- `index`: position (mandatory)

```typescript
"Hello".charCodeAt(0);                  // 72 (UTF-16 code for 'H')
"Hello".charCodeAt(10);                 // NaN
```

---

### `codePointAt(index)`
Gets Unicode code point at index. Returns `number` or `undefined`.
- `index`: position (mandatory)
- Better than charCodeAt() for characters outside Basic Multilingual Plane

```typescript
"Hello".codePointAt(0);                 // 72
"😀".codePointAt(0);                    // 128512 (emoji code point)
"A".codePointAt(0);                     // 65
```

---

## Case Conversion

### `toLowerCase()`
Converts to lowercase. Returns `string`.

```typescript
"Hello World".toLowerCase();            // "hello world"
```

---

### `toUpperCase()`
Converts to uppercase. Returns `string`.

```typescript
"Hello World".toUpperCase();            // "HELLO WORLD"
```

---

### `toLocaleLowerCase(locale?)`
Converts to lowercase using locale rules. Returns `string`.
- `locale`: locale string (optional, e.g., "tr", "en-US")

```typescript
"HELLO".toLocaleLowerCase();            // "hello"
"İSTANBUL".toLocaleLowerCase("tr");     // "istanbul" (Turkish dotted i)
```

---

### `toLocaleUpperCase(locale?)`
Converts to uppercase using locale rules. Returns `string`.
- `locale`: locale string (optional, e.g., "tr", "en-US")

```typescript
"hello".toLocaleUpperCase();            // "HELLO"
"istanbul".toLocaleUpperCase("tr");     // "İSTANBUL" (Turkish dotted I)
```

---

## Trimming & Padding

### `trim()`
Removes whitespace from **both** start and end. Returns `string`.

```typescript
"  Hello World  ".trim();               // "Hello World"
"\n\tHello\n".trim();                   // "Hello"
```

---

### `trimStart()` / `trimLeft()`
Removes whitespace from **start** only. Returns `string`.

```typescript
"  Hello World  ".trimStart();          // "Hello World  "
```

---

### `trimEnd()` / `trimRight()`
Removes whitespace from **end** only. Returns `string`.

```typescript
"  Hello World  ".trimEnd();            // "  Hello World"
```

---

### `padStart(targetLength, padString?)`
Pads string at start to reach target length. Returns `string`.
- `targetLength`: desired length (mandatory)
- `padString`: string to pad with (optional, default: " ")

```typescript
"5".padStart(3, "0");                   // "005"
"Hello".padStart(10);                   // "     Hello" (5 spaces)
"Hello".padStart(10, "abc");            // "abcabHello"
```

---

### `padEnd(targetLength, padString?)`
Pads string at end to reach target length. Returns `string`.
- `targetLength`: desired length (mandatory)
- `padString`: string to pad with (optional, default: " ")

```typescript
"5".padEnd(3, "0");                     // "500"
"Hello".padEnd(10);                     // "Hello     " (5 spaces)
```

---

## Replacing

### `replace(searchValue, replaceValue)`
Replaces **first** occurrence. Returns `string`.
- `searchValue`: string or regex (mandatory)
- `replaceValue`: replacement string (mandatory)

```typescript
"Hello World".replace("o", "0");        // "Hell0 World" (first 'o' only)
"Hello World".replace(/o/g, "0");       // "Hell0 W0rld" (all 'o' with /g)
```

---

### `replaceAll(searchValue, replaceValue)`
Replaces **all** occurrences. Returns `string`.
- `searchValue`: string or regex (mandatory)
- `replaceValue`: replacement string (mandatory)

```typescript
"Hello World".replaceAll("o", "0");     // "Hell0 W0rld"
"Hello World".replaceAll(/o/g, "0");    // "Hell0 W0rld"
```

---

## Splitting & Joining

### `split(separator?, limit?)`
Splits string into array. Returns `string[]`.
- `separator`: delimiter (optional, string or regex)
- `limit`: max array length (optional)

```typescript
"Hello World".split(" ");               // ["Hello", "World"]
"Hello World".split("");                // ["H","e","l","l","o"," ","W","o","r","l","d"]
"a,b,c,d".split(",", 2);                // ["a", "b"] (limit to 2)
"Hello".split();                        // ["Hello"] (no separator = whole string)
```

---

### `repeat(count)`
Repeats string. Returns `string`.
- `count`: number of repetitions (mandatory)

```typescript
"Ha".repeat(3);                         // "HaHaHa"
"=".repeat(10);                         // "=========="
```

---

### `concat(str1, str2, ...)`
Concatenates strings. Returns `string`.
- `str1, str2, ...`: strings to join (mandatory)
- Prefer `+` or template literals instead

```typescript
"Hello".concat(" ", "World");           // "Hello World"
// Better: "Hello" + " " + "World"
// Best: `Hello World`
```

---

## Other Methods

### `normalize(form?)`
Returns Unicode normalized form of string. Returns `string`.
- `form`: "NFC" (default), "NFD", "NFKC", or "NFKD" (optional)
- Used for comparing strings with accents/special characters

```typescript
"café".normalize("NFC");                // Composed form
"café".normalize("NFD");                // Decomposed form
// Useful for comparison: str1.normalize() === str2.normalize()
```

---

### `toString()`
Converts to string. Returns `string`.
- Usually not needed (strings are already strings)

```typescript
"Hello".toString();                     // "Hello"
let str = String(123);
str.toString();                         // "123"
```

---

### `valueOf()`
Returns primitive string value. Returns `string`.
- Rarely used directly

```typescript
"Hello".valueOf();                      // "Hello"
```

---

### `length` (property, not method)
Returns string length.

```typescript
"Hello World".length;                   // 11
```

---

### `localeCompare(compareString)`
Compares strings alphabetically. Returns `number`.
- Returns: negative (before), 0 (equal), positive (after)

```typescript
"a".localeCompare("b");                 // -1 (a comes before b)
"b".localeCompare("a");                 // 1 (b comes after a)
"a".localeCompare("a");                 // 0 (equal)
```

---

## Static Methods (String.method)

### `String.fromCharCode(...codes)`
Creates string from UTF-16 code units. Returns `string`.
- `codes`: one or more numbers (mandatory)

```typescript
String.fromCharCode(72, 101, 108, 108, 111);  // "Hello"
String.fromCharCode(65);                       // "A"
String.fromCharCode(48, 49, 50);               // "012"
```

---

### `String.fromCodePoint(...codePoints)`
Creates string from Unicode code points. Returns `string`.
- `codePoints`: one or more numbers (mandatory)
- Better than fromCharCode() for emojis and special characters

```typescript
String.fromCodePoint(72, 101, 108, 108, 111);  // "Hello"
String.fromCodePoint(128512);                  // "😀"
String.fromCodePoint(9733, 9734);              // "★☆"
```

---

### `String.raw(template, ...substitutions)`
Returns raw string (no escape processing). Returns `string`.
- Used with template literals

```typescript
String.raw`C:\Users\name`;              // "C:\Users\name" (no escape)
String.raw`Line 1\nLine 2`;             // "Line 1\nLine 2" (literal \n)
// Compare with:
`Line 1\nLine 2`;                       // "Line 1
                                        //  Line 2" (actual newline)
```

---

## Quick Tips

**Strings are immutable** - methods create new strings  
**Use `slice()`** instead of `substring()` or `substr()`  
**`slice()` accepts negative** indices, `substring()` doesn't  
**Template literals** `${var}` are better than concatenation  
**Use `/g` flag** in regex for global replacement  
**Most methods are case-sensitive** - convert case first if needed

---

## Common Patterns

```typescript
// Remove spaces
str.trim()

// Check if empty
str.trim().length === 0

// Get first character
str[0]  or  str.charAt(0)  or  str.at(0)

// Get last character
str[str.length - 1]  or  str.slice(-1)  or  str.at(-1)

// Reverse string (no built-in method)
str.split("").reverse().join("")

// Capitalize first letter
str.charAt(0).toUpperCase() + str.slice(1)

// Capitalize all words
str.split(" ").map(word => word.charAt(0).toUpperCase() + word.slice(1)).join(" ")

// Check if contains (case-insensitive)
str.toLowerCase().includes("search")

// Extract between two strings
str.split("start")[1].split("end")[0]

// Remove all whitespace
str.replace(/\s+/g, "")

// Check if string is numeric
!isNaN(Number(str)) && str.trim() !== ""

// Convert string to array of characters
str.split("")  or  [...str]  or  Array.from(str)

// Count occurrences of substring
(str.match(/search/g) || []).length

// Insert string at position
str.slice(0, pos) + insert + str.slice(pos)
```
