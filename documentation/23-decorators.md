# 23. Decorators in TypeScript

[<- Previous: Closures & Callbacks](./22-closures-callbacks.md) | [Next: Advanced Types ->](./24-advanced-types.md)

**Quick Reference:** [Decorators Cheatsheet](../cheatsheets/decorators-cheatsheet.md)

---

## What Are Decorators?

Decorators are special functions that can modify classes, methods, properties, or parameters at design time. They are widely used in frameworks like Angular, NestJS, and TypeORM.

**Visual explanation:**
```
[Without Decorators]

  class UserService {
      getUser(id) {
          console.log("Starting...");   <-- Boilerplate in every method
          const result = fetch(id);
          console.log("Done");
          return result;
      }
  }


[With Decorators]

  class UserService {
      @log                              <-- Decorator adds behavior
      getUser(id) {
          return fetch(id);             <-- Clean method, no boilerplate
      }
  }

  The @log decorator automatically adds logging!
```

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
    // Repeat for every method... tedious and error-prone!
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

// The @log decorator adds logging automatically!
// Output when calling getUser("123"):
// Calling getUser with: ["123"]
// getUser returned: { id: "123", name: "Alice" }
```

---

## Decorator Types

TypeScript supports five types of decorators:

```
[Where Decorators Can Be Applied]

  @ClassDecorator                   <-- On the class
  class Example {
  
      @PropertyDecorator            <-- On a property
      name: string;
      
      @AccessorDecorator            <-- On a getter/setter
      get value() { }
      
      @MethodDecorator              <-- On a method
      doWork(
          @ParameterDecorator       <-- On a parameter
          input: string
      ) { }
  }
```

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

**General Syntax:**
```typescript
function decoratorName(constructor: Function): void {
    // Modify or observe the constructor
}

@decoratorName
class MyClass { }
```

### Basic Class Decorator

```typescript
// Simple class decorator that logs when class is defined
function logClass(constructor: Function): void {
    console.log(`Class defined: ${constructor.name}`);
}

@logClass
class MyService {
    // Class body
}
// Output (when class is defined): Class defined: MyService

@logClass
class AnotherService {
    // Class body
}
// Output (when class is defined): Class defined: AnotherService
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
console.log(doc.title);
// Output: My Doc

console.log((doc as any).createdAt);
// Output: 2024-01-15T10:30:00.000Z (current date/time)

const doc2 = new Document("Another Doc");
console.log((doc2 as any).createdAt);
// Output: 2024-01-15T10:30:05.000Z (different timestamp)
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
try {
    (BankAccount.prototype as any).newMethod = () => {};
} catch (e) {
    console.log("Cannot modify sealed class");
}
// Output: Cannot modify sealed class (in strict mode)
```

---

## Method Decorators

Method decorators can observe, modify, or replace a method definition.

**General Syntax:**
```typescript
function decoratorName(
    target: any,           // Class prototype (or constructor for static)
    propertyKey: string,   // Method name
    descriptor: PropertyDescriptor  // Contains the method
): void {
    // Modify descriptor.value to wrap/replace the method
}
```

**Parameters received:**
1. `target` - The prototype of the class (for instance methods) or constructor (for static methods)
2. `propertyKey` - The name of the method
3. `descriptor` - The property descriptor (contains the method in `descriptor.value`)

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
    
    @log
    multiply(a: number, b: number): number {
        return a * b;
    }
}

const calc = new Calculator();

calc.add(2, 3);
// Output: Calling add with: [2, 3]
// Output: add returned: 5

calc.multiply(4, 5);
// Output: Calling multiply with: [4, 5]
// Output: multiply returned: 20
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
        console.log(`${propertyKey} took ${(end - start).toFixed(2)}ms`);
        return result;
    };
}

class DataProcessor {
    @timing
    process(data: number[]): number {
        // Simulate some work
        let sum = 0;
        for (const n of data) {
            sum += n;
        }
        return sum;
    }
}

const processor = new DataProcessor();
const result = processor.process([1, 2, 3, 4, 5]);
// Output: process took 0.05ms

console.log("Sum:", result);
// Output: Sum: 15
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
            console.error(`Error in ${propertyKey}:`, (error as Error).message);
            return null;
        }
    };
}

class FileService {
    @catchError
    readFile(path: string): string {
        // Simulate an error
        throw new Error("File not found");
    }
    
    @catchError
    parseJSON(json: string): object {
        return JSON.parse(json);
    }
}

const fileService = new FileService();

const content = fileService.readFile("missing.txt");
// Output: Error in readFile: File not found
console.log("Result:", content);
// Output: Result: null

const parsed = fileService.parseJSON('{"valid": true}');
console.log("Parsed:", parsed);
// Output: Parsed: { valid: true }

const invalid = fileService.parseJSON("not json");
// Output: Error in parseJSON: Unexpected token 'o' at position 1
console.log("Invalid result:", invalid);
// Output: Invalid result: null
```

