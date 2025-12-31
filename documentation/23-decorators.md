# 23. Decorators in TypeScript

[<- Previous: Closures & Callbacks](./22-closures-callbacks.md) | [Next: Advanced Types ->](./24-advanced-types.md)

**Quick Reference:** [Decorators Cheatsheet](../cheatsheets/decorators-cheatsheet.md)

---

## Overview

Decorators are special functions that can modify classes, methods, properties, or parameters at design time. They are widely used in frameworks like Angular, NestJS, and TypeORM.

**What Decorators Do:**
- Add metadata to classes and members
- Modify or replace class definitions
- Implement cross-cutting concerns (logging, validation, caching)
- Enable declarative programming patterns

**Important:** Decorators are an experimental feature. Enable them in tsconfig.json:

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

---

## What Problem Decorators Solve

Without decorators, you often write repetitive boilerplate code:

```typescript
// Without decorators - repetitive logging
class UserService {
    getUser(id: string): User {
        console.log("Calling getUser with:", id);
        const result = this.fetchUser(id);
        console.log("getUser returned:", result);
        return result;
    }
    
    updateUser(user: User): void {
        console.log("Calling updateUser with:", user);
        this.saveUser(user);
        console.log("updateUser completed");
    }
    // Repeat for every method...
}
```

With decorators, you declare behavior once:

```typescript
// With decorators - clean and declarative
class UserService {
    @log
    getUser(id: string): User {
        return this.fetchUser(id);
    }
    
    @log
    updateUser(user: User): void {
        this.saveUser(user);
    }
}
```

---

## Decorator Types

TypeScript supports five types of decorators:

| Type | Target | Receives |
|------|--------|----------|
| Class | Class constructor | Constructor function |
| Method | Class method | Target, property key, descriptor |
| Property | Class property | Target, property key |
| Accessor | Getter/setter | Target, property key, descriptor |
| Parameter | Method parameter | Target, property key, parameter index |

---

## Class Decorators

A class decorator is applied to the class constructor. It can observe, modify, or replace a class definition.

### Basic Class Decorator

```typescript
// Simple class decorator that logs when class is defined
function logClass(constructor: Function): void {
    console.log(`Class defined: ${constructor.name}`);
}

@logClass
class MyService {
    // When this class is defined, "Class defined: MyService" is logged
}
```

### Class Decorator that Adds Properties

```typescript
// Add a timestamp property to any class
function addTimestamp<T extends { new(...args: any[]): {} }>(
    constructor: T
) {
    return class extends constructor {
        createdAt = new Date();
    };
}

@addTimestamp
class Document {
    title: string;
    
    constructor(title: string) {
        this.title = title;
    }
}

const doc = new Document("My Doc");
console.log((doc as any).createdAt);  // Date object
```

### Sealed Class Decorator

```typescript
// Prevent modifications to the class
function sealed(constructor: Function): void {
    Object.seal(constructor);
    Object.seal(constructor.prototype);
}

@sealed
class BankAccount {
    balance: number = 0;
}

// Cannot add new properties to BankAccount or its prototype
```

---

## Method Decorators

Method decorators can observe, modify, or replace a method definition.

**Parameters received:**
1. `target` - The prototype of the class (for instance methods) or constructor (for static methods)
2. `propertyKey` - The name of the method
3. `descriptor` - The property descriptor (contains the method)

### Basic Method Decorator

```typescript
function log(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
): void {
    const originalMethod = descriptor.value;
    
    descriptor.value = function(...args: any[]) {
        console.log(`Calling ${propertyKey} with:`, args);
        const result = originalMethod.apply(this, args);
        console.log(`${propertyKey} returned:`, result);
        return result;
    };
}

class Calculator {
    @log
    add(a: number, b: number): number {
        return a + b;
    }
}

const calc = new Calculator();
calc.add(2, 3);
// Logs: Calling add with: [2, 3]
// Logs: add returned: 5
```

### Timing Decorator

