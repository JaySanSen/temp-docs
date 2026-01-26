# 7b. Multidimensional Arrays in TypeScript

[<- Previous: Arrays](./07-arrays.md) | [Next: Collections (Map & Set) ->](./08-collections.md)

---

## What Is a Multidimensional Array?

A multidimensional array is an array that contains other arrays. The most common type is a **2D array** (two-dimensional), which you can think of as a grid or table with rows and columns.

**In Plain Words:**
Imagine a spreadsheet. Each row is an array, and the spreadsheet itself is an array of those rows. That gives you a 2D array: rows and columns of data.

**Visual Representation:**

```
    Regular Array (1D):
    
    Index:    0       1       2
           ┌─────┐ ┌─────┐ ┌─────┐
           │  1  │ │  2  │ │  3  │
           └─────┘ └─────┘ └─────┘
    
    
    2D Array (Array of Arrays):
    
              Column 0   Column 1   Column 2
             ┌─────────┬─────────┬─────────┐
    Row 0    │    1    │    2    │    3    │
             ├─────────┼─────────┼─────────┤
    Row 1    │    4    │    5    │    6    │
             ├─────────┼─────────┼─────────┤
    Row 2    │    7    │    8    │    9    │
             └─────────┴─────────┴─────────┘
    
    Access: array[row][column]
    Example: array[1][2] = 6
```

**Why Use Multidimensional Arrays?**
- **Grids and matrices:** Game boards, spreadsheets, images (pixels)
- **Tables of data:** Student grades, sales by region and month
- **Coordinates:** Maps, graphs, 3D models
- **Organized grouping:** Categories containing items

---

## Creating 2D Arrays

### Method 1: Direct Initialization

The simplest way is to define the array with its values directly.

```typescript
// 2D array of numbers (3 rows, 3 columns)
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

console.log(matrix);
// Output: [ [ 1, 2, 3 ], [ 4, 5, 6 ], [ 7, 8, 9 ] ]
```

**Line-by-Line Explanation:**
- `const matrix` - Declares a constant variable named `matrix`
- `: number[][]` - Type annotation meaning "array of arrays of numbers"
- The outer `[...]` contains 3 inner arrays (the rows)
- Each inner array `[1, 2, 3]` is one row of the grid

### Method 2: Using Array Generic Syntax

You can also use the `Array<>` generic syntax.

```typescript
// Same thing using generic syntax
const grid: Array<Array<number>> = [
    [10, 20],
    [30, 40],
    [50, 60]
];

console.log(grid);
// Output: [ [ 10, 20 ], [ 30, 40 ], [ 50, 60 ] ]
```

**Note:** `number[][]` and `Array<Array<number>>` are equivalent. Most developers prefer `number[][]` because it is shorter.

### Method 3: Empty Array Then Fill

Start with an empty array and add rows later.

```typescript
// Start with empty 2D array
const data: string[][] = [];

// Add rows one at a time
data.push(["Alice", "Bob"]);
data.push(["Charlie", "Diana"]);
data.push(["Eve", "Frank"]);

console.log(data);
// Output: [ [ 'Alice', 'Bob' ], [ 'Charlie', 'Diana' ], [ 'Eve', 'Frank' ] ]

console.log(data.length);
// Output: 3 (three rows)
```

### Method 4: Create with Specific Size

Create an array with a specific number of rows and columns, filled with a default value.

```typescript
// Create a 3x4 grid filled with zeros
const rows = 3;
const cols = 4;

const grid: number[][] = Array.from(
    { length: rows },
    () => Array(cols).fill(0)
);

console.log(grid);
// Output:
// [ [ 0, 0, 0, 0 ],
//   [ 0, 0, 0, 0 ],
//   [ 0, 0, 0, 0 ] ]
```

**Line-by-Line Explanation:**
- `Array.from({ length: rows }, ...)` - Creates an array with `rows` elements
- `() => Array(cols).fill(0)` - For each row, create a new array of `cols` zeros
- Each row is a separate array (important for avoiding reference issues)

**Common Mistake - Sharing References:**

```typescript
// WRONG: All rows share the same array reference!
const badGrid: number[][] = Array(3).fill(Array(4).fill(0));

badGrid[0][0] = 99;
console.log(badGrid);
// Output: [ [ 99, 0, 0, 0 ], [ 99, 0, 0, 0 ], [ 99, 0, 0, 0 ] ]
// Changing one cell changed ALL rows because they point to the same array!

// CORRECT: Each row is a new array
const goodGrid: number[][] = Array.from(
    { length: 3 },
    () => Array(4).fill(0)
);

goodGrid[0][0] = 99;
console.log(goodGrid);
// Output: [ [ 99, 0, 0, 0 ], [ 0, 0, 0, 0 ], [ 0, 0, 0, 0 ] ]
// Only the intended cell changed
```