---

## Property Decorators

Property decorators observe property declarations. They cannot directly modify the property value but can add metadata or define getters/setters.

**General Syntax:**
```typescript
function decoratorName(
    target: any,        // Class prototype
    propertyKey: string // Property name
): void {
    // Add metadata or define property behavior
}
```

**Parameters received:**
1. `target` - The prototype of the class
2. `propertyKey` - The name of the property

### Basic Property Decorator

```typescript
function logProperty(target: any, propertyKey: string): void {
    console.log(`Property decorated: ${propertyKey}`);
}

class User {
    @logProperty
    username: string;
    
    @logProperty
    email: string;
    
    nickname?: string;  // No decorator
}
// Output (when class is defined): Property decorated: username
// Output (when class is defined): Property decorated: email
```

### Property with Getter/Setter

You can use property decorators to define custom getters and setters:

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
    
    @uppercase
    city: string;
}

const person = new Person();

person.name = "john doe";
console.log(person.name);
// Output: JOHN DOE

person.city = "new york";
console.log(person.city);
// Output: NEW YORK
```

---

## Accessor Decorators

Accessor decorators are applied to getters or setters. They receive the same parameters as method decorators.

**General Syntax:**
```typescript
function decoratorName(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
): void {
    // Modify the getter/setter behavior
}
```

```typescript
function logAccess(prefix: string) {
    return function(
        target: any,
        propertyKey: string,
        descriptor: PropertyDescriptor
    ): void {
        const originalGetter = descriptor.get;
        const originalSetter = descriptor.set;
        
        if (originalGetter) {
            descriptor.get = function() {
                const value = originalGetter.call(this);
                console.log(`[${prefix}] Getting ${propertyKey}: ${value}`);
                return value;
            };
        }
        
        if (originalSetter) {
            descriptor.set = function(value: any) {
                console.log(`[${prefix}] Setting ${propertyKey} to: ${value}`);
                originalSetter.call(this, value);
            };
        }
    };
}

class Point {
    private _x: number = 0;
    private _y: number = 0;
    
    @logAccess("Point")
    get x(): number {
        return this._x;
    }
    
    set x(value: number) {
        this._x = value;
    }
    
    @logAccess("Point")
    get y(): number {
        return this._y;
    }
    
    set y(value: number) {
        this._y = value;
    }
}

const point = new Point();

point.x = 10;
// Output: [Point] Setting x to: 10

console.log(point.x);
// Output: [Point] Getting x: 10
// Output: 10

point.y = 20;
// Output: [Point] Setting y to: 20
```

---

## Parameter Decorators

Parameter decorators observe parameter declarations. They are often used with method decorators to implement validation or dependency injection.

**General Syntax:**
```typescript
function decoratorName(
    target: any,           // Class prototype
    propertyKey: string,   // Method name
    parameterIndex: number // Parameter position (0-based)
): void {
    // Store metadata about the parameter
}
```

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
    console.log(`Parameter ${parameterIndex} of ${propertyKey} decorated`);
}

class UserController {
    getUser(
        @logParameter id: string,
        @logParameter includeDetails: boolean
    ): void {
        console.log(`Getting user ${id}`);
    }
}
// Output (when class is defined): Parameter 0 of getUser decorated
// Output (when class is defined): Parameter 1 of getUser decorated

const controller = new UserController();
controller.getUser("123", true);
// Output: Getting user 123
```

