# Regular Expressions Cheat Sheet

[<- Back to Guide](../guide.md)

Quick reference for JavaScript/TypeScript regular expressions (RegExp).

---

## What Problem Regular Expressions Solve

Regular expressions (regex) provide a powerful way to search, match, and manipulate text patterns. Without regex, you would need complex loops and conditionals to find patterns like "all email addresses" or "words starting with capital letters".

**Common Use Cases:**
- Validate input (email, phone, password rules)
- Search and replace text patterns
- Extract information from strings
- Split strings on complex delimiters

---

## Creating Regular Expressions

### Literal Syntax (Preferred)

```typescript
const pattern = /hello/;
const caseInsensitive = /hello/i;
const global = /hello/g;
```

### Constructor Syntax

Use when pattern is dynamic (from variables):

```typescript
const pattern = new RegExp("hello");
const withFlags = new RegExp("hello", "gi");

// Dynamic pattern
const searchTerm = "user";
const dynamic = new RegExp(searchTerm, "i");
```

---

## Flags

| Flag | Name | Description |
|------|------|-------------|
| `g` | Global | Find all matches, not just first |
| `i` | Case-insensitive | Ignore case when matching |
| `m` | Multiline | `^` and `$` match line starts/ends |
| `s` | Dotall | `.` matches newlines too |
| `u` | Unicode | Enable unicode support |
| `y` | Sticky | Match at exact position |

```typescript
/hello/g      // Find all "hello"
/hello/i      // Match "hello", "Hello", "HELLO"
/hello/gi     // Both global and case-insensitive
/^start/m     // Match "start" at beginning of any line
```

---

## Basic Patterns

### Literal Characters

```typescript
/hello/.test("hello world");  // true - matches "hello"
/cat/.test("catalog");        // true - matches "cat" in "catalog"
```

### Special Characters (Escape with \)

```typescript
// These need escaping: . * + ? ^ $ { } [ ] ( ) | \ /
/1\+1/.test("1+1");           // true
/file\.txt/.test("file.txt"); // true
/\$100/.test("$100");         // true
```

---

## Character Classes

| Pattern | Description | Example |
|---------|-------------|---------|
| `.` | Any character (except newline) | `/a.c/` matches "abc", "a1c" |
| `\d` | Digit (0-9) | `/\d/` matches "5" |
| `\D` | Non-digit | `/\D/` matches "a" |
| `\w` | Word character (a-z, A-Z, 0-9, _) | `/\w/` matches "a" |
| `\W` | Non-word character | `/\W/` matches "@" |
| `\s` | Whitespace (space, tab, newline) | `/\s/` matches " " |
| `\S` | Non-whitespace | `/\S/` matches "a" |

```typescript
/\d\d\d/.test("123");         // true - three digits
/\w+/.test("hello");          // true - one or more word chars
/\s/.test("hello world");     // true - contains whitespace
```

---

## Character Sets

### Custom Character Sets [...]

```typescript
/[aeiou]/.test("hello");      // true - matches any vowel
/[0-9]/.test("abc123");       // true - matches any digit
/[a-zA-Z]/.test("Hello");     // true - matches any letter
```

### Negated Sets [^...]

```typescript
/[^0-9]/.test("abc");         // true - matches non-digit
/[^aeiou]/.test("hello");     // true - matches consonant or other
```

### Common Sets

```typescript
/[a-z]/     // lowercase letter
/[A-Z]/     // uppercase letter
/[a-zA-Z]/  // any letter
/[0-9]/     // digit (same as \d)
/[a-zA-Z0-9_]/  // word character (same as \w)
```

---

## Quantifiers

| Quantifier | Description | Example |
|------------|-------------|---------|
| `*` | 0 or more | `/ab*c/` matches "ac", "abc", "abbc" |
| `+` | 1 or more | `/ab+c/` matches "abc", "abbc" (not "ac") |
| `?` | 0 or 1 | `/ab?c/` matches "ac", "abc" (not "abbc") |
| `{n}` | Exactly n | `/a{3}/` matches "aaa" |
| `{n,}` | n or more | `/a{2,}/` matches "aa", "aaa", "aaaa"... |
| `{n,m}` | Between n and m | `/a{2,4}/` matches "aa", "aaa", "aaaa" |