---

## Accessing Elements

Access elements using two indices: `array[row][column]`.

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

// Access single element
const topLeft = matrix[0][0];      // 1 (row 0, column 0)
const center = matrix[1][1];       // 5 (row 1, column 1)
const bottomRight = matrix[2][2];  // 9 (row 2, column 2)

console.log(`Top-left: ${topLeft}`);
// Output: Top-left: 1

console.log(`Center: ${center}`);
// Output: Center: 5

console.log(`Bottom-right: ${bottomRight}`);
// Output: Bottom-right: 9

// Access entire row
const firstRow = matrix[0];
console.log(firstRow);
// Output: [ 1, 2, 3 ]

const lastRow = matrix[matrix.length - 1];
console.log(lastRow);
// Output: [ 7, 8, 9 ]
```

**Visual of Index Access:**

```
    matrix[row][column]
    
              col 0    col 1    col 2
             ┌────────┬────────┬────────┐
    row 0    │ [0][0] │ [0][1] │ [0][2] │     →  [1, 2, 3]
             │   1    │   2    │   3    │
             ├────────┼────────┼────────┤
    row 1    │ [1][0] │ [1][1] │ [1][2] │     →  [4, 5, 6]
             │   4    │   5    │   6    │
             ├────────┼────────┼────────┤
    row 2    │ [2][0] │ [2][1] │ [2][2] │     →  [7, 8, 9]
             │   7    │   8    │   9    │
             └────────┴────────┴────────┘
```

---

## Modifying Elements

You can change any element by assigning a new value to its position.

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

// Modify single element
matrix[1][1] = 100;

console.log(matrix);
// Output: [ [ 1, 2, 3 ], [ 4, 100, 6 ], [ 7, 8, 9 ] ]

// Modify entire row
matrix[0] = [10, 20, 30];

console.log(matrix);
// Output: [ [ 10, 20, 30 ], [ 4, 100, 6 ], [ 7, 8, 9 ] ]

// Modify using variables
const row = 2;
const col = 0;
matrix[row][col] = 999;

console.log(matrix);
// Output: [ [ 10, 20, 30 ], [ 4, 100, 6 ], [ 999, 8, 9 ] ]
```

---

## Getting Dimensions

Find out how many rows and columns your array has.

```typescript
const matrix: number[][] = [
    [1, 2, 3, 4],
    [5, 6, 7, 8],
    [9, 10, 11, 12]
];

// Number of rows
const numRows = matrix.length;
console.log(`Rows: ${numRows}`);
// Output: Rows: 3

// Number of columns (in first row)
const numCols = matrix[0].length;
console.log(`Columns: ${numCols}`);
// Output: Columns: 4

// Total elements
const totalElements = numRows * numCols;
console.log(`Total elements: ${totalElements}`);
// Output: Total elements: 12
```

**Important:** In a "rectangular" array, all rows have the same number of columns. In a "jagged" array (covered later), rows can have different lengths.

---

## Iterating Over 2D Arrays

### Method 1: Nested For Loops (With Index)

Use this when you need to know the row and column position.

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

// Iterate with indices
for (let row = 0; row < matrix.length; row++) {
    for (let col = 0; col < matrix[row].length; col++) {
        console.log(`matrix[${row}][${col}] = ${matrix[row][col]}`);
    }
}
// Output:
// matrix[0][0] = 1
// matrix[0][1] = 2
// matrix[0][2] = 3
// matrix[1][0] = 4
// matrix[1][1] = 5
// matrix[1][2] = 6
// matrix[2][0] = 7
// matrix[2][1] = 8
// matrix[2][2] = 9
```

### Method 2: For-Of Loops (Without Index)

Cleaner syntax when you only need the values.

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

// For-of: each row is an array
for (const row of matrix) {
    for (const value of row) {
        process.stdout.write(value + " ");  // Print without newline
    }
    console.log();  // Newline after each row
}
// Output:
// 1 2 3 
// 4 5 6 
// 7 8 9 
```

### Method 3: forEach Method

Functional approach using callbacks.

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

// forEach with arrow functions
matrix.forEach((row, rowIndex) => {
    row.forEach((value, colIndex) => {
        console.log(`[${rowIndex}][${colIndex}] = ${value}`);
    });
});
// Output:
// [0][0] = 1
// [0][1] = 2
// ... (same as nested for loops)
```

### Method 4: Flatten Then Iterate

If you just need all values without caring about position.

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

// flat() converts 2D to 1D
const allValues = matrix.flat();
console.log(allValues);
// Output: [ 1, 2, 3, 4, 5, 6, 7, 8, 9 ]

// Now iterate over flat array
allValues.forEach(value => console.log(value * 2));
// Output: 2, 4, 6, 8, 10, 12, 14, 16, 18
```