### Validation with Parameter Decorators

Combine parameter and method decorators for powerful validation:

```typescript
const requiredParams = new Map<string, number[]>();

// Parameter decorator: marks a parameter as required
function required(
    target: any,
    propertyKey: string,
    parameterIndex: number
): void {
    const existing = requiredParams.get(propertyKey) || [];
    existing.push(parameterIndex);
    requiredParams.set(propertyKey, existing);
}

// Method decorator: validates required parameters
function validate(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
): void {
    const originalMethod = descriptor.value;
    
    descriptor.value = function(...args: any[]) {
        const requiredIndexes = requiredParams.get(propertyKey) || [];
        for (const index of requiredIndexes) {
            if (args[index] === undefined || args[index] === null) {
                throw new Error(`Parameter at index ${index} is required`);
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
        console.log(`Order created: ${userId} - ${productId} x${quantity || 1}`);
    }
}

const service = new OrderService();

service.createOrder("user1", "prod1");
// Output: Order created: user1 - prod1 x1

service.createOrder("user1", "prod1", 5);
// Output: Order created: user1 - prod1 x5

try {
    service.createOrder("user1", undefined as any);
} catch (e) {
    console.log((e as Error).message);
}
// Output: Parameter at index 1 is required
```

---

## Decorator Factories

A decorator factory is a function that returns a decorator. This allows you to customize the decorator's behavior with parameters.

**General Syntax:**
```typescript
function decoratorFactory(param: Type) {    // Factory function
    return function(target, key, desc) {    // Actual decorator
        // Use param here
    };
}

@decoratorFactory("value")  // Call factory with argument
class MyClass { }
```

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
            const result = originalMethod.apply(this, args);
            console.log(`[${prefix}] ${propertyKey} completed`);
            return result;
        };
    };
}

class API {
    @log("HTTP")
    fetchData(): string {
        return "data";
    }
    
    @log("DB")
    queryDatabase(): string {
        return "records";
    }
    
    @log("CACHE")
    getFromCache(): string {
        return "cached";
    }
}

const api = new API();

api.fetchData();
// Output: [HTTP] Calling fetchData
// Output: [HTTP] fetchData completed

api.queryDatabase();
// Output: [DB] Calling queryDatabase
// Output: [DB] queryDatabase completed

api.getFromCache();
// Output: [CACHE] Calling getFromCache
// Output: [CACHE] getFromCache completed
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
                    console.log(`Attempt ${i + 1} failed, retrying in ${delay}ms...`);
                    await new Promise(r => setTimeout(r, delay));
                }
            }
        };
    };
}

class NetworkService {
    private failCount = 0;
    
    @retry(3, 500)
    async fetchData(): Promise<string> {
        this.failCount++;
        if (this.failCount < 3) {
            throw new Error("Network error");
        }
        return "Success!";
    }
}

const network = new NetworkService();

try {
    const result = await network.fetchData();
    console.log("Result:", result);
} catch (e) {
    console.log("All retries failed:", (e as Error).message);
}
// Output: Attempt 1 failed, retrying in 500ms...
// Output: Attempt 2 failed, retrying in 500ms...
// Output: Result: Success!
```

---

## Decorator Composition

Multiple decorators can be applied to a single declaration. Understanding the order of execution is important.

**Execution Order:**
```
  @first()    <-- Factory evaluated 1st
  @second()   <-- Factory evaluated 2nd
  @third()    <-- Factory evaluated 3rd
  method() { }
  
  But decorators are CALLED in reverse order:
  third() called  -> second() called -> first() called
  (bottom-up)
