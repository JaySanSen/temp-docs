# Decorators Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [Decorators](../documentation/23-decorators.md)

Quick reference for TypeScript decorators.

---

## What Problem Decorators Solve

Without decorators, you repeat cross-cutting concerns (logging, validation, caching) in every method. Decorators let you declare behavior once and apply it anywhere.

```typescript
// Before: repetitive
class Service {
    getData() {
        console.log("Calling getData");  // Repeated everywhere
        // ...
    }
}

// After: declarative
class Service {
    @log
    getData() { /* ... */ }
}
```

---

## Enable Decorators

```json
// tsconfig.json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

---

## Decorator Types

| Type | Applied To | Parameters |
|------|------------|------------|
| Class | `@dec class X {}` | constructor |
| Method | `@dec method() {}` | target, key, descriptor |
| Property | `@dec prop: T` | target, key |
| Accessor | `@dec get x() {}` | target, key, descriptor |
| Parameter | `method(@dec p: T)` | target, key, index |

---

## Class Decorator

```typescript
function sealed(constructor: Function) {
    Object.seal(constructor);
    Object.seal(constructor.prototype);
}

@sealed
class User {}
```

### Add Properties

```typescript
function addId<T extends { new(...args: any[]): {} }>(ctor: T) {
    return class extends ctor {
        id = Math.random().toString(36);
    };
}

@addId
class Entity {}
// new Entity() has .id property
```

---

## Method Decorator

```typescript
function log(
    target: any,
    key: string,
    descriptor: PropertyDescriptor
) {
    const original = descriptor.value;
    
    descriptor.value = function(...args: any[]) {
        console.log(`${key} called with:`, args);
        return original.apply(this, args);
    };
}

class API {
    @log
    fetch(url: string) { /* ... */ }
}
```

### Timing

```typescript
function timing(target: any, key: string, desc: PropertyDescriptor) {
    const original = desc.value;
    
    desc.value = function(...args: any[]) {
        const start = Date.now();
        const result = original.apply(this, args);
        console.log(`${key}: ${Date.now() - start}ms`);
        return result;
    };
}
```

### Error Handling

```typescript
function catchError(target: any, key: string, desc: PropertyDescriptor) {
    const original = desc.value;
    
    desc.value = function(...args: any[]) {
        try {
            return original.apply(this, args);
        } catch (e) {
            console.error(`${key} error:`, e);
            return null;
        }
    };
}
```

---

## Property Decorator

```typescript
function uppercase(target: any, key: string) {
    let value: string;
    
    Object.defineProperty(target, key, {
        get: () => value,
        set: (v: string) => { value = v.toUpperCase(); }
    });
}

class Person {
    @uppercase
    name: string;
}

const p = new Person();
p.name = "john";  // Stored as "JOHN"
```

---

## Parameter Decorator

```typescript
function logParam(target: any, key: string, index: number) {
    console.log(`Param ${index} of ${key} decorated`);
}

class Controller {
    getUser(@logParam id: string) {}
}
```

---

## Decorator Factory

Returns a decorator with configuration:

```typescript
function log(prefix: string) {
    return function(target: any, key: string, desc: PropertyDescriptor) {
        const original = desc.value;
        desc.value = function(...args: any[]) {
            console.log(`[${prefix}] ${key}`);
            return original.apply(this, args);
        };
    };
}

class Service {
    @log("DB")
    query() {}  // Logs: [DB] query
    
    @log("HTTP")
    fetch() {}  // Logs: [HTTP] fetch
}
```

### Retry Factory

```typescript
function retry(attempts: number, delay = 1000) {
    return function(target: any, key: string, desc: PropertyDescriptor) {
        const original = desc.value;
        
        desc.value = async function(...args: any[]) {
            for (let i = 0; i < attempts; i++) {
                try {
                    return await original.apply(this, args);
                } catch (e) {
                    if (i === attempts - 1) throw e;
                    await new Promise(r => setTimeout(r, delay));
                }
            }
        };
    };
}

class API {
    @retry(3, 500)
    async fetch() { /* ... */ }
}
```

---

## Decorator Composition

Multiple decorators execute bottom-to-top:

```typescript
class Example {
    @first    // Called second
    @second   // Called first
    method() {}
}
```

---

## Common Patterns

### Memoize

```typescript
function memoize(target: any, key: string, desc: PropertyDescriptor) {
    const original = desc.value;
    const cache = new Map();
    
    desc.value = function(...args: any[]) {
        const cacheKey = JSON.stringify(args);
        if (cache.has(cacheKey)) return cache.get(cacheKey);
        const result = original.apply(this, args);
        cache.set(cacheKey, result);
        return result;
    };
}
```

### Debounce

```typescript
function debounce(ms: number) {
    return function(target: any, key: string, desc: PropertyDescriptor) {
        const original = desc.value;
        let timeout: ReturnType<typeof setTimeout>;
        
        desc.value = function(...args: any[]) {
            clearTimeout(timeout);
            timeout = setTimeout(() => original.apply(this, args), ms);
        };
    };
}
```

### Readonly

```typescript
function readonly(target: any, key: string, desc: PropertyDescriptor) {
    desc.writable = false;
}

class Config {
    @readonly
    getVersion() { return "1.0.0"; }
}
```

### Deprecated

```typescript
function deprecated(message: string) {
    return function(target: any, key: string, desc: PropertyDescriptor) {
        const original = desc.value;
        desc.value = function(...args: any[]) {
            console.warn(`DEPRECATED: ${key} - ${message}`);
            return original.apply(this, args);
        };
    };
}

class API {
    @deprecated("Use fetchV2 instead")
    fetch() {}
}
```

---

## Framework Examples

### Angular-style

```typescript
@Component({
    selector: "app-user",
    template: "<div>{{name}}</div>"
})
class UserComponent {
    @Input() name: string;
    @Output() selected = new EventEmitter();
}
```

### NestJS-style

```typescript
@Controller("/users")
class UserController {
    @Get("/:id")
    getUser(@Param("id") id: string) {}
    
    @Post("/")
    createUser(@Body() dto: CreateUserDto) {}
}

@Injectable()
class UserService {}
```

### TypeORM-style

```typescript
@Entity()
class User {
    @PrimaryGeneratedColumn()
    id: number;
    
    @Column()
    name: string;
    
    @OneToMany(() => Post, post => post.author)
    posts: Post[];
}
```

---

## Metadata (reflect-metadata)

```typescript
import "reflect-metadata";

function logType(target: any, key: string) {
    const type = Reflect.getMetadata("design:type", target, key);
    console.log(`${key}: ${type.name}`);
}

class Example {
    @logType
    name: string;  // Logs: name: String
}
```

| Metadata Key | Returns |
|--------------|---------|
| `design:type` | Property type |
| `design:paramtypes` | Parameter types array |
| `design:returntype` | Return type |

---

## Quick Reference

```typescript
// Class
function Dec(ctor: Function) {}
@Dec class X {}

// Method
function Dec(t: any, k: string, d: PropertyDescriptor) {}
class X { @Dec m() {} }

// Property
function Dec(t: any, k: string) {}
class X { @Dec p: string }

// Parameter
function Dec(t: any, k: string, i: number) {}
class X { m(@Dec p: string) {} }

// Factory
function Dec(config: any) {
    return function(t: any, k: string, d: PropertyDescriptor) {};
}
@Dec({ option: true })
```

---

## Key Points

- Enable with `experimentalDecorators: true`
- Factories allow configuration
- Multiple decorators: bottom-to-top execution
- Use for cross-cutting concerns
- Common in Angular, NestJS, TypeORM
