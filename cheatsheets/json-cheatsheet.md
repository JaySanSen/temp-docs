# JSON Cheat Sheet

[<- Back to Guide](../guide.md)

Quick reference for JSON parsing and serialization in TypeScript.

---

## What Problem JSON Methods Solve

JSON (JavaScript Object Notation) is the standard format for data exchange between client and server. JavaScript provides built-in methods to convert between JavaScript objects and JSON strings.

**Common Use Cases:**
- Sending data to an API (stringify)
- Receiving data from an API (parse)
- Storing structured data in localStorage
- Deep cloning objects

---

## JSON.parse()

Converts a JSON string into a JavaScript value.

### Basic Usage

```typescript
const jsonString = '{"name": "Alice", "age": 30}';
const obj = JSON.parse(jsonString);

console.log(obj.name);  // "Alice"
console.log(obj.age);   // 30
```

### Return Type is `any`

By default, `JSON.parse()` returns `any`. Use type assertions or validation for type safety:

```typescript
interface User {
    name: string;
    age: number;
}

// Type assertion (simple but unsafe)
const user = JSON.parse(jsonString) as User;

// Better: Validate the shape
function parseUser(json: string): User {
    const parsed = JSON.parse(json);
    
    if (
        typeof parsed === "object" &&
        parsed !== null &&
        typeof parsed.name === "string" &&
        typeof parsed.age === "number"
    ) {
        return parsed as User;
    }
    
    throw new Error("Invalid user JSON");
}
```

### Handling Parse Errors

`JSON.parse()` throws on invalid JSON:

```typescript
try {
    const data = JSON.parse('invalid json');
} catch (error) {
    if (error instanceof SyntaxError) {
        console.error("Invalid JSON:", error.message);
    }
}

// Safe parse helper
function safeJsonParse<T>(json: string, fallback: T): T {
    try {
        return JSON.parse(json) as T;
    } catch {
        return fallback;
    }
}

const config = safeJsonParse('{"debug": true}', { debug: false });
```

### Reviver Function

Transform values during parsing:

```typescript
const json = '{"date": "2024-01-15T10:30:00.000Z", "name": "Event"}';

// Parse with date conversion
const obj = JSON.parse(json, (key, value) => {
    // Convert ISO date strings to Date objects
    if (key === "date" && typeof value === "string") {
        return new Date(value);
    }
    return value;
});

console.log(obj.date instanceof Date);  // true
```

---

## JSON.stringify()

Converts a JavaScript value to a JSON string.

### Basic Usage

```typescript
const obj = { name: "Alice", age: 30 };
const json = JSON.stringify(obj);

console.log(json);  // '{"name":"Alice","age":30}'
```

### Formatting with Spaces

Add indentation for readable output:

```typescript
const obj = { name: "Alice", age: 30, active: true };

JSON.stringify(obj);           // '{"name":"Alice","age":30,"active":true}'
JSON.stringify(obj, null, 2);  // Pretty-printed with 2-space indent

/*
{
  "name": "Alice",
  "age": 30,
  "active": true
}
*/

JSON.stringify(obj, null, "\t");  // Tab indentation
```

### What Gets Stringified

```typescript
// Included
JSON.stringify({ str: "hello" });        // '{"str":"hello"}'
JSON.stringify({ num: 123 });            // '{"num":123}'
JSON.stringify({ bool: true });          // '{"bool":true}'
JSON.stringify({ arr: [1, 2, 3] });      // '{"arr":[1,2,3]}'
JSON.stringify({ obj: { a: 1 } });       // '{"obj":{"a":1}}'
JSON.stringify({ nil: null });           // '{"nil":null}'

// Excluded or transformed
JSON.stringify({ fn: () => {} });        // '{}' (functions omitted)
JSON.stringify({ undef: undefined });    // '{}' (undefined omitted)
JSON.stringify({ sym: Symbol() });       // '{}' (symbols omitted)
JSON.stringify({ date: new Date() });    // '{"date":"2024-01-15T..."}' (toString)
JSON.stringify({ nan: NaN });            // '{"nan":null}' (NaN becomes null)
JSON.stringify({ inf: Infinity });       // '{"inf":null}' (Infinity becomes null)
```

### Circular References

`JSON.stringify()` throws on circular references:

```typescript
const obj: any = { name: "Alice" };
obj.self = obj;  // Circular reference

// JSON.stringify(obj);  // TypeError: Converting circular structure to JSON

// Solutions:
// 1. Use a library like 'flatted' or 'circular-json'
// 2. Use replacer to handle circular refs
// 3. Remove circular refs before stringifying
```

### Replacer Function

Transform or filter values during stringification:

```typescript
const user = {
    name: "Alice",
    password: "secret123",
    email: "alice@example.com"
};

// Filter out sensitive fields
const safeJson = JSON.stringify(user, (key, value) => {
    if (key === "password") {
        return undefined;  // Exclude from output
    }
    return value;
});

console.log(safeJson);  // '{"name":"Alice","email":"alice@example.com"}'
```

