# 25. Declaration Files (.d.ts)

[<- Previous: Advanced Types](./24-advanced-types.md) | [Next: tsconfig.json ->](./26-tsconfig.md)

**Quick Reference:** [Declaration Files Cheatsheet](../cheatsheets/declaration-files-cheatsheet.md)

---

## Overview

Declaration files (`.d.ts`) describe the shape of JavaScript code to TypeScript. They contain only type information, no runtime code.

**Why Declaration Files?**
- Use JavaScript libraries with TypeScript type safety
- Share types between projects
- Document API shapes for consumers
- Enable IDE autocomplete for untyped code

---

## What Problem Declaration Files Solve

When you import a JavaScript library that has no TypeScript types, you get errors:

```typescript
// Error: Could not find a declaration file for module 'some-js-library'
import { helper } from "some-js-library";
```

Declaration files solve this by telling TypeScript what types the library exports, without modifying the original JavaScript.

---

## Basic Syntax

Declaration files use the same type syntax as TypeScript, but with `declare` keyword and no implementations.

```typescript
// types.d.ts

// Declare a variable
declare const VERSION: string;

// Declare a function
declare function greet(name: string): string;

// Declare a class
declare class User {
    name: string;
    constructor(name: string);
    sayHello(): void;
}

// Declare an interface (no 'declare' needed)
interface Config {
    debug: boolean;
    timeout: number;
}

// Declare a type alias (no 'declare' needed)
type ID = string | number;
```

---

## Declaring Modules

### External Module Declaration

Describe what a module exports:

```typescript
// lodash.d.ts
declare module "lodash" {
    export function chunk<T>(array: T[], size: number): T[][];
    export function compact<T>(array: T[]): T[];
    export function uniq<T>(array: T[]): T[];
    // ... more functions
}
```

### Wildcard Module Declarations

Handle non-JavaScript imports:

```typescript
// images.d.ts
declare module "*.png" {
    const src: string;
    export default src;
}

declare module "*.svg" {
    const content: string;
    export default content;
}

declare module "*.css" {
    const classes: { [className: string]: string };
    export default classes;
}

declare module "*.json" {
    const value: unknown;
    export default value;
}
```

Now you can import these files:

```typescript
import logo from "./logo.png";      // string
import styles from "./app.css";     // { [key: string]: string }
import config from "./config.json"; // unknown
```

### Shorthand Module Declaration

Quick way to silence errors (not recommended for production):

```typescript
// untyped-modules.d.ts
declare module "some-untyped-library";
declare module "another-library";
```

This makes imports work but everything is typed as `any`.

---

## Declaring Global Variables

