# 17. Testing with Mocha

[<- Previous: Error Handling](./16-error-handling.md) | [Next: Type Guards ->](./18-type-guards.md)

**Quick Reference:** [Testing Cheatsheet](../cheatsheets/testing-mocha-cheatsheet.md)

---

## Overview

Testing ensures your code works correctly. Mocha is a test framework that runs your tests and reports results. We use Node's built-in `assert` module for assertions.

**Why Write Tests?**
- Catch bugs before production
- Refactor with confidence
- Document expected behavior
- Regression prevention

**Types of Tests:**
- **Unit tests**: Test individual functions/classes in isolation
- **Integration tests**: Test multiple components together
- **End-to-end tests**: Test complete user flows

---

## Setup

### Install Dependencies

```bash
npm install mocha @types/mocha --save-dev
```

### Configure package.json

```json
{
  "scripts": {
    "test": "npx tsc && mocha ./build/tests/index.test.js"
  }
}
```

### Project Structure

```
project/
├── src/
│   └── calculator.ts
├── tests/
│   ├── index.test.ts     # Import all tests
│   └── sample.test.ts
└── build/                 # Compiled output
```

---

## Basic Test Structure

```typescript
// tests/sample.test.ts
import * as assert from 'assert';

describe("Calculator", () => {
    describe("add()", () => {
        it("should add two positive numbers", () => {
            assert.strictEqual(2 + 3, 5);
        });
        
        it("should handle negative numbers", () => {
            assert.strictEqual(-1 + 1, 0);
        });
        
        it("should handle zero", () => {
            assert.strictEqual(0 + 5, 5);
        });
    });
});
```

---

## Describe and It Blocks

Tests are organized hierarchically. `describe` groups related tests, `it` defines individual test cases. Use descriptive names that read like documentation:

```typescript
// describe - groups related tests
describe("Feature or Module", () => {
    
    // Nested describe - sub-groups
    describe("Specific function", () => {
        
        // it - individual test case
        it("should do something specific", () => {
            // Test code
        });
        
        it("should handle edge case", () => {
            // Test code
        });
    });
});
```

---

## Node's Assert Module

We use Node's built-in `assert` module for assertions. It's simple and requires no extra dependencies:

```typescript
import * as assert from 'assert';

// Strict equality (===)
assert.strictEqual(actual, expected);
assert.strictEqual(5, 5);           // ✅ passes
assert.strictEqual("5", 5);         // ❌ fails (different types)

// Not equal
assert.notStrictEqual(actual, expected);
assert.notStrictEqual(5, 10);       // ✅ passes

// Deep equality (for objects/arrays)
assert.deepStrictEqual({ a: 1 }, { a: 1 });     // ✅ passes
assert.deepStrictEqual([1, 2], [1, 2]);         // ✅ passes

// Truthiness
assert.ok(value);                   // Passes if value is truthy
assert.ok(true);                    // ✅ passes
assert.ok(1);                       // ✅ passes
assert.ok("hello");                 // ✅ passes

// Check for throws
assert.throws(() => {
    throw new Error("oops");
});

// Check specific error
assert.throws(
    () => { throw new Error("oops"); },
    Error
);
```

---

## Common Assert Methods

| Method | Description |
|--------|-------------|
| `assert.strictEqual(a, b)` | a === b |
| `assert.notStrictEqual(a, b)` | a !== b |
| `assert.deepStrictEqual(a, b)` | Deep comparison for objects/arrays |
| `assert.ok(value)` | Value is truthy |
| `assert.throws(fn)` | Function throws an error |
| `assert.fail(message)` | Force test to fail |

---

## Hooks (Setup and Teardown)

Hooks run code before/after tests. Use them for setup (creating objects) and teardown (cleanup):

| Hook | When it runs |
|------|-------------|
| `before` | Once before ALL tests in describe |
| `after` | Once after ALL tests in describe |
| `beforeEach` | Before EACH test |
| `afterEach` | After EACH test |

```typescript
import * as assert from 'assert';

describe("My very own test cases", function () {
    before(() => {
        console.log("this runs only once before all the test cases");
    });
    
    beforeEach(() => {
        console.log("Before each runs before each test case");
    });
    
    after(() => {
        console.log("this runs after all the test cases");
    });
    
    afterEach(() => {
        console.log("this runs after each test case");
    });

    it('sample test case 1', () => {
        console.log("Hey from test case 1");
    });
    
    it('sample test case 2', () => {
        console.log("Hey from test case 2");
    });
});
```

