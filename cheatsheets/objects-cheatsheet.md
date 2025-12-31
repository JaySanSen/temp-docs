# Object Methods Cheat Sheet

[<- Back to Guide](../guide.md)

Quick reference for JavaScript/TypeScript Object static methods.

---

## What Problem Object Methods Solve

Plain objects in JavaScript are key-value stores, but they lack built-in methods for common operations like getting all keys, all values, or transforming entries. The `Object` class provides static methods to work with objects.

**Note:** All these methods are on `Object` itself, not on object instances. Use `Object.keys(myObj)`, not `myObj.keys()`.

---

## Getting Keys, Values, and Entries

### `Object.keys(obj)`
Returns an array of the object's own enumerable property names (keys).

```typescript
const user = { name: "Alice", age: 30, active: true };

Object.keys(user);  // ["name", "age", "active"]

// TypeScript types keys as string[], not keyof
const keys: string[] = Object.keys(user);

// For typed keys, use type assertion or keyof
(Object.keys(user) as (keyof typeof user)[]).forEach(key => {
    console.log(user[key]);  // Typed access
});
```

---

### `Object.values(obj)`
Returns an array of the object's own enumerable property values.

```typescript
const user = { name: "Alice", age: 30, active: true };

Object.values(user);  // ["Alice", 30, true]

// Sum numeric values
const scores = { math: 90, science: 85, english: 88 };
const total = Object.values(scores).reduce((sum, score) => sum + score, 0);
// total = 263
```

---

### `Object.entries(obj)`
Returns an array of the object's own enumerable `[key, value]` pairs.

```typescript
const user = { name: "Alice", age: 30 };

Object.entries(user);  // [["name", "Alice"], ["age", 30]]

// Iterate with destructuring
for (const [key, value] of Object.entries(user)) {
    console.log(`${key}: ${value}`);
}
// name: Alice
// age: 30

// Transform object
const doubled = Object.fromEntries(
    Object.entries({ a: 1, b: 2 }).map(([k, v]) => [k, v * 2])
);
// { a: 2, b: 4 }
```

---

### `Object.fromEntries(entries)`
Creates an object from an array of `[key, value]` pairs. The reverse of `Object.entries()`.

```typescript
const entries: [string, number][] = [["a", 1], ["b", 2], ["c", 3]];

Object.fromEntries(entries);  // { a: 1, b: 2, c: 3 }

// From Map
const map = new Map([["name", "Alice"], ["city", "NYC"]]);
Object.fromEntries(map);  // { name: "Alice", city: "NYC" }

// Filter object properties
const obj = { a: 1, b: 2, c: 3, d: 4 };
const filtered = Object.fromEntries(
    Object.entries(obj).filter(([key, value]) => value > 2)
);
// { c: 3, d: 4 }
```

---

## Copying and Merging Objects

### `Object.assign(target, ...sources)`
Copies properties from source objects to target object. Mutates and returns target.

```typescript
const target = { a: 1 };
const source = { b: 2, c: 3 };

Object.assign(target, source);
// target is now { a: 1, b: 2, c: 3 }
// Returns target

// Multiple sources (later sources override earlier)
const result = Object.assign({}, { a: 1 }, { b: 2 }, { a: 99 });
// { a: 99, b: 2 }

// Shallow copy
const original = { x: 1, y: 2 };
const copy = Object.assign({}, original);

// Clone with modifications
const user = { name: "Alice", age: 30 };
const updated = Object.assign({}, user, { age: 31 });
// { name: "Alice", age: 31 }
```

**Note:** `Object.assign()` does shallow copying. Nested objects are copied by reference:

```typescript
const obj = { data: { value: 1 } };
const copy = Object.assign({}, obj);

copy.data.value = 99;
console.log(obj.data.value);  // 99 (original also changed!)

// For deep copy, use structuredClone() or a library
const deepCopy = structuredClone(obj);
```

---

### Spread Operator (Preferred for Copying)
Modern alternative to `Object.assign()` for creating copies:

```typescript
const user = { name: "Alice", age: 30 };

// Copy
const copy = { ...user };

// Copy with overrides
const updated = { ...user, age: 31 };

// Merge multiple objects
const merged = { ...obj1, ...obj2, ...obj3 };

// Note: Also shallow copy
```

---

## Freezing and Sealing

### `Object.freeze(obj)`
Prevents any changes to an object: no adding, removing, or modifying properties. Returns the frozen object.

```typescript
const config = Object.freeze({
    apiUrl: "https://api.example.com",
    timeout: 5000
});

// All of these silently fail (or throw in strict mode)
// config.apiUrl = "http://other.com";  // No effect
// config.newProp = "value";            // No effect
// delete config.timeout;               // No effect

Object.isFrozen(config);  // true

// TypeScript: Use Readonly<T> for compile-time immutability
const typedConfig: Readonly<{ apiUrl: string; timeout: number }> = {
    apiUrl: "https://api.example.com",
    timeout: 5000
};
```

**Note:** `Object.freeze()` is shallow. Nested objects are not frozen:

```typescript
const obj = Object.freeze({ data: { value: 1 } });
obj.data.value = 99;  // This works! data itself is frozen, not its contents

// Deep freeze helper
function deepFreeze<T>(obj: T): T {
    Object.freeze(obj);
    Object.values(obj as object).forEach(value => {
        if (typeof value === "object" && value !== null) {
            deepFreeze(value);
        }
    });
    return obj;
}
```

---

### `Object.seal(obj)`
Prevents adding or removing properties, but allows modifying existing values.

```typescript
const user = Object.seal({ name: "Alice", age: 30 });

user.age = 31;           // OK - can modify
// user.email = "...";   // Fails - cannot add
// delete user.name;     // Fails - cannot delete

Object.isSealed(user);  // true
```

---

### `Object.isFrozen(obj)` / `Object.isSealed(obj)` / `Object.isExtensible(obj)`
Check object's mutability state.

```typescript
const obj = { a: 1 };

Object.isFrozen(obj);      // false
Object.isSealed(obj);      // false
Object.isExtensible(obj);  // true (can add properties)

Object.freeze(obj);

Object.isFrozen(obj);      // true
Object.isSealed(obj);      // true (frozen is also sealed)
Object.isExtensible(obj);  // false
```

---

### `Object.preventExtensions(obj)`
Prevents adding new properties but allows modification and deletion of existing ones.

```typescript
const obj = Object.preventExtensions({ a: 1, b: 2 });

obj.a = 99;          // OK - can modify
delete obj.b;        // OK - can delete
// obj.c = 3;        // Fails - cannot add

Object.isExtensible(obj);  // false
```

---

## Property Descriptors

### `Object.getOwnPropertyDescriptor(obj, prop)`
Gets the descriptor for a specific property.

```typescript
const obj = { name: "Alice" };

Object.getOwnPropertyDescriptor(obj, "name");
// {
//   value: "Alice",
//   writable: true,
//   enumerable: true,
//   configurable: true
// }
```

---

### `Object.getOwnPropertyDescriptors(obj)`
Gets descriptors for all own properties.

```typescript
const obj = { a: 1, b: 2 };

Object.getOwnPropertyDescriptors(obj);
// {
//   a: { value: 1, writable: true, enumerable: true, configurable: true },
//   b: { value: 2, writable: true, enumerable: true, configurable: true }
// }
```

---

### `Object.defineProperty(obj, prop, descriptor)`
Defines or modifies a property with specific attributes.

```typescript
const obj: { readonly id?: number; name?: string } = {};

// Define a readonly property
Object.defineProperty(obj, "id", {
    value: 123,
    writable: false,      // Cannot change value
    enumerable: true,     // Shows up in Object.keys()
    configurable: false   // Cannot delete or redefine
});

obj.id = 999;  // Silently fails (or throws in strict mode)
console.log(obj.id);  // 123

// Define a hidden property (not enumerable)
Object.defineProperty(obj, "name", {
    value: "secret",
    enumerable: false
});

Object.keys(obj);  // ["id"] (name is hidden)
```

---

### `Object.defineProperties(obj, descriptors)`
Defines multiple properties at once.

