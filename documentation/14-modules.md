# 14. Modules in TypeScript

[<- Previous: OOP & Classes](./13-oop.md) | [Next: Async/Await ->](./15-async-await.md)

---

## What Are Modules?

Modules are a way to organize code into separate files. Each file is its own module. You choose what to share (export) and what to keep private.

**Visual model:**
```
+-- math.ts (module) --------+
|                            |
|  const secret = 42;        |  <-- Private (not exported)
|                            |
|  export function add() {}  |  <-- Public (exported)
|  export function sub() {}  |  <-- Public (exported)
|                            |
+----------------------------+
              |
              | import { add, sub } from "./math"
              v
+-- app.ts (another module) -+
|                            |
|  add(2, 3);  // Works      |
|  secret;     // Error!     |  <-- Cannot access private
|                            |
+----------------------------+
```

---

## Overview

Modules let you organize code into separate files and control what gets exported and imported.

**Why Modules?**
| Benefit | Description |
|---------|-------------|
| Organization | Split code into logical files |
| Encapsulation | Hide internal details, expose only public API |
| Reusability | Import the same module in multiple files |
| No globals | Avoid polluting global namespace |

**Key Concepts:**
- A file with `import` or `export` is a module
- Anything not exported is private to the file
- Named exports: multiple per file, import by exact name
- Default export: one per file, import with any name

---

## Exporting

Exports make functions, classes, variables, and types available to other files.

**General Syntax:**
```typescript
// Export inline (as you declare)
export const value = 1;
export function fn() { }
export class MyClass { }
export interface MyInterface { }
export type MyType = string;

// Export at end of file
const a = 1;
const b = 2;
export { a, b };

// Export with rename
export { internalName as publicName };
```

### Named Exports

```typescript
// math.ts
export const PI = 3.14159;

export function add(a: number, b: number): number {
    return a + b;
}

export function multiply(a: number, b: number): number {
    return a * b;
}

export class Calculator {
    add(a: number, b: number): number {
        return a + b;
    }
}

export interface MathResult {
    value: number;
    operation: string;
}

// Using in another file:
// import { PI, add, multiply, Calculator } from "./math";
// console.log(add(2, 3));
// Output: 5
```

### Export at End

Useful when you want to see all exports in one place:

```typescript
// utils.ts
const helper1 = (): void => {
    console.log("Helper 1");
};

const helper2 = (): void => {
    console.log("Helper 2");
};

const helper3 = (): void => {
    console.log("Helper 3");
};

// Export all at once
export { helper1, helper2, helper3 };
```

### Export with Rename

Expose with a different public name:

```typescript
// utils.ts
function internalName(): string {
    return "internal";
}

export { internalName as publicName };

// In another file:
// import { publicName } from "./utils";
// publicName();  // Works
// internalName(); // Error - not exported with this name
```

---

## Default Exports

Default exports are the "main" export of a file. You can only have one per file. When importing, you can use any name you want.

**Named vs Default:**
| Feature | Named Export | Default Export |
|---------|--------------|----------------|
| Count per file | Many | One |
| Import syntax | `{ name }` | `anyName` |
| Must match name | Yes | No |

**Example - Default class:**
```typescript
// Logger.ts
export default class Logger {
    log(message: string): void {
        console.log(`[LOG] ${message}`);
    }
}

// In another file - can use ANY name:
// import Logger from "./Logger";
// import MyLogger from "./Logger";  // Same thing!
// import L from "./Logger";          // Also works!

// const logger = new Logger();
// logger.log("Hello");
// Output: [LOG] Hello
```

**Example - Default function:**
```typescript
// greet.ts
export default function greet(name: string): string {
    return `Hello, ${name}!`;
}

// import greet from "./greet";
// console.log(greet("World"));
// Output: Hello, World!
```

### Mixed Exports

Combine default and named exports:

```typescript
// api.ts
export default class ApiClient {
    fetch(url: string): Promise<unknown> {
        console.log(`Fetching: ${url}`);
        return Promise.resolve({ data: "response" });
    }
}

// Named exports alongside default
export const API_VERSION = "1.0";
export interface ApiConfig {
    baseUrl: string;
    timeout: number;
}

// Importing:
// import ApiClient, { API_VERSION, ApiConfig } from "./api";
// console.log(API_VERSION);
// Output: 1.0
```

---

## Importing

**All import styles:**
```typescript
// Named imports
import { add, multiply } from "./math";

// Named with rename
import { add as sum } from "./math";

// Import all as namespace
import * as MathLib from "./math";

// Default import
import Logger from "./Logger";

// Default + named
import ApiClient, { API_VERSION } from "./api";

// Type-only import
import type { User } from "./types";

// Side-effect only
import "./styles.css";
```