---

## Common Operations

### Sum All Elements

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

// Method 1: Nested loops
let sum = 0;
for (const row of matrix) {
    for (const value of row) {
        sum += value;
    }
}
console.log(`Sum: ${sum}`);
// Output: Sum: 45

// Method 2: flat() and reduce()
const sum2 = matrix.flat().reduce((acc, val) => acc + val, 0);
console.log(`Sum: ${sum2}`);
// Output: Sum: 45
```

### Find Maximum Value

```typescript
const matrix: number[][] = [
    [3, 8, 2],
    [9, 1, 7],
    [4, 6, 5]
];

// Using flat() and Math.max()
const max = Math.max(...matrix.flat());
console.log(`Maximum: ${max}`);
// Output: Maximum: 9

// With position tracking
let maxValue = matrix[0][0];
let maxRow = 0;
let maxCol = 0;

for (let row = 0; row < matrix.length; row++) {
    for (let col = 0; col < matrix[row].length; col++) {
        if (matrix[row][col] > maxValue) {
            maxValue = matrix[row][col];
            maxRow = row;
            maxCol = col;
        }
    }
}

console.log(`Maximum: ${maxValue} at [${maxRow}][${maxCol}]`);
// Output: Maximum: 9 at [1][0]
```

### Search for a Value

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

function findValue(grid: number[][], target: number): [number, number] | null {
    for (let row = 0; row < grid.length; row++) {
        for (let col = 0; col < grid[row].length; col++) {
            if (grid[row][col] === target) {
                return [row, col];  // Return position as tuple
            }
        }
    }
    return null;  // Not found
}

const position = findValue(matrix, 5);
console.log(position);
// Output: [ 1, 1 ]

const notFound = findValue(matrix, 99);
console.log(notFound);
// Output: null
```

### Copy a 2D Array (Deep Copy)

Creating a true copy so changes do not affect the original.

```typescript
const original: number[][] = [
    [1, 2, 3],
    [4, 5, 6]
];

// WRONG: Shallow copy - inner arrays are still shared
const shallowCopy = [...original];
shallowCopy[0][0] = 999;
console.log(original[0][0]);
// Output: 999 (original was modified!)

// Reset
original[0][0] = 1;

// CORRECT: Deep copy - each row is also copied
const deepCopy = original.map(row => [...row]);
deepCopy[0][0] = 999;
console.log(original[0][0]);
// Output: 1 (original unchanged)

console.log(deepCopy[0][0]);
// Output: 999 (only copy was modified)
```

### Transpose a Matrix

Swap rows and columns (row 0 becomes column 0, etc.).

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6]
];

// Original: 2 rows x 3 columns
// Transposed: 3 rows x 2 columns

function transpose(grid: number[][]): number[][] {
    const rows = grid.length;
    const cols = grid[0].length;
    
    // Create new array with swapped dimensions
    const result: number[][] = [];
    
    for (let col = 0; col < cols; col++) {
        const newRow: number[] = [];
        for (let row = 0; row < rows; row++) {
            newRow.push(grid[row][col]);
        }
        result.push(newRow);
    }
    
    return result;
}

const transposed = transpose(matrix);
console.log(transposed);
// Output: [ [ 1, 4 ], [ 2, 5 ], [ 3, 6 ] ]

// Visual:
// Original:    Transposed:
// [1, 2, 3]    [1, 4]
// [4, 5, 6]    [2, 5]
//              [3, 6]
```

### Rotate Matrix 90 Degrees Clockwise

```typescript
function rotateClockwise(matrix: number[][]): number[][] {
    const rows = matrix.length;
    const cols = matrix[0].length;
    const rotated: number[][] = [];
    
    // New dimensions: cols x rows
    for (let col = 0; col < cols; col++) {
        const newRow: number[] = [];
        for (let row = rows - 1; row >= 0; row--) {
            newRow.push(matrix[row][col]);
        }
        rotated.push(newRow);
    }
    
    return rotated;
}

const original: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

const rotated = rotateClockwise(original);
console.log(rotated);
// Output:
// [ [ 7, 4, 1 ],
//   [ 8, 5, 2 ],
//   [ 9, 6, 3 ] ]

