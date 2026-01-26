# 13. OOP - Object-Oriented Programming

[<- Previous: Generics](./12-generics.md) | [Next: Modules ->](./14-modules.md)

**Quick Reference:** [OOP Cheatsheet](../cheatsheets/oop-cheatsheet.md)

---

## Overview

TypeScript provides full support for object-oriented programming with classes, inheritance, interfaces, and access modifiers.

**The Four Pillars of OOP:**
- **Encapsulation**: Hide internal details, expose only what's needed (private/public)
- **Abstraction**: Hide complexity behind simple interfaces (abstract classes)
- **Inheritance**: Create new classes based on existing ones (extends)
- **Polymorphism**: Same interface, different implementations

---

## Classes

Classes are blueprints for creating objects. They bundle data (properties) and behavior (methods) together:

### Basic Class

```typescript
class Person {
    name: string;
    age: number;
    
    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }
    
    greet(): void {
        console.log(`Hello, I'm ${this.name}`);
    }
}

const person = new Person("Alex", 25);
person.greet();  // "Hello, I'm Alex"
```

### Shorthand Constructor

TypeScript allows you to declare and initialize properties directly in the constructor parameters. Add an access modifier (public/private/protected) to auto-create the property:

```typescript
class Person {
    constructor(
        public name: string,
        public age: number
    ) {}
    // Properties are automatically created and assigned
}

const person = new Person("Alex", 25);
console.log(person.name);  // "Alex"
```

---

## Access Modifiers

Access modifiers control where properties and methods can be accessed from:

| Modifier | Class | Subclass | Outside |
|----------|-------|----------|--------|
| `public` | Yes | Yes | Yes |
| `protected` | Yes | Yes | No |
| `private` | Yes | No | No |
| `readonly` | Write once in constructor |

### public (default)

```typescript
class Person {
    public name: string;  // Accessible everywhere
    
    constructor(name: string) {
        this.name = name;
    }
}

const p = new Person("Alex");
console.log(p.name);  // OK
```

### private

```typescript
class BankAccount {
    private balance: number = 0;
    
    deposit(amount: number): void {
        this.balance += amount;
    }
    
    getBalance(): number {
        return this.balance;
    }
}

const account = new BankAccount();
account.deposit(100);
console.log(account.getBalance());  // 100
// console.log(account.balance);    // Error: private
```

### protected

```typescript
class Animal {
    protected species: string;
    
    constructor(species: string) {
        this.species = species;
    }
}

class Dog extends Animal {
    bark(): void {
        console.log(`${this.species} says woof!`);  // OK in subclass
    }
}

const dog = new Dog("Canine");
dog.bark();  // "Canine says woof!"
// console.log(dog.species);  // Error: protected
```

### readonly

```typescript
class Config {
    readonly apiUrl: string;
    
    constructor(apiUrl: string) {
        this.apiUrl = apiUrl;  // OK: Can set in constructor
    }
    
    updateUrl(newUrl: string): void {
        // this.apiUrl = newUrl;  // Error: readonly
    }
}
```

---

## Getters and Setters

Getters and setters let you control access to properties. They look like properties but execute code when read/written:

```typescript
class Circle {
    private _radius: number;
    
    constructor(radius: number) {
        this._radius = radius;
    }
    
    // Getter
    get radius(): number {
        return this._radius;
    }
    
    // Setter with validation
    set radius(value: number) {
        if (value <= 0) {
            throw new Error("Radius must be positive");
        }
        this._radius = value;
    }
    
    // Computed property (getter only)
    get area(): number {
        return Math.PI * this._radius ** 2;
    }
}

const circle = new Circle(5);
console.log(circle.radius);  // 5
console.log(circle.area);    // ~78.54

circle.radius = 10;          // Uses setter
console.log(circle.area);    // ~314.16
```

---

## Inheritance

Inheritance lets a class extend another class, inheriting its properties and methods. Use `extends` keyword and `super()` to call the parent constructor:

```typescript
class Animal {
    constructor(public name: string) {}
    