```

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

// Output (in order):
// first(): factory evaluated
// second(): factory evaluated
// second(): decorator called
// first(): decorator called
```

**Key Points:**
1. Decorator factories are evaluated **top-to-bottom**
2. Decorator functions are called **bottom-to-top**
3. Think of it like layers wrapping the method: innermost (bottom) applied first

---

## Real-World Patterns

### Dependency Injection (NestJS-style)

Decorators are commonly used for dependency injection in frameworks:

```typescript
const registry = new Map<string, any>();

// Class decorator: registers a service as injectable
function Injectable() {
    return function<T extends { new(...args: any[]): {} }>(constructor: T) {
        console.log(`Registering ${constructor.name}`);
        registry.set(constructor.name, new constructor());
    };
}

// Property decorator: injects a registered service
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
        console.log(`[LOG] ${message}`);
    }
}
// Output: Registering LoggerService

@Injectable()
class DatabaseService {
    query(sql: string): string {
        return `Results for: ${sql}`;
    }
}
// Output: Registering DatabaseService

class UserController {
    @Inject("LoggerService")
    logger!: LoggerService;
    
    @Inject("DatabaseService")
    db!: DatabaseService;
    
    createUser(name: string): void {
        this.logger.log(`Creating user: ${name}`);
        const result = this.db.query(`INSERT INTO users VALUES ('${name}')`);
        this.logger.log(result);
    }
}

const controller = new UserController();
controller.createUser("Alice");
// Output: [LOG] Creating user: Alice
// Output: [LOG] Results for: INSERT INTO users VALUES ('Alice')
```

### Route Decorators (Express-style)

Web frameworks use decorators to define routes declaratively:

```typescript
const routes: { method: string; path: string; handler: string; controller: string }[] = [];

function Controller(basePath: string) {
    return function<T extends { new(...args: any[]): {} }>(constructor: T) {
        console.log(`Registering controller at ${basePath}`);
        // Update all routes for this controller with the base path
        routes.forEach(route => {
            if (route.controller === constructor.name) {
                route.path = basePath + route.path;
            }
        });
    };
}

function Get(path: string) {
    return function(target: any, propertyKey: string) {
        routes.push({ 
            method: "GET", 
            path, 
            handler: propertyKey,
            controller: target.constructor.name 
        });
    };
}

function Post(path: string) {
    return function(target: any, propertyKey: string) {
        routes.push({ 
            method: "POST", 
            path, 
            handler: propertyKey,
            controller: target.constructor.name 
        });
    };
}

@Controller("/users")
class UserController {
    @Get("/")
    getAllUsers(): void {
        console.log("Getting all users");
    }
    
    @Get("/:id")
    getUser(): void {
        console.log("Getting single user");
    }
    
    @Post("/")
    createUser(): void {
        console.log("Creating user");
    }
}
// Output: Registering controller at /users

// Show registered routes
console.log("Registered routes:");
routes.forEach(r => console.log(`  ${r.method} ${r.path} -> ${r.handler}`));
// Output: Registered routes:
// Output:   GET /users/ -> getAllUsers
// Output:   GET /users/:id -> getUser
// Output:   POST /users/ -> createUser
```

### Memoization Decorator

Cache expensive computation results:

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
            console.log(`[Cache HIT] ${propertyKey}(${args})`);
            return cache.get(key);
        }
        
        console.log(`[Cache MISS] ${propertyKey}(${args}) - computing...`);
        const result = originalMethod.apply(this, args);
        cache.set(key, result);
        return result;
    };
}

class MathService {
    @memoize
    factorial(n: number): number {
        if (n <= 1) return 1;
        return n * this.factorial(n - 1);
    }
    
    @memoize
    fibonacci(n: number): number {
        if (n <= 1) return n;
        return this.fibonacci(n - 1) + this.fibonacci(n - 2);
    }
}

const math = new MathService();

console.log(math.factorial(5));
// Output: [Cache MISS] factorial(5) - computing...
// Output: [Cache MISS] factorial(4) - computing...
// ... (and so on for each level)
// Output: 120