// Visual:
// Original:    Rotated 90° CW:
// [1, 2, 3]    [7, 4, 1]
// [4, 5, 6]    [8, 5, 2]
// [7, 8, 9]    [9, 6, 3]
```

### Compare Two Matrices

```typescript
function matricesEqual(a: number[][], b: number[][]): boolean {
    // Check dimensions
    if (a.length !== b.length) return false;
    
    for (let row = 0; row < a.length; row++) {
        if (a[row].length !== b[row].length) return false;
        
        for (let col = 0; col < a[row].length; col++) {
            if (a[row][col] !== b[row][col]) return false;
        }
    }
    
    return true;
}

const matrix1: number[][] = [[1, 2], [3, 4]];
const matrix2: number[][] = [[1, 2], [3, 4]];
const matrix3: number[][] = [[1, 2], [3, 5]];

console.log(matricesEqual(matrix1, matrix2));
// Output: true

console.log(matricesEqual(matrix1, matrix3));
// Output: false
```

### Check If Matrix Is Rectangular

```typescript
function isRectangular(matrix: unknown[][]): boolean {
    if (matrix.length === 0) return true;
    
    const expectedCols = matrix[0].length;
    
    for (const row of matrix) {
        if (row.length !== expectedCols) {
            return false;
        }
    }
    
    return true;
}

const rectangular: number[][] = [[1, 2, 3], [4, 5, 6]];
const jagged: number[][] = [[1, 2, 3], [4, 5]];

console.log(isRectangular(rectangular));
// Output: true

console.log(isRectangular(jagged));
// Output: false
```

---

## Adding and Removing Rows/Columns

### Add a Row

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6]
];

// Add row at the end
matrix.push([7, 8, 9]);
console.log(matrix);
// Output: [ [ 1, 2, 3 ], [ 4, 5, 6 ], [ 7, 8, 9 ] ]

// Add row at the beginning
matrix.unshift([0, 0, 0]);
console.log(matrix);
// Output: [ [ 0, 0, 0 ], [ 1, 2, 3 ], [ 4, 5, 6 ], [ 7, 8, 9 ] ]

// Add row at specific index (insert at index 2)
matrix.splice(2, 0, [10, 20, 30]);
console.log(matrix);
// Output: [ [ 0, 0, 0 ], [ 1, 2, 3 ], [ 10, 20, 30 ], [ 4, 5, 6 ], [ 7, 8, 9 ] ]
```

### Remove a Row

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

// Remove last row
const lastRow = matrix.pop();
console.log(lastRow);
// Output: [ 7, 8, 9 ]
console.log(matrix);
// Output: [ [ 1, 2, 3 ], [ 4, 5, 6 ] ]

// Remove first row
const firstRow = matrix.shift();
console.log(firstRow);
// Output: [ 1, 2, 3 ]
console.log(matrix);
// Output: [ [ 4, 5, 6 ] ]
```

### Add a Column

```typescript
const matrix: number[][] = [
    [1, 2],
    [3, 4],
    [5, 6]
];

// Add column at the end of each row
for (const row of matrix) {
    row.push(0);
}
console.log(matrix);
// Output: [ [ 1, 2, 0 ], [ 3, 4, 0 ], [ 5, 6, 0 ] ]

// Add column at specific index (insert at column 1)
for (const row of matrix) {
    row.splice(1, 0, 99);
}
console.log(matrix);
// Output: [ [ 1, 99, 2, 0 ], [ 3, 99, 4, 0 ], [ 5, 99, 6, 0 ] ]
```

### Remove a Column

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

// Remove last column from each row
for (const row of matrix) {
    row.pop();
}
console.log(matrix);
// Output: [ [ 1, 2 ], [ 4, 5 ], [ 7, 8 ] ]

// Remove column at specific index (remove column 0)
for (const row of matrix) {
    row.splice(0, 1);
}
console.log(matrix);
// Output: [ [ 2 ], [ 5 ], [ 8 ] ]
```

### Extract a Column as Array

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

function getColumn(grid: number[][], colIndex: number): number[] {
    return grid.map(row => row[colIndex]);
}

console.log(getColumn(matrix, 0));
// Output: [ 1, 4, 7 ]

console.log(getColumn(matrix, 2));
// Output: [ 3, 6, 9 ]
```

---

## Fill Patterns

### Fill with Specific Value

```typescript
// Create 3x3 matrix filled with a value
function createFilled(rows: number, cols: number, value: number): number[][] {
    return Array.from({ length: rows }, () => Array(cols).fill(value));
}

const zeros = createFilled(3, 3, 0);
console.log(zeros);
// Output: [ [ 0, 0, 0 ], [ 0, 0, 0 ], [ 0, 0, 0 ] ]

