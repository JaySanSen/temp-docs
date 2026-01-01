# 01. Variables and Data Types

[Back to Guide](../guide.md) | [Next: Operators ->](./02-operators.md)

**Quick Reference:** [Variables Cheatsheet](../cheatsheets/variables-cheatsheet.md)

---

## Overview

Variables are containers that store data values. In Java, every variable must have a declared type that determines what kind of data it can hold.

Java is a **statically typed** language, meaning:
- You must declare the type of a variable before using it
- The type cannot change after declaration
- The compiler checks types at compile time

---

## Declaring Variables

Basic syntax:

```java
// Syntax: type variableName = value;
int age = 25;
String name = "Alice";
boolean isActive = true;
```

You can declare without initializing, then assign later:

```java
int count;      // Declaration
count = 10;     // Assignment

// Or declare multiple variables of the same type
int x, y, z;
x = 1;
y = 2;
z = 3;

// Or declare and initialize multiple
int a = 1, b = 2, c = 3;
```

---

## Primitive Data Types

Java has 8 primitive types. They store simple values directly in memory.

### Integer Types

| Type | Size | Range | Use Case |
|------|------|-------|----------|
| `byte` | 1 byte | -128 to 127 | Small numbers, file data |
| `short` | 2 bytes | -32,768 to 32,767 | Rarely used |
| `int` | 4 bytes | -2.1 billion to 2.1 billion | Default for integers |
| `long` | 8 bytes | Very large numbers | Large calculations |

```java
byte smallNumber = 100;
short mediumNumber = 30000;
int regularNumber = 2000000000;
long bigNumber = 9223372036854775807L;  // Note the 'L' suffix

// Underscores for readability (Java 7+)
int million = 1_000_000;
long creditCardNumber = 1234_5678_9012_3456L;
```

### Floating-Point Types

| Type | Size | Precision | Use Case |
|------|------|-----------|----------|
| `float` | 4 bytes | ~7 decimal digits | Graphics, games |
| `double` | 8 bytes | ~15 decimal digits | Default for decimals |

```java
float price = 19.99f;           // Note the 'f' suffix
double preciseValue = 3.141592653589793;

// Scientific notation
double avogadro = 6.022e23;     // 6.022 x 10^23
float tiny = 1.5e-10f;          // 0.00000000015
```

### Character Type

| Type | Size | Range | Use Case |
|------|------|-------|----------|
| `char` | 2 bytes | Unicode characters | Single characters |

```java
char letter = 'A';
char digit = '7';
char symbol = '@';
char unicode = '\u0041';        // 'A' in Unicode
char newline = '\n';            // Escape sequence
```

### Boolean Type

| Type | Size | Values | Use Case |
|------|------|--------|----------|
| `boolean` | 1 bit* | true/false | Conditions, flags |

```java
boolean isJavaFun = true;
boolean isFishTasty = false;

// Result of comparisons
boolean isAdult = age >= 18;
boolean isEqual = (x == y);
```

*Actual memory usage depends on JVM implementation.

---

## Reference Types

Reference types store references (addresses) to objects in memory, not the actual values.

### String

String is not a primitive but is commonly used like one:

```java
String greeting = "Hello, World!";
String empty = "";
String nullString = null;       // No object reference

// String concatenation
String fullName = "John" + " " + "Doe";

// Text blocks (Java 15+) for multi-line strings
String json = """
    {
        "name": "Alice",
        "age": 30
    }
    """;
```

### Arrays

```java
int[] numbers = {1, 2, 3, 4, 5};
String[] names = {"Alice", "Bob", "Charlie"};

// Access elements (0-indexed)
int first = numbers[0];         // 1
String lastName = names[2];     // "Charlie"
```

### Objects

```java
// Any class instance is a reference type
Scanner scanner = new Scanner(System.in);
ArrayList<String> list = new ArrayList<>();
```

---

## The var Keyword (Java 10+)

Use `var` for local variable type inference. The compiler determines the type from the assigned value:

```java
var count = 10;                 // Inferred as int
var name = "Alice";             // Inferred as String
var prices = new ArrayList<Double>();  // Inferred as ArrayList<Double>
var active = true;              // Inferred as boolean
```

**When to use var:**
- When the type is obvious from the right side
- To reduce verbosity with long type names
- For local variables only (not fields or parameters)

**When NOT to use var:**
- When the type is not obvious
- When you want to document the type explicitly
- For public API or shared code

```java
// Good use of var - type is obvious
var users = new HashMap<String, User>();
var stream = list.stream().filter(x -> x > 0);

// Avoid - type not obvious
var result = someMethod();      // What type is result?
var data = parse(input);        // Unclear
```

---

## Constants

Use `final` to create constants (values that cannot change):

```java
final int MAX_SIZE = 100;
final double PI = 3.14159;
final String COMPANY_NAME = "Acme Inc";

// Convention: uppercase with underscores
final int MAX_RETRY_COUNT = 3;
final String DEFAULT_ENCODING = "UTF-8";
```

Attempting to reassign throws a compile error:

```java
final int x = 10;
x = 20;  // Error: cannot assign a value to final variable x
```

---

## Type Casting

Converting one type to another.

### Widening Casting (Automatic)

Smaller type to larger type - no data loss:

```java
// byte -> short -> int -> long -> float -> double
int myInt = 100;
long myLong = myInt;            // Automatic
double myDouble = myLong;       // Automatic

System.out.println(myInt);      // 100
System.out.println(myLong);     // 100
System.out.println(myDouble);   // 100.0
```