```typescript
function timing(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
): void {
    const originalMethod = descriptor.value;
    
    descriptor.value = function(...args: any[]) {
        const start = performance.now();
        const result = originalMethod.apply(this, args);
        const end = performance.now();
        console.log(`${propertyKey} took ${end - start}ms`);
        return result;
    };
}

class DataProcessor {
    @timing
    process(data: number[]): number {
        return data.reduce((sum, n) => sum + n, 0);
    }
}
```

### Error Handling Decorator

```typescript
function catchError(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
): void {
    const originalMethod = descriptor.value;
    
    descriptor.value = function(...args: any[]) {
        try {
            return originalMethod.apply(this, args);
        } catch (error) {
            console.error(`Error in ${propertyKey}:`, error);
            return null;
        }
    };
}

class FileService {
    @catchError
    readFile(path: string): string {
        // If this throws, error is caught and logged
        throw new Error("File not found");
    }
}
```

---

## Property Decorators

Property decorators observe property declarations. They cannot directly modify the property value but can add metadata.

**Parameters received:**
1. `target` - The prototype of the class
2. `propertyKey` - The name of the property

### Basic Property Decorator

```typescript
function required(target: any, propertyKey: string): void {
    // Store metadata about required fields
    const requiredFields = Reflect.getMetadata("required", target) || [];
    requiredFields.push(propertyKey);
    Reflect.defineMetadata("required", requiredFields, target);
}

class User {
    @required
    username: string;
    
    @required
    email: string;
    
    nickname?: string;
}

// Later, validate required fields
function validate(obj: any): boolean {
    const requiredFields = Reflect.getMetadata("required", obj) || [];
    return requiredFields.every((field: string) => obj[field] !== undefined);
}
```

### Property with Getter/Setter

```typescript
function uppercase(target: any, propertyKey: string): void {
    let value: string;
    
    const getter = function() {
        return value;
    };
    
    const setter = function(newVal: string) {
        value = newVal.toUpperCase();
    };
    
    Object.defineProperty(target, propertyKey, {
        get: getter,
        set: setter,
        enumerable: true,
        configurable: true
    });
}

class Person {
    @uppercase
    name: string;
}

const person = new Person();
person.name = "john";
console.log(person.name);  // "JOHN"
```

---

## Accessor Decorators

Accessor decorators are applied to getters or setters.

```typescript
function configurable(value: boolean) {
    return function(
        target: any,
        propertyKey: string,
        descriptor: PropertyDescriptor
    ): void {
        descriptor.configurable = value;
    };
}

class Point {
    private _x: number = 0;
    
    @configurable(false)
    get x(): number {
        return this._x;
    }
    
    set x(value: number) {
        this._x = value;
    }
}
```

---

## Parameter Decorators

Parameter decorators observe parameter declarations. Often used with method decorators to implement validation.

**Parameters received:**
1. `target` - The prototype of the class
2. `propertyKey` - The name of the method
3. `parameterIndex` - The index of the parameter (0-based)

```typescript
function logParameter(
    target: any,
    propertyKey: string,
    parameterIndex: number
): void {
    const existingParams = Reflect.getMetadata("logParams", target, propertyKey) || [];
    existingParams.push(parameterIndex);
    Reflect.defineMetadata("logParams", existingParams, target, propertyKey);
}

class UserController {
    getUser(@logParameter id: string): void {
        // The parameter index is stored as metadata
    }
}
```

### Validation with Parameter Decorators

```typescript
const requiredParams = new Map<string, number[]>();

function required(
    target: any,
    propertyKey: string,
    parameterIndex: number
): void {
    const existing = requiredParams.get(propertyKey) || [];
    existing.push(parameterIndex);
    requiredParams.set(propertyKey, existing);
}

function validate(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
): void {
    const originalMethod = descriptor.value;
    
    descriptor.value = function(...args: any[]) {
        const required = requiredParams.get(propertyKey) || [];
        for (const index of required) {
            if (args[index] === undefined || args[index] === null) {
                throw new Error(`Parameter ${index} is required`);
            }
        }
        return originalMethod.apply(this, args);
    };
}

class OrderService {
    @validate
    createOrder(
        @required userId: string,
        @required productId: string,
        quantity?: number
    ): void {
        console.log("Order created");
    }
}

const service = new OrderService();
service.createOrder("user1", "prod1");     // Works
service.createOrder("user1", undefined);   // Throws: Parameter 1 is required
```