const ones = createFilled(2, 4, 1);
console.log(ones);
// Output: [ [ 1, 1, 1, 1 ], [ 1, 1, 1, 1 ] ]
```

### Identity Matrix

```typescript
// Create identity matrix (1s on diagonal, 0s elsewhere)
function createIdentity(size: number): number[][] {
    const matrix: number[][] = [];
    
    for (let i = 0; i < size; i++) {
        const row: number[] = [];
        for (let j = 0; j < size; j++) {
            row.push(i === j ? 1 : 0);
        }
        matrix.push(row);
    }
    
    return matrix;
}

console.log(createIdentity(3));
// Output:
// [ [ 1, 0, 0 ],
//   [ 0, 1, 0 ],
//   [ 0, 0, 1 ] ]
```

### Fill Diagonal

```typescript
const matrix: number[][] = [
    [0, 0, 0],
    [0, 0, 0],
    [0, 0, 0]
];

// Fill main diagonal
for (let i = 0; i < Math.min(matrix.length, matrix[0].length); i++) {
    matrix[i][i] = 1;
}

console.log(matrix);
// Output: [ [ 1, 0, 0 ], [ 0, 1, 0 ], [ 0, 0, 1 ] ]
```

### Fill Border

```typescript
function fillBorder(rows: number, cols: number, borderValue: number, innerValue: number): number[][] {
    const matrix: number[][] = [];
    
    for (let r = 0; r < rows; r++) {
        const row: number[] = [];
        for (let c = 0; c < cols; c++) {
            // Check if on border
            const isBorder = r === 0 || r === rows - 1 || c === 0 || c === cols - 1;
            row.push(isBorder ? borderValue : innerValue);
        }
        matrix.push(row);
    }
    
    return matrix;
}

console.log(fillBorder(4, 5, 1, 0));
// Output:
// [ [ 1, 1, 1, 1, 1 ],
//   [ 1, 0, 0, 0, 1 ],
//   [ 1, 0, 0, 0, 1 ],
//   [ 1, 1, 1, 1, 1 ] ]
```

---

## Matrix Math Operations

### Add Two Matrices

```typescript
function addMatrices(a: number[][], b: number[][]): number[][] | null {
    // Matrices must have same dimensions
    if (a.length !== b.length || a[0].length !== b[0].length) {
        return null;
    }
    
    const result: number[][] = [];
    
    for (let row = 0; row < a.length; row++) {
        const newRow: number[] = [];
        for (let col = 0; col < a[row].length; col++) {
            newRow.push(a[row][col] + b[row][col]);
        }
        result.push(newRow);
    }
    
    return result;
}

const matrixA: number[][] = [[1, 2], [3, 4]];
const matrixB: number[][] = [[5, 6], [7, 8]];

console.log(addMatrices(matrixA, matrixB));
// Output: [ [ 6, 8 ], [ 10, 12 ] ]
```

### Multiply Matrix by Scalar

```typescript
function multiplyByScalar(matrix: number[][], scalar: number): number[][] {
    return matrix.map(row => row.map(value => value * scalar));
}

const matrix: number[][] = [[1, 2], [3, 4]];
console.log(multiplyByScalar(matrix, 2));
// Output: [ [ 2, 4 ], [ 6, 8 ] ]
```

### Multiply Two Matrices

```typescript
function multiplyMatrices(a: number[][], b: number[][]): number[][] | null {
    // Number of columns in A must equal number of rows in B
    if (a[0].length !== b.length) {
        return null;
    }
    
    const rowsA = a.length;
    const colsA = a[0].length;
    const colsB = b[0].length;
    
    // Result will be rowsA x colsB
    const result: number[][] = Array.from(
        { length: rowsA },
        () => Array(colsB).fill(0)
    );
    
    for (let i = 0; i < rowsA; i++) {
        for (let j = 0; j < colsB; j++) {
            for (let k = 0; k < colsA; k++) {
                result[i][j] += a[i][k] * b[k][j];
            }
        }
    }
    
    return result;
}

const A: number[][] = [
    [1, 2],
    [3, 4]
];

const B: number[][] = [
    [5, 6],
    [7, 8]
];

console.log(multiplyMatrices(A, B));
// Output: [ [ 19, 22 ], [ 43, 50 ] ]

// Calculation:
// [1,2] * [5,6]   [1*5+2*7, 1*6+2*8]   [19, 22]
// [3,4]   [7,8] = [3*5+4*7, 3*6+4*8] = [43, 50]
```

---

## Jagged Arrays

A jagged array is a 2D array where rows can have different lengths.

```typescript
// Jagged array - rows have different lengths
const jagged: number[][] = [
    [1, 2, 3, 4, 5],
    [10, 20],
    [100, 200, 300]
];

console.log(jagged);
// Output: [ [ 1, 2, 3, 4, 5 ], [ 10, 20 ], [ 100, 200, 300 ] ]

// Access elements
console.log(jagged[0].length);  // 5
console.log(jagged[1].length);  // 2
console.log(jagged[2].length);  // 3