```typescript
/\d+/.test("123");            // true - one or more digits
/\d{3}/.test("123");          // true - exactly 3 digits
/\d{2,4}/.test("12345");      // true - 2 to 4 digits (matches "1234")
```

### Greedy vs Lazy

Quantifiers are greedy (match as much as possible) by default. Add `?` to make lazy (match as little as possible):

```typescript
const html = "<div>content</div>";

/<.+>/.exec(html)?.[0];       // "<div>content</div>" (greedy)
/<.+?>/.exec(html)?.[0];      // "<div>" (lazy)

// Practical example
const str = "'hello' and 'world'";
str.match(/'.+'/g);           // ["'hello' and 'world'"] (greedy)
str.match(/'.+?'/g);          // ["'hello'", "'world'"] (lazy)
```

---

## Anchors

| Anchor | Description |
|--------|-------------|
| `^` | Start of string (or line with `m` flag) |
| `$` | End of string (or line with `m` flag) |
| `\b` | Word boundary |
| `\B` | Non-word boundary |

```typescript
/^hello/.test("hello world"); // true - starts with "hello"
/world$/.test("hello world"); // true - ends with "world"
/^hello$/.test("hello");      // true - exactly "hello"

// Word boundaries
/\bcat\b/.test("the cat sat");   // true - "cat" as whole word
/\bcat\b/.test("catalog");       // false - "cat" is part of word
```

---

## Groups and Capturing

### Capturing Groups (...)

```typescript
const pattern = /(\d{3})-(\d{4})/;
const match = "555-1234".match(pattern);

match?.[0];  // "555-1234" (full match)
match?.[1];  // "555" (first group)
match?.[2];  // "1234" (second group)
```

### Named Groups (?<name>...)

```typescript
const pattern = /(?<area>\d{3})-(?<number>\d{4})/;
const match = "555-1234".match(pattern);

match?.groups?.area;    // "555"
match?.groups?.number;  // "1234"
```

### Non-Capturing Groups (?:...)

Group without capturing (for quantifiers, alternation):

```typescript
const pattern = /(?:ab)+/;   // Match "ab" one or more times
pattern.test("ababab");      // true

// No group captured
"ababab".match(/(?:ab)+/)?.[1];  // undefined
```

---

## Alternation

Use `|` for OR:

```typescript
/cat|dog/.test("I have a cat");   // true
/cat|dog/.test("I have a dog");   // true
/cat|dog/.test("I have a bird");  // false

// With groups
/(Mon|Tues|Wednes|Thurs|Fri|Satur|Sun)day/
```

---

## Lookahead and Lookbehind

### Positive Lookahead (?=...)

Match only if followed by pattern:

```typescript
/\d+(?=px)/.exec("100px 50em")?.[0];  // "100" (followed by "px")
```

### Negative Lookahead (?!...)

Match only if NOT followed by pattern:

```typescript
/\d+(?!px)/.exec("100px 50em")?.[0];  // "50" (not followed by "px")
```

### Positive Lookbehind (?<=...)

Match only if preceded by pattern:

```typescript
/(?<=\$)\d+/.exec("$100")?.[0];       // "100" (preceded by "$")
```

### Negative Lookbehind (?<!...)

Match only if NOT preceded by pattern:

```typescript
/(?<!\$)\d+/.exec("$100 50")?.[0];    // "50" (not preceded by "$")
```

---

## String Methods with RegExp

### `test(string)` - Returns boolean

```typescript
const pattern = /\d+/;
pattern.test("abc123");   // true
pattern.test("abc");      // false
```

### `exec(string)` - Returns match details

```typescript
const pattern = /(\d+)/g;
let match;

while ((match = pattern.exec("a1 b2 c3")) !== null) {
    console.log(match[0], match.index);
}
// "1" 1
// "2" 4
// "3" 7
```

### `match(regexp)` - Returns matches