---

## Decorator Factories

A decorator factory is a function that returns a decorator. This allows you to customize the decorator's behavior.

```typescript
// Decorator factory - returns a decorator
function log(prefix: string) {
    // This is the actual decorator
    return function(
        target: any,
        propertyKey: string,
        descriptor: PropertyDescriptor
    ): void {
        const originalMethod = descriptor.value;
        
        descriptor.value = function(...args: any[]) {
            console.log(`[${prefix}] Calling ${propertyKey}`);
            return originalMethod.apply(this, args);
        };
    };
}

class API {
    @log("HTTP")
    fetchData(): void {
        // Logs: [HTTP] Calling fetchData
    }
    
    @log("DB")
    queryDatabase(): void {
        // Logs: [DB] Calling queryDatabase
    }
}
```

### Configurable Retry Decorator

```typescript
function retry(attempts: number, delay: number = 1000) {
    return function(
        target: any,
        propertyKey: string,
        descriptor: PropertyDescriptor
    ): void {
        const originalMethod = descriptor.value;
        
        descriptor.value = async function(...args: any[]) {
            for (let i = 0; i < attempts; i++) {
                try {
                    return await originalMethod.apply(this, args);
                } catch (error) {
                    if (i === attempts - 1) throw error;
                    console.log(`Attempt ${i + 1} failed, retrying...`);
                    await new Promise(r => setTimeout(r, delay));
                }
            }
        };
    };
}

class NetworkService {
    @retry(3, 500)
    async fetchData(): Promise<string> {
        // Will retry up to 3 times with 500ms delay
        return "data";
    }
}
```

---

## Decorator Composition

Multiple decorators can be applied to a single declaration. They are evaluated bottom-up but called top-down.

```typescript
function first() {
    console.log("first(): factory evaluated");
    return function(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
        console.log("first(): decorator called");
    };
}

function second() {
    console.log("second(): factory evaluated");
    return function(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
        console.log("second(): decorator called");
    };
}

class Example {
    @first()
    @second()
    method() {}
}

// Output:
// first(): factory evaluated
// second(): factory evaluated
// second(): decorator called
// first(): decorator called
```

**Evaluation Order:**
1. Decorator factories are evaluated top-to-bottom
2. Decorator functions are called bottom-to-top

---

## Real-World Patterns

### Dependency Injection (NestJS-style)

```typescript
const registry = new Map<string, any>();

function Injectable() {
    return function<T extends { new(...args: any[]): {} }>(constructor: T) {
        registry.set(constructor.name, new constructor());
    };
}

function Inject(serviceName: string) {
    return function(target: any, propertyKey: string) {
        Object.defineProperty(target, propertyKey, {
            get: () => registry.get(serviceName),
            enumerable: true,
            configurable: true
        });
    };
}

@Injectable()
class LoggerService {
    log(message: string): void {
        console.log(message);
    }
}

class UserController {
    @Inject("LoggerService")
    logger: LoggerService;
    
    createUser(): void {
        this.logger.log("User created");
    }
}
```

### Route Decorators (Express-style)

```typescript
const routes: { method: string; path: string; handler: string }[] = [];

function Controller(basePath: string) {
    return function<T extends { new(...args: any[]): {} }>(constructor: T) {
        // Store controller metadata
        Reflect.defineMetadata("basePath", basePath, constructor);
    };
}

function Get(path: string) {
    return function(target: any, propertyKey: string) {
        routes.push({ method: "GET", path, handler: propertyKey });
    };
}

function Post(path: string) {
    return function(target: any, propertyKey: string) {
        routes.push({ method: "POST", path, handler: propertyKey });
    };
}

@Controller("/users")
class UserController {
    @Get("/")
    getAllUsers(): void {
        // Handle GET /users
    }
    
    @Get("/:id")
    getUser(): void {
        // Handle GET /users/:id
    }
    
    @Post("/")
    createUser(): void {
        // Handle POST /users
    }
}
```

