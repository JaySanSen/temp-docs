# OOP (Classes) Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [OOP](../documentation/13-oop.md)

Quick reference for TypeScript OOP: classes, modifiers, inheritance, abstract classes, interfaces, and common patterns.

---

## What Problem OOP Types Solve

JavaScript lets you create objects in many ways. Without types, it’s easy to accidentally:
- forget required properties
- call methods that don’t exist
- mutate internal state in unsafe ways

TypeScript adds **contracts** and **access rules** that catch mistakes early.

---

## The Four Pillars (Short Version)

- Encapsulation: keep internal state private, expose safe methods
- Abstraction: expose a simple API, hide complexity
- Inheritance: reuse behavior by extending a base class
- Polymorphism: same method name, different implementations

---

## Basic Class

```ts
class Person {
    // Properties (fields)
    name: string;
    age: number;

    constructor(name: string, age: number) {
        // `this` refers to the instance being created.
        this.name = name;
        this.age = age;
    }

    greet(): void {
        console.log(`Hello, I'm ${this.name}`);
    }
}

const person = new Person("John", 25);
person.greet();
```

---

## Shorthand Constructor (Parameter Properties)

```ts
class Person {
    // Adding public/private/protected/readonly here automatically:
    // 1) declares a property
    // 2) assigns the constructor value to it
    constructor(
        public name: string,
        public age: number
    ) {}
}

const p = new Person("John", 25);
console.log(p.name);
```

---

## Access Modifiers (Where Can You Access It?)

- `public`: accessible everywhere (default)
- `private`: only inside the class
- `protected`: inside the class and subclasses
- `readonly`: can be assigned once (typically in constructor)

```ts
class BankAccount {
    // private means code outside cannot access balance directly.
    private balance: number = 0;

    deposit(amount: number): void {
        // balance is accessible inside the class.
        this.balance += amount;
    }

    getBalance(): number {
        return this.balance;
    }
}

const account = new BankAccount();
account.deposit(100);
console.log(account.getBalance());

// account.balance;
// Error: Property 'balance' is private.
```

---

## `protected` (Visible in Subclasses)

```ts
class Animal {
    // Subclasses can access this.
    protected species: string;

    constructor(species: string) {
        this.species = species;
    }
}

class Dog extends Animal {
    bark(): void {
        // Allowed: protected is visible in subclasses.
        console.log(`${this.species} says woof`);
    }
}

const dog = new Dog("Canine");
dog.bark();

// dog.species;
// Error: protected is not accessible from outside.
```

---

## `readonly`

```ts
class Config {
    readonly apiUrl: string;

    constructor(apiUrl: string) {
        // readonly can be assigned here.
        this.apiUrl = apiUrl;
    }

    updateUrl(newUrl: string): void {
        // this.apiUrl = newUrl;
        // Error: Cannot assign to 'apiUrl' because it is read-only.
        console.log(newUrl);
    }
}
```

---

## Getters and Setters

```ts
class Circle {
    private _radius: number;

    constructor(radius: number) {
        this._radius = radius;
    }

    // Getter: accessed like a property.
    get radius(): number {
        return this._radius;
    }

    // Setter: lets you validate.
    set radius(value: number) {
        if (value <= 0) {
            throw new Error("Radius must be positive");
        }
        this._radius = value;
    }

    // Getter-only computed property.
    get area(): number {
        return Math.PI * this._radius ** 2;
    }
}

const c = new Circle(5);
console.log(c.area);

c.radius = 10;
console.log(c.area);
```

---

## Inheritance (`extends`) and Overriding

```ts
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
        // super() calls the parent constructor.
        super(name);
    }

    // Override: same method name, different behavior.
    speak(): void {
        console.log(`${this.name} barks`);
    }

    fetch(): void {
        console.log(`${this.name} fetches the ball`);
    }
}

const d = new Dog("Buddy", "Retriever");
d.move();
d.speak();
d.fetch();
```

---

## Abstract Classes

Abstract classes are blueprints that cannot be instantiated directly.
They can include:
- abstract methods (must be implemented)
- concrete methods (shared behavior)

```ts
abstract class Shape {
    constructor(public color: string) {}

    // Must be implemented by subclasses.
    abstract getArea(): number;