console.log(math.factorial(5));
// Output: [Cache HIT] factorial(5)
// Output: 120

console.log(math.factorial(6));
// Output: [Cache MISS] factorial(6) - computing...
// Output: [Cache HIT] factorial(5)  (reuses cached result!)
// Output: 720
```

### Validation Decorators (class-validator style)

Build a reusable validation system with decorators:

```typescript
type ValidationRule = {
    property: string;
    validator: (value: any) => boolean;
    message: string;
};

const validations = new Map<string, ValidationRule[]>();

function MinLength(length: number) {
    return function(target: any, propertyKey: string) {
        const className = target.constructor.name;
        const existing = validations.get(className) || [];
        existing.push({
            property: propertyKey,
            validator: (value: string) => value && value.length >= length,
            message: `${propertyKey} must be at least ${length} characters`
        });
        validations.set(className, existing);
    };
}

function MaxLength(length: number) {
    return function(target: any, propertyKey: string) {
        const className = target.constructor.name;
        const existing = validations.get(className) || [];
        existing.push({
            property: propertyKey,
            validator: (value: string) => value && value.length <= length,
            message: `${propertyKey} must be at most ${length} characters`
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
    @MaxLength(20)
    username!: string;
    
    @IsEmail()
    email!: string;
}

// Valid input
const validUser = new CreateUserDto();
validUser.username = "alice";
validUser.email = "alice@example.com";

console.log("Errors:", validateObject(validUser));
// Output: Errors: []

// Invalid input
const invalidUser = new CreateUserDto();
invalidUser.username = "ab";
invalidUser.email = "not-an-email";

console.log("Errors:", validateObject(invalidUser));
// Output: Errors: [
//   "username must be at least 3 characters",
//   "email must be a valid email"
// ]
```

---

## Decorator Metadata (reflect-metadata)

The `reflect-metadata` library enables rich metadata reflection, allowing you to get type information at runtime.

**Installation:**
```bash
npm install reflect-metadata
```

Then import at the top of your entry file:

```typescript
import "reflect-metadata";
```

### Using Metadata

```typescript
import "reflect-metadata";

function logType(target: any, propertyKey: string): void {
    const typeInfo = Reflect.getMetadata("design:type", target, propertyKey);
    console.log(`${propertyKey} type: ${typeInfo.name}`);
}

class Example {
    @logType
    name!: string;
    // Output (when class is defined): name type: String
    
    @logType
    count!: number;
    // Output (when class is defined): count type: Number
    
    @logType
    active!: boolean;
    // Output (when class is defined): active type: Boolean
    
    @logType
    createdAt!: Date;
    // Output (when class is defined): createdAt type: Date
}
```

### Common Metadata Keys

| Key | Description | Example |
|-----|-------------|----------|
| `design:type` | Type of property | `String`, `Number`, `Date` |
| `design:paramtypes` | Types of method parameters | `[String, Number]` |
| `design:returntype` | Return type of method | `Promise` |

---

## Summary

| Decorator Type | What It Decorates | Common Use Cases | Example |
|---------------|-------------------|------------------|---------|
| Class | Class constructor | DI, routing, validation | `@Injectable()`, `@Controller()` |
| Method | Class method | Logging, timing, caching | `@log`, `@timing`, `@memoize` |
| Property | Class property | Validation rules, metadata | `@MinLength(3)`, `@IsEmail()` |
| Accessor | Getter/setter | Computed properties | `@configurable(false)` |
| Parameter | Method parameter | Validation, injection | `@required`, `@Body()` |

**Key Points:**
- Enable `experimentalDecorators: true` in tsconfig.json
- Decorator factories allow customization with parameters
- Multiple decorators execute bottom-to-top (innermost first)
- Use `reflect-metadata` for runtime type information
- Commonly used in Angular, NestJS, TypeORM, and similar frameworks
- Decorators are evaluated at class definition time, not at runtime