### Memoization Decorator

```typescript
function memoize(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
): void {
    const originalMethod = descriptor.value;
    const cache = new Map<string, any>();
    
    descriptor.value = function(...args: any[]) {
        const key = JSON.stringify(args);
        
        if (cache.has(key)) {
            console.log("Cache hit");
            return cache.get(key);
        }
        
        const result = originalMethod.apply(this, args);
        cache.set(key, result);
        return result;
    };
}

class MathService {
    @memoize
    fibonacci(n: number): number {
        if (n <= 1) return n;
        return this.fibonacci(n - 1) + this.fibonacci(n - 2);
    }
}
```

### Validation Decorators (class-validator style)

```typescript
const validations = new Map<string, { property: string; validator: (value: any) => boolean; message: string }[]>();

function MinLength(length: number) {
    return function(target: any, propertyKey: string) {
        const className = target.constructor.name;
        const existing = validations.get(className) || [];
        existing.push({
            property: propertyKey,
            validator: (value: string) => value.length >= length,
            message: `${propertyKey} must be at least ${length} characters`
        });
        validations.set(className, existing);
    };
}

function IsEmail() {
    return function(target: any, propertyKey: string) {
        const className = target.constructor.name;
        const existing = validations.get(className) || [];
        existing.push({
            property: propertyKey,
            validator: (value: string) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value),
            message: `${propertyKey} must be a valid email`
        });
        validations.set(className, existing);
    };
}

function validateObject<T extends object>(obj: T): string[] {
    const errors: string[] = [];
    const className = obj.constructor.name;
    const rules = validations.get(className) || [];
    
    for (const rule of rules) {
        const value = (obj as any)[rule.property];
        if (!rule.validator(value)) {
            errors.push(rule.message);
        }
    }
    
    return errors;
}

class CreateUserDto {
    @MinLength(3)
    username: string;
    
    @IsEmail()
    email: string;
}

const dto = new CreateUserDto();
dto.username = "ab";
dto.email = "invalid";

const errors = validateObject(dto);
// ["username must be at least 3 characters", "email must be a valid email"]
```

---

## Decorator Metadata (reflect-metadata)

The `reflect-metadata` library enables rich metadata reflection. Install it:

```
npm install reflect-metadata
```

Then import at the top of your entry file:

```typescript
import "reflect-metadata";
```

### Using Metadata

```typescript
import "reflect-metadata";

function type(target: any, propertyKey: string): void {
    const typeInfo = Reflect.getMetadata("design:type", target, propertyKey);
    console.log(`${propertyKey} type: ${typeInfo.name}`);
}

class Example {
    @type
    name: string;  // Logs: name type: String
    
    @type
    count: number;  // Logs: count type: Number
}
```

### Common Metadata Keys

| Key | Description |
|-----|-------------|
| `design:type` | Type of property |
| `design:paramtypes` | Types of method parameters |
| `design:returntype` | Return type of method |

---

## Summary

| Decorator Type | Use Case | Example |
|---------------|----------|---------|
| Class | Modify class behavior | `@Injectable()`, `@Controller()` |
| Method | Wrap method logic | `@log`, `@timing`, `@memoize` |
| Property | Add metadata | `@required`, `@MinLength(3)` |
| Accessor | Configure getter/setter | `@configurable(false)` |
| Parameter | Mark parameters | `@Inject()`, `@Body()` |

**Key Points:**
- Enable `experimentalDecorators` in tsconfig.json
- Decorator factories allow customization
- Multiple decorators execute bottom-to-top
- Use with reflect-metadata for rich type information
- Common in Angular, NestJS, TypeORM
