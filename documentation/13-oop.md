# 13. OOP - Object-Oriented Programming

[<- Previous: Generics](./12-generics.md) | [Next: Modules ->](./14-modules.md)

**Quick Reference:** [OOP Cheatsheet](../cheatsheets/oop-cheatsheet.md)

---

## What Is Object-Oriented Programming?

Object-Oriented Programming (OOP) is a way of organizing code around "objects" - things that combine data (properties) and behavior (methods). Instead of writing separate functions and variables, you group related code together.

**Visual model:**
```
+------------------+
|   Class (Blueprint)  |
+------------------+
|  Properties:     |     Class defines the structure
|    - name        |     
|    - age         |     
+------------------+
|  Methods:        |
|    - greet()     |
|    - walk()      |
+------------------+
         |
         | new Person()
         v
+------------------+
|  Object (Instance)   |     Object is a real thing
+------------------+     made from the class
|  name: "Alice"   |
|  age: 30         |
+------------------+
```

---

## Overview

TypeScript provides full support for object-oriented programming with classes, inheritance, interfaces, and access modifiers.

**The Four Pillars of OOP:**
| Pillar | What It Means | TypeScript Feature |
|--------|---------------|--------------------|
| Encapsulation | Hide internal details, expose only what is needed | `private`, `public`, `protected` |
| Abstraction | Hide complexity behind simple interfaces | `abstract` classes |
| Inheritance | Create new classes based on existing ones | `extends` |
| Polymorphism | Same interface, different implementations | Method overriding |

---

## Classes

Classes are blueprints for creating objects. They bundle data (properties) and behavior (methods) together.

**General Syntax:**
```typescript
class ClassName {
    // Properties (data)
    propertyName: Type;
    
    // Constructor (runs when creating new object)
    constructor(param: Type) {
        this.propertyName = param;
    }
    
    // Methods (behavior)
    methodName(): ReturnType {
        // code
    }
}
```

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
    
    describe(): string {
        return `${this.name} is ${this.age} years old`;
    }
}

const person = new Person("Alex", 25);
person.greet();
// Output: Hello, I'm Alex

console.log(person.describe());
// Output: Alex is 25 years old

console.log(person.name);
// Output: Alex
```

### Shorthand Constructor

TypeScript allows you to declare and initialize properties directly in the constructor parameters. Add an access modifier (public/private/protected) to auto-create the property:

```typescript
class Person {
    // Properties automatically created from constructor parameters
    constructor(
        public name: string,
        public age: number
    ) {
        // No manual assignment needed!
    }
}

const person = new Person("Alex", 25);
console.log(person.name);
// Output: Alex

console.log(person.age);
// Output: 25
```

---

## Access Modifiers

Access modifiers control where properties and methods can be accessed from:

**Visual model:**
```
+-------------------+
|      Class        |
|  +-------------+  |
|  |  private    |  |  Only inside this class
|  +-------------+  |
|  +-------------+  |
|  |  protected  |  |  This class + subclasses
|  +-------------+  |
|  +-------------+  |
|  |  public     |  |  Anywhere
|  +-------------+  |
+-------------------+
```

| Modifier | Class | Subclass | Outside |
|----------|-------|----------|--------|
| `public` | Yes | Yes | Yes |
| `protected` | Yes | Yes | No |
| `private` | Yes | No | No |
| `readonly` | Write once in constructor |

### public (default)

Accessible everywhere - this is the default if you do not specify a modifier:

```typescript
class Person {
    public name: string;  // Accessible everywhere
    
    constructor(name: string) {
        this.name = name;
    }
}

const p = new Person("Alex");
console.log(p.name);
// Output: Alex

p.name = "Jordan";  // Can modify
console.log(p.name);
// Output: Jordan
```

### private

Only accessible inside the class - use for internal state:

```typescript
class BankAccount {
    private balance: number = 0;
    
    deposit(amount: number): void {
        this.balance += amount;
        console.log(`Deposited: $${amount}`);
    }
    
    withdraw(amount: number): boolean {
        if (amount > this.balance) {
            console.log("Insufficient funds");
            return false;
        }
        this.balance -= amount;
        console.log(`Withdrew: $${amount}`);
        return true;
    }
    
    getBalance(): number {
        return this.balance;
    }
}

const account = new BankAccount();
account.deposit(100);
// Output: Deposited: $100