### Narrowing Casting (Manual)

Larger type to smaller type - may lose data:

```java
// double -> float -> long -> int -> short -> byte
double myDouble = 9.78;
int myInt = (int) myDouble;     // Manual cast required

System.out.println(myDouble);   // 9.78
System.out.println(myInt);      // 9 (decimal part lost)

// Be careful with overflow
int bigValue = 130;
byte smallValue = (byte) bigValue;  // -126 (overflow!)
```

### String Conversions

```java
// Primitive to String
int num = 42;
String str1 = String.valueOf(num);      // "42"
String str2 = Integer.toString(num);    // "42"
String str3 = num + "";                 // "42" (concatenation)

// String to primitive
String text = "123";
int parsed = Integer.parseInt(text);           // 123
double decimal = Double.parseDouble("3.14");   // 3.14
boolean flag = Boolean.parseBoolean("true");   // true

// Be careful with invalid input
int bad = Integer.parseInt("abc");  // NumberFormatException!
```

---

## Default Values

Instance variables (fields) get default values if not initialized. Local variables do not.

| Type | Default Value |
|------|---------------|
| `byte`, `short`, `int`, `long` | 0 |
| `float`, `double` | 0.0 |
| `char` | '\u0000' (null character) |
| `boolean` | false |
| Reference types | null |

```java
public class Example {
    int count;              // Default: 0
    String name;            // Default: null
    boolean active;         // Default: false
    
    public void method() {
        int localVar;       // No default! Must initialize before use
        // System.out.println(localVar);  // Error: variable not initialized
        
        localVar = 10;      // Now it's initialized
        System.out.println(localVar);  // OK: 10
    }
}
```

---

## Wrapper Classes

Each primitive has a corresponding wrapper class for use with collections and generics:

| Primitive | Wrapper Class |
|-----------|---------------|
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

```java
// Autoboxing: primitive to wrapper (automatic)
Integer wrapped = 100;          // int -> Integer
Double boxed = 3.14;            // double -> Double

// Unboxing: wrapper to primitive (automatic)
int unwrapped = wrapped;        // Integer -> int
double unboxed = boxed;         // Double -> double

// Useful methods
int max = Integer.MAX_VALUE;    // 2147483647
int min = Integer.MIN_VALUE;    // -2147483648
int parsed = Integer.parseInt("42");
String binary = Integer.toBinaryString(10);  // "1010"

// Nullable - wrappers can be null, primitives cannot
Integer nullableCount = null;   // OK
// int count = null;            // Error!
```

---

## Scope

Variables are only accessible within their scope (the block where they are declared):

```java
public class ScopeExample {
    int classLevel = 1;         // Accessible anywhere in class
    
    public void method() {
        int methodLevel = 2;    // Accessible within this method
        
        if (true) {
            int blockLevel = 3; // Accessible only in this block
            System.out.println(classLevel);   // OK
            System.out.println(methodLevel);  // OK
            System.out.println(blockLevel);   // OK
        }
        
        // System.out.println(blockLevel);   // Error! Out of scope
    }
}
```

---

## Naming Conventions

Java naming conventions:

```java
// Variables: camelCase
int itemCount;
String firstName;
boolean isVisible;

// Constants: UPPER_SNAKE_CASE
final int MAX_SIZE = 100;
final String API_KEY = "abc123";

// Classes: PascalCase
class UserAccount { }
class HttpConnection { }

// Packages: lowercase
package com.example.myapp;
```

---

## Common Mistakes

### 1. Integer Division

```java
// Integer division truncates
int result = 5 / 2;             // 2, not 2.5

// Fix: use double or cast
double correct = 5.0 / 2;       // 2.5
double alsoCorrect = (double) 5 / 2;  // 2.5
```

### 2. Comparing Strings

```java
String a = "hello";
String b = "hello";
String c = new String("hello");

// == compares references, not content
System.out.println(a == b);     // true (same string pool reference)
System.out.println(a == c);     // false (different objects)

// Use .equals() for content comparison
System.out.println(a.equals(c)); // true
```

### 3. Uninitialized Variables

```java
int count;
// System.out.println(count);  // Error: variable not initialized

count = 0;  // Initialize first
System.out.println(count);     // OK: 0
```

### 4. Overflow

```java
int max = Integer.MAX_VALUE;    // 2147483647
int overflow = max + 1;         // -2147483648 (wraps around!)

// Use long for larger values
long safe = (long) max + 1;     // 2147483648
```

---

## Summary

| Concept | Description |
|---------|-------------|
| Primitive types | 8 basic types: byte, short, int, long, float, double, char, boolean |
| Reference types | Objects, arrays, String - store memory addresses |
| var keyword | Type inference for local variables (Java 10+) |
| final | Creates constants that cannot be reassigned |
| Widening cast | Automatic: smaller to larger type |
| Narrowing cast | Manual: larger to smaller type (may lose data) |
| Wrapper classes | Object versions of primitives for collections |
| Autoboxing | Automatic conversion between primitives and wrappers |

**Key Points:**
- Java is statically typed - declare types before use
- Use `int` for integers, `double` for decimals by default
- Use `var` when the type is obvious from context
- Use `final` for constants
- Be careful with integer division and overflow
- Use `.equals()` to compare String content