    move(): void {
        console.log(`${this.name} is moving`);
    }
    
    speak(): void {
        console.log(`${this.name} makes a sound`);
    }
}

class Dog extends Animal {
    constructor(name: string, public breed: string) {
        super(name);  // Call parent constructor
    }
    
    // Override method
    speak(): void {
        console.log(`${this.name} barks!`);
    }
    
    // New method
    fetch(): void {
        console.log(`${this.name} fetches the ball`);
    }
}

class Cat extends Animal {
    speak(): void {
        console.log(`${this.name} meows!`);
    }
}

const dog = new Dog("Buddy", "Golden Retriever");
dog.move();   // "Buddy is moving" (inherited)
dog.speak();  // "Buddy barks!" (overridden)
dog.fetch();  // "Buddy fetches the ball"

const cat = new Cat("Whiskers");
cat.speak();  // "Whiskers meows!"
```

---

## Abstract Classes

Abstract classes define a contract that subclasses must follow. They cannot be instantiated directly - only subclassed. Use them to define common behavior with some methods left for subclasses to implement:

Cannot be instantiated directly - must be subclassed:

```typescript
abstract class Shape {
    constructor(public color: string) {}
    
    // Abstract method - must be implemented by subclasses
    abstract getArea(): number;
    
    // Regular method - inherited by subclasses
    describe(): void {
        console.log(`A ${this.color} shape with area ${this.getArea()}`);
    }
}

class Circle extends Shape {
    constructor(color: string, public radius: number) {
        super(color);
    }
    
    getArea(): number {
        return Math.PI * this.radius ** 2;
    }
}

class Rectangle extends Shape {
    constructor(
        color: string,
        public width: number,
        public height: number
    ) {
        super(color);
    }
    
    getArea(): number {
        return this.width * this.height;
    }
}

// const shape = new Shape("red");  // Error: Cannot instantiate abstract

const circle = new Circle("red", 5);
circle.describe();  // "A red shape with area 78.54..."

const rect = new Rectangle("blue", 4, 6);
rect.describe();  // "A blue shape with area 24"
```

---

## Static Members

Static members belong to the class itself, not to instances. Access them using the class name. Use for utility functions or shared constants:

Belong to the class, not instances:

```typescript
class MathUtils {
    static PI: number = 3.14159;
    
    static add(a: number, b: number): number {
        return a + b;
    }
    
    static circleArea(radius: number): number {
        return this.PI * radius ** 2;
    }
}

// Access without creating instance
console.log(MathUtils.PI);           // 3.14159
console.log(MathUtils.add(2, 3));    // 5
console.log(MathUtils.circleArea(5)); // ~78.54

// Cannot access on instance
const utils = new MathUtils();
// console.log(utils.PI);  // Error
```

### Static Factory Pattern

```typescript
class User {
    private constructor(
        public id: number,
        public name: string
    ) {}
    
    static create(name: string): User {
        const id = Math.floor(Math.random() * 10000);
        return new User(id, name);
    }
    
    static createGuest(): User {
        return new User(0, "Guest");
    }
}

const user = User.create("Alex");
const guest = User.createGuest();
```

---

## Implementing Interfaces

```typescript
interface Printable {
    print(): void;
}

interface Saveable {
    save(): boolean;
}

class Document implements Printable, Saveable {
    constructor(public content: string) {}
    
    print(): void {
        console.log(this.content);
    }
    
    save(): boolean {
        console.log("Saving document...");
        return true;
    }
}

// Interface as type
function process(item: Printable): void {
    item.print();
}

const doc = new Document("Hello World");
process(doc);  // "Hello World"
```

---

## Polymorphism

Polymorphism means "many forms". The same method name can have different implementations in different classes. This lets you treat different objects uniformly:

```typescript
abstract class Employee {
    constructor(public name: string) {}
    abstract calculatePay(): number;
}

