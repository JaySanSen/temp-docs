# Math Methods & Properties Cheat Sheet

[<- Back to Guide](../guide.md)

Quick reference for TypeScript/JavaScript Math object.

---

## What Problem Math Methods Solve

Math operations go beyond basic arithmetic. You need them when:
- Rounding numbers (for display, calculations)
- Generating random values (IDs, games, sampling)
- Working with angles and trigonometry
- Finding min/max, powers, roots

The Math object provides optimized, accurate implementations of these operations.

**Note:** All Math methods are **static** - use `Math.method()`, not on instances.

---

## Constants (Properties)

### `Math.PI`
Pi (π) - ratio of circumference to diameter.

```typescript
Math.PI;                                // 3.141592653589793
```

---

### `Math.E`
Euler's number - base of natural logarithms.

```typescript
Math.E;                                 // 2.718281828459045
```

---

### `Math.LN2`
Natural logarithm of 2.

```typescript
Math.LN2;                               // 0.6931471805599453
```

---

### `Math.LN10`
Natural logarithm of 10.

```typescript
Math.LN10;                              // 2.302585092994046
```

---

### `Math.LOG2E`
Base-2 logarithm of E.

```typescript
Math.LOG2E;                             // 1.4426950408889634
```

---

### `Math.LOG10E`
Base-10 logarithm of E.

```typescript
Math.LOG10E;                            // 0.4342944819032518
```

---

### `Math.SQRT1_2`
Square root of 1/2.

```typescript
Math.SQRT1_2;                           // 0.7071067811865476
```

---

### `Math.SQRT2`
Square root of 2.

```typescript
Math.SQRT2;                             // 1.4142135623730951
```

---

## Basic Math Operations

### `Math.abs(x)`
Returns absolute value (distance from zero). Returns `number`.
- `x`: number (mandatory)

```typescript
Math.abs(5);                            // 5
Math.abs(-5);                           // 5
Math.abs(0);                            // 0
Math.abs(-3.14);                        // 3.14
```

---

### `Math.sign(x)`
Returns sign of number (-1, 0, 1). Returns `number`.
- `x`: number (mandatory)
- Returns: -1 (negative), 0 (zero), 1 (positive), NaN (not a number)

```typescript
Math.sign(5);                           // 1
Math.sign(-5);                          // -1
Math.sign(0);                           // 0
Math.sign(-0);                          // -0
Math.sign(NaN);                         // NaN
```

---

## Rounding Methods

### `Math.round(x)`
Rounds to nearest integer (0.5 rounds up). Returns `number`.
- `x`: number (mandatory)

```typescript
Math.round(4.5);                        // 5
Math.round(4.4);                        // 4
Math.round(-4.5);                       // -4 (rounds toward positive infinity)
Math.round(-4.6);                       // -5
```

---

### `Math.floor(x)`
Rounds down to nearest integer. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.floor(4.9);                        // 4
Math.floor(4.1);                        // 4
Math.floor(-4.1);                       // -5 (toward negative infinity)
Math.floor(-4.9);                       // -5
```

---

### `Math.ceil(x)`
Rounds up to nearest integer. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.ceil(4.1);                         // 5
Math.ceil(4.9);                         // 5
Math.ceil(-4.9);                        // -4 (toward positive infinity)
Math.ceil(-4.1);                        // -4
```

---

### `Math.trunc(x)`
Removes decimal part (toward zero). Returns `number`.
- `x`: number (mandatory)

```typescript
Math.trunc(4.9);                        // 4
Math.trunc(4.1);                        // 4
Math.trunc(-4.9);                       // -4 (just removes decimal)
Math.trunc(-4.1);                       // -4
```

---

## Min/Max

### `Math.min(...values)`
Returns smallest number. Returns `number`.
- `values`: one or more numbers (mandatory)
- Returns `Infinity` if no arguments

```typescript
Math.min(1, 2, 3);                      // 1
Math.min(5, -10, 3);                    // -10
Math.min(...[1, 2, 3, 4]);              // 1 (spread array)
Math.min();                             // Infinity
```