```typescript
const obj = {};

Object.defineProperties(obj, {
    id: {
        value: 1,
        writable: false
    },
    name: {
        value: "Alice",
        enumerable: true
    }
});
```

---

## Prototype Methods

### `Object.getPrototypeOf(obj)`
Gets the prototype of an object.

```typescript
const arr = [1, 2, 3];
Object.getPrototypeOf(arr) === Array.prototype;  // true

class User {}
const user = new User();
Object.getPrototypeOf(user) === User.prototype;  // true
```

---

### `Object.setPrototypeOf(obj, prototype)`
Sets the prototype of an object. Generally avoid for performance reasons.

```typescript
const obj = { a: 1 };
const proto = { greet() { return "Hello"; } };

Object.setPrototypeOf(obj, proto);
(obj as any).greet();  // "Hello"
```

---

### `Object.create(proto, properties?)`
Creates a new object with the specified prototype.

```typescript
// Object with no prototype (truly empty)
const empty = Object.create(null);
empty.toString;  // undefined (no inherited methods)

// Object with specific prototype
const proto = { greet() { return "Hello"; } };
const obj = Object.create(proto);
obj.greet();  // "Hello"

// With property descriptors
const user = Object.create(proto, {
    name: { value: "Alice", enumerable: true }
});
```

---

## Checking Properties

### `Object.hasOwn(obj, prop)`
Checks if object has own property (not inherited). Preferred over `hasOwnProperty()`.

```typescript
const obj = { name: "Alice" };

Object.hasOwn(obj, "name");      // true
Object.hasOwn(obj, "toString");  // false (inherited)

// Safer than obj.hasOwnProperty() for objects with null prototype
const nullProto = Object.create(null);
nullProto.key = "value";

Object.hasOwn(nullProto, "key");           // true
// nullProto.hasOwnProperty("key");        // Error: not a function
```

---

### `Object.getOwnPropertyNames(obj)`
Returns all own property names (including non-enumerable).

```typescript
const obj = { visible: 1 };
Object.defineProperty(obj, "hidden", { value: 2, enumerable: false });

Object.keys(obj);                 // ["visible"]
Object.getOwnPropertyNames(obj);  // ["visible", "hidden"]
```

---

### `Object.getOwnPropertySymbols(obj)`
Returns all own Symbol properties.

```typescript
const sym = Symbol("secret");
const obj = { name: "Alice", [sym]: "hidden" };

Object.keys(obj);                   // ["name"]
Object.getOwnPropertySymbols(obj);  // [Symbol(secret)]
```

---

## Comparison

### `Object.is(value1, value2)`
Strict equality with special handling for `NaN` and signed zeros.

```typescript
Object.is(1, 1);         // true
Object.is("a", "a");     // true
Object.is({}, {});       // false (different objects)

// Differences from ===
Object.is(NaN, NaN);     // true  (=== returns false)
Object.is(0, -0);        // false (=== returns true)

NaN === NaN;             // false
0 === -0;                // true
```

---

## Summary Table

| Method | Description | Mutates? |
|--------|-------------|----------|
| `Object.keys(obj)` | Get array of keys | No |
| `Object.values(obj)` | Get array of values | No |
| `Object.entries(obj)` | Get array of [key, value] pairs | No |
| `Object.fromEntries(arr)` | Create object from entries | No |
| `Object.assign(target, ...sources)` | Copy properties to target | Yes |
| `Object.freeze(obj)` | Prevent all changes | Yes |
| `Object.seal(obj)` | Prevent add/remove | Yes |
| `Object.preventExtensions(obj)` | Prevent adding properties | Yes |
| `Object.isFrozen(obj)` | Check if frozen | No |
| `Object.isSealed(obj)` | Check if sealed | No |
| `Object.isExtensible(obj)` | Check if extensible | No |
| `Object.hasOwn(obj, prop)` | Check own property | No |
| `Object.getOwnPropertyNames(obj)` | All own property names | No |
| `Object.create(proto)` | Create with prototype | No |
| `Object.is(a, b)` | Strict equality check | No |