For libraries that add global variables (like jQuery's `$`):

```typescript
// globals.d.ts

// Single global variable
declare const $: JQueryStatic;

// Global function
declare function alert(message: string): void;

// Global class
declare class Observable<T> {
    subscribe(observer: (value: T) => void): void;
}

// Extend existing global
declare global {
    interface Window {
        myApp: {
            version: string;
            init(): void;
        };
    }
    
    // Add to global namespace
    var DEBUG: boolean;
}

// Required when using 'declare global' in a module
export {};
```

---

## Declaring Namespaces

For libraries that use namespace patterns:

```typescript
// mylib.d.ts
declare namespace MyLib {
    interface Options {
        debug: boolean;
        timeout: number;
    }
    
    function init(options: Options): void;
    function destroy(): void;
    
    class Widget {
        constructor(element: HTMLElement);
        render(): void;
    }
    
    namespace Utils {
        function format(value: number): string;
        function parse(text: string): number;
    }
}

// Usage
MyLib.init({ debug: true, timeout: 1000 });
const widget = new MyLib.Widget(document.body);
MyLib.Utils.format(42);
```

### UMD Pattern

Libraries that work both as modules and globals:

```typescript
// mylib.d.ts
export as namespace MyLib;

export interface Options {
    debug: boolean;
}

export function init(options: Options): void;
export class Widget {
    render(): void;
}
```

This allows both:

```typescript
// As module
import { init } from "mylib";
init({ debug: true });

// As global (in script tag context)
MyLib.init({ debug: true });
```

---

## Function Overloads

Declare multiple signatures for a function:

```typescript
// utils.d.ts
declare function parse(input: string): object;
declare function parse(input: string, reviver: (key: string, value: unknown) => unknown): object;

declare function createElement(tag: "div"): HTMLDivElement;
declare function createElement(tag: "span"): HTMLSpanElement;
declare function createElement(tag: "input"): HTMLInputElement;
declare function createElement(tag: string): HTMLElement;
```

---

## Class Declarations

```typescript
// myclass.d.ts
declare class EventEmitter {
    // Constructor
    constructor();
    
    // Properties
    readonly count: number;
    
    // Methods
    on(event: string, listener: (...args: unknown[]) => void): this;
    off(event: string, listener: (...args: unknown[]) => void): this;
    emit(event: string, ...args: unknown[]): boolean;
    
    // Static members
    static defaultMaxListeners: number;
}

// Class with generics
declare class Container<T> {
    value: T;
    constructor(value: T);
    map<U>(fn: (value: T) => U): Container<U>;
}
```

---

## Interface Declarations

Interfaces don't need `declare` but are common in `.d.ts` files:

```typescript
// types.d.ts
interface User {
    id: number;
    name: string;
    email: string;
    createdAt: Date;
}

interface APIResponse<T> {
    data: T;
    status: number;
    message: string;
}

// Callable interface
interface Formatter {
    (value: number): string;
    locale: string;
    precision: number;
}

// Indexable interface
interface Dictionary<T> {
    [key: string]: T;
}

// Hybrid interface (callable + properties)
interface Counter {
    (): number;
    count: number;
    reset(): void;
}
```

---

## Extending Existing Types

### Extend Built-in Types

```typescript
// extensions.d.ts

// Extend String prototype
interface String {
    toTitleCase(): string;
    truncate(length: number): string;
}

// Extend Array prototype
interface Array<T> {
    first(): T | undefined;
    last(): T | undefined;
    unique(): T[];
}

// Extend Window
interface Window {
    analytics: {
        track(event: string, data?: object): void;
    };
}

// Extend NodeJS global
declare namespace NodeJS {
    interface ProcessEnv {
        NODE_ENV: "development" | "production" | "test";
        API_KEY: string;
        DATABASE_URL: string;
    }
}
```

### Module Augmentation

Add types to existing modules:

```typescript
// express-extensions.d.ts
import "express";

declare module "express" {
    interface Request {
        user?: {
            id: string;
            role: string;
        };
        sessionId: string;
    }
    
    interface Response {
        success(data: unknown): void;
        error(message: string, code?: number): void;
    }
}
```

Now these properties are available:

```typescript
import express from "express";

const app = express();

app.get("/", (req, res) => {
    console.log(req.user?.id);      // Type-safe
    console.log(req.sessionId);     // Type-safe
    res.success({ message: "OK" }); // Type-safe
});
```

---

## Creating Declaration Files

### For Your Own Library

Structure your project:

```
my-library/
├── src/
│   ├── index.ts
│   └── utils.ts
├── dist/
│   ├── index.js
│   ├── index.d.ts    <- Generated
│   └── utils.d.ts    <- Generated
├── package.json
└── tsconfig.json
```

Configure tsconfig.json:

```json
{
  "compilerOptions": {
    "declaration": true,
    "declarationDir": "./dist",
    "outDir": "./dist",
    "declarationMap": true
  }
}
```

Configure package.json:

```json
{
  "name": "my-library",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "files": ["dist"]
}
```

### Manual Declaration File

For JavaScript code you want to type:

```javascript
// math.js
function add(a, b) {
    return a + b;
}

function multiply(a, b) {
    return a * b;
}

module.exports = { add, multiply };
```

```typescript
// math.d.ts
export function add(a: number, b: number): number;
export function multiply(a: number, b: number): number;
```

---

## Using DefinitelyTyped (@types)

Most popular JavaScript libraries have community-maintained types:

```bash
# Install types for a library
npm install --save-dev @types/lodash
npm install --save-dev @types/express
npm install --save-dev @types/node

# Types are automatically picked up by TypeScript
```

Check if types exist:
- Search [npmjs.com](https://www.npmjs.com) for `@types/library-name`
- Check [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)

### When Types Don't Exist

1. **Check if library includes types** - Look for `types` or `typings` field in package.json
2. **Search for @types package** - `npm search @types/library-name`
3. **Create your own** - Write a local `.d.ts` file
4. **Use shorthand declaration** - Quick fix with `declare module "library"`

---

## Triple-Slash Directives

Special comments for declaration files:

```typescript
// Reference another declaration file
/// <reference path="./other-types.d.ts" />

// Reference a types package
/// <reference types="node" />

// Reference a library
/// <reference lib="es2020" />
/// <reference lib="dom" />
```

Place these at the top of the file, before any code.

---

## Declaration File Patterns

### Factory Function Pattern

```typescript
// factory.d.ts
interface WidgetOptions {
    width: number;
    height: number;
}

interface Widget {
    render(): void;
    destroy(): void;
}

interface WidgetFactory {
    (options: WidgetOptions): Widget;
    defaultOptions: WidgetOptions;
}

declare const createWidget: WidgetFactory;
export = createWidget;
```

### Plugin Pattern

```typescript
// plugin.d.ts
interface PluginOptions {
    name: string;
}

interface Plugin {
    install(app: Application): void;
}

interface Application {
    use(plugin: Plugin): this;
    plugins: Plugin[];
}

declare function createPlugin(options: PluginOptions): Plugin;
export = createPlugin;
```

### Callback Pattern

```typescript
// async-lib.d.ts
interface Callback<T> {
    (error: Error | null, result?: T): void;
}

declare function readFile(path: string, callback: Callback<string>): void;
declare function writeFile(path: string, data: string, callback: Callback<void>): void;

// Promise version
declare function readFileAsync(path: string): Promise<string>;
declare function writeFileAsync(path: string, data: string): Promise<void>;
```

---

## Best Practices

### Do

```typescript
// Use specific types
declare function getId(): string;

// Use generics for flexibility
declare function wrap<T>(value: T): { value: T };

// Export types for consumers
export interface Options {
    debug: boolean;
}

// Document with JSDoc
/**
 * Formats a number with thousand separators.
 * @param value - The number to format
 * @param locale - Optional locale (default: "en-US")
 */
declare function formatNumber(value: number, locale?: string): string;
```

### Don't

```typescript
// Avoid 'any' when possible
declare function process(data: any): any;  // Bad

// Don't use 'object' for specific shapes
declare function configure(options: object): void;  // Bad

// Don't forget to export
interface InternalType {}  // Not accessible if not exported
```

---

## Troubleshooting

### Types Not Found

```typescript
// Error: Cannot find module 'my-lib' or its type declarations

// Solution 1: Install @types
npm install --save-dev @types/my-lib

// Solution 2: Create declaration file
// src/types/my-lib.d.ts
declare module "my-lib" {
    export function doSomething(): void;
}

// Solution 3: Add to tsconfig.json
{
  "compilerOptions": {
    "typeRoots": ["./node_modules/@types", "./src/types"]
  }
}
```

### Declaration File Not Picked Up

Check tsconfig.json includes the file:

```json
{
  "include": ["src/**/*", "types/**/*"],
  "compilerOptions": {
    "typeRoots": ["./node_modules/@types", "./types"]
  }
}
```

### Conflicting Declarations

```typescript
// Use module augmentation instead of redeclaring
declare module "existing-module" {
    // Add new types
    interface ExistingInterface {
        newProperty: string;
    }
}
```

---

## Summary

| Concept | Purpose | Syntax |
|---------|---------|--------|
| `declare` | Describe existing JS | `declare function fn(): void` |
| Module declaration | Type a module | `declare module "name" {}` |
| Wildcard module | Type file imports | `declare module "*.png"` |
| Global declaration | Type globals | `declare global {}` |
| Namespace | Group related types | `declare namespace X {}` |
| Triple-slash | Reference other types | `/// <reference types="" />` |

**Key Points:**
- Declaration files contain types only, no runtime code
- Use `declare` for existing JavaScript code
- Install `@types/*` packages for popular libraries
- Create local `.d.ts` files for untyped dependencies
- Configure `typeRoots` in tsconfig.json for custom types