### Named Imports

```typescript
// Import specific exports by name
import { add, multiply, PI } from "./math";

console.log(add(2, 3));
// Output: 5

console.log(multiply(2, 3));
// Output: 6

console.log(PI);
// Output: 3.14159
```

### Import with Rename

Rename imports to avoid conflicts or improve clarity:

```typescript
import { add as sum, multiply as mult } from "./math";

console.log(sum(2, 3));
// Output: 5

console.log(mult(2, 3));
// Output: 6

// Useful for conflicts
import { format as formatDate } from "./dateUtils";
import { format as formatNumber } from "./numberUtils";
```

### Import All

Import everything as a namespace object:

```typescript
import * as MathLib from "./math";

console.log(MathLib.add(2, 3));
// Output: 5

console.log(MathLib.PI);
// Output: 3.14159

const calc = new MathLib.Calculator();
console.log(calc.add(10, 5));
// Output: 15
```

### Default Import

```typescript
// Can use any name - no braces
import Logger from "./Logger";
import MyLogger from "./Logger";  // Same thing, different name

const logger = new Logger();
logger.log("Application started");
// Output: [LOG] Application started
```

### Mixed Import

Combine default and named imports:

```typescript
import ApiClient, { API_VERSION, ApiConfig } from "./api";

console.log("API Version:", API_VERSION);
// Output: API Version: 1.0

const client = new ApiClient();
await client.fetch("/users");
// Output: Fetching: /users
```

---

## Re-exporting

Re-exporting lets you create "barrel" files that aggregate exports from multiple modules. This simplifies imports for consumers.

**Visual model:**
```
src/
  math/
    add.ts      --> export function add() {}
    multiply.ts --> export function multiply() {}
    index.ts    --> export * from "./add";
                    export * from "./multiply";

// Consumer can now:
import { add, multiply } from "./math";  // Instead of importing each file
```

### Re-export Everything

```typescript
// index.ts (barrel file)
export * from "./math";
export * from "./utils";
export * from "./types";

// Now consumers can:
// import { add, format, User } from "./index";
// Instead of:
// import { add } from "./math";
// import { format } from "./utils";
// import { User } from "./types";
```

### Selective Re-export

Only re-export specific items:

```typescript
// index.ts
export { add, multiply } from "./math";
// (subtract is NOT re-exported - stays internal)

export { format } from "./utils";
export type { User, Config } from "./types";
```

### Re-export with Rename

```typescript
export { add as addition, multiply as multiplication } from "./math";

// Now consumers use:
// import { addition, multiplication } from "./index";
```

### Re-export Default

```typescript
// Re-export another module's default
export { default } from "./Logger";

// Or re-export with a name
export { default as Logger } from "./Logger";

// Consumer:
// import Logger from "./index";  // Gets Logger
// import { Logger } from "./index";  // Also works
```

---

## Type-Only Imports/Exports

Type-only imports are completely removed during compilation. Use them for interfaces and type aliases to make it clear they have no runtime impact.

**Why use type-only imports?**
- Makes intent clear: "this is only for type checking"
- Guarantees no runtime code is generated
- Helps bundlers optimize better

```typescript
// types.ts
export interface User {
    id: number;
    name: string;
}

export type Status = "active" | "inactive";

export class UserService {  // This has runtime code
    getUser(id: number): User {
        return { id, name: "Alice" };
    }
}
```

```typescript
// main.ts

// Type-only import - removed in compiled JS
import type { User, Status } from "./types";

// Mixed: type-only and regular in one import
import { UserService, type User } from "./types";

// Type-only export
export type { User, Status };

// Usage
function greet(user: User): void {  // Type used only for checking
    console.log(`Hello, ${user.name}!`);
}

const user: User = { id: 1, name: "Alice" };
greet(user);
// Output: Hello, Alice!
```

**Compiled JavaScript (types are gone):**
```javascript
// The compiled JS has NO trace of User or Status
import { UserService } from "./types";

function greet(user) {
    console.log(`Hello, ${user.name}!`);
}
```

---

## Side-Effect Imports

Some modules do not export anything - they just run code when imported (like polyfills or initialization):

```typescript
// polyfills.ts
console.log("Polyfills loaded");
// Adds methods to global objects, etc.

// init.ts  
console.log("App initializing...");
// Sets up global state, registers handlers, etc.
```

