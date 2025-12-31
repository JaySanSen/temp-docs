# Testing (Mocha) Cheat Sheet
[<- Back to Guide](../guide.md) | **Full Documentation:** [Testing](../documentation/17-testing.md)
Quick reference for testing TypeScript code with Mocha + Node’s built-in `assert`.

---

## What Problem Tests Solve

Without tests, you usually find bugs late (during manual testing or in production).

Tests help you:
- catch bugs early
- refactor safely
- document expected behavior
- prevent regressions

TypeScript types reduce many errors, but tests still matter because types cannot prove your logic is correct.

---

## Typical Project Flow (TypeScript + Mocha)

1. Compile TypeScript to JavaScript
2. Run Mocha against the compiled `build/` output

```json
{
  "scripts": {
    "test": "npx tsc && mocha ./build/tests/index.test.js"
  }
}
```

Note: The `tsc` command compiles TypeScript to the `build/` folder. The compiled JavaScript files are then run by Mocha.

---

## Basic Test Structure

```ts
// tests/sample.test.ts
import * as assert from "assert";

// describe groups related tests (a test suite).
describe("Calculator", () => {
    // Nested describe groups a specific function.
    describe("add()", () => {
        // it defines an individual test case.
        it("adds two positive numbers", () => {
            // Arrange
            const a = 2;
            const b = 3;

            // Act
            const result = a + b;

            // Assert
            assert.strictEqual(result, 5);
        });

        it("handles negatives", () => {
            assert.strictEqual(-1 + 1, 0);
        });

        it("handles zero", () => {
            assert.strictEqual(0 + 5, 5);
        });
    });
});
```

---

## `describe` and `it`

- `describe("group name", fn)` groups tests.
- `it("test name", fn)` defines one test.

Good test names read like documentation.

---

## Node’s `assert` (Common Methods)

```ts
import * as assert from "assert";

// strictEqual: uses ===
assert.strictEqual(5, 5);

// notStrictEqual: uses !==
assert.notStrictEqual(5, 10);

// deepStrictEqual: deep comparison for arrays/objects
assert.deepStrictEqual({ a: 1 }, { a: 1 });
assert.deepStrictEqual([1, 2], [1, 2]);

// ok: truthy check
assert.ok(true);
assert.ok("hello");
assert.ok(1);

// throws: verifies a function throws
assert.throws(() => {
    throw new Error("oops");
});

// fail: force failure
// assert.fail("Not implemented yet");
```

---

## Hooks (Setup and Teardown)

Hooks help you avoid repeating setup code.

- `before`: once before all tests in the suite
- `after`: once after all tests in the suite
- `beforeEach`: before every test
- `afterEach`: after every test

```ts
import * as assert from "assert";

describe("Example hooks", () => {
    let values: number[];

    before(() => {
        // Runs once
        values = [];
    });

    beforeEach(() => {
        // Runs before each test
        values = [1, 2, 3];
    });

    afterEach(() => {
        // Runs after each test
        values = [];
    });

    it("starts with 3 values", () => {
        assert.strictEqual(values.length, 3);
    });
});
```

---

## Testing Exceptions

```ts
import * as assert from "assert";

function divide(a: number, b: number): number {
    // Throwing is normal for invalid inputs.
    if (b === 0) {
        throw new Error("Division by zero");
    }
    return a / b;
}

describe("divide()", () => {
    it("throws on division by zero", () => {
        assert.throws(() => {
            divide(10, 0);
        });
    });

    it("throws with a specific message", () => {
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

```ts
import * as assert from "assert";

async function getValue(): Promise<string> {
    // Simulate async work.
    return "ok";
}

describe("async tests", () => {
    it("supports async/await", async () => {
        const value = await getValue();
        assert.strictEqual(value, "ok");
    });
});
```

### `done` Callback

```ts
import * as assert from "assert";

describe("done callback", () => {
    it("finishes when done() is called", (done) => {
        setTimeout(() => {
            assert.ok(true);
            done();
        }, 50);
    });
});
```

Rule of thumb:
- Prefer async/await for modern code.
- Use `done` only when you must (legacy callback APIs).

---

## Skipping and Focusing Tests

```ts
describe("suite", () => {
    it.skip("skipped test", () => {
        // This test will not run.
    });

    it.only("focused test", () => {
        // Only this test will run in the file.
    });

    describe.skip("skipped suite", () => {
        it("will not run", () => {
            // Not executed.
        });
    });
});
```

---

## Pending Tests (TODO)

```ts
describe("future work", () => {
    // No function body means the test is pending.
    it("should implement feature X");
});
```

---

## Timeouts

```ts
describe("slow suite", function () {
    // Use function () instead of arrow to access Mocha's `this`.
    this.timeout(5000);

    it("can override per test", async function () {
        this.timeout(10000);
        // await slowOperation();
    });
});
```

---

## Index Test File Pattern

An index file helps control what runs.

```ts
// tests/index.test.ts
// Import the test files you want Mocha to run.
import "./sample.test";

// Add more as you create them:
// import "./array.test";
// import "./string.test";
```

---

## AAA Pattern (Arrange, Act, Assert)

```ts
import * as assert from "assert";

describe("AAA pattern", () => {
    it("demonstrates arrange-act-assert", () => {
        // Arrange
        const a = 5;
        const b = 3;

        // Act
        const result = a + b;

        // Assert
        assert.strictEqual(result, 8);
    });
});
```

---

## Quick Reference

```ts
import * as assert from "assert";

describe("Module", () => {
    before(() => {
        // once
    });

    beforeEach(() => {
        // before each test
    });

    afterEach(() => {
        // after each test
    });

    after(() => {
        // once
    });

    it("does something", () => {
        assert.strictEqual(1 + 1, 2);
    });
});

// Common asserts
assert.strictEqual(1, 1);
assert.notStrictEqual(1, 2);
assert.deepStrictEqual({ a: 1 }, { a: 1 });
assert.ok(true);
assert.throws(() => {
    throw new Error("fail");
});
```