```typescript
// Without g flag: first match with groups
"abc123def456".match(/(\d+)/);
// ["123", "123", index: 3, ...]

// With g flag: all matches (no groups)
"abc123def456".match(/\d+/g);
// ["123", "456"]
```

### `matchAll(regexp)` - Returns iterator of all matches

```typescript
const str = "test1 test2";
const matches = str.matchAll(/test(\d)/g);

for (const match of matches) {
    console.log(match[0], match[1]);
}
// "test1" "1"
// "test2" "2"
```

### `search(regexp)` - Returns index

```typescript
"hello world".search(/world/);   // 6
"hello world".search(/xyz/);     // -1
```

### `replace(regexp, replacement)` - Returns new string

```typescript
// Replace first
"hello hello".replace(/hello/, "hi");     // "hi hello"

// Replace all
"hello hello".replace(/hello/g, "hi");    // "hi hi"

// With capture groups
"John Smith".replace(/(\w+) (\w+)/, "$2, $1");  // "Smith, John"

// With function
"hello".replace(/./g, (char) => char.toUpperCase());  // "HELLO"
```

### `replaceAll(regexp, replacement)`

```typescript
// Same as replace with g flag, but more readable
"hello hello".replaceAll(/hello/g, "hi");   // "hi hi"

// For string patterns (no regex needed)
"hello hello".replaceAll("hello", "hi");    // "hi hi"
```

### `split(regexp)` - Split string

```typescript
"a,b;c|d".split(/[,;|]/);   // ["a", "b", "c", "d"]
"a1b2c3".split(/\d/);       // ["a", "b", "c", ""]
```

---

## Common Patterns

### Email (Simple)

```typescript
const email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
email.test("user@example.com");   // true
email.test("invalid");            // false
```

### URL

```typescript
const url = /^https?:\/\/[^\s]+$/;
url.test("https://example.com");  // true
```

### Phone (US Format)

```typescript
const phone = /^\d{3}-\d{3}-\d{4}$/;
phone.test("555-123-4567");       // true
```

### Password (Min 8 chars, letter + number)

```typescript
const password = /^(?=.*[A-Za-z])(?=.*\d).{8,}$/;
password.test("abc12345");        // true
password.test("abcdefgh");        // false (no number)
```

### Extract Numbers

```typescript
"Price: $19.99".match(/\d+\.?\d*/g);   // ["19.99"]
"a1 b22 c333".match(/\d+/g);           // ["1", "22", "333"]
```

### Remove Extra Whitespace

```typescript
"  hello   world  ".replace(/\s+/g, " ").trim();  // "hello world"
```

### Validate Hex Color

```typescript
const hex = /^#([0-9A-Fa-f]{3}|[0-9A-Fa-f]{6})$/;
hex.test("#fff");      // true
hex.test("#ffffff");   // true
hex.test("#gggggg");   // false
```

---

## TypeScript Types

```typescript
// RegExp type
const pattern: RegExp = /hello/;

// Match result type
const match: RegExpMatchArray | null = "test".match(/\w+/);

// Exec result type  
const execResult: RegExpExecArray | null = /\w+/.exec("test");

// With groups
interface MatchGroups {
    area: string;
    number: string;
}

const phoneMatch = "555-1234".match(/(?<area>\d{3})-(?<number>\d{4})/);
const groups = phoneMatch?.groups as MatchGroups | undefined;
```

---

## Quick Reference

| Pattern | Meaning |
|---------|---------|
| `.` | Any character |
| `\d` | Digit |
| `\w` | Word character |
| `\s` | Whitespace |
| `[abc]` | a, b, or c |
| `[^abc]` | Not a, b, or c |
| `a*` | 0+ of a |
| `a+` | 1+ of a |
| `a?` | 0 or 1 of a |
| `a{3}` | Exactly 3 of a |
| `^` | Start |
| `$` | End |
| `\b` | Word boundary |
| `(...)` | Capture group |
| `(?:...)` | Non-capturing group |
| `a\|b` | a or b |
| `(?=...)` | Positive lookahead |
| `(?!...)` | Negative lookahead |
