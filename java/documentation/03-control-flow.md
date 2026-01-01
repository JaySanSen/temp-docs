# 03. Control Flow

[<- Back: Operators](./02-operators.md) | [Back to Guide](../guide.md) | [Next: Arrays ->](./04-arrays.md)

**Quick Reference:** [Control Flow Cheatsheet](../cheatsheets/control-flow-cheatsheet.md)

---

## Overview

Control flow statements determine the order in which code executes. Java provides several control flow constructs:

- **Conditional statements** - Execute code based on conditions (if, else, switch)
- **Loops** - Repeat code multiple times (for, while, do-while)
- **Branching statements** - Alter loop flow (break, continue, return)

These constructs are fundamental to any Java program, allowing you to make decisions and repeat operations.

---

## If Statement

The `if` statement executes a block of code only if a condition is true.

### Basic If

```java
int age = 20;

if (age >= 18) {
    System.out.println("You are an adult");
}

// Single statement (braces optional but recommended)
if (age >= 18)
    System.out.println("You are an adult");

// Always use braces for clarity and to avoid bugs
if (age >= 18) {
    System.out.println("You are an adult");
    System.out.println("You can vote");  // Clearly part of the if block
}
```

### If-Else

The `else` block executes when the condition is false.

```java
int temperature = 15;

if (temperature > 30) {
    System.out.println("It's hot");
} else {
    System.out.println("It's not hot");
}

// Assigning values based on condition
String message;
if (temperature > 30) {
    message = "Wear light clothes";
} else {
    message = "You might need a jacket";
}
```

### If-Else-If Chain

Use `else if` to check multiple conditions in sequence.

```java
int score = 85;

if (score >= 90) {
    System.out.println("Grade: A");
} else if (score >= 80) {
    System.out.println("Grade: B");
} else if (score >= 70) {
    System.out.println("Grade: C");
} else if (score >= 60) {
    System.out.println("Grade: D");
} else {
    System.out.println("Grade: F");
}
```

**Important:** Only the first matching condition executes. Once a condition is true, the remaining conditions are skipped.

```java
int value = 15;

// Only "Greater than 5" prints, even though both conditions are true
if (value > 5) {
    System.out.println("Greater than 5");
} else if (value > 10) {
    System.out.println("Greater than 10");  // Never reached
}

// To check both independently, use separate if statements
if (value > 5) {
    System.out.println("Greater than 5");
}
if (value > 10) {
    System.out.println("Greater than 10");
}
```

### Nested If Statements

You can nest if statements inside other if statements.

```java
int age = 25;
boolean hasLicense = true;

if (age >= 18) {
    if (hasLicense) {
        System.out.println("You can drive");
    } else {
        System.out.println("You need a license");
    }
} else {
    System.out.println("You are too young to drive");
}

// Often cleaner to combine conditions
if (age >= 18 && hasLicense) {
    System.out.println("You can drive");
} else if (age >= 18) {
    System.out.println("You need a license");
} else {
    System.out.println("You are too young to drive");
}
```

### Common Patterns

```java
// Null check before accessing
String name = getName();
if (name != null) {
    System.out.println(name.toUpperCase());
}

// Bounds checking
int index = 5;
int[] array = {1, 2, 3};
if (index >= 0 && index < array.length) {
    System.out.println(array[index]);
}

// Early return pattern
public void processUser(User user) {
    if (user == null) {
        return;  // Exit early if invalid
    }
    // Process user...
}

// Guard clauses
public double divide(double a, double b) {
    if (b == 0) {
        throw new IllegalArgumentException("Cannot divide by zero");
    }
    return a / b;
}
```

---

## Switch Statement

The switch statement selects one of many code blocks to execute based on a value. It's often cleaner than long if-else-if chains when comparing a single variable against multiple values.

### Traditional Switch

