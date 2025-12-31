# 14. Modules in TypeScript

[<- Previous: OOP & Classes](./13-oop.md) | [Next: Async/Await ->](./15-async-await.md)

---

## Overview

Modules let you organize code into separate files and control what gets exported and imported.

**Why Modules?**
- Organize code into logical units
- Avoid global namespace pollution
- Control what's public vs private
- Enable code reuse across files

**Key Concepts:**
- A file with `import` or `export` is a module
- Anything not exported is private to the file
- Named exports: multiple per file, import by exact name
- Default export: one per file, import with any name

---

## Exporting

Exports make functions, classes, variables, and types available to other files:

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
```

### Export at End

```typescript
// utils.ts
const helper1 = () => { };
const helper2 = () => { };
const helper3 = () => { };

export { helper1, helper2, helper3 };
```

### Export with Rename

```typescript
// utils.ts
function internalName() { }

export { internalName as publicName };
```

---

## Default Exports

Default exports are the "main" export of a file. You can only have one per file. When importing, you can use any name:

One per file - main export:

```typescript
// Logger.ts
export default class Logger {
    log(message: string): void {
        console.log(message);
    }
}

// Can also be a function
// export default function createLogger() { }

// Or a value
// export default { name: "config" };
```

### Mixed Exports

```typescript
// api.ts
export default class ApiClient {
    // main class
}

export const API_VERSION = "1.0";
export interface ApiConfig {
    baseUrl: string;
}
```

---

## Importing

### Named Imports

```typescript
// Import specific exports
import { add, multiply, PI } from "./math";

console.log(add(2, 3));      // 5
console.log(multiply(2, 3)); // 6
console.log(PI);             // 3.14159
```

### Import with Rename

```typescript
import { add as sum, multiply as mult } from "./math";

console.log(sum(2, 3));   // 5
console.log(mult(2, 3));  // 6
```

### Import All

```typescript
import * as MathLib from "./math";

console.log(MathLib.add(2, 3));
console.log(MathLib.PI);
console.log(new MathLib.Calculator());
```

### Default Import

```typescript
// Can use any name
import Logger from "./Logger";
import MyLogger from "./Logger";  // Same thing

const logger = new Logger();
```

### Mixed Import

```typescript
import ApiClient, { API_VERSION, ApiConfig } from "./api";

const client = new ApiClient();
console.log(API_VERSION);
```

---

## Re-exporting

Re-exporting lets you create "barrel" files that aggregate exports from multiple modules. This simplifies imports for consumers:

### Re-export Everything

```typescript
// index.ts (barrel file)
export * from "./math";
export * from "./utils";
export * from "./types";
```

### Selective Re-export

```typescript
// index.ts
export { add, multiply } from "./math";
export { format } from "./utils";
export type { User, Config } from "./types";
```

### Re-export with Rename

```typescript
export { add as addition } from "./math";
```

### Re-export Default

```typescript
export { default } from "./Logger";
export { default as Logger } from "./Logger";
```

---

## Type-Only Imports/Exports

Type-only imports are completely removed during compilation. Use them for interfaces and type aliases to make it clear they have no runtime impact:

For types that should be erased in compiled JavaScript:

```typescript
// types.ts
export interface User {
    id: number;
    name: string;
}

export type Status = "active" | "inactive";

// main.ts
import type { User, Status } from "./types";

// Or inline
import { type User, type Status } from "./types";

// Type-only export
export type { User, Status };
```

---

## Side-Effect Imports

Import just for side effects (e.g., polyfills):

```typescript
import "./polyfills";
import "./init";

// The module runs but nothing is imported
```

---

## Dynamic Imports

Load modules at runtime:

```typescript
// Load module conditionally
async function loadModule() {
    if (needsFeature) {
        const module = await import("./feature");
        module.doSomething();
    }
}

// With destructuring
async function loadMath() {
    const { add, multiply } = await import("./math");
    console.log(add(2, 3));
}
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

Simplify imports with barrel files:

```typescript
// src/components/index.ts
export { Button } from "./Button";
export { Input } from "./Input";
export { Modal } from "./Modal";

// Now import from folder
import { Button, Input, Modal } from "./components";
// Instead of:
// import { Button } from "./components/Button";
// import { Input } from "./components/Input";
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

```typescript
// userService.ts
interface User {
    id: number;
    name: string;
}

const users: User[] = [];

export function getUsers(): User[] {
    return [...users];
}

export function addUser(user: User): void {
    users.push(user);
}

export function findUser(id: number): User | undefined {
    return users.find(u => u.id === id);
}
```

### Factory Pattern

```typescript
// factory.ts
interface Logger {
    log(message: string): void;
}

class ConsoleLogger implements Logger {
    log(message: string): void {
        console.log(message);
    }
}

class FileLogger implements Logger {
    log(message: string): void {
        // Write to file
    }
}

export function createLogger(type: "console" | "file"): Logger {
    switch (type) {
        case "console":
            return new ConsoleLogger();
        case "file":
            return new FileLogger();
    }
}
```

### Singleton Pattern

```typescript
// config.ts
class Config {
    private static instance: Config;
    
    private constructor() {}
    
    static getInstance(): Config {
        if (!Config.instance) {
            Config.instance = new Config();
        }
        return Config.instance;
    }
    
    apiUrl: string = "https://api.example.com";
}

export default Config.getInstance();

// Usage
import config from "./config";
console.log(config.apiUrl);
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

```typescript
// Named export
export const x = 1;
export function fn() { }
export class C { }
export interface I { }

// Default export
export default class { }

// Import named
import { x, fn, C } from "./module";

// Import default
import Something from "./module";

// Import all
import * as M from "./module";

// Re-export
export * from "./other";
export { x } from "./other";

// Type-only import
import type { T } from "./types";

// Dynamic import
const mod = await import("./module");

// Side effect import
import "./setup";
```

---

[<- Previous: OOP & Classes](./13-oop.md) | [Next: Async/Await ->](./15-async-await.md)
