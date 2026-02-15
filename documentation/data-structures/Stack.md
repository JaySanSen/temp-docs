# Stack — Complete Guide

## What is a Stack?

A stack is a data structure that follows the **LIFO** principle — **Last In, First Out**. The last item you add is the first item you take out.

### Real-Life Analogy

**A stack of plates in a cafeteria:**
- You place a clean plate on top of the stack
- When someone needs a plate, they take the one from the top
- You never pull a plate from the middle or bottom — always the top
- The last plate placed is the first plate taken

Other real-life examples:
- **Browser back button** — the last page you visited is the first one you go back to
- **Undo/Redo** — the last action you did is the first one undone
- **Function call stack** — the last function called is the first one to return

### Visual Structure

```
         +-----+
  top -> | 30  |   <-- last added, first removed
         +-----+
         | 20  |
         +-----+
         | 10  |   <-- first added, last removed
         +-----+
```

---

## The Problem Without a Stack

In JavaScript, a plain array has no rules — you can push, pop, shift, splice from anywhere. A Stack **enforces discipline**: you can ONLY interact with the top element. This makes certain problems (undo/redo, browser history, function call tracking, expression parsing) much simpler and safer.

Without a Stack class, you'd have to remember "only use push and pop on this array" — but nothing stops you from accidentally using `splice` or `shift`. The Stack class enforces this rule.

---

## Why Generics Make It Reusable

Without generics, you'd need separate classes for every type:

```typescript
class NumberStack { ... }
class StringStack { ... }
class UserStack { ... }
```

All with identical logic — only the types differ. With `Stack<T>`, one class works for everything:

```typescript
const numStack = new Stack<number>();    // only numbers allowed
numStack.push(10);                       // OK
numStack.push("hello");                  // TypeScript ERROR

const strStack = new Stack<string>();    // only strings allowed
strStack.push("hello");                  // OK
strStack.push(10);                       // TypeScript ERROR
```

The `<T>` is a type parameter — a placeholder that gets replaced with a real type when you create the stack. It flows through every method:
- `push(input: T)` — only accepts the correct type
- `pop(): T | undefined` — returns the correct type
- `peek(): T | undefined` — returns the correct type

---

## Implementation

```typescript
class Stack<T> {
    private items: T[] = [];

    // Add item to the top of the stack
    public push(input: T): void {
        this.items.unshift(input);
    }

    // Remove and return the top item
    public pop(): T | undefined {
        return this.items.shift();
    }

    // Look at the top item without removing it
    public peek(): T | undefined {
        return this.items[0];
    }

    // Check if the stack has no items
    public isEmpty(): boolean {
        return this.items.length === 0;
    }

    // Return the number of items
    public size(): number {
        return this.items.length;
    }
}
```

---

## Method Breakdown

### push(input: T) — Add to Top

Adds an item to the top of the stack. The new item becomes the top element.

```typescript
const stack = new Stack<number>();
stack.push(10);  // stack: [10]         top -> 10
stack.push(20);  // stack: [20, 10]     top -> 20
stack.push(30);  // stack: [30, 20, 10] top -> 30
```

Uses `unshift()` to add to the front of the internal array (front = top in our implementation).

### pop() — Remove from Top

Removes and returns the top item. Returns `undefined` if the stack is empty.

```typescript
stack.pop();   // returns 30, stack: [20, 10]  top -> 20
stack.pop();   // returns 20, stack: [10]      top -> 10
stack.pop();   // returns 10, stack: []        empty
stack.pop();   // returns undefined            nothing to pop
```

Uses `shift()` to remove from the front of the internal array.

### peek() — Look at Top Without Removing

Returns the top item but does NOT remove it. The stack stays the same. Returns `undefined` if empty.

```typescript
const stack = new Stack<number>();
stack.push(10);
stack.push(20);
stack.peek();   // returns 20, stack still: [20, 10]
stack.peek();   // returns 20 again, nothing changed
```

### isEmpty() — Check If Empty

Returns `true` if the stack has no items, `false` otherwise.

```typescript
const stack = new Stack<number>();
stack.isEmpty();  // true
stack.push(10);
stack.isEmpty();  // false
stack.pop();
stack.isEmpty();  // true
```

### size() — Get Item Count

Returns how many items are currently in the stack.

```typescript
const stack = new Stack<number>();
stack.size();    // 0
stack.push(10);
stack.push(20);
stack.size();    // 2
stack.pop();
stack.size();    // 1
```

---

## Complete Walkthrough with Output

```typescript
const numberStack = new Stack<number>();
numberStack.push(10);
numberStack.push(20);
numberStack.push(30);
console.log("Peek:", numberStack.peek());       // Peek: 30
console.log("Pop:", numberStack.pop());         // Pop: 30
console.log("Size:", numberStack.size());       // Size: 2
console.log("Empty?", numberStack.isEmpty());   // Empty? false

const stringStack = new Stack<string>();
stringStack.push("first");
stringStack.push("second");
console.log("Pop:", stringStack.pop());         // Pop: second
console.log("Pop:", stringStack.pop());         // Pop: first
console.log("Empty?", stringStack.isEmpty());   // Empty? true
```

