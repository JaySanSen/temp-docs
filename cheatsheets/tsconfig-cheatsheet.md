# tsconfig.json Cheat Sheet

[<- Back to Guide](../guide.md) | **Full Documentation:** [tsconfig.json](../documentation/26-tsconfig.md)

Quick reference for TypeScript configuration.

---

## What Problem tsconfig.json Solves

- Configures TypeScript compiler for your project
- Controls strictness of type checking
- Defines input/output paths
- Enables consistent compilation across team

---

## Create tsconfig.json

```bash
npx tsc --init
```

---

## Minimal Config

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

## Target and Module

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "moduleResolution": "node",
    "esModuleInterop": true
  }
}
```

| Target | Use Case |
|--------|----------|
| `ES5` | Legacy browsers |
| `ES2020` | Node 14+, modern browsers |
| `ES2022` | Node 16+ |
| `ESNext` | Latest features |

| Module | Use Case |
|--------|----------|
| `commonjs` | Node.js |
| `ESNext` | Bundlers, ESM |
| `NodeNext` | Node ESM |

---

## Strict Mode

```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

Enables all strict checks:
- `noImplicitAny` - Error on implicit any
- `strictNullChecks` - null/undefined distinct
- `strictFunctionTypes` - Strict function types
- `strictPropertyInitialization` - Init class props
- `noImplicitThis` - Error on implicit this
- `alwaysStrict` - Emit "use strict"

---

## Additional Checks

```json
{
  "compilerOptions": {
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true
  }
}
```

---

## Output

```json
{
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src",
    "sourceMap": true,
    "declaration": true,
    "declarationDir": "./types",
    "removeComments": true,
    "noEmit": true
  }
}
```

---

## Path Aliases

```json
{
  "compilerOptions": {
    "baseUrl": "./src",
    "paths": {
      "@/*": ["*"],
      "@components/*": ["components/*"],
      "@utils/*": ["utils/*"]
    }
  }
}
```

Usage:
```typescript
import { Button } from "@components/Button";
```

---

## Type Roots

```json
{
  "compilerOptions": {
    "typeRoots": ["./node_modules/@types", "./src/types"],
    "types": ["node", "jest"],
    "lib": ["ES2020", "DOM"]
  }
}
```

---

## Include/Exclude

```json
{
  "include": ["src/**/*", "tests/**/*.ts"],
  "exclude": ["node_modules", "dist", "**/*.test.ts"]
}
```

| Pattern | Matches |
|---------|---------|
| `*` | Any filename |
| `**` | Any directory depth |
| `*.ts` | All .ts files |

---

## Extending Configs

```json
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist"
  }
}
```

Community bases:
```bash
npm install --save-dev @tsconfig/node20
```

```json
{
  "extends": "@tsconfig/node20/tsconfig.json"
}
```

---

## Common Configs

### Node.js

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "moduleResolution": "node",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "resolveJsonModule": true
  },
  "include": ["src/**/*"]
}
```

### React

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noEmit": true,
    "isolatedModules": true
  },
  "include": ["src"]
}
```

### Library

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "strict": true
  },
  "include": ["src/**/*"]
}
```

---

## Decorators

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

---

## Performance

```json
{
  "compilerOptions": {
    "skipLibCheck": true,
    "incremental": true,
    "tsBuildInfoFile": "./.tsbuildinfo"
  }
}
```

---

## CLI Commands

```bash
# Compile
npx tsc

# Watch mode
npx tsc --watch

# Specific config
npx tsc --project tsconfig.build.json

# Check only (no emit)
npx tsc --noEmit

# Initialize
npx tsc --init
```

---

## Quick Reference

| Option | Purpose |
|--------|---------|
| `target` | JS output version |
| `module` | Module system |
| `strict` | Enable all strict checks |
| `outDir` | Output directory |
| `rootDir` | Source directory |
| `declaration` | Generate .d.ts |
| `sourceMap` | Generate source maps |
| `baseUrl` | Base for path resolution |
| `paths` | Path aliases |
| `include` | Files to compile |
| `exclude` | Files to skip |
| `extends` | Inherit from config |

---

## Recommended Starter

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

---

## Key Points

- Always enable `strict` for new projects
- Use `skipLibCheck` for faster builds
- Configure `paths` for cleaner imports
- Use `extends` to share configs
- Create separate configs for build/dev/test
