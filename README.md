# Programming Documentation and Cheatsheets

A complete learning resource with detailed documentation and quick-reference cheatsheets.

---

## Languages

| Language | Description | Start Here |
|----------|-------------|------------|
| [TypeScript](#typescript) | JavaScript with types | [Variables](./documentation/02-variables.md) |
| [Java](./java/README.md) | Java 21+ documentation | [Variables](./java/documentation/01-variables.md) |

---

# TypeScript

Complete TypeScript learning resource with detailed documentation and quick-reference cheatsheets.

---

## Getting Started

### New to TypeScript?

Follow the **Recommended Learning Path** in order:

1. **[Variables](./documentation/02-variables.md)** - Start here! Learn var, let, const
2. **[Type Annotations](./documentation/03-type-annotations.md)** - Core TypeScript: adding types
3. **[Conditionals & Loops](./documentation/04-conditionals-loops.md)** - Control flow
4. **[Functions](./documentation/05-functions.md)** - Typed functions, parameters
5. **[Strings](./documentation/06-strings.md)** - String methods
6. **[Arrays](./documentation/07-arrays.md)** - Array methods
7. **[Collections](./documentation/08-collections.md)** - Map and Set
8. **[Interfaces](./documentation/09-interfaces.md)** - Object shapes
9. **[Type Aliases](./documentation/10-type-aliases.md)** - Custom types
10. **[Enums](./documentation/11-enums.md)** - Named constants
11. **[Generics](./documentation/12-generics.md)** - Reusable typed code
12. **[OOP & Classes](./documentation/13-oop.md)** - Object-oriented programming
13. **[Modules](./documentation/14-modules.md)** - import/export
14. **[Async/Await](./documentation/15-async-await.md)** - Asynchronous code
15. **[Error Handling](./documentation/16-error-handling.md)** - Try/catch patterns
16. **[Testing](./documentation/17-testing.md)** - Mocha testing
17. **[Type Guards](./documentation/18-type-guards.md)** - Type narrowing
18. **[Type Assertions](./documentation/19-type-assertions.md)** - Type casting
19. **[keyof & typeof](./documentation/20-keyof-typeof.md)** - Type operators
20. **[Utility Types](./documentation/21-utility-types.md)** - Built-in type helpers
21. **[Closures & Callbacks](./documentation/22-closures-callbacks.md)** - Closures, callbacks, patterns
22. **[Decorators](./documentation/23-decorators.md)** - Class/method decorators (Angular, NestJS)
23. **[Advanced Types](./documentation/24-advanced-types.md)** - Conditional, template literal, mapped types
24. **[Declaration Files](./documentation/25-declaration-files.md)** - .d.ts files, working with JS libraries
25. **[tsconfig.json](./documentation/26-tsconfig.md)** - TypeScript compiler configuration

### Already Know TypeScript?

- **[Full Guide](./guide.md)** - Complete index with all topics organized by category
- **[Cheatsheets](#cheatsheets)** - Quick reference cards below

---

## Quick Navigation

### By Topic

| Want to learn about... | Go to |
|------------------------|-------|
| Basic types (string, number, boolean) | [Type Annotations](./documentation/03-type-annotations.md) |
| Objects and their shapes | [Interfaces](./documentation/09-interfaces.md) |
| Custom types and unions | [Type Aliases](./documentation/10-type-aliases.md) |
| Working with arrays | [Arrays](./documentation/07-arrays.md) + [Cheatsheet](./cheatsheets/arrays-cheatsheet.md) |
| Async code and Promises | [Async/Await](./documentation/15-async-await.md) |
| Classes and inheritance | [OOP & Classes](./documentation/13-oop.md) |
| Generic functions/types | [Generics](./documentation/12-generics.md) |
| Type safety patterns | [Type Guards](./documentation/18-type-guards.md) |
| Utility types (Partial, Pick, etc.) | [Utility Types](./documentation/21-utility-types.md) |

---

## Cheatsheets

Quick reference cards - great for looking up syntax while coding.

### JavaScript/TypeScript Methods
| Cheatsheet | What it covers |
|------------|----------------|
| [Strings](./cheatsheets/strings-cheatsheet.md) | All string methods (includes, slice, split, etc.) |
| [Arrays](./cheatsheets/arrays-cheatsheet.md) | Array methods (map, filter, reduce, etc.) |
| [Objects](./cheatsheets/objects-cheatsheet.md) | Object.keys, values, entries, assign |
| [Map](./cheatsheets/map-cheatsheet.md) | Map methods (set, get, has, delete) |
| [Set](./cheatsheets/set-cheatsheet.md) | Set methods and set operations |
| [Date](./cheatsheets/date-cheatsheet.md) | Date creation and formatting |
| [Math](./cheatsheets/math-cheatsheet.md) | Math methods and constants |
| [RegExp](./cheatsheets/regexp-cheatsheet.md) | Regular expression syntax |
| [JSON](./cheatsheets/json-cheatsheet.md) | JSON.parse and stringify |
| [WeakMap & WeakSet](./cheatsheets/weak-collections-cheatsheet.md) | Weak reference collections |

### TypeScript Features
| Cheatsheet | What it covers |
|------------|----------------|
| [Functions](./cheatsheets/functions-cheatsheet.md) | Function types, overloads |
| [Interfaces](./cheatsheets/interfaces-cheatsheet.md) | Interface patterns |
| [Type Aliases](./cheatsheets/type-aliases-cheatsheet.md) | Unions, intersections, mapped types |
| [Enums](./cheatsheets/enums-cheatsheet.md) | Enum patterns |
| [Generics](./cheatsheets/generics-cheatsheet.md) | Generic patterns |
| [OOP & Classes](./cheatsheets/oop-cheatsheet.md) | Class syntax |
| [Async/Await](./cheatsheets/async-await-cheatsheet.md) | Promise patterns |
| [Error Handling](./cheatsheets/error-handling-cheatsheet.md) | Try-catch, custom errors |
| [Closures & Callbacks](./cheatsheets/closures-callbacks-cheatsheet.md) | Closures, callbacks, debounce |
| [Decorators](./cheatsheets/decorators-cheatsheet.md) | Class/method decorators |
| [Advanced Types](./cheatsheets/advanced-types-cheatsheet.md) | Conditional, template literal, mapped |
| [Declaration Files](./cheatsheets/declaration-files-cheatsheet.md) | .d.ts files, @types packages |
| [tsconfig.json](./cheatsheets/tsconfig-cheatsheet.md) | Compiler configuration |
| [Testing](./cheatsheets/testing-mocha-cheatsheet.md) | Mocha patterns |

---

## How to Use This Repository

1. **Learning**: Start with [Variables](./documentation/02-variables.md) and follow the "Next" links at the bottom of each page
2. **Reference**: Use the [Full Guide](./guide.md) to jump to any topic
3. **Quick Lookup**: Open the relevant [cheatsheet](#cheatsheets) while coding
4. **Each documentation page** has:
   - Navigation links (Previous/Next) at top and bottom
   - Related cheatsheet link when applicable
   - Examples you can copy and run

---

## Tips for Learning TypeScript

1. **Enable strict mode** - Add `"strict": true` to your tsconfig.json
2. **Read error messages** - TypeScript errors are descriptive and helpful
3. **Start simple** - Don't use `any` as an escape hatch
4. **Practice with examples** - Modify the code examples to see what happens
5. **Use IDE support** - VS Code with TypeScript gives great autocomplete

---

## Structure

```
useful-short-docs/
|-- README.md              <- You are here (start)
|-- guide.md               <- Full index of all content
|-- documentation/         <- Detailed explanations
|   |-- 02-variables.md
|   |-- 03-type-annotations.md
|   |-- ... (21 files)
|-- cheatsheets/           <- Quick reference cards
    |-- arrays-cheatsheet.md
    |-- strings-cheatsheet.md
    |-- ... (20 files)
```

---

[Start Learning: Variables ->](./documentation/02-variables.md) | [Full Guide](./guide.md)
