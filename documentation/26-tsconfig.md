# 26. TypeScript Configuration (tsconfig.json)

[<- Previous: Declaration Files](./25-declaration-files.md) | [Back to Guide](../guide.md)

**Quick Reference:** [tsconfig.json Cheatsheet](../cheatsheets/tsconfig-cheatsheet.md)

---

## Overview

The `tsconfig.json` file configures the TypeScript compiler for your project. It controls how TypeScript compiles your code, which files to include, and how strict the type checking should be.

**Why tsconfig.json Matters:**
- Enables consistent compilation across your team
- Controls strictness of type checking
- Configures module resolution and output
- Defines which files to compile

---

## Creating a tsconfig.json

### Generate with TypeScript CLI

```bash
# Initialize a new tsconfig.json with defaults
npx tsc --init
```

This creates a tsconfig.json with common options commented out.

### Minimal Configuration

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "strict": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

---

## File Structure

```json
{
  "compilerOptions": {
    // How TypeScript compiles code
  },
  "include": [
    // Files/patterns to compile
  ],
  "exclude": [
    // Files/patterns to skip
  ],
  "extends": "./base-config.json",  // Inherit from another config
  "references": [
    // Project references for monorepos
  ]
}
```

---

## Compiler Options by Category

### Target and Module

Control the output JavaScript version and module system:

```json
{
  "compilerOptions": {
    // JavaScript version to compile to
    "target": "ES2020",
    
    // Module system for output
    "module": "commonjs",
    
    // How to resolve module imports
    "moduleResolution": "node",
    
    // Allow default imports from modules without default export
    "esModuleInterop": true,
    
    // Ensure consistent casing in imports
    "forceConsistentCasingInFileNames": true
  }
}
```

**Target Options:**
| Value | Use Case |
|-------|----------|
| `ES5` | Legacy browser support |
| `ES6`/`ES2015` | Modern browsers, older Node |
| `ES2020` | Node 14+, modern browsers |
| `ES2022` | Node 16+, latest features |
| `ESNext` | Latest ECMAScript features |

**Module Options:**
| Value | Use Case |
|-------|----------|
| `commonjs` | Node.js (require/module.exports) |
| `ES6`/`ES2020` | Modern bundlers, ESM |
| `NodeNext` | Node.js with ESM support |
| `AMD` | RequireJS |
| `UMD` | Universal (browser + Node) |

---

### Strict Type Checking

The `strict` flag enables all strict options. You can also enable them individually:

```json
{
  "compilerOptions": {
    // Enable all strict options (recommended)
    "strict": true,
    
    // Or enable individually:
    "noImplicitAny": true,           // Error on implicit 'any'
    "strictNullChecks": true,        // null/undefined are distinct types
    "strictFunctionTypes": true,     // Strict function type checking
    "strictBindCallApply": true,     // Check bind, call, apply
    "strictPropertyInitialization": true,  // Class properties must be initialized
    "noImplicitThis": true,          // Error on 'this' with implicit 'any'
    "useUnknownInCatchVariables": true,    // catch variables are 'unknown'
    "alwaysStrict": true             // Emit "use strict" in output
  }
}
```

**Why Use Strict Mode?**

Without strict mode:
```typescript
function greet(name) {        // name is implicitly 'any' - no error
    return name.toUpperCase();
}
greet(123);  // Runtime error! No compile-time warning
```

With strict mode:
```typescript
function greet(name) {        // Error: Parameter 'name' implicitly has 'any' type
    return name.toUpperCase();
}
```

---

### Additional Type Checks

Extra checks beyond strict mode:

```json
{
  "compilerOptions": {
    "noUnusedLocals": true,              // Error on unused variables
    "noUnusedParameters": true,          // Error on unused parameters
    "noImplicitReturns": true,           // Error if not all paths return
    "noFallthroughCasesInSwitch": true,  // Error on fallthrough in switch
    "noUncheckedIndexedAccess": true,    // Add undefined to index access
    "noImplicitOverride": true,          // Require 'override' keyword
    "exactOptionalPropertyTypes": true   // Differentiate optional vs undefined
  }
}
```

**Example: noUncheckedIndexedAccess**