---

### `Math.max(...values)`
Returns largest number. Returns `number`.
- `values`: one or more numbers (mandatory)
- Returns `-Infinity` if no arguments

```typescript
Math.max(1, 2, 3);                      // 3
Math.max(5, -10, 3);                    // 5
Math.max(...[1, 2, 3, 4]);              // 4 (spread array)
Math.max();                             // -Infinity
```

---

## Power & Roots

### `Math.pow(base, exponent)`
Returns base to the power of exponent. Returns `number`.
- `base`: base number (mandatory)
- `exponent`: power (mandatory)
- Prefer `**` operator instead

```typescript
Math.pow(2, 3);                         // 8 (2³)
Math.pow(5, 2);                         // 25 (5²)
Math.pow(2, -1);                        // 0.5 (2⁻¹)
// Better: 2 ** 3
```

---

### `Math.sqrt(x)`
Returns square root. Returns `number`.
- `x`: number (mandatory)
- Returns `NaN` for negative numbers

```typescript
Math.sqrt(9);                           // 3
Math.sqrt(2);                           // 1.4142135623730951
Math.sqrt(0);                           // 0
Math.sqrt(-1);                          // NaN
```

---

### `Math.cbrt(x)`
Returns cube root. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.cbrt(8);                           // 2 (∛8)
Math.cbrt(27);                          // 3
Math.cbrt(-8);                          // -2 (works with negatives)
```

---

### `Math.hypot(...values)`
Returns square root of sum of squares (Pythagorean theorem). Returns `number`.
- `values`: one or more numbers (mandatory)

```typescript
Math.hypot(3, 4);                       // 5 (√(3² + 4²))
Math.hypot(1, 2, 3);                    // 3.7416573867739413 (√(1² + 2² + 3²))
Math.hypot();                           // 0
```

---

## Exponential & Logarithms

### `Math.exp(x)`
Returns e raised to power x (e^x). Returns `number`.
- `x`: exponent (mandatory)

```typescript
Math.exp(1);                            // 2.718281828459045 (e¹)
Math.exp(2);                            // 7.38905609893065 (e²)
Math.exp(0);                            // 1
```

---

### `Math.expm1(x)`
Returns e^x - 1 (more accurate for small x). Returns `number`.
- `x`: exponent (mandatory)

```typescript
Math.expm1(1);                          // 1.718281828459045
Math.expm1(0);                          // 0
Math.expm1(0.0000001);                  // More accurate than Math.exp(0.0000001) - 1
```

---

### `Math.log(x)`
Returns natural logarithm (base e). Returns `number`.
- `x`: number (mandatory)
- Returns `NaN` for negative, `-Infinity` for 0

```typescript
Math.log(Math.E);                       // 1 (ln(e) = 1)
Math.log(10);                           // 2.302585092994046
Math.log(1);                            // 0
Math.log(0);                            // -Infinity
Math.log(-1);                           // NaN
```

---

### `Math.log10(x)`
Returns base-10 logarithm. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.log10(100);                        // 2 (log₁₀(100) = 2)
Math.log10(1000);                       // 3
Math.log10(10);                         // 1
```

---

