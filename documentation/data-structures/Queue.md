# Queue — Complete Guide

## What is a Queue?

A queue is a data structure that follows the **FIFO** principle — **First In, First Out**. The first item you add is the first item you take out.

### Real-Life Analogy

**A line at a movie theater:**
- New people join at the **back** of the line
- The person at the **front** gets served first
- First person who joined the line is the first person to get a ticket
- No cutting the line — order is strictly maintained

Other real-life examples:
- **Print queue** — first document sent is the first one printed
- **Customer service** — calls are answered in the order received
- **Task scheduling** — CPU processes tasks in the order they arrive
- **Message queue** — messages are processed in the order they were sent

### Visual Structure

```
  front                              back
    |                                  |
    v                                  v
+-------+    +-------+    +-------+
| Alice | -> |  Bob  | -> |Charlie|
+-------+    +-------+    +-------+

dequeue from front          enqueue to back
```

---

## The Problem Without a Queue

A plain array lets you add/remove from anywhere. A Queue **enforces the rule**: add at the back, remove from the front. This ensures fairness (first come, first served) and prevents accidentally processing items out of order.

Without a Queue class, you'd have to remember "only use push and shift on this array" — but nothing stops you from accidentally using `pop`, `splice`, or accessing by index. The Queue class enforces this discipline.

---

## Why Generics Make It Reusable

Without generics, you'd need separate classes for every type:

```typescript
class StringQueue { ... }
class NumberQueue { ... }
class TaskQueue { ... }
```

With `Queue<T>`, one class handles all types:

```typescript
const strQueue = new Queue<string>();    // only strings allowed
strQueue.enqueue("Alice");               // OK
strQueue.enqueue(42);                    // TypeScript ERROR

const numQueue = new Queue<number>();    // only numbers allowed
numQueue.enqueue(1);                     // OK
numQueue.enqueue("hello");               // TypeScript ERROR
```

The `<T>` flows through every method:
- `enqueue(input: T)` — only accepts the correct type
- `dequeue(): T | undefined` — returns the correct type
- `front(): T | undefined` — returns the correct type

---

## Implementation

```typescript
class Queue<T> {
    private items: T[] = [];

    // Add item to the back of the queue
    public enqueue(input: T): void {
        this.items.push(input);
    }

    // Remove and return the front item
    public dequeue(): T | undefined {
        return this.items.shift();
    }

    // Look at the front item without removing it
    public front(): T | undefined {
        return this.items[0];
    }

    // Check if the queue has no items
    public isEmpty(): boolean {
        return this.size() === 0;
    }

    // Return the number of items
    public size(): number {
        return this.items.length;
    }
}
```

---

## Method Breakdown

### enqueue(input: T) — Add to Back

Adds an item to the back of the queue. It will be the LAST one served.

```typescript
const queue = new Queue<string>();
queue.enqueue("Alice");    // queue: [Alice]           front -> Alice
queue.enqueue("Bob");      // queue: [Alice, Bob]      front -> Alice
queue.enqueue("Charlie");  // queue: [Alice, Bob, Charlie]  front -> Alice
```

Uses `push()` to add to the end of the internal array.

### dequeue() — Remove from Front

Removes and returns the front item (the one that has been waiting longest). Returns `undefined` if the queue is empty.

```typescript
queue.dequeue();  // returns "Alice",  queue: [Bob, Charlie]    front -> Bob
queue.dequeue();  // returns "Bob",    queue: [Charlie]         front -> Charlie
queue.dequeue();  // returns "Charlie", queue: []               empty
queue.dequeue();  // returns undefined                          nothing to dequeue
```

Uses `shift()` to remove from the front of the internal array.

### front() — Look at Front Without Removing

Returns the front item but does NOT remove it. The queue stays the same. Returns `undefined` if empty.

```typescript
const queue = new Queue<string>();
queue.enqueue("Alice");
queue.enqueue("Bob");
queue.front();   // returns "Alice", queue still: [Alice, Bob]
queue.front();   // returns "Alice" again, nothing changed
```

### isEmpty() — Check If Empty

Returns `true` if the queue has no items, `false` otherwise.

```typescript
const queue = new Queue<number>();
queue.isEmpty();   // true
queue.enqueue(1);
queue.isEmpty();   // false
queue.dequeue();
queue.isEmpty();   // true
```

### size() — Get Item Count

Returns how many items are currently in the queue.

```typescript
const queue = new Queue<number>();
queue.size();      // 0
queue.enqueue(1);
queue.enqueue(2);
queue.size();      // 2
queue.dequeue();
queue.size();      // 1
```

---

## Complete Walkthrough with Output

```typescript
const queue = new Queue<string>();
queue.enqueue("Alice");
queue.enqueue("Bob");
queue.enqueue("Charlie");
console.log("Front:", queue.front());       // Front: Alice
console.log("Dequeue:", queue.dequeue());   // Dequeue: Alice
console.log("Front:", queue.front());       // Front: Bob
console.log("Size:", queue.size());         // Size: 2

const numQueue = new Queue<number>();
numQueue.enqueue(1);
numQueue.enqueue(2);
numQueue.enqueue(3);
console.log("Dequeue:", numQueue.dequeue());  // Dequeue: 1
console.log("Dequeue:", numQueue.dequeue());  // Dequeue: 2
console.log("Empty?", numQueue.isEmpty());    // Empty? false
```