```typescript
const arr = [1, 2, 3];

// Without noUncheckedIndexedAccess
const x = arr[10];  // x is number (but actually undefined!)

// With noUncheckedIndexedAccess
const x = arr[10];  // x is number | undefined (safer!)
```

---

### Output Configuration

Control where and how TypeScript outputs files:

```json
{
  "compilerOptions": {
    // Output directory
    "outDir": "./dist",
    
    // Source directory (for directory structure)
    "rootDir": "./src",
    
    // Generate source maps for debugging
    "sourceMap": true,
    
    // Generate declaration files (.d.ts)
    "declaration": true,
    
    // Output directory for declarations
    "declarationDir": "./types",
    
    // Generate declaration maps
    "declarationMap": true,
    
    // Remove comments from output
    "removeComments": true,
    
    // Do not emit output files
    "noEmit": true,
    
    // Do not emit on error
    "noEmitOnError": true
  }
}
```

---

### Path Mapping

Configure import path aliases:

```json
{
  "compilerOptions": {
    "baseUrl": "./src",
    "paths": {
      "@/*": ["*"],
      "@components/*": ["components/*"],
      "@utils/*": ["utils/*"],
      "@types/*": ["types/*"]
    }
  }
}
```

Now you can use:

```typescript
// Instead of: import { Button } from "../../../components/Button"
import { Button } from "@components/Button";

// Instead of: import { format } from "../../utils/format"
import { format } from "@utils/format";
```

**Note:** You also need to configure your bundler (Webpack, Vite) or Node.js to understand these paths.

---

### Type Roots and Type Acquisition

Control where TypeScript finds type definitions:

```json
{
  "compilerOptions": {
    // Folders to include type definitions from
    "typeRoots": [
      "./node_modules/@types",
      "./src/types"
    ],
    
    // Specific type packages to include
    "types": ["node", "jest"],
    
    // Lib files to include (built-in types)
    "lib": ["ES2020", "DOM", "DOM.Iterable"]
  }
}
```

**Lib Options:**
| Value | Includes |
|-------|----------|
| `ES5` | Core ES5 types |
| `ES2015`-`ES2023` | Features from that year |
| `ESNext` | Latest ECMAScript |
| `DOM` | Browser APIs (window, document) |
| `DOM.Iterable` | Iterable DOM collections |
| `WebWorker` | Web Worker APIs |

---

### JavaScript Support

Enable TypeScript to process JavaScript files:

```json
{
  "compilerOptions": {
    // Allow JavaScript files
    "allowJs": true,
    
    // Check JavaScript files for errors
    "checkJs": true,
    
    // Max errors before stopping (0 = unlimited)
    "maxNodeModuleJsDepth": 1
  }
}
```

Useful for gradually migrating JavaScript to TypeScript.

---

### Experimental Features

Enable experimental language features:

```json
{
  "compilerOptions": {
    // Enable decorators
    "experimentalDecorators": true,
    
    // Emit decorator metadata
    "emitDecoratorMetadata": true
  }
}
```

Required for frameworks like Angular, NestJS, TypeORM.

---

### Module Resolution

Control how TypeScript finds modules:

```json
{
  "compilerOptions": {
    // Resolution strategy
    "moduleResolution": "node",
    
    // Allow importing JSON files
    "resolveJsonModule": true,
    
    // Treat each file as a separate module
    "isolatedModules": true,
    
    // Allow importing .ts extensions
    "allowImportingTsExtensions": true,
    
    // Allow synthetic default imports
    "allowSyntheticDefaultImports": true
  }
}
```

**moduleResolution Options:**
| Value | Description |
|-------|-------------|
| `node` | Node.js-style resolution |
| `node16`/`nodenext` | Node.js ESM resolution |
| `bundler` | For bundlers (Webpack, Vite) |
| `classic` | Legacy TypeScript resolution |

---

## Include and Exclude

Specify which files to compile:

```json
{
  "include": [
    "src/**/*",           // All files in src
    "tests/**/*.ts",      // All .ts files in tests
    "types/**/*.d.ts"     // All declaration files in types
  ],
  "exclude": [
    "node_modules",       // Skip node_modules
    "dist",               // Skip output directory
    "**/*.spec.ts",       // Skip test files
    "**/*.test.ts"
  ]
}
```

**Glob Patterns:**
| Pattern | Matches |
|---------|---------|
| `*` | Any filename |
| `**` | Any directory depth |
| `?` | Single character |
| `*.ts` | All .ts files |
| `src/**/*` | All files under src |