```typescript
// main.ts
import "./polyfills";  // Just runs the module
import "./init";       // Nothing is imported

console.log("App starting");

// Output order:
// Polyfills loaded
// App initializing...
// App starting
```

---

## Dynamic Imports

Load modules at runtime instead of at startup. Useful for code splitting and lazy loading.

**General Syntax:**
```typescript
const module = await import("./path/to/module");
```

**Example with outputs:**
```typescript
// Load module conditionally
async function loadFeature(featureName: string): Promise<void> {
    if (featureName === "charts") {
        console.log("Loading charts module...");
        const charts = await import("./charts");
        charts.renderChart();
        console.log("Charts loaded!");
    }
}

await loadFeature("charts");
// Output: Loading charts module...
// Output: Charts loaded!

// With destructuring
async function calculate(): Promise<void> {
    console.log("Loading math module on demand...");
    const { add, multiply } = await import("./math");
    
    console.log("2 + 3 =", add(2, 3));
    console.log("4 * 5 =", multiply(4, 5));
}

await calculate();
// Output: Loading math module on demand...
// Output: 2 + 3 = 5
// Output: 4 * 5 = 20

// Handle import errors
try {
    const module = await import("./optional-feature");
    module.init();
} catch (error) {
    console.log("Feature not available");
}
// Output: Feature not available (if module doesn't exist)
```

---

## Module Resolution

### Relative Imports

```typescript
import { foo } from "./utils";        // Same folder
import { bar } from "../shared";      // Parent folder
import { baz } from "./sub/helper";   // Subfolder
```

### Non-Relative Imports

```typescript
import express from "express";        // node_modules
import { Component } from "react";
```

---

## Barrel Files (index.ts)

A barrel file re-exports items from multiple files in a folder. This creates a cleaner public API.

**Visual model:**
```
components/
  Button.ts     --> export class Button {}
  Input.ts      --> export class Input {}
  Modal.ts      --> export class Modal {}
  index.ts      --> export { Button } from "./Button";
                    export { Input } from "./Input";
                    export { Modal } from "./Modal";
```

**Example:**
```typescript
// src/components/Button.ts
export class Button {
    render(): string { return "<button>Click</button>"; }
}

// src/components/Input.ts
export class Input {
    render(): string { return "<input />"; }
}

// src/components/Modal.ts
export class Modal {
    render(): string { return "<div class='modal'>...</div>"; }
}

// src/components/index.ts (barrel file)
export { Button } from "./Button";
export { Input } from "./Input";
export { Modal } from "./Modal";
```

```typescript
// Now import from folder (cleaner!)
import { Button, Input, Modal } from "./components";

const btn = new Button();
console.log(btn.render());
// Output: <button>Click</button>

// Instead of verbose individual imports:
// import { Button } from "./components/Button";
// import { Input } from "./components/Input";
// import { Modal } from "./components/Modal";
```

---

## Namespaces (Legacy)

Older way to organize code (prefer modules):

```typescript
namespace Validation {
    export interface Validator {
        isValid(value: string): boolean;
    }
    
    export class EmailValidator implements Validator {
        isValid(value: string): boolean {
            return value.includes("@");
        }
    }
}

const validator = new Validation.EmailValidator();
```

---

## Module Patterns

### Service Pattern

Encapsulate related functionality with private state:

```typescript
// userService.ts
interface User {
    id: number;
    name: string;
}

// Private - not exported
const users: User[] = [];

// Public API - exported
export function getUsers(): User[] {
    return [...users];  // Return copy to prevent mutation
}

export function addUser(user: User): void {
    users.push(user);
    console.log(`Added user: ${user.name}`);
}

export function findUser(id: number): User | undefined {
    return users.find(u => u.id === id);
}

// Usage in another file:
// import { addUser, getUsers, findUser } from "./userService";

// addUser({ id: 1, name: "Alice" });
// Output: Added user: Alice

// addUser({ id: 2, name: "Bob" });
// Output: Added user: Bob

// console.log(getUsers());
// Output: [{ id: 1, name: "Alice" }, { id: 2, name: "Bob" }]

// console.log(findUser(1));
// Output: { id: 1, name: "Alice" }
```

### Factory Pattern

Create objects without exposing the class:

```typescript
// factory.ts
interface Logger {
    log(message: string): void;
}

// Private classes - not exported
class ConsoleLogger implements Logger {
    log(message: string): void {
        console.log(`[Console] ${message}`);
    }
}

class FileLogger implements Logger {
    log(message: string): void {
        console.log(`[File] Writing: ${message}`);
    }
}

class SilentLogger implements Logger {
    log(message: string): void {
        // Do nothing
    }
}

// Public factory function
export function createLogger(type: "console" | "file" | "silent"): Logger {
    switch (type) {
        case "console":
            return new ConsoleLogger();
        case "file":
            return new FileLogger();
        case "silent":
            return new SilentLogger();
    }
}

// Usage:
// import { createLogger } from "./factory";

// const logger = createLogger("console");
// logger.log("Hello");
// Output: [Console] Hello

// const fileLogger = createLogger("file");
// fileLogger.log("Data");
// Output: [File] Writing: Data
```

### Singleton Pattern

Ensure only one instance exists:

```typescript
// config.ts
class Config {
    private static instance: Config;
    
    // Private constructor prevents direct instantiation
    private constructor() {
        console.log("Config instance created");
    }
    
    static getInstance(): Config {
        if (!Config.instance) {
            Config.instance = new Config();
        }
        return Config.instance;
    }
    
    apiUrl: string = "https://api.example.com";
    timeout: number = 5000;
    debug: boolean = false;
}

// Export the single instance
export default Config.getInstance();

// Usage:
// import config from "./config";
// Output: Config instance created (only once!)

// console.log(config.apiUrl);
// Output: https://api.example.com

// import config from "./config";  // Second import
// (No output - same instance is reused)

// config.debug = true;  // Changes are shared everywhere
```

**Simpler singleton using module scope:**
```typescript
// simpleConfig.ts
// Module-level variables are singletons by nature

const config = {
    apiUrl: "https://api.example.com",
    timeout: 5000,
    debug: false
};

export default config;

// Every import gets the same object
```

---

## Project Structure Example

```
src/
├── index.ts              # Entry point
├── types/
│   ├── index.ts         # Barrel: export * from './user'
│   ├── user.ts          # export interface User
│   └── config.ts        # export interface Config
├── services/
│   ├── index.ts         # Barrel
│   ├── userService.ts
│   └── authService.ts
├── utils/
│   ├── index.ts         # Barrel
│   ├── format.ts
│   └── validate.ts
└── components/
    ├── index.ts         # Barrel
    ├── Button.ts
    └── Modal.ts
```

```typescript
// index.ts - Clean imports with barrels
import { User, Config } from "./types";
import { userService, authService } from "./services";
import { format, validate } from "./utils";
```

---

## tsconfig.json Module Settings

```json
{
  "compilerOptions": {
    "module": "commonjs",        // or "ES2020", "NodeNext"
    "moduleResolution": "node",  // or "bundler", "NodeNext"
    "baseUrl": "./src",          // For non-relative imports
    "paths": {                   // Path aliases
      "@/*": ["*"],
      "@services/*": ["services/*"]
    }
  }
}
```

### With Path Aliases

```typescript
// Instead of
import { userService } from "../../../services/userService";

// Use
import { userService } from "@services/userService";
```

---

## Best Practices

```typescript
// 1. One class/function per file
// user.ts
export class User { }

// 2. Use barrel files for clean imports
// components/index.ts
export * from "./Button";

// 3. Type-only imports for interfaces
import type { User } from "./types";

// 4. Default export for main thing
export default class MainService { }
export { helperFunction };

// 5. Consistent naming
// UserService.ts exports UserService class
// userUtils.ts exports utility functions
```

---

## Quick Reference

### Export Syntax

| What | Syntax |
|------|--------|
| Named inline | `export const x = 1;` |
| Named function | `export function fn() {}` |
| Named class | `export class C {}` |
| Named type | `export interface I {}` |
| Export at end | `export { a, b, c };` |
| Export renamed | `export { x as y };` |
| Default | `export default class {}` |
| Re-export all | `export * from "./module";` |
| Re-export named | `export { x } from "./module";` |
| Type-only export | `export type { T };` |

### Import Syntax

| What | Syntax |
|------|--------|
| Named | `import { x, y } from "./m";` |
| Named renamed | `import { x as z } from "./m";` |
| All as namespace | `import * as M from "./m";` |
| Default | `import X from "./m";` |
| Default + named | `import X, { y } from "./m";` |
| Type-only | `import type { T } from "./m";` |
| Side-effect | `import "./setup";` |
| Dynamic | `const m = await import("./m");` |

### Common Patterns

```typescript
// Barrel file (index.ts)
export * from "./submodule";
export { default as Name } from "./other";

// Type-only import
import type { User } from "./types";
import { UserService, type Config } from "./services";

// Dynamic import
const { feature } = await import("./feature");
```

---

[<- Previous: OOP & Classes](./13-oop.md) | [Next: Async/Await ->](./15-async-await.md)