### `Math.log2(x)`
Returns base-2 logarithm. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.log2(8);                           // 3 (log₂(8) = 3)
Math.log2(16);                          // 4
Math.log2(2);                           // 1
```

---

### `Math.log1p(x)`
Returns natural log of (1 + x) (more accurate for small x). Returns `number`.
- `x`: number (mandatory)

```typescript
Math.log1p(0);                          // 0
Math.log1p(Math.E - 1);                 // 1
Math.log1p(0.0000001);                  // More accurate than Math.log(1.0000001)
```

---

## Trigonometry (Radians)

### `Math.sin(x)`
Returns sine. Returns `number`.
- `x`: angle in radians (mandatory)

```typescript
Math.sin(0);                            // 0
Math.sin(Math.PI / 2);                  // 1 (sin(90°))
Math.sin(Math.PI);                      // ~0 (very small number, close to 0)
```

---

### `Math.cos(x)`
Returns cosine. Returns `number`.
- `x`: angle in radians (mandatory)

```typescript
Math.cos(0);                            // 1
Math.cos(Math.PI / 2);                  // ~0 (cos(90°))
Math.cos(Math.PI);                      // -1 (cos(180°))
```

---

### `Math.tan(x)`
Returns tangent. Returns `number`.
- `x`: angle in radians (mandatory)

```typescript
Math.tan(0);                            // 0
Math.tan(Math.PI / 4);                  // ~1 (tan(45°))
Math.tan(Math.PI / 2);                  // Very large number (approaching infinity)
```

---

### `Math.asin(x)`
Returns arcsine (inverse sine) in radians. Returns `number`.
- `x`: number between -1 and 1 (mandatory)

```typescript
Math.asin(0);                           // 0
Math.asin(1);                           // 1.5707963267948966 (π/2, which is 90°)
Math.asin(-1);                          // -1.5707963267948966 (-π/2)
Math.asin(2);                           // NaN (outside range)
```

---

### `Math.acos(x)`
Returns arccosine (inverse cosine) in radians. Returns `number`.
- `x`: number between -1 and 1 (mandatory)

```typescript
Math.acos(1);                           // 0
Math.acos(0);                           // 1.5707963267948966 (π/2, which is 90°)
Math.acos(-1);                          // 3.141592653589793 (π, which is 180°)
```

---

### `Math.atan(x)`
Returns arctangent (inverse tangent) in radians. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.atan(0);                           // 0
Math.atan(1);                           // 0.7853981633974483 (π/4, which is 45°)
Math.atan(Infinity);                    // 1.5707963267948966 (π/2, which is 90°)
```

---

### `Math.atan2(y, x)`
Returns angle in radians between positive x-axis and point (x, y). Returns `number`.
- `y`: y-coordinate (mandatory)
- `x`: x-coordinate (mandatory)
- Better than atan() for getting angle from coordinates

```typescript
Math.atan2(1, 1);                       // 0.7853981633974483 (π/4, which is 45°)
Math.atan2(0, 1);                       // 0 (0°)
Math.atan2(1, 0);                       // 1.5707963267948966 (π/2, which is 90°)
Math.atan2(-1, -1);                     // -2.356194490192345 (-3π/4, which is -135°)
```

---

## Hyperbolic Functions

### `Math.sinh(x)`
Returns hyperbolic sine. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.sinh(0);                           // 0
Math.sinh(1);                           // 1.1752011936438014
```

---

### `Math.cosh(x)`
Returns hyperbolic cosine. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.cosh(0);                           // 1
Math.cosh(1);                           // 1.5430806348152437
```

---

### `Math.tanh(x)`
Returns hyperbolic tangent. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.tanh(0);                           // 0
Math.tanh(1);                           // 0.7615941559557649
Math.tanh(Infinity);                    // 1
```

---

### `Math.asinh(x)`
Returns inverse hyperbolic sine. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.asinh(0);                          // 0
Math.asinh(1);                          // 0.881373587019543
```

---

### `Math.acosh(x)`
Returns inverse hyperbolic cosine. Returns `number`.
- `x`: number >= 1 (mandatory)

```typescript
Math.acosh(1);                          // 0
Math.acosh(2);                          // 1.3169578969248166
Math.acosh(0.5);                        // NaN (x must be >= 1)
```

---

### `Math.atanh(x)`
Returns inverse hyperbolic tangent. Returns `number`.
- `x`: number between -1 and 1 (mandatory)

```typescript
Math.atanh(0);                          // 0
Math.atanh(0.5);                        // 0.5493061443340548
Math.atanh(1);                          // Infinity
Math.atanh(2);                          // NaN (outside range)
```

---

## Other Methods

### `Math.random()`
Returns random number between 0 (inclusive) and 1 (exclusive). Returns `number`.
- No parameters