**Step-by-step trace for numberStack:**

```
push(10):  items = [10]          top -> 10
push(20):  items = [20, 10]     top -> 20
push(30):  items = [30, 20, 10] top -> 30
peek():    returns 30            items unchanged
pop():     returns 30            items = [20, 10]  top -> 20
size():    returns 2
isEmpty(): returns false
```

---

## Two Implementation Approaches

There are two valid ways to implement a stack using an array:

### Approach 1: Front of Array = Top (our implementation)

```typescript
push(item)  -> this.items.unshift(item)   // add to front
pop()       -> this.items.shift()          // remove from front
peek()      -> this.items[0]               // front element
```

### Approach 2: End of Array = Top (more performant)

```typescript
push(item)  -> this.items.push(item)       // add to end
pop()       -> this.items.pop()            // remove from end
peek()      -> this.items[this.items.length - 1]  // last element
```

### Performance Comparison

| Operation | Approach 1 (unshift/shift) | Approach 2 (push/pop) |
|-----------|---------------------------|----------------------|
| push | O(n) — shifts all elements right | O(1) — just appends |
| pop | O(n) — shifts all elements left | O(1) — just removes last |
| peek | O(1) — index 0 | O(1) — last index |

**Why the difference?** `unshift` and `shift` operate on the FRONT of the array, so every other element has to be shuffled one position. `push` and `pop` operate on the END, so nothing else moves.

**Both give correct LIFO behavior.** For small arrays (which is most use cases), the difference is negligible. For large arrays (thousands+ of items), Approach 2 is significantly faster.

---

## Core Operations Summary

| Operation | What It Does | Returns | Time Complexity |
|-----------|-------------|---------|----------------|
| `push(item)` | Add to top | `void` | O(1)* |
| `pop()` | Remove from top | `T \| undefined` | O(1)* |
| `peek()` | Look at top | `T \| undefined` | O(1) |
| `isEmpty()` | Check if empty | `boolean` | O(1) |
| `size()` | Count items | `number` | O(1) |

*O(1) with push/pop approach. O(n) with unshift/shift approach.

---

## Key TypeScript Concepts in the Stack

### `private items: T[] = []`

The `private` keyword means no one outside the class can directly access or modify `items`. Users MUST use `push`, `pop`, etc. This is called **encapsulation** — hiding internal state and exposing a controlled interface.

### `T | undefined` Return Type

`pop()` and `peek()` might be called on an empty stack. Instead of throwing an error, we return `undefined` to say "there's nothing here." The caller must handle this possibility.

### Inline Initialization `= []`

`private items: T[] = []` initializes the array at declaration time. No constructor needed for this simple default. The array starts empty and grows as items are pushed.

---

## Common Pitfalls

### Pitfall 1: Using unshift/shift When Performance Matters

For small stacks this is fine, but for large datasets (1000+ items), `push`/`pop` is much faster because `unshift`/`shift` re-index every element.

### Pitfall 2: Not Handling Empty Stack

Always check `isEmpty()` before `pop()` or `peek()` if your code can't handle `undefined`:

```typescript
const result = stack.pop();
if (result !== undefined) {
    // safe to use result
}
```

### Pitfall 3: Verbose isEmpty

```typescript
// WRONG — redundant ternary
return this.items.length === 0 ? true : false;

// RIGHT — the comparison already returns a boolean
return this.items.length === 0;
```

### Pitfall 4: Adding `<T>` on Methods Inside a Generic Class

```typescript
// WRONG — <T> on push creates a NEW type parameter that shadows the class T
class Stack<T> {
    push<T>(item: T): void { ... }  // This T is NOT the same as the class T!
}

// RIGHT — method uses the class-level T automatically
class Stack<T> {
    push(item: T): void { ... }  // This T IS the class T
}
```

This is called **type parameter shadowing**. The method's `<T>` creates a separate type variable that hides the class's `<T>`. The method would accept ANY type, breaking the stack's type safety.

---

## Stack vs Queue — Quick Comparison

| Feature | Stack (LIFO) | Queue (FIFO) |
|---------|-------------|--------------|
| Add item | `push()` — top | `enqueue()` — back |
| Remove item | `pop()` — top | `dequeue()` — front |
| Peek | `peek()` — top | `front()` — front |
| Analogy | Stack of plates | Movie theater line |
| Key difference | Remove from SAME end you add to | Remove from OPPOSITE end |

---

## Real-World Use Cases

- **Undo/Redo systems** — push actions, pop to undo
- **Browser back/forward** — push visited pages, pop to go back
- **Function call stack** — each function call pushes, each return pops
- **Expression evaluation** — parsing balanced parentheses, postfix notation
- **Depth-First Search (DFS)** — explore deepest path first, backtrack by popping