// Iterate safely (each row has its own length)
for (let row = 0; row < jagged.length; row++) {
    console.log(`Row ${row} has ${jagged[row].length} elements`);
    for (let col = 0; col < jagged[row].length; col++) {
        console.log(`  [${row}][${col}] = ${jagged[row][col]}`);
    }
}
// Output:
// Row 0 has 5 elements
//   [0][0] = 1
//   [0][1] = 2
//   [0][2] = 3
//   [0][3] = 4
//   [0][4] = 5
// Row 1 has 2 elements
//   [1][0] = 10
//   [1][1] = 20
// Row 2 has 3 elements
//   [2][0] = 100
//   [2][1] = 200
//   [2][2] = 300
```

**Use Cases for Jagged Arrays:**
- Representing data with variable-length groups
- Adjacency lists for graphs
- Storing sentences where each has different word counts

---

## 3D Arrays and Beyond

You can have arrays of 2D arrays, creating 3D structures.

```typescript
// 3D array: 2 layers, each with 2 rows and 3 columns
const cube: number[][][] = [
    // Layer 0
    [
        [1, 2, 3],
        [4, 5, 6]
    ],
    // Layer 1
    [
        [7, 8, 9],
        [10, 11, 12]
    ]
];

// Access: array[layer][row][column]
console.log(cube[0][1][2]);  // 6 (layer 0, row 1, column 2)
console.log(cube[1][0][0]);  // 7 (layer 1, row 0, column 0)

// Dimensions
console.log(`Layers: ${cube.length}`);        // 2
console.log(`Rows: ${cube[0].length}`);       // 2
console.log(`Columns: ${cube[0][0].length}`); // 3

// Iterate through all elements
for (let layer = 0; layer < cube.length; layer++) {
    console.log(`Layer ${layer}:`);
    for (let row = 0; row < cube[layer].length; row++) {
        console.log(`  Row ${row}: ${cube[layer][row]}`);
    }
}
// Output:
// Layer 0:
//   Row 0: 1,2,3
//   Row 1: 4,5,6
// Layer 1:
//   Row 0: 7,8,9
//   Row 1: 10,11,12
```

---

## Type Annotations for Multidimensional Arrays

### Basic Type Syntax

```typescript
// 2D array of numbers
let matrix2D: number[][];

// 2D array of strings
let grid2D: string[][];

// 3D array of booleans
let cube3D: boolean[][][];

// Using Array generic syntax
let matrix: Array<Array<number>>;
let cube: Array<Array<Array<number>>>;
```

### With Interfaces

```typescript
// Define a type for a row
type Row = number[];

// Define a type for a matrix
type Matrix = Row[];

// Use the types
const myMatrix: Matrix = [
    [1, 2, 3],
    [4, 5, 6]
];

// Or define inline with interface
interface GameBoard {
    cells: string[][];
    rows: number;
    cols: number;
}

const board: GameBoard = {
    cells: [
        ["X", "O", "X"],
        ["O", "X", "O"],
        ["X", "O", "X"]
    ],
    rows: 3,
    cols: 3
};

console.log(board.cells[1][1]);
// Output: X
```

### Readonly Arrays

Prevent modifications to the array.

```typescript
// Readonly 2D array
const readonlyMatrix: readonly (readonly number[])[] = [
    [1, 2, 3],
    [4, 5, 6]
];

// These would cause TypeScript errors:
// readonlyMatrix[0][0] = 99;  // Error: Cannot assign
// readonlyMatrix.push([7, 8, 9]);  // Error: Cannot push
// readonlyMatrix[0].push(4);  // Error: Cannot push
```

---

## Practical Examples

### Example 1: Tic-Tac-Toe Board

```typescript
type Cell = "X" | "O" | null;
type Board = Cell[][];

function createBoard(): Board {
    return [
        [null, null, null],
        [null, null, null],
        [null, null, null]
    ];
}

function printBoard(board: Board): void {
    for (const row of board) {
        console.log(row.map(cell => cell ?? "-").join(" | "));
    }
}

function makeMove(board: Board, row: number, col: number, player: "X" | "O"): boolean {
    if (board[row][col] === null) {
        board[row][col] = player;
        return true;
    }
    return false;  // Cell already occupied
}

// Play a game
const game = createBoard();
makeMove(game, 0, 0, "X");
makeMove(game, 1, 1, "O");
makeMove(game, 0, 2, "X");

printBoard(game);
// Output:
// X | - | X
// - | O | -
// - | - | -
```

### Example 2: Student Grades Table

```typescript
interface GradeTable {
    students: string[];
    subjects: string[];
    grades: number[][];  // grades[studentIndex][subjectIndex]
}