```java
int day = 3;

switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    case 3:
        System.out.println("Wednesday");
        break;
    case 4:
        System.out.println("Thursday");
        break;
    case 5:
        System.out.println("Friday");
        break;
    case 6:
        System.out.println("Saturday");
        break;
    case 7:
        System.out.println("Sunday");
        break;
    default:
        System.out.println("Invalid day");
}
```

**The break statement is crucial.** Without it, execution "falls through" to the next case.

```java
int day = 2;

// Without break - falls through!
switch (day) {
    case 1:
        System.out.println("Monday");
    case 2:
        System.out.println("Tuesday");   // Prints
    case 3:
        System.out.println("Wednesday"); // Also prints (fall-through)
        break;
    case 4:
        System.out.println("Thursday");
}
// Output:
// Tuesday
// Wednesday
```

### Fall-Through (Intentional)

Sometimes fall-through is useful to group cases.

```java
int month = 2;
int year = 2024;
int days;

switch (month) {
    case 1: case 3: case 5: case 7: case 8: case 10: case 12:
        days = 31;
        break;
    case 4: case 6: case 9: case 11:
        days = 30;
        break;
    case 2:
        days = (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0) ? 29 : 28;
        break;
    default:
        days = 0;
}

System.out.println("Days in month: " + days);
```

### Switch with Strings

Since Java 7, switch works with Strings.

```java
String command = "start";

switch (command.toLowerCase()) {
    case "start":
        System.out.println("Starting...");
        break;
    case "stop":
        System.out.println("Stopping...");
        break;
    case "restart":
        System.out.println("Restarting...");
        break;
    default:
        System.out.println("Unknown command");
}
```

### Switch with Enums

Switch works naturally with enums.

```java
enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY }

Day today = Day.WEDNESDAY;

switch (today) {
    case MONDAY:
    case TUESDAY:
    case WEDNESDAY:
    case THURSDAY:
    case FRIDAY:
        System.out.println("Weekday");
        break;
    case SATURDAY:
    case SUNDAY:
        System.out.println("Weekend");
        break;
}
```

---

## Switch Expressions (Java 14+)

Java 14 introduced switch expressions, which are more concise and safer (no fall-through issues).

### Arrow Syntax

The arrow `->` syntax eliminates the need for break statements.

```java
int day = 3;

// Switch expression with arrow syntax
String dayName = switch (day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    case 3 -> "Wednesday";
    case 4 -> "Thursday";
    case 5 -> "Friday";
    case 6 -> "Saturday";
    case 7 -> "Sunday";
    default -> "Invalid";
};

System.out.println(dayName);  // Wednesday
```

### Multiple Labels

Combine multiple cases with commas.

```java
int day = 6;

String dayType = switch (day) {
    case 1, 2, 3, 4, 5 -> "Weekday";
    case 6, 7 -> "Weekend";
    default -> "Invalid";
};

System.out.println(dayType);  // Weekend
```

### Block with yield

Use a block and `yield` when you need multiple statements.

```java
int day = 3;

String description = switch (day) {
    case 1 -> "Start of work week";
    case 2, 3, 4 -> "Middle of work week";
    case 5 -> {
        System.out.println("TGIF!");  // Can have multiple statements
        yield "End of work week";      // yield returns the value
    }
    case 6, 7 -> "Weekend!";
    default -> "Invalid day";
};
```

### Exhaustiveness

Switch expressions must be exhaustive (cover all possible values). The compiler enforces this.

```java
enum Season { SPRING, SUMMER, FALL, WINTER }

Season season = Season.SUMMER;

// Must cover all enum values or have default
String weather = switch (season) {
    case SPRING -> "Mild";
    case SUMMER -> "Hot";
    case FALL -> "Cool";
    case WINTER -> "Cold";
    // No default needed - all enum values covered
};

// With other types, default is required
int value = 5;
String result = switch (value) {
    case 1 -> "One";
    case 2 -> "Two";
    default -> "Other";  // Required
};
```

### Switch Expression vs Statement

