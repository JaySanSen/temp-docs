# Linked List — Complete Guide

## What is a Linked List?

A linked list is a **chain of nodes** where each node holds a value and a pointer to the next node.

### Array vs Linked List — The Core Difference

**Array = a row of lockers in a hallway:**
- All lockers are side by side, numbered 0, 1, 2, 3...
- To find locker 5, you walk straight to position 5 (instant access — O(1))
- To INSERT a new locker in the middle, you have to physically shift every locker after it to make room (O(n))

**Linked List = a treasure hunt with clues:**
- Each stop (node) has two things: a **treasure** (the value) and a **clue to the next stop** (a pointer)
- To find the 5th item, you MUST start at the first stop and follow clues one by one (O(n))
- To INSERT a new stop, you just change where the clues point — no shifting needed (O(1) if you have the position)

### Visual Structure

```
[Node1] --> [Node2] --> [Node3] --> null
  ^
 head (the starting point — we always know where this is)
```

Each node:
```
+--------+--------+
| value  |  next  |  --> points to another node (or null if it's the last one)
+--------+--------+
```

---

## The Building Block: ListNode

Every linked list is made of **nodes**. A node holds exactly two things:
1. **value** — the actual data (a number, string, object, etc.)
2. **next** — a pointer to the next node in the chain, or `null` if it's the last node

### Implementation

```typescript
class ListNode<T> {
    public value: T;
    public next: ListNode<T> | null;

    constructor(value: T) {
        this.value = value;
        this.next = null;  // new nodes always start disconnected
    }
}
```

### Why the Constructor is Needed

Without a constructor, the node would be created in an **invalid state** — `value` would be `undefined` until someone manually sets it. The constructor **guarantees** every node is valid the moment it's created.

- `value` — REQUIRED parameter. You always know what data you're storing when you create a node.
- `next` — defaults to `null`. You almost never know the next neighbor at creation time. The LinkedList will connect it later.

**Analogy:** Creating a new train car — you paint a number on it (value), but it's sitting alone in the workshop (next = null) until someone hooks it to the train.

### CRITICAL: Why `next` is `ListNode<T> | null`, NOT `T | null`

This is a common mistake. The `next` property is NOT another value — it's a **pointer to another NODE**.

```
WRONG:  next: T | null
  [10 | 20]  — I know the next VALUE is 20, but where's 30? Dead end.

RIGHT:  next: ListNode<T> | null
  [10 | ref] ---> [20 | ref] ---> [30 | null]  — I can follow the whole chain!
```

If `next` were `T | null`, node 1 would just know the VALUE of node 2 (say, 20), but it would have no way to get to node 3. The chain would break. By making `next: ListNode<T> | null`, node 1 points to the entire node 2 **object**, which itself contains a value AND a pointer to node 3.

### Why Properties are `public`, Not `private`

The `LinkedList` class needs to READ and MODIFY `value` and `next` on each node. With `private`, only the `ListNode` class itself can access those properties — the LinkedList couldn't do things like `node.next = newNode` or read `node.value`.

---

## The LinkedList Class

The LinkedList is the **manager** that keeps track of the chain and provides operations (append, prepend, remove, etc.).

### Properties

```typescript
class LinkedList<T> {
    public head: ListNode<T> | null;  // pointer to the first node
    private count: number;             // how many nodes in the list

    constructor() {
        this.head = null;  // empty list
        this.count = 0;
    }
}
```

- **`head`** — a pointer to the FIRST node (or `null` if the list is empty). This is our entry point — without it, we can't access anything.
- **`count`** — tracks how many nodes exist. Private because only the LinkedList itself should modify this.

### How Head Works

`head` always points to whatever is **currently the first node**. It does NOT permanently remember the original first element.

```
Empty list:        head = null
Append 10:         head --> [10 | null]
Append 20:         head --> [10 | next] --> [20 | null]         (head stays at 10)
Append 30:         head --> [10 | next] --> [20 | next] --> [30 | null]  (head stays at 10)
Prepend 5:         head --> [5 | next] --> [10 | next] --> ...  (head MOVES to 5)
Remove 5 (head):   head --> [10 | next] --> [20 | next] --> ... (head MOVES to 10)
Remove 20 (middle): head stays at 10 (middle removal doesn't affect head)
Remove everything:  head = null
```

**Rule:** Head changes when you add/remove at the BEGINNING. Adding/removing in the middle or end doesn't affect head.

---

## Method 1: append(value) — Add to End

Adds a new node at the **end** of the list.

### Two Scenarios

**Scenario 1: Empty list (head is null)**
```
Before: head = null
append(10)
After:  head --> [10 | null]
```
Create a new node and make it the head. Done.

**Scenario 2: List has nodes already**
```
Before: head --> [10 | next] --> [20 | null]
append(30)
After:  head --> [10 | next] --> [20 | next] --> [30 | null]
```
Walk from head to the last node, then attach the new node.