```typescript
Math.random();                          // e.g., 0.5432123456789
Math.random();                          // e.g., 0.8765432109876

// Random integer between 0 and max (exclusive)
Math.floor(Math.random() * max);

// Random integer between min (inclusive) and max (exclusive)
Math.floor(Math.random() * (max - min)) + min;

// Random integer between min and max (both inclusive)
Math.floor(Math.random() * (max - min + 1)) + min;
```

---

### `Math.clz32(x)`
Returns number of leading zero bits in 32-bit binary representation. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.clz32(1);                          // 31 (binary: 00000000000000000000000000000001)
Math.clz32(4);                          // 29 (binary: 00000000000000000000000000000100)
Math.clz32(0);                          // 32 (all zeros)
```

---

### `Math.imul(x, y)`
Returns 32-bit integer multiplication. Returns `number`.
- `x`: number (mandatory)
- `y`: number (mandatory)

```typescript
Math.imul(2, 4);                        // 8
Math.imul(0xffffffff, 5);               // -5 (32-bit overflow)
```

---

### `Math.fround(x)`
Returns nearest 32-bit single precision float. Returns `number`.
- `x`: number (mandatory)

```typescript
Math.fround(1.5);                       // 1.5
Math.fround(1.337);                     // 1.3370000123977661 (precision loss)
```

---

## Quick Tips

**All methods are static** - use `Math.method()`, never `new Math()`  
**Angles are in radians** - convert degrees with `degrees * Math.PI / 180`  
**Convert radians to degrees** - `radians * 180 / Math.PI`  
**Math.random() is NOT cryptographically secure** - use `crypto.getRandomValues()` for security  
**Prefer ** operator** over `Math.pow()` for readability  
**Use Math.trunc()** instead of `~~` or `| 0` for clarity  
**Math.round() rounds 0.5 up** - use custom function for banker's rounding  
**Math.min/max with arrays** - use spread: `Math.max(...array)`

---

## Common Patterns

```typescript
// Random integer between min and max (inclusive)
function randomInt(min: number, max: number): number {
    return Math.floor(Math.random() * (max - min + 1)) + min;
}

// Random from array
function randomElement<T>(arr: T[]): T {
    return arr[Math.floor(Math.random() * arr.length)];
}

// Clamp value between min and max
function clamp(value: number, min: number, max: number): number {
    return Math.min(Math.max(value, min), max);
}

// Check if number is even
function isEven(n: number): boolean {
    return n % 2 === 0;
}

// Convert degrees to radians
function toRadians(degrees: number): number {
    return degrees * Math.PI / 180;
}

// Convert radians to degrees
function toDegrees(radians: number): number {
    return radians * 180 / Math.PI;
}

// Round to n decimal places
function roundTo(num: number, decimals: number): number {
    return Math.round(num * 10 ** decimals) / 10 ** decimals;
}

// Linear interpolation (lerp)
function lerp(start: number, end: number, t: number): number {
    return start + (end - start) * t;
}

// Calculate distance between two points
function distance(x1: number, y1: number, x2: number, y2: number): number {
    return Math.hypot(x2 - x1, y2 - y1);
}

// Calculate percentage
function percentage(part: number, whole: number): number {
    return (part / whole) * 100;
}

// Calculate percentage of a number
function percentOf(percent: number, num: number): number {
    return (percent / 100) * num;
}

// Check if power of 2
function isPowerOfTwo(n: number): boolean {
    return n > 0 && (n & (n - 1)) === 0;
}

// Get random boolean
function randomBoolean(): boolean {
    return Math.random() < 0.5;
}

// Round to nearest multiple
function roundToNearest(num: number, multiple: number): number {
    return Math.round(num / multiple) * multiple;
}

// Normalize value from one range to another
function normalize(value: number, min: number, max: number): number {
    return (value - min) / (max - min);
}

// Map value from one range to another
function mapRange(
    value: number, 
    inMin: number, 
    inMax: number, 
    outMin: number, 
    outMax: number
): number {
    return (value - inMin) * (outMax - outMin) / (inMax - inMin) + outMin;
}
```