    describe(): void {
        console.log(`A ${this.color} shape with area ${this.getArea()}`);
    }
}

class Rectangle extends Shape {
    constructor(color: string, public width: number, public height: number) {
        super(color);
    }

    getArea(): number {
        return this.width * this.height;
    }
}

const rect = new Rectangle("blue", 4, 6);
rect.describe();

// new Shape("red");
// Error: Cannot create an instance of an abstract class.
```

---

## Static Members

Static members belong to the class, not instances.

```ts
class MathUtils {
    static PI: number = 3.14159;

    static add(a: number, b: number): number {
        return a + b;
    }

    static circleArea(radius: number): number {
        return this.PI * radius ** 2;
    }
}

console.log(MathUtils.PI);
console.log(MathUtils.add(2, 3));
```

### Static Factory Pattern

```ts
class User {
    // private constructor prevents direct new User(...)
    private constructor(
        public id: number,
        public name: string
    ) {}

    static create(name: string): User {
        // Math.random is just for demo; real apps use real ID generation.
        const id = Math.floor(Math.random() * 10000);
        return new User(id, name);
    }

    static createGuest(): User {
        return new User(0, "Guest");
    }
}

const u1 = User.create("John");
const u2 = User.createGuest();
```

---

## Implementing Interfaces

Interfaces describe a contract; classes can promise to satisfy it.

```ts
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

function process(item: Printable): void {
    // We only rely on Printable's contract.
    item.print();
}

const doc = new Document("Hello World");
process(doc);
```

---

## Polymorphism

Polymorphism means you treat different subclasses through a shared base type.

```ts
abstract class Employee {
    constructor(public name: string) {}

    // Each employee must implement pay calculation.
    abstract calculatePay(): number;
}

class FullTimeEmployee extends Employee {
    constructor(name: string, private yearlySalary: number) {
        super(name);
    }

    calculatePay(): number {
        return this.yearlySalary / 12;
    }
}

class ContractEmployee extends Employee {
    constructor(name: string, private hourlyRate: number, private hours: number) {
        super(name);
    }

    calculatePay(): number {
        return this.hourlyRate * this.hours;
    }
}

const employees: Employee[] = [
    new FullTimeEmployee("Alice", 120000),
    new ContractEmployee("Bob", 50, 160)
];

for (const emp of employees) {
    console.log(`${emp.name}: ${emp.calculatePay()}`);
}
```

---

## Composition Over Inheritance

Instead of a deep class hierarchy, you can combine smaller components.

```ts
interface Logger {
    log(message: string): void;
}

interface Validator {
    // Use unknown instead of any to keep safety.
    validate(data: unknown): boolean;
}

class ConsoleLogger implements Logger {
    log(message: string): void {
        console.log(`[LOG] ${message}`);
    }
}

class DataValidator implements Validator {
    validate(data: unknown): boolean {
        return data !== null && data !== undefined;
    }
}

class DataService {
    constructor(
        private logger: Logger,
        private validator: Validator
    ) {}

    process(data: unknown): void {
        if (this.validator.validate(data)) {
            this.logger.log("Processing valid data");
        } else {
            this.logger.log("Invalid data rejected");
        }
    }
}

const service = new DataService(new ConsoleLogger(), new DataValidator());
service.process({ value: 42 });
```

---

## Method Chaining (`this` return type)

```ts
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

console.log(query);
```

---

## `this` Parameter (Enforce Correct Call Site)

```ts
class Counter {
    count: number = 0;

    // This special parameter is type-only.
    // It means: increment must be called with `this` being a Counter.
    increment(this: Counter): void {
        this.count++;
    }
}

const counter = new Counter();
counter.increment();

const fn = counter.increment;
// fn();
// Error (TypeScript): 'this' of type 'void' is not assignable to 'Counter'.

// Fix: bind.
const boundFn = counter.increment.bind(counter);
boundFn();
```

---

## Quick Reference

```ts
class A {
    public x: number = 1;
    private y: number = 2;
    protected z: number = 3;
    readonly r: number = 4;

    static s: number = 10;
}

abstract class Base {
    abstract run(): void;
}

interface I {
    doIt(): void;
}

class C implements I {
    doIt(): void {
        console.log("done");
    }
}
```