```java
int day = 3;

// Switch STATEMENT (traditional) - no value returned
switch (day) {
    case 1 -> System.out.println("Monday");
    case 2 -> System.out.println("Tuesday");
    default -> System.out.println("Other day");
}

// Switch EXPRESSION - returns a value
String dayName = switch (day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    default -> "Other day";
};
```

---

## Pattern Matching in Switch (Java 21+)

Java 21 introduced pattern matching for switch, allowing type patterns and guards.

### Type Patterns

```java
Object obj = "Hello";

String result = switch (obj) {
    case Integer i -> "Integer: " + i;
    case String s -> "String: " + s;
    case Double d -> "Double: " + d;
    case null -> "Null value";
    default -> "Unknown type";
};

System.out.println(result);  // String: Hello
```

### Guarded Patterns

Use `when` to add conditions to patterns.

```java
Object obj = 15;

String result = switch (obj) {
    case Integer i when i < 0 -> "Negative integer";
    case Integer i when i == 0 -> "Zero";
    case Integer i when i > 0 -> "Positive integer";
    case String s when s.isEmpty() -> "Empty string";
    case String s -> "String: " + s;
    case null -> "Null";
    default -> "Other";
};

System.out.println(result);  // Positive integer
```

### Record Patterns

Deconstruct records directly in switch.

```java
record Point(int x, int y) {}

Object obj = new Point(3, 4);

String result = switch (obj) {
    case Point(int x, int y) when x == 0 && y == 0 -> "Origin";
    case Point(int x, int y) when x == y -> "On diagonal";
    case Point(int x, int y) -> "Point at (" + x + ", " + y + ")";
    default -> "Not a point";
};

System.out.println(result);  // Point at (3, 4)
```

---

## For Loop

The for loop repeats a block of code a specific number of times.

### Basic For Loop

```java
// Syntax: for (initialization; condition; update)
for (int i = 0; i < 5; i++) {
    System.out.println("i = " + i);
}
// Output: i = 0, i = 1, i = 2, i = 3, i = 4

// Counting down
for (int i = 5; i > 0; i--) {
    System.out.println("Countdown: " + i);
}
// Output: 5, 4, 3, 2, 1

// Different step
for (int i = 0; i <= 10; i += 2) {
    System.out.println(i);  // 0, 2, 4, 6, 8, 10
}
```

### Loop Components

Each part of the for loop is optional:

```java
// All parts
for (int i = 0; i < 5; i++) { }

// Variable declared outside
int i = 0;
for (; i < 5; i++) {
    System.out.println(i);
}

// Infinite loop (be careful!)
for (;;) {
    // Runs forever unless break is used
    break;  // Exit the loop
}

// Multiple variables
for (int i = 0, j = 10; i < j; i++, j--) {
    System.out.println("i=" + i + ", j=" + j);
}
// Output: i=0,j=10  i=1,j=9  i=2,j=8  i=3,j=7  i=4,j=6
```

### Iterating Over Arrays

```java
int[] numbers = {10, 20, 30, 40, 50};

// Using index
for (int i = 0; i < numbers.length; i++) {
    System.out.println("Index " + i + ": " + numbers[i]);
}

// Reverse iteration
for (int i = numbers.length - 1; i >= 0; i--) {
    System.out.println(numbers[i]);
}
```

---

## Enhanced For Loop (For-Each)

The enhanced for loop (for-each) provides a simpler way to iterate over arrays and collections.

### Syntax

```java
// Syntax: for (type element : arrayOrCollection)
int[] numbers = {1, 2, 3, 4, 5};

for (int num : numbers) {
    System.out.println(num);
}

// With collections
List<String> names = List.of("Alice", "Bob", "Charlie");

for (String name : names) {
    System.out.println(name);
}
```

### When to Use For-Each vs Traditional For

**Use for-each when:**
- You only need to read elements
- You don't need the index
- You want cleaner, more readable code