---

## Extending Configurations

### Inherit from a Base Config

```json
// tsconfig.base.json
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2020",
    "moduleResolution": "node",
    "esModuleInterop": true
  }
}
```

```json
// tsconfig.json
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist"
  },
  "include": ["src/**/*"]
}
```

### Using Community Bases

Install pre-configured bases:

```bash
npm install --save-dev @tsconfig/node20
npm install --save-dev @tsconfig/recommended
```

```json
{
  "extends": "@tsconfig/node20/tsconfig.json",
  "compilerOptions": {
    "outDir": "./dist"
  }
}
```

Popular bases:
- `@tsconfig/node20` - Node.js 20
- `@tsconfig/node18` - Node.js 18
- `@tsconfig/recommended` - Strictest settings
- `@tsconfig/create-react-app` - Create React App

---

## Common Configurations

### Node.js Project

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "moduleResolution": "node",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### React Project

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "jsx": "react-jsx",
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "forceConsistentCasingInFileNames": true,
    "noEmit": true,
    "isolatedModules": true
  },
  "include": ["src"]
}
```

### Library Project

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "node",
    "strict": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts"]
}
```

### Monorepo with Project References

```json
// packages/shared/tsconfig.json
{
  "compilerOptions": {
    "composite": true,
    "declaration": true,
    "outDir": "./dist"
  }
}
```

```json
// packages/app/tsconfig.json
{
  "compilerOptions": {
    "outDir": "./dist"
  },
  "references": [
    { "path": "../shared" }
  ]
}
```

Build with:
```bash
npx tsc --build
```

---

## Multiple Config Files

Common pattern for different environments:

```
project/
├── tsconfig.json          # Base config
├── tsconfig.build.json    # Production build
└── tsconfig.test.json     # Test configuration
```

```json
// tsconfig.build.json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "noEmit": false,
    "declaration": true
  },
  "exclude": ["**/*.test.ts", "**/*.spec.ts"]
}
```

```json
// tsconfig.test.json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "types": ["jest", "node"]
  },
  "include": ["src/**/*", "tests/**/*"]
}
```

Run specific config:
```bash
npx tsc --project tsconfig.build.json
```

---

## Troubleshooting

### Common Issues

**Files not being compiled:**
```json
// Check include/exclude patterns
{
  "include": ["src/**/*"],  // Make sure pattern matches your files
  "exclude": ["node_modules"]
}
```

**Module not found errors:**
```json
{
  "compilerOptions": {
    "moduleResolution": "node",
    "baseUrl": "./",
    "paths": {
      "*": ["node_modules/*"]
    }
  }
}
```

**Cannot find type definitions:**
```json
{
  "compilerOptions": {
    "typeRoots": ["./node_modules/@types", "./src/types"],
    "types": ["node"]  // Explicitly include types
  }
}
```

**Slow compilation:**
```json
{
  "compilerOptions": {
    "skipLibCheck": true,      // Skip type checking in .d.ts files
    "incremental": true,       // Enable incremental compilation
    "tsBuildInfoFile": "./.tsbuildinfo"
  }
}
```

---

## CLI Options

Override tsconfig.json from command line:

```bash
# Compile with specific config
npx tsc --project tsconfig.build.json

# Watch mode
npx tsc --watch

# Check without emitting
npx tsc --noEmit

# Specific target
npx tsc --target ES2022

# Show all options
npx tsc --help

# Initialize new config
npx tsc --init
```

---

## Summary

| Category | Key Options |
|----------|-------------|
| Target | `target`, `module`, `lib` |
| Strictness | `strict`, `noImplicitAny`, `strictNullChecks` |
| Output | `outDir`, `declaration`, `sourceMap` |
| Paths | `baseUrl`, `paths`, `rootDir` |
| Resolution | `moduleResolution`, `esModuleInterop` |
| Types | `typeRoots`, `types` |
| Files | `include`, `exclude`, `files` |

**Recommended Starting Point:**
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

**Key Points:**
- Always enable `strict` mode for new projects
- Use `skipLibCheck` to improve compilation speed
- Configure `paths` for cleaner imports
- Use `extends` to share configurations
- Create separate configs for build vs development