### Replacer Array

Include only specific properties:

```typescript
const user = {
    id: 1,
    name: "Alice",
    email: "alice@example.com",
    password: "secret"
};

const json = JSON.stringify(user, ["id", "name"]);
console.log(json);  // '{"id":1,"name":"Alice"}'
```

### toJSON Method

Custom objects can define their own serialization:

```typescript
class User {
    constructor(
        public name: string,
        public password: string
    ) {}
    
    // Called by JSON.stringify
    toJSON() {
        return {
            name: this.name
            // password excluded
        };
    }
}

const user = new User("Alice", "secret123");
JSON.stringify(user);  // '{"name":"Alice"}'
```

---

## Type-Safe JSON Helpers

### Generic Parse with Validation

```typescript
function parseJson<T>(
    json: string,
    validate: (data: unknown) => data is T
): T | null {
    try {
        const parsed = JSON.parse(json);
        if (validate(parsed)) {
            return parsed;
        }
        return null;
    } catch {
        return null;
    }
}

// Type guard
function isUser(data: unknown): data is { name: string; age: number } {
    return (
        typeof data === "object" &&
        data !== null &&
        "name" in data &&
        "age" in data &&
        typeof (data as any).name === "string" &&
        typeof (data as any).age === "number"
    );
}

const user = parseJson('{"name": "Alice", "age": 30}', isUser);
// user is { name: string; age: number } | null
```

### Typed Stringify

```typescript
function stringifyTyped<T>(value: T): string {
    return JSON.stringify(value);
}

// Ensures value is serializable at compile time
interface ApiRequest {
    method: string;
    data: Record<string, unknown>;
}

const json = stringifyTyped<ApiRequest>({
    method: "createUser",
    data: { name: "Alice" }
});
```

---

## Common Use Cases

### API Requests

```typescript
interface ApiResponse<T> {
    success: boolean;
    data: T;
    error?: string;
}

async function fetchData<T>(url: string): Promise<T> {
    const response = await fetch(url);
    const text = await response.text();
    
    try {
        const json = JSON.parse(text) as ApiResponse<T>;
        
        if (!json.success) {
            throw new Error(json.error || "Unknown error");
        }
        
        return json.data;
    } catch (error) {
        throw new Error(`Failed to parse response: ${text}`);
    }
}
```

### Local Storage

```typescript
interface UserPrefs {
    theme: "light" | "dark";
    fontSize: number;
}

const PREFS_KEY = "userPrefs";

function savePrefs(prefs: UserPrefs): void {
    localStorage.setItem(PREFS_KEY, JSON.stringify(prefs));
}

function loadPrefs(): UserPrefs | null {
    const json = localStorage.getItem(PREFS_KEY);
    if (!json) return null;
    
    try {
        return JSON.parse(json) as UserPrefs;
    } catch {
        return null;
    }
}

const defaultPrefs: UserPrefs = { theme: "light", fontSize: 14 };
const prefs = loadPrefs() || defaultPrefs;
```

### Deep Clone

```typescript
function deepClone<T>(obj: T): T {
    return JSON.parse(JSON.stringify(obj));
}

const original = { a: 1, b: { c: 2 } };
const clone = deepClone(original);

clone.b.c = 99;
console.log(original.b.c);  // 2 (unchanged)

// Note: This only works for JSON-serializable data
// Functions, undefined, Symbols, and circular refs are not supported
// For complex cases, use structuredClone() or a library
```

### Date Handling

```typescript
interface Event {
    name: string;
    date: Date;
}

// Serialize
const event: Event = {
    name: "Meeting",
    date: new Date()
};

const json = JSON.stringify(event);
// date becomes ISO string: "2024-01-15T10:30:00.000Z"

// Deserialize with date revival
const parsed = JSON.parse(json, (key, value) => {
    // Match ISO date strings
    if (typeof value === "string" && /^\d{4}-\d{2}-\d{2}T/.test(value)) {
        const date = new Date(value);
        if (!isNaN(date.getTime())) {
            return date;
        }
    }
    return value;
}) as Event;

console.log(parsed.date instanceof Date);  // true
```

---

## Summary

| Method | Purpose | Returns |
|--------|---------|---------|
| `JSON.parse(str)` | Parse JSON string to value | `any` |
| `JSON.parse(str, reviver)` | Parse with transformation | `any` |
| `JSON.stringify(val)` | Convert value to JSON string | `string` |
| `JSON.stringify(val, replacer)` | Convert with filter/transform | `string` |
| `JSON.stringify(val, null, spaces)` | Pretty-print with indentation | `string` |

### Key Points

- `JSON.parse()` returns `any` - always validate or assert types
- `JSON.stringify()` ignores functions, undefined, and Symbols
- Dates become ISO strings when stringified
- Circular references throw errors
- Use `try/catch` for parse operations
- Use reviver/replacer for custom transformations
- For deep cloning complex objects, consider `structuredClone()` instead