account.withdraw(30);
// Output: Withdrew: $30

console.log(account.getBalance());
// Output: 70

// console.log(account.balance);  // Error: 'balance' is private
```

### protected

Accessible in the class and its subclasses, but not from outside:

```typescript
class Animal {
    protected species: string;
    
    constructor(species: string) {
        this.species = species;
    }
}

class Dog extends Animal {
    bark(): void {
        console.log(`${this.species} says woof!`);  // OK - can access in subclass
    }
}

const dog = new Dog("Canine");
dog.bark();
// Output: Canine says woof!

// console.log(dog.species);  // Error: 'species' is protected
```

### readonly

Can only be assigned once, in the constructor:

```typescript
class Config {
    readonly apiUrl: string;
    readonly version: number = 1;  // Can also initialize here
    
    constructor(apiUrl: string) {
        this.apiUrl = apiUrl;  // OK: Can set in constructor
    }
    
    updateUrl(newUrl: string): void {
        // this.apiUrl = newUrl;  // Error: Cannot assign to 'apiUrl'
    }
}

const config = new Config("https://api.example.com");
console.log(config.apiUrl);
// Output: https://api.example.com

console.log(config.version);
// Output: 1
```

---

## Getters and Setters

Getters and setters let you control access to properties. They look like properties but execute code when read or written.

**General Syntax:**
```typescript
class MyClass {
    private _property: Type;
    
    // Getter - called when reading: obj.property
    get property(): Type {
        return this._property;
    }
    
    // Setter - called when writing: obj.property = value
    set property(value: Type) {
        this._property = value;
    }
}
```

**Example with outputs:**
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
    
    // Computed property (getter only - read-only)
    get area(): number {
        return Math.PI * this._radius ** 2;
    }
    
    get circumference(): number {
        return 2 * Math.PI * this._radius;
    }
}

const circle = new Circle(5);

console.log("Radius:", circle.radius);
// Output: Radius: 5

console.log("Area:", circle.area.toFixed(2));
// Output: Area: 78.54

circle.radius = 10;  // Uses setter
console.log("New area:", circle.area.toFixed(2));
// Output: New area: 314.16

try {
    circle.radius = -5;  // Setter throws error
} catch (e) {
    console.log((e as Error).message);
}
// Output: Radius must be positive

// circle.area = 100;  // Error: area has no setter (read-only)
```

---

## Inheritance

Inheritance lets a class extend another class, inheriting its properties and methods. Use `extends` keyword and `super()` to call the parent constructor.

**Visual model:**
```
+------------------+
|     Animal       |  <-- Parent (base) class
+------------------+
|  name            |
|  move()          |
|  speak()         |
+------------------+
         ^
         | extends
    +----+----+
    |         |
+-------+  +-------+
|  Dog  |  |  Cat  |  <-- Child (derived) classes
+-------+  +-------+
| breed |  |       |
| fetch |  |       |
| speak |  | speak |  <-- Override parent method
+-------+  +-------+
```

**Example with outputs:**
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
    
    // Override parent method
    speak(): void {
        console.log(`${this.name} barks!`);
    }
    
    // Add new method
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
dog.move();
// Output: Buddy is moving (inherited)

dog.speak();
// Output: Buddy barks! (overridden)

dog.fetch();
// Output: Buddy fetches the ball (new method)

console.log(dog.breed);
// Output: Golden Retriever

const cat = new Cat("Whiskers");
cat.speak();
// Output: Whiskers meows!

cat.move();
// Output: Whiskers is moving (inherited)
```

---

## Abstract Classes

Abstract classes define a contract that subclasses must follow. They cannot be instantiated directly - only subclassed. Use them to define common behavior with some methods left for subclasses to implement.

**General Syntax:**
```typescript
abstract class ClassName {
    // Regular property
    property: Type;
    
    // Abstract method - subclasses MUST implement
    abstract methodName(): ReturnType;
    
    // Regular method - subclasses inherit as-is
    normalMethod(): void {
        // implementation
    }
}
```

**Example with outputs:**
```typescript
abstract class Shape {
    constructor(public color: string) {}
    
    // Abstract method - must be implemented by subclasses
    abstract getArea(): number;
    
