# Declaration Files (.d.ts) Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Declaration Files](../documentation/25-declaration-files.md)

Quick reference for TypeScript declaration files.

---

## What Problem Declaration Files Solve

Declaration files describe JavaScript code to TypeScript, enabling:
- Type safety for JavaScript libraries
- IDE autocomplete for untyped code
- Type sharing between projects

---

## Basic Declarations

```typescript
// Declare variable
declare const VERSION: string;

// Declare function
declare function greet(name: string): string;

// Declare class
declare class User {
    name: string;
    constructor(name: string);
    sayHello(): void;
}

// Interface (no 'declare' needed)
interface Config {
    debug: boolean;
}

// Type alias (no 'declare' needed)
type ID = string | number;
```

---

## Module Declarations

### Declare Module Exports

```typescript
// lodash.d.ts
declare module "lodash" {
    export function chunk<T>(arr: T[], size: number): T[][];
    export function uniq<T>(arr: T[]): T[];
}
```

### Wildcard Modules (File Imports)

```typescript
// For image imports
declare module "*.png" {
    const src: string;
    export default src;
}

// For CSS modules
declare module "*.css" {
    const classes: { [key: string]: string };
    export default classes;
}

// For JSON
declare module "*.json" {
    const value: unknown;
    export default value;
}
```

### Quick Fix (Not Recommended)

```typescript
// Silences errors but types as 'any'
declare module "untyped-library";
```

---

## Global Declarations

```typescript
// globals.d.ts

// Global variable
declare const API_URL: string;

// Global function
declare function log(message: string): void;

// Extend Window
declare global {
    interface Window {
        myApp: { version: string };
    }
    var DEBUG: boolean;
}

export {};  // Required in modules
```

---

## Namespace Declarations

```typescript
declare namespace MyLib {
    interface Options {
        debug: boolean;
    }
    
    function init(opts: Options): void;
    
    class Widget {
        render(): void;
    }
    
    namespace Utils {
        function format(n: number): string;
    }
}

// Usage
MyLib.init({ debug: true });
MyLib.Utils.format(42);
```

---

## Function Overloads

```typescript
declare function parse(input: string): object;
declare function parse(input: string, strict: boolean): object;

declare function createElement(tag: "div"): HTMLDivElement;
declare function createElement(tag: "span"): HTMLSpanElement;
declare function createElement(tag: string): HTMLElement;
```

---

## Class Declarations

```typescript
declare class EventEmitter {
    constructor();
    
    readonly count: number;
    
    on(event: string, fn: Function): this;
    emit(event: string, ...args: unknown[]): boolean;
    
    static defaultMaxListeners: number;
}

// Generic class
declare class Container<T> {
    value: T;
    map<U>(fn: (v: T) => U): Container<U>;
}
```

---

## Extending Existing Types

### Extend Built-in Types

```typescript
// Extend String
interface String {
    toTitleCase(): string;
}

// Extend Array
interface Array<T> {
    first(): T | undefined;
    last(): T | undefined;
}

// Extend Window
interface Window {
    analytics: { track(e: string): void };
}
```

### Module Augmentation

```typescript
// express-ext.d.ts
import "express";

declare module "express" {
    interface Request {
        user?: { id: string };
    }
}
```

---

## TypeScript Config

### Generate Declarations

```json
// tsconfig.json
{
  "compilerOptions": {
    "declaration": true,
    "declarationDir": "./dist",
    "declarationMap": true
  }
}
```

### Package.json

```json
{
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts"
}
```

### Include Custom Types

```json
// tsconfig.json
{
  "compilerOptions": {
    "typeRoots": ["./node_modules/@types", "./src/types"]
  },
  "include": ["src/**/*", "types/**/*"]
}
```

---

## Using @types Packages

```bash
# Install community types
npm install --save-dev @types/lodash
npm install --save-dev @types/express
npm install --save-dev @types/node
```

Types are automatically picked up by TypeScript.

---

## Triple-Slash Directives

```typescript
// Reference another file
/// <reference path="./other.d.ts" />

// Reference types package
/// <reference types="node" />

// Reference lib
/// <reference lib="dom" />
```

---

## Common Patterns

### UMD (Module + Global)

```typescript
export as namespace MyLib;

export function init(): void;
export class Widget {}
```

### Factory Function

```typescript
interface Widget {
    render(): void;
}

interface WidgetFactory {
    (options: object): Widget;
    defaults: object;
}

declare const createWidget: WidgetFactory;
export = createWidget;
```

### Callback Style

```typescript
type Callback<T> = (err: Error | null, result?: T) => void;

declare function readFile(path: string, cb: Callback<string>): void;
```

---

## Quick Fixes

### Types Not Found

```typescript
// Option 1: Install @types
npm install --save-dev @types/library-name

// Option 2: Create local declaration
// src/types/library-name.d.ts
declare module "library-name" {
    export function doThing(): void;
}

// Option 3: Shorthand (quick fix)
declare module "library-name";
```

### Extend Third-Party Types

```typescript
// my-extensions.d.ts
import "original-library";

declare module "original-library" {
    interface ExistingType {
        newProperty: string;
    }
}
```

---

## Project Structure

```
my-library/
├── src/
│   └── index.ts
├── dist/
│   ├── index.js
│   └── index.d.ts   <- Generated
├── types/
│   └── custom.d.ts  <- Manual declarations
├── package.json
└── tsconfig.json
```

---

## Quick Reference

| Task | Syntax |
|------|--------|
| Declare variable | `declare const x: T` |
| Declare function | `declare function fn(): T` |
| Declare class | `declare class X {}` |
| Declare module | `declare module "name" {}` |
| Wildcard module | `declare module "*.ext" {}` |
| Extend global | `declare global {}` |
| Namespace | `declare namespace X {}` |
| UMD export | `export as namespace X` |

---

## Best Practices

1. **Avoid `any`** - Use specific types or `unknown`
2. **Export types** - Make interfaces available to consumers
3. **Use JSDoc** - Document functions in declarations
4. **Check @types first** - Before writing custom declarations
5. **Use module augmentation** - To extend existing types
6. **Configure typeRoots** - For custom declaration locations