const classGrades: GradeTable = {
    students: ["Alice", "Bob", "Charlie"],
    subjects: ["Math", "English", "Science"],
    grades: [
        [85, 90, 88],   // Alice's grades
        [78, 85, 92],   // Bob's grades
        [92, 88, 95]    // Charlie's grades
    ]
};

// Get a specific grade
function getGrade(table: GradeTable, student: string, subject: string): number | null {
    const studentIndex = table.students.indexOf(student);
    const subjectIndex = table.subjects.indexOf(subject);
    
    if (studentIndex === -1 || subjectIndex === -1) {
        return null;
    }
    
    return table.grades[studentIndex][subjectIndex];
}

console.log(getGrade(classGrades, "Bob", "Science"));
// Output: 92

// Calculate student average
function getStudentAverage(table: GradeTable, student: string): number | null {
    const studentIndex = table.students.indexOf(student);
    if (studentIndex === -1) return null;
    
    const grades = table.grades[studentIndex];
    const sum = grades.reduce((acc, val) => acc + val, 0);
    return sum / grades.length;
}

console.log(getStudentAverage(classGrades, "Alice"));
// Output: 87.66666666666667

// Calculate subject average (across all students)
function getSubjectAverage(table: GradeTable, subject: string): number | null {
    const subjectIndex = table.subjects.indexOf(subject);
    if (subjectIndex === -1) return null;
    
    let sum = 0;
    for (const studentGrades of table.grades) {
        sum += studentGrades[subjectIndex];
    }
    return sum / table.students.length;
}

console.log(getSubjectAverage(classGrades, "Math"));
// Output: 85
```

### Example 3: Image Pixel Grid

```typescript
// RGB color type
interface RGB {
    r: number;
    g: number;
    b: number;
}

// Image is a 2D array of pixels
type Image = RGB[][];

function createImage(width: number, height: number, color: RGB): Image {
    const image: Image = [];
    for (let y = 0; y < height; y++) {
        const row: RGB[] = [];
        for (let x = 0; x < width; x++) {
            row.push({ ...color });  // Copy to avoid shared reference
        }
        image.push(row);
    }
    return image;
}

function setPixel(image: Image, x: number, y: number, color: RGB): void {
    if (y >= 0 && y < image.length && x >= 0 && x < image[0].length) {
        image[y][x] = color;
    }
}

function getPixel(image: Image, x: number, y: number): RGB | null {
    if (y >= 0 && y < image.length && x >= 0 && x < image[0].length) {
        return image[y][x];
    }
    return null;
}

// Create a 3x3 black image
const black: RGB = { r: 0, g: 0, b: 0 };
const myImage = createImage(3, 3, black);

// Set center pixel to red
const red: RGB = { r: 255, g: 0, b: 0 };
setPixel(myImage, 1, 1, red);

console.log(getPixel(myImage, 1, 1));
// Output: { r: 255, g: 0, b: 0 }

console.log(getPixel(myImage, 0, 0));
// Output: { r: 0, g: 0, b: 0 }
```

### Example 4: Spreadsheet-like Data

```typescript
type CellValue = string | number | boolean | null;
type SpreadsheetRow = CellValue[];
type Spreadsheet = SpreadsheetRow[];

const salesData: Spreadsheet = [
    ["Product", "Q1", "Q2", "Q3", "Q4"],           // Header row
    ["Widget A", 100, 150, 200, 175],
    ["Widget B", 80, 95, 110, 120],
    ["Widget C", 200, 180, 220, 250]
];

// Get cell by column letter and row number (Excel-style)
function getCell(sheet: Spreadsheet, col: string, row: number): CellValue {
    const colIndex = col.toUpperCase().charCodeAt(0) - 65;  // A=0, B=1, etc.
    const rowIndex = row - 1;  // 1-based to 0-based
    
    if (rowIndex >= 0 && rowIndex < sheet.length &&
        colIndex >= 0 && colIndex < sheet[rowIndex].length) {
        return sheet[rowIndex][colIndex];
    }
    return null;
}

console.log(getCell(salesData, "A", 2));  // "Widget A"
console.log(getCell(salesData, "C", 3));  // 95
console.log(getCell(salesData, "E", 4));  // 250

// Sum a column (skipping header)
function sumColumn(sheet: Spreadsheet, col: string): number {
    const colIndex = col.toUpperCase().charCodeAt(0) - 65;
    let sum = 0;
    
    for (let row = 1; row < sheet.length; row++) {  // Skip header
        const value = sheet[row][colIndex];
        if (typeof value === "number") {
            sum += value;
        }
    }
    return sum;
}