### Execution Order

```
this runs only once before all the test cases
Before each runs before each test case
Hey from test case 1
this runs after each test case
Before each runs before each test case
Hey from test case 2
this runs after each test case
this runs after all the test cases
```

---

## Testing Exceptions

To test that a function throws an error:

```typescript
import * as assert from 'assert';

function divide(a: number, b: number): number {
    if (b === 0) throw new Error("Division by zero");
    return a / b;
}

describe("Error handling", () => {
    it("should throw on division by zero", () => {
        assert.throws(() => {
            divide(10, 0);
        });
    });
    
    it("should throw specific error type", () => {
        assert.throws(
            () => divide(10, 0),
            Error
        );
    });
    
    it("should throw with specific message", () => {
        assert.throws(
            () => divide(10, 0),
            { message: "Division by zero" }
        );
    });
});
```

---

## Async Testing

### Async/Await

```typescript
describe("Async operations", () => {
    it("should complete async operation", async () => {
        const result = await someAsyncFunction();
        assert.strictEqual(result, "expected");
    });
});
```

### Done Callback

```typescript
describe("Callback tests", () => {
    it("should complete callback", (done) => {
        setTimeout(() => {
            assert.ok(true);
            done();  // Signal test completion
        }, 100);
    });
});
```

---

## Skipping and Focusing Tests

```typescript
describe("Tests", () => {
    // Skip a test
    it.skip("should be skipped", () => {
        // This won't run
    });
    
    // Focus on a test (only this runs)
    it.only("only this runs", () => {
        // Only this test runs
    });
    
    // Skip entire describe block
    describe.skip("Skipped suite", () => {
        it("won't run", () => { });
    });
});
```

---

## Pending Tests (TODO)

```typescript
describe("Future features", () => {
    // No callback = pending
    it("should implement feature X");
    it("should handle edge case Y");
});
```

---

## Timeout Configuration

```typescript
describe("Slow operations", function() {
    // Set timeout for all tests in this block
    this.timeout(5000);  // 5 seconds
    
    it("should complete within timeout", async function() {
        // Override for specific test
        this.timeout(10000);
        await slowOperation();
    });
});
```

---

## Index Test File

Use an index file to control which tests run:

```typescript
// tests/index.test.ts
// ==========================================
// MAIN TEST RUNNER
// ==========================================
// This file controls which test files to run.
// Comment/uncomment imports to include/exclude tests.
// ==========================================

// Import test files you want to run:
import './sample.test';

// Future test files (uncomment when ready):
// import './array.test';
// import './string.test';
// import './oop.test';
```

---

## Test Patterns

### Arrange-Act-Assert (AAA)

```typescript
it("should calculate sum correctly", () => {
    // Arrange
    const a = 5;
    const b = 3;
    
    // Act
    const result = a + b;
    
    // Assert
    assert.strictEqual(result, 8);
});
```

---

## Best Practices

### ✅ Do

```typescript
// Test one thing per test
it("should add item to cart", () => { });
it("should update cart total", () => { });

// Use descriptive test names
it("should throw error when dividing by zero", () => { });

// Group related tests
describe("add()", () => {
    it("positive numbers", () => { });
    it("negative numbers", () => { });
    it("zero", () => { });
});
```

### ❌ Don't

```typescript
// Don't test multiple things
it("should add item and update total and apply discount", () => { });

// Don't use vague names
it("should work", () => { });
it("test 1", () => { });
```

---

## Running Tests

```bash
# Run all tests
npm test

# This runs:
# 1. npx tsc           - Compile TypeScript
# 2. mocha ./build/tests/index.test.js  - Run tests
```

---

## Quick Reference

```typescript
import * as assert from 'assert';

// Structure
describe("Module", () => {
    before(() => { /* once before all */ });
    beforeEach(() => { /* before each test */ });
    after(() => { /* once after all */ });
    afterEach(() => { /* after each test */ });
    
    it("should do something", () => {
        assert.strictEqual(actual, expected);
    });
});

// Common assertions
assert.strictEqual(a, b);           // a === b
assert.notStrictEqual(a, b);        // a !== b
assert.deepStrictEqual(obj1, obj2); // Deep compare
assert.ok(value);                   // truthy
assert.throws(() => fn());          // throws error
```

---

[← Previous: Error Handling](./16-error-handling.md) | [Next: LeetCode Patterns →](./18-leetcode.md)