```java
// Good for-each use case
String[] fruits = {"Apple", "Banana", "Cherry"};
for (String fruit : fruits) {
    System.out.println(fruit);
}
```

**Use traditional for when:**
- You need the index
- You need to modify elements
- You need to iterate in a specific way (backwards, skip elements)

```java
// Need index
for (int i = 0; i < fruits.length; i++) {
    System.out.println((i + 1) + ". " + fruits[i]);
}

// Need to modify array
int[] nums = {1, 2, 3};
for (int i = 0; i < nums.length; i++) {
    nums[i] = nums[i] * 2;  // Can't do this with for-each
}

// Skip elements
for (int i = 0; i < nums.length; i += 2) {
    System.out.println(nums[i]);  // Every other element
}
```

### Limitation: Cannot Modify Collection

The for-each loop gives you a copy of each element. Modifying it doesn't affect the original.

```java
int[] numbers = {1, 2, 3};

for (int num : numbers) {
    num = num * 2;  // This modifies the local copy, not the array!
}

// Array is unchanged
System.out.println(Arrays.toString(numbers));  // [1, 2, 3]

// To modify, use traditional for loop
for (int i = 0; i < numbers.length; i++) {
    numbers[i] = numbers[i] * 2;
}
System.out.println(Arrays.toString(numbers));  // [2, 4, 6]
```

---

## While Loop

The while loop repeats as long as a condition is true. Use it when you don't know in advance how many iterations you need.

### Basic While Loop

```java
int count = 0;

while (count < 5) {
    System.out.println("Count: " + count);
    count++;
}
// Output: Count: 0, 1, 2, 3, 4
```

### Common Patterns

```java
// Reading until a condition
Scanner scanner = new Scanner(System.in);
String input = "";

while (!input.equals("quit")) {
    System.out.print("Enter command (quit to exit): ");
    input = scanner.nextLine();
    System.out.println("You entered: " + input);
}

// Processing a queue
Queue<String> tasks = new LinkedList<>();
tasks.add("Task 1");
tasks.add("Task 2");
tasks.add("Task 3");

while (!tasks.isEmpty()) {
    String task = tasks.poll();
    System.out.println("Processing: " + task);
}

// Finding a value
int[] numbers = {4, 7, 2, 9, 1, 5};
int target = 9;
int index = 0;

while (index < numbers.length && numbers[index] != target) {
    index++;
}

if (index < numbers.length) {
    System.out.println("Found at index: " + index);
}
```

### Infinite Loop

```java
// Intentional infinite loop
while (true) {
    // Server loop, game loop, etc.
    // Must have a break condition or run until program stops
    
    if (shouldStop) {
        break;
    }
}
```

### Watch Out for Infinite Loops

```java
// Bug: i never changes, loop runs forever
int i = 0;
while (i < 5) {
    System.out.println(i);
    // Forgot to increment i!
}

// Fix: increment the counter
int i = 0;
while (i < 5) {
    System.out.println(i);
    i++;  // Don't forget this!
}
```

---

## Do-While Loop

The do-while loop executes the block at least once, then repeats while the condition is true.

### Basic Do-While

```java
int count = 0;

do {
    System.out.println("Count: " + count);
    count++;
} while (count < 5);
// Output: Count: 0, 1, 2, 3, 4
```

### Difference from While

The key difference: do-while always executes at least once, even if the condition is initially false.

```java
int x = 10;

// While: condition checked FIRST - never executes
while (x < 5) {
    System.out.println("While: " + x);
}

// Do-while: executes ONCE, then checks condition
do {
    System.out.println("Do-while: " + x);  // Prints once
} while (x < 5);
```

### Common Use Cases