**Step-by-step trace for the string queue:**

```
enqueue("Alice"):   items = ["Alice"]                front -> Alice
enqueue("Bob"):     items = ["Alice", "Bob"]         front -> Alice
enqueue("Charlie"): items = ["Alice", "Bob", "Charlie"]  front -> Alice
front():            returns "Alice"                  items unchanged
dequeue():          returns "Alice"                  items = ["Bob", "Charlie"]  front -> Bob
front():            returns "Bob"                    items unchanged
size():             returns 2
```

---

## How the Array Methods Work

| Queue Method | Array Method | What It Does |
|-------------|-------------|-------------|
| `enqueue()` | `push()` | Adds to the END of the array |
| `dequeue()` | `shift()` | Removes from the BEGINNING of the array |
| `front()` | `items[0]` | Reads the FIRST element (index 0) |

The key insight: `push` adds to the end, `shift` removes from the beginning. This naturally creates FIFO behavior — first item pushed is at index 0, and `shift` always removes index 0 first.

---

## Core Operations Summary

| Operation | What It Does | Returns | Time Complexity |
|-----------|-------------|---------|----------------|
| `enqueue(item)` | Add to back | `void` | O(1) |
| `dequeue()` | Remove from front | `T \| undefined` | O(n)* |
| `front()` | Look at front | `T \| undefined` | O(1) |
| `isEmpty()` | Check if empty | `boolean` | O(1) |
| `size()` | Count items | `number` | O(1) |

*`shift()` is O(n) because after removing the first element, every remaining element has to be re-indexed (shifted left by one position). For most use cases this is fine. For performance-critical queues with thousands of items, a linked list-based queue avoids this cost.

---

## Key TypeScript Concepts in the Queue

### `private items: T[] = []`

The `private` keyword prevents external code from directly accessing the internal array. Users can only interact through `enqueue`, `dequeue`, etc. This is **encapsulation**.

### `T | undefined` Return Type

`dequeue()` and `front()` might be called on an empty queue. Returning `undefined` communicates "nothing here" without throwing an error. The caller handles this possibility.

### `isEmpty()` Delegates to `size()`

```typescript
public isEmpty(): boolean {
    return this.size() === 0;
}
```

Instead of checking `this.items.length === 0` directly, `isEmpty` calls `size()`. This means if the size logic ever changes (e.g., using a counter instead of `.length`), only one place needs updating. Either approach is fine for a simple class like this.

---

## Common Pitfalls

### Pitfall 1: Confusing FIFO and LIFO

```
Queue (FIFO):  enqueue 1, 2, 3 → dequeue gets 1, 2, 3  (same order)
Stack (LIFO):  push 1, 2, 3    → pop gets 3, 2, 1      (reversed order)
```

If you dequeue and get the LAST item added, you built a stack, not a queue.

### Pitfall 2: Using push + pop (That's a Stack!)

```typescript
// WRONG — this is LIFO (stack behavior), not FIFO
enqueue(item) { this.items.push(item); }
dequeue()     { return this.items.pop(); }  // pop removes from END, not front!

// RIGHT — push to end, shift from front
enqueue(item) { this.items.push(item); }
dequeue()     { return this.items.shift(); }  // shift removes from FRONT
```

### Pitfall 3: Using console.log(queue.front()) Before Any Enqueue

`front()` returns `undefined` on an empty queue. If your code assumes it always returns a value, you'll get bugs:

```typescript
const queue = new Queue<string>();
console.log(queue.front().toUpperCase());  // ERROR: Cannot read property of undefined

// Safe approach:
const item = queue.front();
if (item !== undefined) {
    console.log(item.toUpperCase());
}
```

### Pitfall 4: Adding `<T>` on Methods (Type Parameter Shadowing)

Same as Stack — don't add `<T>` on individual methods inside a generic class. The class-level `<T>` already applies to all methods.

```typescript
// WRONG
class Queue<T> {
    enqueue<T>(item: T): void { ... }  // shadows class T!
}

// RIGHT
class Queue<T> {
    enqueue(item: T): void { ... }     // uses class T
}
```

---

## Stack vs Queue — Side-by-Side Comparison

| Feature | Stack (LIFO) | Queue (FIFO) |
|---------|-------------|--------------|
| Add item | `push()` — top/end | `enqueue()` — back/end |
| Remove item | `pop()` — top/end | `dequeue()` — front/beginning |
| Peek | `peek()` — top | `front()` — front |
| Add position | End of array | End of array |
| Remove position | End of array | Beginning of array |
| Analogy | Stack of plates | Movie theater line |
| Use cases | Undo/redo, browser history, DFS | Task scheduling, BFS, print queue |

**The key difference is WHERE you remove from:**
- Stack removes from the **same end** you add to (both at the end)
- Queue removes from the **opposite end** (add at end, remove from beginning)

---

## Real-World Use Cases

- **Task scheduling** — process tasks in the order they arrive
- **Print queue** — print documents in submission order
- **Message queues** — RabbitMQ, Kafka, SQS process messages in order
- **Breadth-First Search (BFS)** — explore nearest neighbors first
- **Rate limiting** — process requests in the order they were received
- **Buffer** — video/audio streaming buffers data in FIFO order