    // Regular method - inherited by subclasses
    describe(): void {
        console.log(`A ${this.color} shape with area ${this.getArea().toFixed(2)}`);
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

// const shape = new Shape("red");  // Error: Cannot instantiate abstract class

const circle = new Circle("red", 5);
circle.describe();
// Output: A red shape with area 78.54

const rect = new Rectangle("blue", 4, 6);
rect.describe();
// Output: A blue shape with area 24.00

// Polymorphism: treat different shapes uniformly
const shapes: Shape[] = [circle, rect];
shapes.forEach(s => console.log(`Area: ${s.getArea().toFixed(2)}`));
// Output: Area: 78.54
// Output: Area: 24.00
```

---

## Static Members

Static members belong to the class itself, not to instances. Access them using the class name. Use for utility functions or shared constants.

**Visual model:**
```
+-------------------+
|   MathUtils       |  <-- Class
+-------------------+
| static PI = 3.14  |  <-- Belongs to class
| static add()      |  <-- Belongs to class
+-------------------+

MathUtils.PI        // Access directly on class
MathUtils.add(2,3)  // No instance needed
```

**Example with outputs:**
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
console.log(MathUtils.PI);
// Output: 3.14159

console.log(MathUtils.add(2, 3));
// Output: 5

console.log(MathUtils.circleArea(5).toFixed(2));
// Output: 78.54

// Cannot access on instance
const utils = new MathUtils();
// console.log(utils.PI);  // Error: Property 'PI' does not exist on type 'MathUtils'
```

### Static Factory Pattern

Use static methods to create instances with custom logic:

```typescript
class User {
    private constructor(
        public id: number,
        public name: string
    ) {}
    
    static create(name: string): User {
        const id = Math.floor(Math.random() * 10000);
        console.log(`Creating user with id: ${id}`);
        return new User(id, name);
    }
    
    static createGuest(): User {
        console.log("Creating guest user");
        return new User(0, "Guest");
    }
}

// const user = new User(1, "Alice");  // Error: constructor is private

const user = User.create("Alex");
// Output: Creating user with id: 4821 (random)
console.log(user.name);
// Output: Alex

const guest = User.createGuest();
// Output: Creating guest user
console.log(guest.name);
// Output: Guest
```

---

## Implementing Interfaces

Classes can implement interfaces to guarantee they have certain properties and methods. A class can implement multiple interfaces.

**General Syntax:**
```typescript
interface InterfaceName {
    property: Type;
    method(): ReturnType;
}

class ClassName implements InterfaceName {
    property: Type;
    method(): ReturnType { }
}
```

**Example with outputs:**
```typescript
interface Printable {
    print(): void;
}

interface Saveable {
    save(): boolean;
}

// Class implements multiple interfaces
class Document implements Printable, Saveable {
    constructor(public content: string) {}
    
    print(): void {
        console.log(`Printing: ${this.content}`);
    }
    
    save(): boolean {
        console.log(`Saving: ${this.content}`);
        return true;
    }
}

const doc = new Document("Hello World");
doc.print();
// Output: Printing: Hello World

const saved = doc.save();
// Output: Saving: Hello World
console.log("Save successful:", saved);
// Output: Save successful: true

// Interface as type - any Printable works
function printItem(item: Printable): void {
    item.print();
}

printItem(doc);
// Output: Printing: Hello World

// Any class implementing Printable works
class Report implements Printable {
    print(): void {
        console.log("Printing report...");
    }
}

printItem(new Report());
// Output: Printing report...
```

---

## Polymorphism

Polymorphism means "many forms". The same method name can have different implementations in different classes. This lets you treat different objects uniformly.

**Visual model:**
```
       Employee (abstract)
            |
     calculatePay()
            |
    +-------+-------+
    |               |
FullTime        Contract
    |               |
calculatePay()  calculatePay()
(salary/12)     (hours*rate)
```

**Example with outputs:**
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

// Polymorphism in action - same interface, different behavior
const employees: Employee[] = [
    new FullTimeEmployee("Alice", 120000),
    new ContractEmployee("Bob", 50, 160),
    new FullTimeEmployee("Charlie", 90000),
    new ContractEmployee("Diana", 75, 120)
];

console.log("=== Payroll ===");
for (const emp of employees) {
    console.log(`${emp.name}: $${emp.calculatePay().toFixed(2)}`);
}
// Output: === Payroll ===
// Output: Alice: $10000.00
// Output: Bob: $8000.00
// Output: Charlie: $7500.00
// Output: Diana: $9000.00

// Calculate total payroll
const totalPayroll = employees.reduce((sum, emp) => sum + emp.calculatePay(), 0);
console.log(`Total: $${totalPayroll.toFixed(2)}`);
// Output: Total: $34500.00
```

---

## Composition Over Inheritance

Instead of deep inheritance hierarchies, compose objects from smaller, reusable pieces. This is more flexible and easier to maintain.

**Visual model:**
```
Inheritance ("is-a")         Composition ("has-a")
========================     ========================
class Dog extends Animal     class DataService {
                                 logger: Logger
                                 validator: Validator
                             }

Hard to change               Easy to swap parts
Tightly coupled              Loosely coupled
```

**Example with outputs:**
```typescript
// Define small, focused interfaces
interface Logger {
    log(message: string): void;
}

interface Validator {
    validate(data: unknown): boolean;
}

// Implement them separately
class ConsoleLogger implements Logger {
    log(message: string): void {
        console.log(`[LOG] ${message}`);
    }
}

class SilentLogger implements Logger {
    log(message: string): void {
        // Do nothing - useful for testing
    }
}

class DataValidator implements Validator {
    validate(data: unknown): boolean {
        const isValid = data !== null && data !== undefined;
        return isValid;
    }
}

// Compose them into a service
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

// Use with console logging
const service = new DataService(
    new ConsoleLogger(),
    new DataValidator()
);

service.process({ value: 42 });
// Output: [LOG] Processing valid data

service.process(null);
// Output: [LOG] Invalid data rejected

// Easy to swap logger for testing
const testService = new DataService(
    new SilentLogger(),  // No output during tests
    new DataValidator()
);
testService.process({ test: true });  // Silent
```

---

## Method Chaining

Method chaining lets you call multiple methods in sequence by returning `this` from each method. This creates a fluent, readable API.

**Key pattern:** Return `this` from methods to enable chaining.

**Example with outputs:**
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
    
    orderBy(column: string): this {
        this.query += `ORDER BY ${column} `;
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
    .orderBy("name")
    .build();

console.log(query);
// Output: SELECT * FROM users WHERE age > 18 ORDER BY name

// Another example - StringBuilder pattern
class StringBuilder {
    private parts: string[] = [];
    
    append(text: string): this {
        this.parts.push(text);
        return this;
    }
    
    appendLine(text: string): this {
        this.parts.push(text + "\n");
        return this;
    }
    
    toString(): string {
        return this.parts.join("");
    }
}

const message = new StringBuilder()
    .appendLine("Hello!")
    .append("Welcome to ")
    .append("TypeScript.")
    .toString();

console.log(message);
// Output: Hello!
// Output: Welcome to TypeScript.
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

### Access Modifiers

| Modifier | Access | Use Case |
|----------|--------|----------|
| `public` | Everywhere | Default, external API |
| `private` | Class only | Internal state |
| `protected` | Class + subclasses | Inherited state |
| `readonly` | Read-only after constructor | Immutable properties |
| `static` | On class, not instances | Shared/utility members |

### Class Syntax

```typescript
// Basic class
class Person {
    name: string;
    constructor(name: string) { this.name = name; }
    greet(): void { console.log(`Hi, ${this.name}`); }
}

// Shorthand constructor (auto-creates properties)
class Person {
    constructor(public name: string, private age: number) {}
}

// Inheritance
class Child extends Parent {
    constructor() { super(); }  // Must call super()
}

// Abstract class
abstract class Shape {
    abstract getArea(): number;  // Subclass must implement
    describe(): void { }         // Regular method
}

// Implementing interface
class MyClass implements MyInterface { }

// Getter/Setter
class C {
    private _value: number = 0;
    get value(): number { return this._value; }
    set value(v: number) { this._value = v; }
}

// Static members
class Utils {
    static PI = 3.14;
    static calculate(): number { return 0; }
}
```

### Key Patterns

| Pattern | Description |
|---------|-------------|
| Factory | Static method creates instances |
| Singleton | Private constructor, static getInstance() |
| Composition | Inject dependencies via constructor |
| Method chaining | Return `this` from methods |

---

[<- Previous: Generics](./12-generics.md) | [Next: Modules ->](./14-modules.md)