```java
// Menu-driven programs
Scanner scanner = new Scanner(System.in);
int choice;

do {
    System.out.println("\n1. Add");
    System.out.println("2. Delete");
    System.out.println("3. View");
    System.out.println("0. Exit");
    System.out.print("Enter choice: ");
    choice = scanner.nextInt();
    
    switch (choice) {
        case 1 -> System.out.println("Adding...");
        case 2 -> System.out.println("Deleting...");
        case 3 -> System.out.println("Viewing...");
        case 0 -> System.out.println("Goodbye!");
        default -> System.out.println("Invalid choice");
    }
} while (choice != 0);

// Input validation
int number;
do {
    System.out.print("Enter a positive number: ");
    number = scanner.nextInt();
} while (number <= 0);

System.out.println("You entered: " + number);
```

---

## Break Statement

The `break` statement exits a loop or switch immediately.

### Break in Loops

```java
// Exit when condition met
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        break;  // Exit loop when i is 5
    }
    System.out.println(i);
}
// Output: 0, 1, 2, 3, 4

// Search and exit
int[] numbers = {4, 7, 2, 9, 1, 5};
int target = 9;
boolean found = false;

for (int num : numbers) {
    if (num == target) {
        found = true;
        break;  // No need to continue searching
    }
}

System.out.println("Found: " + found);  // true
```

### Break Only Exits Innermost Loop

In nested loops, break only exits the innermost loop.

```java
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (j == 1) {
            break;  // Only exits inner loop
        }
        System.out.println("i=" + i + ", j=" + j);
    }
}
// Output: i=0,j=0  i=1,j=0  i=2,j=0
```

### Labeled Break

Use a label to break out of outer loops.

```java
outer:  // Label
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (i == 1 && j == 1) {
            break outer;  // Breaks out of both loops
        }
        System.out.println("i=" + i + ", j=" + j);
    }
}
// Output: i=0,j=0  i=0,j=1  i=0,j=2  i=1,j=0
```

---

## Continue Statement

The `continue` statement skips the rest of the current iteration and moves to the next iteration.

### Basic Continue

```java
// Skip even numbers
for (int i = 0; i < 10; i++) {
    if (i % 2 == 0) {
        continue;  // Skip to next iteration
    }
    System.out.println(i);
}
// Output: 1, 3, 5, 7, 9

// Skip invalid data
String[] items = {"apple", "", "banana", null, "cherry"};

for (String item : items) {
    if (item == null || item.isEmpty()) {
        continue;  // Skip invalid items
    }
    System.out.println(item.toUpperCase());
}
// Output: APPLE, BANANA, CHERRY
```

### Continue in While Loop

```java
int i = 0;
while (i < 10) {
    i++;
    if (i % 2 == 0) {
        continue;  // Skip even numbers
    }
    System.out.println(i);
}
// Output: 1, 3, 5, 7, 9
```

### Labeled Continue

Use a label to continue an outer loop.

```java
outer:
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (j == 1) {
            continue outer;  // Continue outer loop
        }
        System.out.println("i=" + i + ", j=" + j);
    }
}
// Output: i=0,j=0  i=1,j=0  i=2,j=0
```

---

## Return Statement

The `return` statement exits the current method. In loops, it exits both the loop and the method.

```java
public int findIndex(int[] array, int target) {
    for (int i = 0; i < array.length; i++) {
        if (array[i] == target) {
            return i;  // Found - exit method with result
        }
    }
    return -1;  // Not found
}

public void processItems(List<String> items) {
    if (items == null || items.isEmpty()) {
        return;  // Early return - exit method
    }
    
    for (String item : items) {
        System.out.println(item);
    }
}
```

---

## Nested Loops

Loops can be nested inside other loops.

### Basic Nested Loop

```java
// Multiplication table
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= 5; j++) {
        System.out.print(i * j + "\t");
    }
    System.out.println();
}
// Output:
// 1  2  3  4  5
// 2  4  6  8  10
// 3  6  9  12 15
// 4  8  12 16 20
// 5  10 15 20 25
```

### 2D Array Iteration