class FullTimeEmployee extends Employee {
    constructor(name: string, private salary: number) {
        super(name);
    }
    
    calculatePay(): number {
        return this.salary / 12;  // Monthly pay
    }
}

class ContractEmployee extends Employee {
    constructor(
        name: string,
        private hourlyRate: number,
        private hoursWorked: number
    ) {
        super(name);
    }
    
    calculatePay(): number {
        return this.hourlyRate * this.hoursWorked;
    }
}

// Polymorphism in action
const employees: Employee[] = [
    new FullTimeEmployee("employee1", 120000),
    new ContractEmployee("employee2", 50, 160)
];

for (const emp of employees) {
    console.log(`${emp.name}: $${emp.calculatePay()}`);
}
// employee1: $10000
// employee2: $8000
```

---

## Composition Over Inheritance

```typescript
// Instead of deep inheritance, compose behaviors

interface Logger {
    log(message: string): void;
}

interface Validator {
    validate(data: any): boolean;
}

class ConsoleLogger implements Logger {
    log(message: string): void {
        console.log(`[LOG] ${message}`);
    }
}

class DataValidator implements Validator {
    validate(data: any): boolean {
        return data !== null && data !== undefined;
    }
}

class DataService {
    constructor(
        private logger: Logger,
        private validator: Validator
    ) {}
    
    process(data: any): void {
        if (this.validator.validate(data)) {
            this.logger.log("Processing valid data");
        } else {
            this.logger.log("Invalid data rejected");
        }
    }
}

const service = new DataService(
    new ConsoleLogger(),
    new DataValidator()
);

service.process({ value: 42 });
```

---

## Method Chaining

```typescript
class QueryBuilder {
    private query: string = "";
    
    select(columns: string): this {
        this.query += `SELECT ${columns} `;
        return this;
    }
    
    from(table: string): this {
        this.query += `FROM ${table} `;
        return this;
    }
    
    where(condition: string): this {
        this.query += `WHERE ${condition} `;
        return this;
    }
    
    build(): string {
        return this.query.trim();
    }
}

const query = new QueryBuilder()
    .select("*")
    .from("users")
    .where("age > 18")
    .build();

console.log(query);  // "SELECT * FROM users WHERE age > 18"
```

---

## this Parameter

```typescript
class Counter {
    count: number = 0;
    
    // Ensures 'this' is always Counter
    increment(this: Counter): void {
        this.count++;
    }
}

const counter = new Counter();
counter.increment();  // Works

const fn = counter.increment;
// fn();  // Error: 'this' is undefined

// Fix with arrow function or bind
const boundFn = counter.increment.bind(counter);
boundFn();  // Works
```

---

## Best Practices

```typescript
// 1. Use readonly for immutable properties
class Config {
    readonly appName: string;
}

// 2. Prefer private for internal state
class Service {
    private cache: Map<string, any>;
}

// 3. Use interfaces for contracts
interface Repository<T> {
    find(id: number): T | undefined;
    save(item: T): void;
}

// 4. Keep inheritance shallow (max 2-3 levels)
class Base { }
class Child extends Base { }
class GrandChild extends Child { }  // Consider composition instead

// 5. Favor composition over inheritance
class Service {
    constructor(private logger: Logger) { }
}
```

---

## Quick Reference

```typescript
// Class with modifiers
class MyClass {
    public publicProp: string;
    private privateProp: string;
    protected protectedProp: string;
    readonly readonlyProp: string;
    static staticProp: string;
}

// Shorthand constructor
class Person {
    constructor(public name: string, private age: number) {}
}

// Inheritance
class Child extends Parent {
    constructor() { super(); }
}

// Abstract class
abstract class Abstract {
    abstract method(): void;
}

// Implementing interface
class MyClass implements MyInterface { }

// Getter/Setter
class C {
    get prop(): T { return this._prop; }
    set prop(v: T) { this._prop = v; }
}
```

---

[<- Previous: Generics](./12-generics.md) | [Next: Modules ->](./14-modules.md)