### Implementation

```typescript
public append(input: T): void {
    const newListNode: ListNode<T> = new ListNode(input);
    if (this.head == null) {
        this.head = newListNode;
    } else {
        let currentHead: ListNode<T> = this.head;
        while (currentHead.next != null) {
            currentHead = currentHead.next;
        }
        currentHead.next = newListNode;
    }
    this.count += 1;
}
```

### Why the Traversal Variable Works (Reference vs Copy)

When you write `let currentHead = this.head`, this does NOT create a copy. It creates a **reference** (pointer) to the same object in memory.

**Analogy: Two people pointing at the same train**
- `this.head` is Person A pointing at the engine (first car)
- `currentHead` is Person B ALSO pointing at the same engine

When Person B walks down the train (`currentHead = currentHead.next`), Person B is just moving their finger along the same train. Person A's finger hasn't moved — `this.head` still points at the engine.

When Person B reaches the last car and attaches a new car (`currentHead.next = newListNode`), that new car is attached to the **actual train** — because Person B was always walking along the real train, not a copy.

```
Starting state:
  this.head --> [10 | next] --> [20 | null]
  currentHead ---^  (pointing at same object as head)

After while loop:
  this.head --> [10 | next] --> [20 | null]
  currentHead ----------------^  (moved to node 20)

After currentHead.next = newNode:
  this.head --> [10 | next] --> [20 | next] --> [30 | null]
  currentHead ----------------^  (still at 20, which IS part of the real chain)
```

**Key Rule:** Objects in JavaScript/TypeScript are passed by reference, not by value. Modifying a property ON the object (`currentHead.next = ...`) modifies the real object. Only reassigning the variable itself (`currentHead = new ListNode(...)`) would point it at a disconnected object.

### Design Note: Accept Value, Not Node

The method signature takes `input: T` (a value), NOT `input: ListNode<T>`. The caller shouldn't need to know about `ListNode` — it's an internal implementation detail. The method creates the node internally:

```typescript
// Caller just passes a value — clean and simple
list.append(10);

// NOT this — exposes internal structure
list.append(new ListNode(10));
```

### Optimization Note

`this.count += 1` appears in both the if and else branches. Since it always runs, it can be moved after the if/else to avoid duplication.

---

## Method 2: prepend(value) — Add to Beginning

Adds a new node at the **beginning** of the list.

### Visual

```
Before: head --> [10 | next] --> [20 | null]
prepend(5)
After:  head --> [5 | next] --> [10 | next] --> [20 | null]
```

### Why Order of Operations Matters

You MUST:
1. Point the new node's `.next` to the current head FIRST
2. THEN update `this.head` to the new node

If you did step 2 before step 1, you'd lose the reference to the old first node — it would be disconnected and garbage collected.

```
WRONG ORDER:
  this.head = newNode;           // head now points to newNode, old chain is lost!
  newNode.next = ???             // old head is gone, can't connect

RIGHT ORDER:
  newNode.next = this.head;      // new node grabs the old chain
  this.head = newNode;           // head moves to new node, chain intact
```

**Analogy:** Inserting yourself at the front of a line — first grab onto the person currently at the front (step 1), THEN tell the bouncer "I'm the new first person" (step 2).

### Implementation

```typescript
public prepend(input: T): void {
    const newListNode: ListNode<T> = new ListNode(input);
    newListNode.next = this.head;  // works whether head is null or a real node
    this.head = newListNode;
    this.count += 1;
}
```

### No Special Empty-List Case Needed

Unlike append, prepend doesn't need an if/else:

When the list is **empty** (`this.head == null`):
```
newListNode.next = null;     // this.head is null, so next becomes null (correct for only node)
this.head = newListNode;     // head points to the new (and only) node
```

When the list is **non-empty**:
```
newListNode.next = this.head;  // new node connects to old chain
this.head = newListNode;       // head moves to new node
```

Both cases do the same thing — no branching required.

### Why No Traversal Needed

Prepend only interacts with the head of the list. You never need to walk the chain. This makes prepend O(1) — constant time, regardless of list size. (Compare to append which is O(n) — must walk the entire chain.)

---

## Method 3: find(value) — Search for a Node

Searches the list for a node with a matching value and returns it, or `null` if not found.

### Visual

```
head --> [5 | next] --> [10 | next] --> [20 | next] --> [30 | null]

find(20):  5 (no) --> 10 (no) --> 20 (YES!) --> return node
find(99):  5 (no) --> 10 (no) --> 20 (no) --> 30 (no) --> null --> return null
```

### Implementation

```typescript
public find(input: T): ListNode<T> | null {
    let currentHead: ListNode<T> | null = this.head;
    while (currentHead != null) {
        if (currentHead.value === input) {
            return currentHead;  // early return — found it
        }
        currentHead = currentHead.next;
    }
    return null;  // reached end of list without finding it
}
```