```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

// Using indices
for (int row = 0; row < matrix.length; row++) {
    for (int col = 0; col < matrix[row].length; col++) {
        System.out.print(matrix[row][col] + " ");
    }
    System.out.println();
}

// Using for-each
for (int[] row : matrix) {
    for (int value : row) {
        System.out.print(value + " ");
    }
    System.out.println();
}
```

### Pattern Printing

```java
// Right triangle
int n = 5;
for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= i; j++) {
        System.out.print("* ");
    }
    System.out.println();
}
// Output:
// *
// * *
// * * *
// * * * *
// * * * * *

// Pyramid
for (int i = 1; i <= n; i++) {
    // Print spaces
    for (int j = n - i; j > 0; j--) {
        System.out.print(" ");
    }
    // Print stars
    for (int j = 1; j <= (2 * i - 1); j++) {
        System.out.print("*");
    }
    System.out.println();
}
```

---

## Loop Performance Considerations

### Move Invariants Outside the Loop

```java
// Bad: length calculated every iteration
for (int i = 0; i < list.size(); i++) {
    // list.size() called on every iteration
}

// Better: calculate once
int size = list.size();
for (int i = 0; i < size; i++) {
    // size is a local variable
}

// Best for reading: use for-each
for (String item : list) {
    // Clean and efficient
}
```

### Avoid Object Creation in Loops

```java
// Bad: creates new StringBuilder each iteration
for (int i = 0; i < 1000; i++) {
    StringBuilder sb = new StringBuilder();
    sb.append(i);
    // ...
}

// Better: reuse the object
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.setLength(0);  // Clear instead of recreating
    sb.append(i);
    // ...
}
```

---

## Common Mistakes

### 1. Off-by-One Errors

```java
int[] arr = {1, 2, 3, 4, 5};

// Wrong: ArrayIndexOutOfBoundsException
for (int i = 0; i <= arr.length; i++) {  // Should be <, not <=
    System.out.println(arr[i]);
}

// Correct
for (int i = 0; i < arr.length; i++) {
    System.out.println(arr[i]);
}
```

### 2. Modifying Collection While Iterating

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));

// Wrong: ConcurrentModificationException
for (String s : list) {
    if (s.equals("b")) {
        list.remove(s);  // Modifying while iterating
    }
}

// Correct: Use Iterator
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("b")) {
        it.remove();  // Safe removal
    }
}

// Or use removeIf (Java 8+)
list.removeIf(s -> s.equals("b"));
```

### 3. Forgetting break in Switch

```java
// Wrong: falls through to all cases
switch (day) {
    case 1:
        System.out.println("Monday");
        // Missing break!
    case 2:
        System.out.println("Tuesday");  // Also prints!
        break;
}

// Correct: use break or arrow syntax
switch (day) {
    case 1 -> System.out.println("Monday");
    case 2 -> System.out.println("Tuesday");
}
```

### 4. Infinite Loops

```java
// Bug: condition never becomes false
int i = 0;
while (i < 10) {
    System.out.println(i);
    // Forgot i++
}

// Bug: wrong direction
for (int i = 10; i > 0; i++) {  // Should be i--
    System.out.println(i);
}
```

---

## Summary

| Construct | Use When |
|-----------|----------|
| `if-else` | Simple conditions |
| `switch` | Multiple values for one variable |
| `switch expression` | Need a return value (Java 14+) |
| `for` | Known number of iterations |
| `for-each` | Iterating over collections/arrays |
| `while` | Unknown iterations, condition first |
| `do-while` | At least one iteration needed |
| `break` | Exit loop/switch early |
| `continue` | Skip to next iteration |
| Labeled `break`/`continue` | Exit/continue outer loops |

**Key Points:**
- Always use braces for if/else blocks
- Use switch expressions (Java 14+) for cleaner code
- For-each is cleaner when you don't need the index
- Be careful with infinite loops - always ensure termination
- Use labeled break/continue for nested loops
- Don't modify collections while iterating with for-each