console.log(`Q1 Total: ${sumColumn(salesData, "B")}`);
// Output: Q1 Total: 380
```

---

## Common Mistakes

### 1. Off-by-One Errors

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

// WRONG: <= causes index out of bounds
for (let i = 0; i <= matrix.length; i++) {  // Should be <
    console.log(matrix[i]);  // Error when i = 3
}

// CORRECT: Use < not <=
for (let i = 0; i < matrix.length; i++) {
    console.log(matrix[i]);
}
```

### 2. Assuming All Rows Have Same Length

```typescript
const jagged: number[][] = [
    [1, 2, 3],
    [4, 5],       // Only 2 elements!
    [6, 7, 8, 9]
];

// WRONG: Using first row's length for all
const cols = jagged[0].length;
for (let row = 0; row < jagged.length; row++) {
    for (let col = 0; col < cols; col++) {
        console.log(jagged[row][col]);  // undefined for jagged[1][2]
    }
}

// CORRECT: Use each row's actual length
for (let row = 0; row < jagged.length; row++) {
    for (let col = 0; col < jagged[row].length; col++) {
        console.log(jagged[row][col]);
    }
}
```

### 3. Shallow Copy Instead of Deep Copy

```typescript
const original: number[][] = [[1, 2], [3, 4]];

// WRONG: Shallow copy
const shallow = [...original];
shallow[0][0] = 999;
console.log(original[0][0]);  // 999 - original changed!

// CORRECT: Deep copy
const deep = original.map(row => [...row]);
deep[0][0] = 999;
console.log(original[0][0]);  // 1 - original unchanged
```

### 4. Confusing Row and Column Order

```typescript
const grid: string[][] = [
    ["A", "B", "C"],
    ["D", "E", "F"]
];

// Remember: grid[row][column]
// NOT grid[x][y] or grid[column][row]

// Row 0 = first row = ["A", "B", "C"]
// Column 0 = first column = ["A", "D"]

console.log(grid[0][2]);  // "C" (row 0, column 2)
console.log(grid[1][0]);  // "D" (row 1, column 0)
```

---

## Cheat Sheet

### Creating and Accessing

| Task | Code |
|------|------|
| Create 2D array | `const arr: number[][] = [[1,2], [3,4]]` |
| Create empty 2D array | `const arr: number[][] = []` |
| Create with size (filled) | `Array.from({length: rows}, () => Array(cols).fill(0))` |
| Access element | `arr[row][col]` |
| Get row count | `arr.length` |
| Get column count | `arr[0].length` |
| Access entire row | `arr[rowIndex]` |
| Extract column | `arr.map(row => row[colIndex])` |

### Iterating

| Task | Code |
|------|------|
| Nested for loop | `for (let r = 0; r < arr.length; r++) { for (let c = 0; c < arr[r].length; c++) {...} }` |
| Nested for-of | `for (const row of arr) { for (const val of row) {...} }` |
| forEach | `arr.forEach((row, r) => row.forEach((val, c) => {...}))` |

### Modifying

| Task | Code |
|------|------|
| Add row at end | `arr.push([...])` |
| Add row at start | `arr.unshift([...])` |
| Remove last row | `arr.pop()` |
| Remove first row | `arr.shift()` |
| Add column | `for (const row of arr) row.push(value)` |
| Remove last column | `for (const row of arr) row.pop()` |

### Common Operations

| Task | Code |
|------|------|
| Flatten to 1D | `arr.flat()` |
| Deep copy | `arr.map(row => [...row])` |
| Sum all elements | `arr.flat().reduce((a, b) => a + b, 0)` |
| Find max | `Math.max(...arr.flat())` |
| Find min | `Math.min(...arr.flat())` |
| Transpose | See transpose function above |
| Rotate 90 degrees | See rotateClockwise function above |
| Check if rectangular | `arr.every(row => row.length === arr[0].length)` |
| Compare matrices | See matricesEqual function above |
| Add matrices | See addMatrices function above |
| Multiply by scalar | `arr.map(row => row.map(v => v * scalar))` |

---

## Summary

**Key Points:**
- A 2D array is an array of arrays, like a table with rows and columns
- Access elements with two indices: `array[row][column]`
- Use `array.length` for rows and `array[0].length` for columns
- Use nested loops to iterate through all elements
- Be careful with deep copies: use `arr.map(row => [...row])`
- Jagged arrays have rows of different lengths
- TypeScript type syntax: `number[][]` or `Array<Array<number>>`
- Always use `<` not `<=` in loop conditions to avoid out-of-bounds errors
- When creating with `Array(n).fill()`, use `Array.from()` to avoid shared references
- Use `flat()` to convert 2D to 1D for simple operations like sum or max
- Remember: first index is row, second index is column