### Early Return Pattern

Returning directly from inside the loop when a match is found is called an **early return**. The moment you find what you're looking for, exit immediately. The `return null` at the bottom is the "didn't find it" fallback. This is clean, standard, and avoids needing `break` or extra variables.

### No Special Empty-List Case Needed

If the list is empty (`this.head == null`), `currentHead` starts as `null`, the while loop never executes, and we return `null` naturally.

---

## Common Pitfalls and Mistakes

### Pitfall 1: `next: T | null` Instead of `next: ListNode<T> | null`

```typescript
// WRONG — breaks the chain
public next: T | null;

// RIGHT — each node points to the next NODE (which has its own value AND next)
public next: ListNode<T> | null;
```

### Pitfall 2: Loop Condition `currentHead.next != null` Skips the Last Node

This is the most common linked list bug:

```typescript
// WRONG — stops BEFORE the last node, never checks its value
while (currentHead.next != null) {
    if (currentHead.value === input) { return currentHead; }
    currentHead = currentHead.next;
}
// The last node is NEVER checked!
```

**Why it happens:** When `currentHead` is at the last node, `currentHead.next` is `null`, so the loop exits WITHOUT checking the last node's value.

**The fix:** Loop while `currentHead` itself is not null:

```typescript
// RIGHT — checks EVERY node including the last one
let currentHead: ListNode<T> | null = this.head;
while (currentHead != null) {
    if (currentHead.value === input) { return currentHead; }
    currentHead = currentHead.next;
}
```

**When IS `currentHead.next != null` correct?**
In `append()` — because there you WANT to stop AT the last node (to set its `.next`), not go past it. In `find()`, you want to CHECK every node, so you loop while `currentHead` itself is not null.

### Pitfall 3: Wrong Order in Prepend

```typescript
// WRONG — loses the chain
this.head = newNode;
newNode.next = this.head;  // this.head is now newNode, so newNode.next = newNode (infinite loop!)

// RIGHT — grab chain first, then update head
newNode.next = this.head;
this.head = newNode;
```

### Pitfall 4: Forgetting to Update Count

Every method that adds or removes nodes must update `this.count`. Easy to forget, especially in methods with multiple code paths.

### Pitfall 5: Private Properties on ListNode

If `ListNode.value` and `ListNode.next` are `private`, the `LinkedList` class cannot read or modify them. They must be `public` (or use getters/setters).

### Pitfall 6: Type Mismatch on Traversal Variable

When the loop might assign `null` to the traversal variable (because `currentHead.next` could be `null`), the variable type must include `null`:

```typescript
// WRONG — TypeScript error because .next could be null
let currentHead: ListNode<T> = this.head;

// RIGHT — matches the reality that currentHead can become null
let currentHead: ListNode<T> | null = this.head;
```

**Exception:** In `append()`, the loop condition `currentHead.next != null` guarantees we never assign `null` to `currentHead`, so the type `ListNode<T>` (without null) is fine there.

---

## When to Use Which Loop Condition

| Loop Condition | Stops At | Use For |
|----------------|----------|---------|
| `while (current != null)` | After the last node (current becomes null) | **find**, **toArray** — need to visit/check every node |
| `while (current.next != null)` | At the last node (current IS the last node) | **append** — need to stop AT the last node to modify its `.next` |

---

## Generics in the Linked List

The `<T>` on both `ListNode<T>` and `LinkedList<T>` makes the entire data structure type-safe and reusable:

```typescript
// Same code, different types — fully type-safe
const numList = new LinkedList<number>();
numList.append(10);       // only numbers allowed
numList.append("hello");  // TypeScript ERROR

const strList = new LinkedList<string>();
strList.append("hello");  // only strings allowed
strList.append(10);       // TypeScript ERROR
```

Without generics, you'd need `NumberLinkedList`, `StringLinkedList`, `UserLinkedList` — separate classes for every type, all with identical logic.

The `<T>` flows through the entire structure:
- `LinkedList<number>` → `head: ListNode<number> | null`
- `ListNode<number>` → `value: number`, `next: ListNode<number> | null`
- `append(input: number)` — only accepts numbers
- `find(input: number)` → returns `ListNode<number> | null`

---

## Methods Still To Implement

- **remove(value)** — Remove a node with a specific value
- **toArray()** — Convert the linked list to an array for easy viewing
- **isEmpty()** — Check if the list has no nodes
- **size** — Return the count of nodes (getter or method)

---

## Summary So Far

| Method | What It Does | Time Complexity | Traversal Needed? |
|--------|-------------|----------------|-------------------|
| `append(value)` | Add to end | O(n) — walk to last node | Yes |
| `prepend(value)` | Add to beginning | O(1) — just update head | No |
| `find(value)` | Search for a value | O(n) — walk until found | Yes |

---

*This document will be updated as we implement more methods.*