# 27. Enterprise Patterns for Backend Development

## What Are Enterprise Patterns?

Enterprise patterns are **proven solutions** to common problems in large-scale software development. They help you write code that is:

- **Maintainable** - Easy to understand and modify
- **Testable** - Each part can be tested independently
- **Scalable** - Can grow as requirements change
- **Team-friendly** - Multiple developers can work without conflicts

**Visual: Why Enterprise Patterns Matter:**

```
    Without Patterns                    With Patterns
    ─────────────────                   ──────────────
    
    ┌─────────────────────┐            ┌─────────────────────┐
    │   EVERYTHING        │            │     Controller      │ ← Handles HTTP
    │   MIXED TOGETHER    │            ├─────────────────────┤
    │                     │            │      Service        │ ← Business logic
    │   HTTP + Database   │     →      ├─────────────────────┤
    │   + Business Logic  │            │    Repository       │ ← Data access
    │   + Validation      │            ├─────────────────────┤
    │                     │            │     Database        │ ← Storage
    └─────────────────────┘            └─────────────────────┘
    
    Problems:                          Benefits:
    - Hard to test                     - Test each layer independently
    - Hard to change                   - Change one layer without affecting others
    - Hard to understand               - Clear responsibilities
    - Merge conflicts                  - Teams work on different layers
```

---

## Layered Architecture

The most common enterprise pattern is **layered architecture**. Each layer has a specific responsibility and only communicates with adjacent layers.

**Visual: The Four Layers:**

```
    ┌─────────────────────────────────────────────────────────────┐
    │                      HTTP Request                           │
    └─────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
    ┌─────────────────────────────────────────────────────────────┐
    │  CONTROLLER LAYER                                           │
    │  ─────────────────                                          │
    │  Responsibility: Handle HTTP requests and responses         │
    │                                                             │
    │  - Parse request data (body, params, query)                 │
    │  - Validate input format                                    │
    │  - Call appropriate service method                          │
    │  - Return HTTP response with status code                    │
    │                                                             │
    │  Does NOT contain: Business logic, database queries         │
    └─────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
    ┌─────────────────────────────────────────────────────────────┐
    │  SERVICE LAYER                                              │
    │  ─────────────────                                          │
    │  Responsibility: Business logic and orchestration           │
    │                                                             │
    │  - Implement business rules                                 │
    │  - Coordinate between multiple repositories                 │
    │  - Handle transactions                                      │
    │  - Transform data between layers                            │
    │                                                             │
    │  Does NOT contain: HTTP handling, direct database access    │
    └─────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
    ┌─────────────────────────────────────────────────────────────┐
    │  REPOSITORY LAYER                                           │
    │  ─────────────────                                          │
    │  Responsibility: Data access abstraction                    │
    │                                                             │
    │  - CRUD operations (Create, Read, Update, Delete)           │
    │  - Query the database                                       │
    │  - Map database rows to objects                             │
    │  - Hide database implementation details                     │
    │                                                             │
    │  Does NOT contain: Business logic, HTTP concerns            │
    └─────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
    ┌─────────────────────────────────────────────────────────────┐
    │  DATABASE                                                   │
    │  ─────────────────                                          │
    │  PostgreSQL, MySQL, MongoDB, etc.                           │
    └─────────────────────────────────────────────────────────────┘
```

### Why Separate Layers?

| Benefit | Explanation |
|---------|-------------|
| **Testability** | Test services without a database, test controllers without HTTP |
| **Flexibility** | Swap PostgreSQL for MongoDB without changing services |
| **Clarity** | New developers know exactly where to look |
| **Reusability** | Same service can be used by REST API and CLI |
| **Team Work** | Frontend devs work on controllers, backend devs on services |

---

## Project Structure

A typical enterprise TypeScript backend project follows this structure:

```
my-backend-app/
├── src/
│   ├── controllers/          # HTTP request handlers
│   │   ├── user.controller.ts
│   │   ├── product.controller.ts
│   │   └── order.controller.ts
│   │
│   ├── services/             # Business logic
│   │   ├── user.service.ts
│   │   ├── product.service.ts
│   │   └── order.service.ts
│   │
│   ├── repositories/         # Data access
│   │   ├── user.repository.ts
│   │   ├── product.repository.ts
│   │   └── order.repository.ts
│   │
│   ├── models/               # Data structures (entities)
│   │   ├── user.model.ts
│   │   ├── product.model.ts
│   │   └── order.model.ts
│   │
│   ├── dtos/                 # Data Transfer Objects
│   │   ├── user.dto.ts
│   │   ├── product.dto.ts
│   │   └── order.dto.ts
│   │
│   ├── errors/               # Custom error classes
│   │   ├── base.error.ts
│   │   ├── not-found.error.ts
│   │   └── validation.error.ts
│   │
│   ├── middleware/           # Express/HTTP middleware
│   │   ├── auth.middleware.ts
│   │   ├── error.middleware.ts
│   │   └── logging.middleware.ts
│   │
│   ├── config/               # Configuration
│   │   ├── database.config.ts
│   │   ├── app.config.ts
│   │   └── index.ts
│   │
│   ├── utils/                # Helper functions
│   │   ├── logger.ts
│   │   ├── validators.ts
│   │   └── helpers.ts
│   │
│   ├── types/                # TypeScript type definitions
│   │   └── index.ts
│   │
│   ├── app.ts                # Express app setup
│   └── server.ts             # Entry point
│
├── tests/                    # Test files (mirrors src/)
│   ├── controllers/
│   ├── services/
│   └── repositories/
│
├── package.json
├── tsconfig.json
└── .env                      # Environment variables
```

### What Goes Where?

| Folder | Purpose | Example Files |
|--------|---------|---------------|
| `controllers/` | Handle HTTP requests, call services | `user.controller.ts` |
| `services/` | Business logic, orchestration | `user.service.ts` |
| `repositories/` | Database operations | `user.repository.ts` |
| `models/` | Entity/domain objects | `User`, `Product`, `Order` |
| `dtos/` | Request/response shapes | `CreateUserDto`, `UserResponseDto` |
| `errors/` | Custom exception classes | `NotFoundError`, `ValidationError` |
| `middleware/` | Request processing | Auth, logging, error handling |
| `config/` | Environment configuration | Database URLs, API keys |
| `utils/` | Shared helper functions | Logging, date formatting |
| `types/` | TypeScript type definitions | Shared interfaces |

---

## Naming Conventions

Enterprise codebases follow consistent naming patterns:

### Files

```
Pattern: {entity}.{layer}.ts

Examples:
  user.controller.ts      (not UserController.ts)
  user.service.ts         (not userService.ts)
  user.repository.ts
  user.model.ts
  user.dto.ts
  create-user.dto.ts      (specific DTOs use kebab-case)
```

### Classes

```typescript
// Controllers
class UserController { }
class ProductController { }

// Services
class UserService { }
class ProductService { }

// Repositories
class UserRepository { }
class ProductRepository { }

// DTOs
class CreateUserDto { }
class UpdateUserDto { }
class UserResponseDto { }

// Errors
class NotFoundError extends Error { }
class ValidationError extends Error { }
```

### Interfaces

```typescript
// Prefix with 'I' is optional but common in enterprise
interface IUserService { }
interface IUserRepository { }

// OR without prefix (also common)
interface UserService { }
interface UserRepository { }
```

---

## A Complete Example: User Management

Let's build a complete user management feature following enterprise patterns. This shows how all layers work together.

### Step 1: Define the Model

The model represents your core business entity:

```typescript
// src/models/user.model.ts

export interface User {
    id: string;
    email: string;
    name: string;
    passwordHash: string;
    role: "admin" | "user" | "guest";
    isActive: boolean;
    createdAt: Date;
    updatedAt: Date;
}

// What you expose to the outside (no password!)
export interface PublicUser {
    id: string;
    email: string;
    name: string;
    role: "admin" | "user" | "guest";
    createdAt: Date;
}

// Helper to convert User to PublicUser
export function toPublicUser(user: User): PublicUser {
    return {
        id: user.id,
        email: user.email,
        name: user.name,
        role: user.role,
        createdAt: user.createdAt
    };
}
```

### Step 2: Define DTOs

DTOs (Data Transfer Objects) define what data comes in and goes out:

```typescript
// src/dtos/user.dto.ts

// What the client sends to create a user
export interface CreateUserDto {
    email: string;
    name: string;
    password: string;
    role?: "admin" | "user" | "guest";
}

// What the client sends to update a user
export interface UpdateUserDto {
    email?: string;
    name?: string;
    role?: "admin" | "user" | "guest";
}

// What we send back to the client
export interface UserResponseDto {
    id: string;
    email: string;
    name: string;
    role: string;
    createdAt: string;  // ISO string for JSON
}

// Convert internal model to response DTO
export function toUserResponse(user: { 
    id: string; 
    email: string; 
    name: string; 
    role: string; 
    createdAt: Date 
}): UserResponseDto {
    return {
        id: user.id,
        email: user.email,
        name: user.name,
        role: user.role,
        createdAt: user.createdAt.toISOString()
    };
}
```

### Step 3: Define Custom Errors

Custom errors make error handling clean and consistent:

```typescript
// src/errors/base.error.ts

export abstract class AppError extends Error {
    abstract statusCode: number;
    abstract code: string;
    
    constructor(message: string) {
        super(message);
        this.name = this.constructor.name;
        
        // Maintains proper stack trace in V8 environments
        if (Error.captureStackTrace) {
            Error.captureStackTrace(this, this.constructor);
        }
    }
    
    toJSON() {
        return {
            error: {
                code: this.code,
                message: this.message
            }
        };
    }
}
```

```typescript
// src/errors/not-found.error.ts

import { AppError } from "./base.error";

export class NotFoundError extends AppError {
    statusCode = 404;
    code = "NOT_FOUND";
    
    constructor(resource: string, id: string) {
        super(`${resource} with id '${id}' not found`);
    }
}
```

```typescript
// src/errors/validation.error.ts

import { AppError } from "./base.error";

export interface ValidationIssue {
    field: string;
    message: string;
}

export class ValidationError extends AppError {
    statusCode = 400;
    code = "VALIDATION_ERROR";
    issues: ValidationIssue[];
    
    constructor(issues: ValidationIssue[]) {
        super("Validation failed");
        this.issues = issues;
    }
    
    toJSON() {
        return {
            error: {
                code: this.code,
                message: this.message,
                issues: this.issues
            }
        };
    }
}
```

```typescript
// src/errors/conflict.error.ts

import { AppError } from "./base.error";

export class ConflictError extends AppError {
    statusCode = 409;
    code = "CONFLICT";
    
    constructor(message: string) {
        super(message);
    }
}
```

### Step 4: Create the Repository

The repository handles all database operations:

```typescript
// src/repositories/user.repository.ts

import { User } from "../models/user.model";

// Interface for dependency injection and testing
export interface IUserRepository {
    findById(id: string): Promise<User | null>;
    findByEmail(email: string): Promise<User | null>;
    findAll(): Promise<User[]>;
    create(user: Omit<User, "id" | "createdAt" | "updatedAt">): Promise<User>;
    update(id: string, data: Partial<User>): Promise<User | null>;
    delete(id: string): Promise<boolean>;
}

// In-memory implementation (replace with real database)
export class UserRepository implements IUserRepository {
    private users: Map<string, User> = new Map();
    private nextId = 1;
    
    async findById(id: string): Promise<User | null> {
        return this.users.get(id) || null;
    }
    
    async findByEmail(email: string): Promise<User | null> {
        for (const user of this.users.values()) {
            if (user.email === email) {
                return user;
            }
        }
        return null;
    }
    
    async findAll(): Promise<User[]> {
        return Array.from(this.users.values());
    }
    
    async create(userData: Omit<User, "id" | "createdAt" | "updatedAt">): Promise<User> {
        const now = new Date();
        const user: User = {
            ...userData,
            id: String(this.nextId++),
            createdAt: now,
            updatedAt: now
        };
        
        this.users.set(user.id, user);
        console.log(`[Repository] Created user: ${user.id}`);
        return user;
    }
    
    async update(id: string, data: Partial<User>): Promise<User | null> {
        const user = this.users.get(id);
        if (!user) {
            return null;
        }
        
        const updated: User = {
            ...user,
            ...data,
            id: user.id,  // Prevent id change
            createdAt: user.createdAt,  // Prevent createdAt change
            updatedAt: new Date()
        };
        
        this.users.set(id, updated);
        console.log(`[Repository] Updated user: ${id}`);
        return updated;
    }
    
    async delete(id: string): Promise<boolean> {
        const existed = this.users.has(id);
        this.users.delete(id);
        if (existed) {
            console.log(`[Repository] Deleted user: ${id}`);
        }
        return existed;
    }
}
```

### Step 5: Create the Service

The service contains business logic and uses the repository:

```typescript
// src/services/user.service.ts

import { User, toPublicUser, PublicUser } from "../models/user.model";
import { CreateUserDto, UpdateUserDto } from "../dtos/user.dto";
import { IUserRepository } from "../repositories/user.repository";
import { NotFoundError } from "../errors/not-found.error";
import { ConflictError } from "../errors/conflict.error";
import { ValidationError } from "../errors/validation.error";

// Interface for dependency injection
export interface IUserService {
    getUser(id: string): Promise<PublicUser>;
    getAllUsers(): Promise<PublicUser[]>;
    createUser(dto: CreateUserDto): Promise<PublicUser>;
    updateUser(id: string, dto: UpdateUserDto): Promise<PublicUser>;
    deleteUser(id: string): Promise<void>;
}

export class UserService implements IUserService {
    constructor(private userRepository: IUserRepository) {}
    
    async getUser(id: string): Promise<PublicUser> {
        const user = await this.userRepository.findById(id);
        
        if (!user) {
            throw new NotFoundError("User", id);
        }
        
        console.log(`[Service] Found user: ${user.email}`);
        return toPublicUser(user);
    }
    
    async getAllUsers(): Promise<PublicUser[]> {
        const users = await this.userRepository.findAll();
        console.log(`[Service] Retrieved ${users.length} users`);
        return users.map(toPublicUser);
    }
    
    async createUser(dto: CreateUserDto): Promise<PublicUser> {
        // Validation
        const issues = [];
        
        if (!dto.email || !dto.email.includes("@")) {
            issues.push({ field: "email", message: "Valid email is required" });
        }
        
        if (!dto.name || dto.name.length < 2) {
            issues.push({ field: "name", message: "Name must be at least 2 characters" });
        }
        
        if (!dto.password || dto.password.length < 8) {
            issues.push({ field: "password", message: "Password must be at least 8 characters" });
        }
        
        if (issues.length > 0) {
            throw new ValidationError(issues);
        }
        
        // Check for duplicate email
        const existing = await this.userRepository.findByEmail(dto.email);
        if (existing) {
            throw new ConflictError(`Email '${dto.email}' is already registered`);
        }
        
        // Create user (in real app, hash the password!)
        const user = await this.userRepository.create({
            email: dto.email,
            name: dto.name,
            passwordHash: `hashed_${dto.password}`,  // Use bcrypt in production!
            role: dto.role || "user",
            isActive: true
        });
        
        console.log(`[Service] Created user: ${user.email}`);
        return toPublicUser(user);
    }
    
    async updateUser(id: string, dto: UpdateUserDto): Promise<PublicUser> {
        // Check if user exists
        const existing = await this.userRepository.findById(id);
        if (!existing) {
            throw new NotFoundError("User", id);
        }
        
        // Check for email conflict if changing email
        if (dto.email && dto.email !== existing.email) {
            const emailTaken = await this.userRepository.findByEmail(dto.email);
            if (emailTaken) {
                throw new ConflictError(`Email '${dto.email}' is already registered`);
            }
        }
        
        const updated = await this.userRepository.update(id, dto);
        
        if (!updated) {
            throw new NotFoundError("User", id);
        }
        
        console.log(`[Service] Updated user: ${updated.email}`);
        return toPublicUser(updated);
    }
    
    async deleteUser(id: string): Promise<void> {
        const deleted = await this.userRepository.delete(id);
        
        if (!deleted) {
            throw new NotFoundError("User", id);
        }
        
        console.log(`[Service] Deleted user: ${id}`);
    }
}
```

### Step 6: Create the Controller

The controller handles HTTP and delegates to the service:

```typescript
// src/controllers/user.controller.ts

// Note: This example uses a simple request/response interface.
// In real apps, you'd use Express, Fastify, or NestJS types.

import { IUserService } from "../services/user.service";
import { CreateUserDto, UpdateUserDto, toUserResponse } from "../dtos/user.dto";

// Simple request/response interfaces (framework-agnostic)
interface Request {
    params: Record<string, string>;
    body: unknown;
    query: Record<string, string>;
}

interface Response {
    status(code: number): Response;
    json(data: unknown): void;
}

export class UserController {
    constructor(private userService: IUserService) {}
    
    // GET /users/:id
    async getUser(req: Request, res: Response): Promise<void> {
        const { id } = req.params;
        
        const user = await this.userService.getUser(id);
        
        res.status(200).json({
            success: true,
            data: toUserResponse(user)
        });
    }
    
    // GET /users
    async getAllUsers(req: Request, res: Response): Promise<void> {
        const users = await this.userService.getAllUsers();
        
        res.status(200).json({
            success: true,
            data: users.map(toUserResponse),
            count: users.length
        });
    }
    
    // POST /users
    async createUser(req: Request, res: Response): Promise<void> {
        const dto = req.body as CreateUserDto;
        
        const user = await this.userService.createUser(dto);
        
        res.status(201).json({
            success: true,
            data: toUserResponse(user),
            message: "User created successfully"
        });
    }
    
    // PUT /users/:id
    async updateUser(req: Request, res: Response): Promise<void> {
        const { id } = req.params;
        const dto = req.body as UpdateUserDto;
        
        const user = await this.userService.updateUser(id, dto);
        
        res.status(200).json({
            success: true,
            data: toUserResponse(user),
            message: "User updated successfully"
        });
    }
    
    // DELETE /users/:id
    async deleteUser(req: Request, res: Response): Promise<void> {
        const { id } = req.params;
        
        await this.userService.deleteUser(id);
        
        res.status(200).json({
            success: true,
            message: "User deleted successfully"
        });
    }
}
```

### Step 7: Wire It All Together

```typescript
// src/app.ts - Example of wiring up the layers

import { UserRepository } from "./repositories/user.repository";
import { UserService } from "./services/user.service";
import { UserController } from "./controllers/user.controller";

// Create instances (dependency injection)
const userRepository = new UserRepository();
const userService = new UserService(userRepository);
const userController = new UserController(userService);

// Example usage (simulating HTTP requests)
async function main() {
    console.log("=== Creating a user ===");
    
    // Simulate POST /users
    const mockRequest = {
        params: {},
        body: {
            email: "john@example.com",
            name: "John Doe",
            password: "securepassword123"
        },
        query: {}
    };
    
    const mockResponse = {
        statusCode: 0,
        data: null as unknown,
        status(code: number) {
            this.statusCode = code;
            return this;
        },
        json(data: unknown) {
            this.data = data;
            console.log(`Response [${this.statusCode}]:`, JSON.stringify(data, null, 2));
        }
    };
    
    await userController.createUser(mockRequest, mockResponse);
    
    console.log("\n=== Getting all users ===");
    
    await userController.getAllUsers(
        { params: {}, body: {}, query: {} },
        {
            statusCode: 0,
            status(code: number) { this.statusCode = code; return this; },
            json(data: unknown) { console.log(`Response [${this.statusCode}]:`, JSON.stringify(data, null, 2)); }
        }
    );
}

main().catch(console.error);

// Output:
// === Creating a user ===
// [Repository] Created user: 1
// [Service] Created user: john@example.com
// Response [201]: {
//   "success": true,
//   "data": {
//     "id": "1",
//     "email": "john@example.com",
//     "name": "John Doe",
//     "role": "user",
//     "createdAt": "2024-01-15T10:30:00.000Z"
//   },
//   "message": "User created successfully"
// }
//
// === Getting all users ===
// [Service] Retrieved 1 users
// Response [200]: {
//   "success": true,
//   "data": [...],
//   "count": 1
// }
```

---

## Data Flow Summary

**Visual: How a Request Flows Through the Layers:**

```
    Client sends: POST /users { email: "john@example.com", name: "John", password: "..." }
    
    ┌─────────────────────────────────────────────────────────────────────────┐
    │  CONTROLLER                                                             │
    │  ───────────                                                            │
    │  1. Extract body from request                                           │
    │  2. Call userService.createUser(dto)                                    │
    │  3. Convert result to response format                                   │
    │  4. Send HTTP 201 with JSON                                             │
    └─────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │  SERVICE                                                                │
    │  ───────                                                                │
    │  1. Validate the DTO (email format, password length, etc.)              │
    │  2. Check business rules (email not already taken)                      │
    │  3. Hash the password                                                   │
    │  4. Call userRepository.create(userData)                                │
    │  5. Return public user (no password)                                    │
    └─────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │  REPOSITORY                                                             │
    │  ──────────                                                             │
    │  1. Generate ID                                                         │
    │  2. Add timestamps                                                      │
    │  3. Insert into database                                                │
    │  4. Return the created entity                                           │
    └─────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │  DATABASE                                                               │
    │  ────────                                                               │
    │  Store: { id: "1", email: "john@example.com", name: "John", ... }       │
    └─────────────────────────────────────────────────────────────────────────┘
```

---

## Error Handling Middleware

In enterprise applications, you don't handle errors in every controller method. Instead, you use **centralized error handling middleware** that catches all errors in one place.

**Visual: How Error Middleware Works:**

```
    Request → Controller → Service → Repository
                  │            │          │
                  └────────────┴──────────┘
                              │
                        (error thrown)
                              │
                              ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │  ERROR MIDDLEWARE (catches ALL errors)                                  │
    │  ──────────────────                                                     │
    │                                                                         │
    │  1. Identify error type (NotFoundError? ValidationError? Unknown?)      │
    │  2. Log the error (with stack trace for debugging)                      │
    │  3. Convert to appropriate HTTP response                                │
    │  4. Send consistent JSON error format to client                         │
    │                                                                         │
    └─────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
    Client receives: { "error": { "code": "NOT_FOUND", "message": "..." } }
```

### Complete Error Hierarchy

First, let's expand our error classes to cover common scenarios:

```typescript
// src/errors/index.ts - Export all errors from one place

export { AppError } from "./base.error";
export { NotFoundError } from "./not-found.error";
export { ValidationError, ValidationIssue } from "./validation.error";
export { ConflictError } from "./conflict.error";

// Additional enterprise error types:

// src/errors/unauthorized.error.ts
import { AppError } from "./base.error";

export class UnauthorizedError extends AppError {
    statusCode = 401;
    code = "UNAUTHORIZED";
    
    constructor(message: string = "Authentication required") {
        super(message);
    }
}

// src/errors/forbidden.error.ts
import { AppError } from "./base.error";

export class ForbiddenError extends AppError {
    statusCode = 403;
    code = "FORBIDDEN";
    
    constructor(message: string = "You do not have permission to perform this action") {
        super(message);
    }
}

// src/errors/bad-request.error.ts
import { AppError } from "./base.error";

export class BadRequestError extends AppError {
    statusCode = 400;
    code = "BAD_REQUEST";
    
    constructor(message: string) {
        super(message);
    }
}

// src/errors/internal.error.ts
import { AppError } from "./base.error";

export class InternalError extends AppError {
    statusCode = 500;
    code = "INTERNAL_ERROR";
    
    constructor(message: string = "An unexpected error occurred") {
        super(message);
    }
}
```

### HTTP Status Code Reference

| Status Code | Name | When to Use |
|-------------|------|-------------|
| **200** | OK | Successful GET, PUT, PATCH, DELETE |
| **201** | Created | Successful POST that creates a resource |
| **204** | No Content | Successful DELETE with no response body |
| **400** | Bad Request | Invalid request format, missing fields |
| **401** | Unauthorized | No authentication provided or invalid token |
| **403** | Forbidden | Authenticated but not allowed |
| **404** | Not Found | Resource doesn't exist |
| **409** | Conflict | Duplicate entry, resource already exists |
| **422** | Unprocessable Entity | Validation failed |
| **500** | Internal Server Error | Unexpected server error |

### Error Handling Middleware Implementation

```typescript
// src/middleware/error.middleware.ts

import { Request, Response, NextFunction } from "express";
import { AppError } from "../errors/base.error";
import { ValidationError } from "../errors/validation.error";
import { logger } from "../utils/logger";

// The error handling middleware signature requires 4 parameters
export function errorMiddleware(
    error: Error,
    req: Request,
    res: Response,
    next: NextFunction
): void {
    // Log all errors for debugging
    logger.error("Error occurred", {
        error: error.message,
        stack: error.stack,
        path: req.path,
        method: req.method,
        body: req.body,
        params: req.params,
        query: req.query
    });
    
    // Handle known application errors
    if (error instanceof AppError) {
        // Validation errors have extra information
        if (error instanceof ValidationError) {
            res.status(error.statusCode).json({
                success: false,
                error: {
                    code: error.code,
                    message: error.message,
                    issues: error.issues
                }
            });
            return;
        }
        
        // All other AppError types
        res.status(error.statusCode).json({
            success: false,
            error: {
                code: error.code,
                message: error.message
            }
        });
        return;
    }
    
    // Handle unexpected errors (don't leak details to client)
    res.status(500).json({
        success: false,
        error: {
            code: "INTERNAL_ERROR",
            message: "An unexpected error occurred"
        }
    });
}
```

### Async Handler Wrapper

Express doesn't automatically catch errors from async functions. Use a wrapper:

```typescript
// src/utils/async-handler.ts

import { Request, Response, NextFunction, RequestHandler } from "express";

// Wraps async route handlers to catch errors automatically
export function asyncHandler(
    fn: (req: Request, res: Response, next: NextFunction) => Promise<void>
): RequestHandler {
    return (req, res, next) => {
        Promise.resolve(fn(req, res, next)).catch(next);
    };
}

// Usage in routes:
// router.get("/users/:id", asyncHandler(userController.getUser));
```

### Setting Up Error Middleware in Express

```typescript
// src/app.ts

import express from "express";
import { errorMiddleware } from "./middleware/error.middleware";
import { userRoutes } from "./routes/user.routes";

const app = express();

// Body parsing
app.use(express.json());

// Routes
app.use("/api/users", userRoutes);

// 404 handler for unknown routes
app.use((req, res) => {
    res.status(404).json({
        success: false,
        error: {
            code: "ROUTE_NOT_FOUND",
            message: `Route ${req.method} ${req.path} not found`
        }
    });
});

// Error middleware MUST be last
app.use(errorMiddleware);

export { app };
```

---

## API Response Patterns

Consistent API responses make your API predictable and easier to consume.

**Visual: Consistent Response Structure:**

```
    SUCCESS RESPONSE                    ERROR RESPONSE
    ────────────────                    ──────────────
    
    {                                   {
      "success": true,                    "success": false,
      "data": { ... },                    "error": {
      "message": "Optional",                "code": "NOT_FOUND",
      "meta": {                             "message": "User not found",
        "page": 1,                          "issues": [...]  // validation only
        "total": 100                      }
      }                                   }
    }
```

### Response Helper Functions

```typescript
// src/utils/response.ts

import { Response } from "express";

// Standard success response
export function sendSuccess<T>(
    res: Response,
    data: T,
    statusCode: number = 200,
    message?: string
): void {
    const response: SuccessResponse<T> = {
        success: true,
        data
    };
    
    if (message) {
        response.message = message;
    }
    
    res.status(statusCode).json(response);
}

// Success with pagination
export function sendPaginated<T>(
    res: Response,
    data: T[],
    pagination: PaginationMeta
): void {
    res.status(200).json({
        success: true,
        data,
        meta: {
            page: pagination.page,
            limit: pagination.limit,
            total: pagination.total,
            totalPages: Math.ceil(pagination.total / pagination.limit)
        }
    });
}

// Created response (201)
export function sendCreated<T>(res: Response, data: T, message?: string): void {
    sendSuccess(res, data, 201, message || "Resource created successfully");
}

// No content response (204)
export function sendNoContent(res: Response): void {
    res.status(204).send();
}

// Type definitions
interface SuccessResponse<T> {
    success: true;
    data: T;
    message?: string;
    meta?: Record<string, unknown>;
}

interface PaginationMeta {
    page: number;
    limit: number;
    total: number;
}
```

### Using Response Helpers in Controllers

```typescript
// src/controllers/user.controller.ts

import { Request, Response } from "express";
import { sendSuccess, sendCreated, sendPaginated, sendNoContent } from "../utils/response";
import { IUserService } from "../services/user.service";

export class UserController {
    constructor(private userService: IUserService) {}
    
    // GET /users/:id
    async getUser(req: Request, res: Response): Promise<void> {
        const user = await this.userService.getUser(req.params.id);
        sendSuccess(res, user);
    }
    
    // GET /users?page=1&limit=10
    async getAllUsers(req: Request, res: Response): Promise<void> {
        const page = parseInt(req.query.page as string) || 1;
        const limit = parseInt(req.query.limit as string) || 10;
        
        const { users, total } = await this.userService.getPaginatedUsers(page, limit);
        
        sendPaginated(res, users, { page, limit, total });
    }
    
    // POST /users
    async createUser(req: Request, res: Response): Promise<void> {
        const user = await this.userService.createUser(req.body);
        sendCreated(res, user);
    }
    
    // PUT /users/:id
    async updateUser(req: Request, res: Response): Promise<void> {
        const user = await this.userService.updateUser(req.params.id, req.body);
        sendSuccess(res, user, 200, "User updated successfully");
    }
    
    // DELETE /users/:id
    async deleteUser(req: Request, res: Response): Promise<void> {
        await this.userService.deleteUser(req.params.id);
        sendNoContent(res);
    }
}
```

### Pagination Pattern

```typescript
// src/services/user.service.ts

interface PaginatedResult<T> {
    items: T[];
    total: number;
}

export class UserService {
    async getPaginatedUsers(page: number, limit: number): Promise<{
        users: PublicUser[];
        total: number;
    }> {
        // Validate pagination params
        const safePage = Math.max(1, page);
        const safeLimit = Math.min(100, Math.max(1, limit));  // Cap at 100
        
        const offset = (safePage - 1) * safeLimit;
        
        const { items, total } = await this.userRepository.findPaginated(offset, safeLimit);
        
        return {
            users: items.map(toPublicUser),
            total
        };
    }
}

// Repository method
async findPaginated(offset: number, limit: number): Promise<PaginatedResult<User>> {
    const allUsers = Array.from(this.users.values());
    
    return {
        items: allUsers.slice(offset, offset + limit),
        total: allUsers.length
    };
}
```

---

## Logging Patterns

Enterprise applications need structured, searchable logs.

**Visual: Log Levels:**

```
    LEVEL        WHEN TO USE                           PRODUCTION
    ─────        ───────────                           ──────────
    
    ERROR   →    Something broke, needs attention      Always log
    WARN    →    Something unusual, may cause issues   Always log
    INFO    →    Normal operations (requests, etc.)    Usually log
    DEBUG   →    Detailed debugging info               Rarely log
    TRACE   →    Very detailed (SQL queries, etc.)     Never log
    
    Log Level Hierarchy:
    ERROR > WARN > INFO > DEBUG > TRACE
    
    If level = INFO, you see: ERROR, WARN, INFO
    If level = DEBUG, you see: ERROR, WARN, INFO, DEBUG
```

### Structured Logger Implementation

```typescript
// src/utils/logger.ts

type LogLevel = "error" | "warn" | "info" | "debug";

interface LogEntry {
    timestamp: string;
    level: LogLevel;
    message: string;
    context?: Record<string, unknown>;
    error?: {
        message: string;
        stack?: string;
    };
}

class Logger {
    private level: LogLevel;
    private levels: Record<LogLevel, number> = {
        error: 0,
        warn: 1,
        info: 2,
        debug: 3
    };
    
    constructor(level: LogLevel = "info") {
        this.level = level;
    }
    
    private shouldLog(level: LogLevel): boolean {
        return this.levels[level] <= this.levels[this.level];
    }
    
    private formatLog(entry: LogEntry): string {
        // In production, you'd output JSON for log aggregators
        // For development, we'll pretty-print
        const { timestamp, level, message, context, error } = entry;
        
        let output = `[${timestamp}] ${level.toUpperCase()}: ${message}`;
        
        if (context && Object.keys(context).length > 0) {
            output += `\n  Context: ${JSON.stringify(context)}`;
        }
        
        if (error) {
            output += `\n  Error: ${error.message}`;
            if (error.stack) {
                output += `\n  Stack: ${error.stack}`;
            }
        }
        
        return output;
    }
    
    private log(level: LogLevel, message: string, context?: Record<string, unknown>): void {
        if (!this.shouldLog(level)) {
            return;
        }
        
        const entry: LogEntry = {
            timestamp: new Date().toISOString(),
            level,
            message,
            context
        };
        
        const formatted = this.formatLog(entry);
        
        if (level === "error") {
            console.error(formatted);
        } else if (level === "warn") {
            console.warn(formatted);
        } else {
            console.log(formatted);
        }
    }
    
    error(message: string, context?: Record<string, unknown>): void {
        this.log("error", message, context);
    }
    
    warn(message: string, context?: Record<string, unknown>): void {
        this.log("warn", message, context);
    }
    
    info(message: string, context?: Record<string, unknown>): void {
        this.log("info", message, context);
    }
    
    debug(message: string, context?: Record<string, unknown>): void {
        this.log("debug", message, context);
    }
}

// Singleton instance
export const logger = new Logger(
    (process.env.LOG_LEVEL as LogLevel) || "info"
);

// Usage examples:
// logger.info("User created", { userId: "123", email: "john@example.com" });
// Output: [2024-01-15T10:30:00.000Z] INFO: User created
//   Context: {"userId":"123","email":"john@example.com"}

// logger.error("Database connection failed", { host: "localhost", port: 5432 });
// Output: [2024-01-15T10:30:00.000Z] ERROR: Database connection failed
//   Context: {"host":"localhost","port":5432}
```

### Request Logging Middleware

Log every incoming request for debugging and monitoring:

```typescript
// src/middleware/logging.middleware.ts

import { Request, Response, NextFunction } from "express";
import { logger } from "../utils/logger";

export function requestLoggingMiddleware(
    req: Request,
    res: Response,
    next: NextFunction
): void {
    const startTime = Date.now();
    
    // Generate unique request ID
    const requestId = `req_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
    
    // Attach to request for use in other middleware/handlers
    (req as any).requestId = requestId;
    
    // Log incoming request
    logger.info("Incoming request", {
        requestId,
        method: req.method,
        path: req.path,
        query: req.query,
        ip: req.ip,
        userAgent: req.get("User-Agent")
    });
    
    // Log response when finished
    res.on("finish", () => {
        const duration = Date.now() - startTime;
        
        const logData = {
            requestId,
            method: req.method,
            path: req.path,
            statusCode: res.statusCode,
            duration: `${duration}ms`
        };
        
        if (res.statusCode >= 400) {
            logger.warn("Request completed with error", logData);
        } else {
            logger.info("Request completed", logData);
        }
    });
    
    next();
}
```

### Adding Logging to Services

```typescript
// src/services/user.service.ts

import { logger } from "../utils/logger";

export class UserService {
    async createUser(dto: CreateUserDto): Promise<PublicUser> {
        logger.info("Creating user", { email: dto.email });
        
        // ... validation ...
        
        const existing = await this.userRepository.findByEmail(dto.email);
        if (existing) {
            logger.warn("Duplicate email attempt", { email: dto.email });
            throw new ConflictError(`Email '${dto.email}' is already registered`);
        }
        
        const user = await this.userRepository.create({
            email: dto.email,
            name: dto.name,
            passwordHash: await this.hashPassword(dto.password),
            role: dto.role || "user",
            isActive: true
        });
        
        logger.info("User created successfully", { 
            userId: user.id, 
            email: user.email 
        });
        
        return toPublicUser(user);
    }
}
```

### What to Log and What NOT to Log

| DO Log | DON'T Log |
|--------|-----------|
| User IDs | Passwords |
| Email addresses (for debugging) | Credit card numbers |
| Request paths and methods | Social security numbers |
| Error messages and codes | API keys and secrets |
| Response status codes | Session tokens |
| Operation durations | Personal health info |
| Database query times | Full request bodies with sensitive data |

```typescript
// WRONG - logging sensitive data
logger.info("User login", { 
    email: "john@example.com", 
    password: "secret123"  // NEVER!
});

// RIGHT - log only what's needed
logger.info("User login attempt", { 
    email: "john@example.com",
    success: true
});

// WRONG - logging tokens
logger.debug("Auth check", { 
    token: "eyJhbGciOiJIUzI1NiIs..."  // NEVER!
});

// RIGHT - log without sensitive data
logger.debug("Auth check", { 
    userId: "123",
    tokenValid: true,
    expiresIn: "2h"
});
```

---

## Complete Express App Setup

Putting it all together:

```typescript
// src/app.ts

import express from "express";
import { requestLoggingMiddleware } from "./middleware/logging.middleware";
import { errorMiddleware } from "./middleware/error.middleware";
import { userRoutes } from "./routes/user.routes";
import { productRoutes } from "./routes/product.routes";
import { logger } from "./utils/logger";

export function createApp(): express.Application {
    const app = express();
    
    // 1. Body parsing (must be first)
    app.use(express.json({ limit: "10mb" }));
    app.use(express.urlencoded({ extended: true }));
    
    // 2. Request logging
    app.use(requestLoggingMiddleware);
    
    // 3. Health check endpoint (for load balancers)
    app.get("/health", (req, res) => {
        res.status(200).json({ status: "ok", timestamp: new Date().toISOString() });
    });
    
    // 4. API routes
    app.use("/api/v1/users", userRoutes);
    app.use("/api/v1/products", productRoutes);
    
    // 5. 404 handler (after all routes)
    app.use((req, res) => {
        res.status(404).json({
            success: false,
            error: {
                code: "ROUTE_NOT_FOUND",
                message: `Cannot ${req.method} ${req.path}`
            }
        });
    });
    
    // 6. Error handler (must be last)
    app.use(errorMiddleware);
    
    return app;
}

// src/server.ts

import { createApp } from "./app";
import { logger } from "./utils/logger";

const PORT = process.env.PORT || 3000;

const app = createApp();

app.listen(PORT, () => {
    logger.info("Server started", { port: PORT, environment: process.env.NODE_ENV });
});

// Output when starting:
// [2024-01-15T10:30:00.000Z] INFO: Server started
//   Context: {"port":3000,"environment":"development"}
```

---

## Cheat Sheet: Error Handling and Responses

### Error Classes Quick Reference

| Error Class | Status | When to Use |
|------------|--------|-------------|
| `BadRequestError` | 400 | Invalid request format |
| `ValidationError` | 400 | Field validation failed |
| `UnauthorizedError` | 401 | Not logged in |
| `ForbiddenError` | 403 | Logged in but not allowed |
| `NotFoundError` | 404 | Resource doesn't exist |
| `ConflictError` | 409 | Duplicate resource |
| `InternalError` | 500 | Unexpected error |

### Response Format

```typescript
// Success
{ success: true, data: {...}, message?: "..." }

// Success with pagination
{ success: true, data: [...], meta: { page, limit, total, totalPages } }

// Error
{ success: false, error: { code: "...", message: "...", issues?: [...] } }
```

### Middleware Order (Important!)

```
1. Body parsers (express.json)
2. Request logging
3. Authentication (coming in batch 3)
4. Routes
5. 404 handler
6. Error handler (MUST be last)
```

---

## Configuration Management

Enterprise applications run in multiple environments (development, staging, production). Configuration management ensures your app behaves correctly in each environment without code changes.

**Visual: Why Configuration Matters:**

```
    SAME CODE, DIFFERENT CONFIGS
    ────────────────────────────
    
    ┌─────────────────────────────────────────────────────────────────────────┐
    │                        Your Application Code                            │
    │                     (doesn't change between envs)                       │
    └─────────────────────────────────────────────────────────────────────────┘
                    │                   │                   │
                    ▼                   ▼                   ▼
    ┌───────────────────┐ ┌───────────────────┐ ┌───────────────────┐
    │   DEVELOPMENT     │ │     STAGING       │ │    PRODUCTION     │
    ├───────────────────┤ ├───────────────────┤ ├───────────────────┤
    │ DB: localhost     │ │ DB: staging.db    │ │ DB: prod.db       │
    │ Port: 3000        │ │ Port: 3000        │ │ Port: 80          │
    │ Debug: ON         │ │ Debug: ON         │ │ Debug: OFF        │
    │ Log Level: debug  │ │ Log Level: info   │ │ Log Level: warn   │
    │ API Key: test_xxx │ │ API Key: stg_xxx  │ │ API Key: prod_xxx │
    └───────────────────┘ └───────────────────┘ └───────────────────┘
```

### The 12-Factor App Principle

The industry standard is to store configuration in **environment variables**, not in code:

| Rule | Reason |
|------|--------|
| Never commit secrets to git | Secrets in git history = security breach |
| Use environment variables | Same code works everywhere |
| Validate config at startup | Fail fast if config is missing |
| Use defaults for development | Easy local setup |
| Never log secrets | Logs can be compromised |

### Environment Variables Basics

Environment variables are key-value pairs set outside your application:

```bash
# Setting environment variables (Linux/Mac)
export DATABASE_URL="postgresql://localhost:5432/mydb"
export API_KEY="secret123"
export PORT=3000

# Setting environment variables (Windows PowerShell)
$env:DATABASE_URL="postgresql://localhost:5432/mydb"
$env:API_KEY="secret123"
$env:PORT=3000

# Reading in Node.js
console.log(process.env.DATABASE_URL);
// Output: postgresql://localhost:5432/mydb
```

### The .env File Pattern

For local development, use a `.env` file instead of setting variables manually:

```bash
# .env (in project root - NEVER commit this file!)

# Server
NODE_ENV=development
PORT=3000
HOST=localhost

# Database
DATABASE_URL=postgresql://localhost:5432/mydb
DATABASE_POOL_SIZE=10

# Authentication
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRES_IN=24h

# External APIs
STRIPE_API_KEY=sk_test_xxxxxxxxxxxxx
SENDGRID_API_KEY=SG.xxxxxxxxxxxxx

# Feature Flags
ENABLE_NEW_CHECKOUT=false
ENABLE_ANALYTICS=true
```

**Critical:** Add `.env` to `.gitignore`:

```gitignore
# .gitignore

# Environment files
.env
.env.local
.env.*.local

# Keep example file
!.env.example
```

**Create a template for other developers:**

```bash
# .env.example (commit this file - no real secrets!)

# Server
NODE_ENV=development
PORT=3000
HOST=localhost

# Database
DATABASE_URL=postgresql://localhost:5432/mydb
DATABASE_POOL_SIZE=10

# Authentication
JWT_SECRET=change-me-in-production
JWT_EXPIRES_IN=24h

# External APIs
STRIPE_API_KEY=sk_test_your_key_here
SENDGRID_API_KEY=your_key_here

# Feature Flags
ENABLE_NEW_CHECKOUT=false
ENABLE_ANALYTICS=true
```

### Loading .env Files

Use the `dotenv` package to load `.env` files:

```bash
npm install dotenv
```

```typescript
// src/server.ts - Load .env FIRST, before anything else

import dotenv from "dotenv";

// Load environment variables from .env file
// This must happen before importing any other modules!
dotenv.config();

// Now import everything else
import { createApp } from "./app";
import { config } from "./config";
import { logger } from "./utils/logger";

const app = createApp();

app.listen(config.port, () => {
    logger.info("Server started", { 
        port: config.port, 
        environment: config.nodeEnv 
    });
});
```

---

## Type-Safe Configuration

Raw `process.env` values are always strings and might be undefined. Create a type-safe configuration module:

**Visual: Configuration Flow:**

```
    .env file                    Environment
    ─────────                    ───────────
         │                            │
         └──────────┬─────────────────┘
                    │
                    ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │  CONFIG MODULE                                                          │
    │  ─────────────                                                          │
    │                                                                         │
    │  1. Read from process.env                                               │
    │  2. Validate required values exist                                      │
    │  3. Parse types (string → number, string → boolean)                     │
    │  4. Apply defaults for optional values                                  │
    │  5. Freeze object (prevent accidental changes)                          │
    │  6. Export typed config object                                          │
    │                                                                         │
    └─────────────────────────────────────────────────────────────────────────┘
                    │
                    ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │  TYPED CONFIG OBJECT                                                    │
    │                                                                         │
    │  config.port          → number (not string!)                            │
    │  config.databaseUrl   → string (validated to exist)                     │
    │  config.isProduction  → boolean (not string!)                           │
    │                                                                         │
    └─────────────────────────────────────────────────────────────────────────┘
```

### Configuration Module Implementation

```typescript
// src/config/index.ts

interface Config {
    // Server
    nodeEnv: "development" | "staging" | "production";
    port: number;
    host: string;
    
    // Database
    databaseUrl: string;
    databasePoolSize: number;
    
    // Authentication
    jwtSecret: string;
    jwtExpiresIn: string;
    
    // External Services
    stripeApiKey: string;
    sendgridApiKey: string;
    
    // Feature Flags
    enableNewCheckout: boolean;
    enableAnalytics: boolean;
    
    // Computed
    isProduction: boolean;
    isDevelopment: boolean;
}

// Helper functions for parsing
function requireEnv(key: string): string {
    const value = process.env[key];
    if (value === undefined || value === "") {
        throw new Error(`Missing required environment variable: ${key}`);
    }
    return value;
}

function optionalEnv(key: string, defaultValue: string): string {
    return process.env[key] || defaultValue;
}

function parseNumber(key: string, defaultValue: number): number {
    const value = process.env[key];
    if (value === undefined) {
        return defaultValue;
    }
    const parsed = parseInt(value, 10);
    if (isNaN(parsed)) {
        throw new Error(`Environment variable ${key} must be a number, got: ${value}`);
    }
    return parsed;
}

function parseBoolean(key: string, defaultValue: boolean): boolean {
    const value = process.env[key];
    if (value === undefined) {
        return defaultValue;
    }
    if (value === "true" || value === "1" || value === "yes") {
        return true;
    }
    if (value === "false" || value === "0" || value === "no") {
        return false;
    }
    throw new Error(`Environment variable ${key} must be boolean, got: ${value}`);
}

function parseNodeEnv(): "development" | "staging" | "production" {
    const value = process.env.NODE_ENV || "development";
    if (value !== "development" && value !== "staging" && value !== "production") {
        throw new Error(`NODE_ENV must be development, staging, or production, got: ${value}`);
    }
    return value;
}

// Build the config object
function loadConfig(): Config {
    const nodeEnv = parseNodeEnv();
    
    const config: Config = {
        // Server
        nodeEnv,
        port: parseNumber("PORT", 3000),
        host: optionalEnv("HOST", "localhost"),
        
        // Database
        databaseUrl: requireEnv("DATABASE_URL"),
        databasePoolSize: parseNumber("DATABASE_POOL_SIZE", 10),
        
        // Authentication
        jwtSecret: requireEnv("JWT_SECRET"),
        jwtExpiresIn: optionalEnv("JWT_EXPIRES_IN", "24h"),
        
        // External Services
        stripeApiKey: requireEnv("STRIPE_API_KEY"),
        sendgridApiKey: optionalEnv("SENDGRID_API_KEY", ""),
        
        // Feature Flags
        enableNewCheckout: parseBoolean("ENABLE_NEW_CHECKOUT", false),
        enableAnalytics: parseBoolean("ENABLE_ANALYTICS", true),
        
        // Computed
        isProduction: nodeEnv === "production",
        isDevelopment: nodeEnv === "development"
    };
    
    return Object.freeze(config);  // Prevent accidental modification
}

// Export singleton
export const config = loadConfig();

// Usage:
// import { config } from "./config";
// console.log(config.port);        // 3000 (number, not string!)
// console.log(config.isProduction); // false (boolean)
```

### Validating Config at Startup

If required configuration is missing, fail immediately:

```typescript
// src/config/validate.ts

import { config } from "./index";
import { logger } from "../utils/logger";

export function validateConfig(): void {
    const errors: string[] = [];
    
    // Check JWT secret strength in production
    if (config.isProduction) {
        if (config.jwtSecret.length < 32) {
            errors.push("JWT_SECRET must be at least 32 characters in production");
        }
        
        if (config.jwtSecret === "change-me-in-production") {
            errors.push("JWT_SECRET has not been changed from default");
        }
    }
    
    // Validate database URL format
    if (!config.databaseUrl.startsWith("postgresql://") && 
        !config.databaseUrl.startsWith("mysql://")) {
        errors.push("DATABASE_URL must be a valid connection string");
    }
    
    // Validate pool size
    if (config.databasePoolSize < 1 || config.databasePoolSize > 100) {
        errors.push("DATABASE_POOL_SIZE must be between 1 and 100");
    }
    
    // Log warnings for development defaults in production
    if (config.isProduction) {
        if (!config.sendgridApiKey) {
            logger.warn("SENDGRID_API_KEY not set - emails will not be sent");
        }
    }
    
    // Fail if there are errors
    if (errors.length > 0) {
        logger.error("Configuration validation failed", { errors });
        throw new Error(`Invalid configuration:\n${errors.join("\n")}`);
    }
    
    logger.info("Configuration validated", {
        environment: config.nodeEnv,
        features: {
            newCheckout: config.enableNewCheckout,
            analytics: config.enableAnalytics
        }
    });
}
```

```typescript
// src/server.ts - Updated startup

import dotenv from "dotenv";
dotenv.config();

import { createApp } from "./app";
import { config } from "./config";
import { validateConfig } from "./config/validate";
import { logger } from "./utils/logger";

// Validate configuration before starting
validateConfig();

const app = createApp();

app.listen(config.port, () => {
    logger.info("Server started", { 
        port: config.port, 
        environment: config.nodeEnv 
    });
});
```

---

## Environment-Specific Configuration

Sometimes you need different behavior per environment:

```typescript
// src/config/database.config.ts

import { config } from "./index";

interface DatabaseConfig {
    url: string;
    poolSize: number;
    ssl: boolean;
    logging: boolean;
}

export function getDatabaseConfig(): DatabaseConfig {
    const base = {
        url: config.databaseUrl,
        poolSize: config.databasePoolSize
    };
    
    if (config.isProduction) {
        return {
            ...base,
            ssl: true,         // Always use SSL in production
            logging: false     // Don't log queries in production
        };
    }
    
    if (config.nodeEnv === "staging") {
        return {
            ...base,
            ssl: true,
            logging: true      // Log queries for debugging
        };
    }
    
    // Development
    return {
        ...base,
        ssl: false,        // No SSL locally
        logging: true      // Log all queries
    };
}
```

### Feature Flags Pattern

Use configuration to enable/disable features:

```typescript
// src/config/features.ts

import { config } from "./index";

interface FeatureFlags {
    newCheckout: boolean;
    analytics: boolean;
    betaFeatures: boolean;
    maintenanceMode: boolean;
}

export const features: FeatureFlags = {
    newCheckout: config.enableNewCheckout,
    analytics: config.enableAnalytics,
    betaFeatures: !config.isProduction,  // Only in non-prod
    maintenanceMode: false
};

// Usage in service
export class CheckoutService {
    processCheckout(cart: Cart): void {
        if (features.maintenanceMode) {
            throw new ServiceUnavailableError("Checkout is temporarily unavailable");
        }
        
        if (features.newCheckout) {
            this.processNewCheckout(cart);
        } else {
            this.processLegacyCheckout(cart);
        }
        
        if (features.analytics) {
            this.trackCheckout(cart);
        }
    }
}
```

---

## Secrets Management

**Never hardcode secrets. Never commit secrets to git.**

### Secrets Hierarchy (Least to Most Secure)

```
    SECURITY LEVEL              METHOD                      USE CASE
    ──────────────              ──────                      ────────
    
    LOW                         .env files                  Local development only
         │
         ▼
    MEDIUM                      Environment variables       Simple deployments
         │                      set in hosting platform
         ▼
    HIGH                        Secret managers             Enterprise production
                                (AWS Secrets Manager,
                                 Azure Key Vault,
                                 HashiCorp Vault)
```

### Secret Manager Pattern

Abstract secrets retrieval so you can swap implementations:

```typescript
// src/config/secrets.ts

// Interface for secret providers
interface SecretProvider {
    getSecret(key: string): Promise<string>;
}

// Simple implementation for development (uses env vars)
class EnvSecretProvider implements SecretProvider {
    async getSecret(key: string): Promise<string> {
        const value = process.env[key];
        if (!value) {
            throw new Error(`Secret not found: ${key}`);
        }
        return value;
    }
}

// AWS Secrets Manager implementation (for production)
class AWSSecretProvider implements SecretProvider {
    // In real implementation, use AWS SDK
    async getSecret(key: string): Promise<string> {
        // const client = new SecretsManagerClient({ region: "us-east-1" });
        // const response = await client.send(new GetSecretValueCommand({ SecretId: key }));
        // return response.SecretString;
        throw new Error("AWS Secrets Manager not configured");
    }
}

// Factory to get the right provider
function createSecretProvider(): SecretProvider {
    const provider = process.env.SECRET_PROVIDER || "env";
    
    switch (provider) {
        case "aws":
            return new AWSSecretProvider();
        case "env":
        default:
            return new EnvSecretProvider();
    }
}

export const secrets = createSecretProvider();

// Usage:
// const apiKey = await secrets.getSecret("STRIPE_API_KEY");
```

### Rotating Secrets

Enterprise applications need to support secret rotation without restarts:

```typescript
// src/config/rotating-secret.ts

import { secrets } from "./secrets";

class RotatingSecret {
    private value: string | null = null;
    private lastFetch: number = 0;
    private ttlMs: number;
    
    constructor(
        private key: string,
        ttlSeconds: number = 300  // Refresh every 5 minutes
    ) {
        this.ttlMs = ttlSeconds * 1000;
    }
    
    async getValue(): Promise<string> {
        const now = Date.now();
        
        // Return cached value if still valid
        if (this.value && (now - this.lastFetch) < this.ttlMs) {
            return this.value;
        }
        
        // Fetch fresh value
        this.value = await secrets.getSecret(this.key);
        this.lastFetch = now;
        
        return this.value;
    }
    
    // Force refresh (call this when you get an auth error)
    async refresh(): Promise<string> {
        this.value = null;
        return this.getValue();
    }
}

// Usage:
export const stripeApiKey = new RotatingSecret("STRIPE_API_KEY", 300);

// In your service:
// const key = await stripeApiKey.getValue();
```

---

## Configuration for Different Deployment Methods

### Docker

```dockerfile
# Dockerfile

FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY dist ./dist

# Don't set secrets here! Pass at runtime
ENV NODE_ENV=production

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

```yaml
# docker-compose.yml

version: "3.8"
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - PORT=3000
      - DATABASE_URL=postgresql://db:5432/mydb
    env_file:
      - .env.production  # Load secrets from file
    depends_on:
      - db
  
  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_PASSWORD=secret
```

### Kubernetes

```yaml
# k8s/configmap.yaml - Non-secret configuration

apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  NODE_ENV: "production"
  PORT: "3000"
  DATABASE_POOL_SIZE: "20"
  ENABLE_ANALYTICS: "true"
```

```yaml
# k8s/secret.yaml - Secrets (base64 encoded)

apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  DATABASE_URL: cG9zdGdyZXNxbDovLy4uLg==  # base64 encoded
  JWT_SECRET: c3VwZXItc2VjcmV0LWtleQ==
```

```yaml
# k8s/deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  template:
    spec:
      containers:
        - name: api
          image: myapp:latest
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: app-secrets
```

---

## Cheat Sheet: Configuration

### Environment Variable Naming

| Convention | Example | Notes |
|------------|---------|-------|
| SCREAMING_SNAKE_CASE | `DATABASE_URL` | Standard for env vars |
| Prefix by category | `DB_HOST`, `DB_PORT` | Groups related vars |
| Boolean as flags | `ENABLE_FEATURE` | Clear intent |

### Config Module Pattern

```typescript
// 1. Parse and validate env vars
function requireEnv(key: string): string { ... }
function parseNumber(key: string, default: number): number { ... }
function parseBoolean(key: string, default: boolean): boolean { ... }

// 2. Build typed config object
const config = Object.freeze({
    port: parseNumber("PORT", 3000),
    dbUrl: requireEnv("DATABASE_URL"),
    isProduction: process.env.NODE_ENV === "production"
});

// 3. Export singleton
export { config };
```

### Security Checklist

```
[ ] .env is in .gitignore
[ ] .env.example exists (no real secrets)
[ ] Secrets validated at startup
[ ] Different secrets per environment
[ ] Secrets not logged
[ ] Production uses secret manager (not .env)
```

### Common Environment Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `NODE_ENV` | Environment name | `development`, `production` |
| `PORT` | Server port | `3000` |
| `DATABASE_URL` | Database connection | `postgresql://...` |
| `JWT_SECRET` | Token signing key | Random 32+ chars |
| `LOG_LEVEL` | Logging verbosity | `debug`, `info`, `warn` |
| `API_KEY_*` | External API keys | Varies by service |

---

## Dependency Injection (DI)

Dependency Injection is a technique where objects receive their dependencies from the outside, rather than creating them internally. This is one of the most important patterns in enterprise development.

**Visual: The Problem DI Solves:**

```
    WITHOUT DEPENDENCY INJECTION           WITH DEPENDENCY INJECTION
    ────────────────────────────           ─────────────────────────
    
    class UserService {                    class UserService {
        private repo = new UserRepo();         constructor(
        private email = new EmailService();        private repo: IUserRepo,
        private logger = new Logger();             private email: IEmailService,
    }                                              private logger: ILogger
                                               ) {}
    Problems:                              }
    - UserService creates its own deps    
    - Hard to test (can't mock)            Benefits:
    - Hard to change implementations       - Dependencies passed in
    - Tightly coupled                      - Easy to test (pass mocks)
                                           - Easy to swap implementations
                                           - Loosely coupled
```

### What Is a Dependency?

A **dependency** is any object that another object needs to do its work:

```typescript
// UserService DEPENDS ON:
// - UserRepository (to access database)
// - EmailService (to send emails)
// - Logger (to log events)

class UserService {
    // These are dependencies
    constructor(
        private userRepository: IUserRepository,
        private emailService: IEmailService,
        private logger: ILogger
    ) {}
    
    async createUser(email: string, name: string): Promise<User> {
        this.logger.info("Creating user", { email });
        
        const user = await this.userRepository.create({ email, name });
        
        await this.emailService.sendWelcomeEmail(user.email, user.name);
        
        return user;
    }
}
```

### The Three Types of Dependency Injection

**Visual: DI Methods:**

```
    1. CONSTRUCTOR INJECTION (Preferred)
    ────────────────────────────────────
    
    class Service {
        constructor(private dep: IDependency) {}
    }
    
    - Dependencies are clear
    - Object is ready to use after construction
    - Can't forget to set dependencies
    
    
    2. PROPERTY INJECTION
    ─────────────────────
    
    class Service {
        dep!: IDependency;  // Set after construction
    }
    
    service.dep = new Dependency();
    
    - Useful for optional dependencies
    - Risk of forgetting to set
    
    
    3. METHOD INJECTION
    ───────────────────
    
    class Service {
        doWork(dep: IDependency): void {
            dep.help();
        }
    }
    
    - Good when dependency varies per call
    - Not for persistent dependencies
```

### Constructor Injection (The Standard)

Always prefer constructor injection:

```typescript
// src/services/user.service.ts

// 1. Define interfaces for dependencies
interface IUserRepository {
    findById(id: string): Promise<User | null>;
    create(data: CreateUserData): Promise<User>;
    update(id: string, data: Partial<User>): Promise<User>;
}

interface IEmailService {
    sendWelcomeEmail(email: string, name: string): Promise<void>;
    sendPasswordReset(email: string, token: string): Promise<void>;
}

interface ILogger {
    info(message: string, context?: object): void;
    error(message: string, context?: object): void;
}

// 2. Accept interfaces in constructor
class UserService {
    constructor(
        private userRepository: IUserRepository,
        private emailService: IEmailService,
        private logger: ILogger
    ) {}
    
    async createUser(email: string, name: string): Promise<User> {
        this.logger.info("Creating user", { email });
        
        // Validate
        const existing = await this.userRepository.findByEmail(email);
        if (existing) {
            throw new ConflictError("Email already registered");
        }
        
        // Create
        const user = await this.userRepository.create({ email, name });
        
        // Send welcome email
        await this.emailService.sendWelcomeEmail(email, name);
        
        this.logger.info("User created", { userId: user.id });
        
        return user;
    }
}

// 3. Create and inject dependencies
const userRepository = new UserRepository(database);
const emailService = new EmailService(smtpConfig);
const logger = new Logger("UserService");

const userService = new UserService(userRepository, emailService, logger);
```

---

## Inversion of Control (IoC)

Inversion of Control means that instead of your code controlling its dependencies, something else controls them and provides them to you.

**Visual: Control Flow:**

```
    NORMAL CONTROL                         INVERTED CONTROL
    ──────────────                         ────────────────
    
    UserService                            Container/Factory
         │                                       │
         ├── creates UserRepository              ├── creates UserRepository
         ├── creates EmailService                ├── creates EmailService
         └── creates Logger                      ├── creates Logger
                                                 │
         UserService controls                    └── creates UserService
         everything                                  (with all deps injected)
                                            
                                                 Container controls
                                                 creation order
```

### Simple IoC Container

You don't need a framework for DI. Here's a simple container:

```typescript
// src/container/container.ts

type Constructor<T> = new (...args: any[]) => T;
type Factory<T> = () => T;

class Container {
    private instances = new Map<string, any>();
    private factories = new Map<string, Factory<any>>();
    
    // Register a singleton (one instance shared)
    registerSingleton<T>(token: string, factory: Factory<T>): void {
        this.factories.set(token, factory);
    }
    
    // Register a factory (new instance each time)
    registerFactory<T>(token: string, factory: Factory<T>): void {
        this.factories.set(token, () => factory());
    }
    
    // Get or create instance
    resolve<T>(token: string): T {
        // Return existing singleton if available
        if (this.instances.has(token)) {
            return this.instances.get(token);
        }
        
        // Create new instance
        const factory = this.factories.get(token);
        if (!factory) {
            throw new Error(`No registration for: ${token}`);
        }
        
        const instance = factory();
        this.instances.set(token, instance);
        
        return instance;
    }
    
    // Clear all instances (useful for testing)
    clear(): void {
        this.instances.clear();
    }
}

export const container = new Container();
```

### Using the Container

```typescript
// src/container/setup.ts

import { container } from "./container";
import { config } from "../config";
import { Logger } from "../utils/logger";
import { UserRepository } from "../repositories/user.repository";
import { EmailService } from "../services/email.service";
import { UserService } from "../services/user.service";
import { UserController } from "../controllers/user.controller";

export function setupContainer(): void {
    // Register logger (singleton)
    container.registerSingleton("Logger", () => {
        return new Logger(config.logLevel);
    });
    
    // Register repositories
    container.registerSingleton("UserRepository", () => {
        return new UserRepository(config.databaseUrl);
    });
    
    // Register services (with dependencies)
    container.registerSingleton("EmailService", () => {
        const logger = container.resolve<Logger>("Logger");
        return new EmailService(config.smtpUrl, logger);
    });
    
    container.registerSingleton("UserService", () => {
        const userRepository = container.resolve<UserRepository>("UserRepository");
        const emailService = container.resolve<EmailService>("EmailService");
        const logger = container.resolve<Logger>("Logger");
        
        return new UserService(userRepository, emailService, logger);
    });
    
    // Register controllers
    container.registerSingleton("UserController", () => {
        const userService = container.resolve<UserService>("UserService");
        return new UserController(userService);
    });
}

// Usage in app startup
import { setupContainer } from "./container/setup";
import { container } from "./container/container";

setupContainer();

const userController = container.resolve<UserController>("UserController");
```

---

## Composition Root

The **Composition Root** is the single place in your application where all dependencies are wired together. This is typically in your main entry point.

**Visual: Composition Root:**

```
    ┌─────────────────────────────────────────────────────────────────────────┐
    │  COMPOSITION ROOT (server.ts or app.ts)                                 │
    │  ─────────────────────────────────────                                  │
    │                                                                         │
    │  This is the ONLY place that knows about concrete implementations       │
    │                                                                         │
    │  1. Create repositories                                                 │
    │  2. Create services (inject repositories)                               │
    │  3. Create controllers (inject services)                                │
    │  4. Wire up routes with controllers                                     │
    │                                                                         │
    └─────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │  REST OF APPLICATION                                                    │
    │  ───────────────────                                                    │
    │                                                                         │
    │  Only knows about INTERFACES, not concrete classes                      │
    │  Receives dependencies through constructors                             │
    │                                                                         │
    └─────────────────────────────────────────────────────────────────────────┘
```

### Manual Composition Root (No Framework)

```typescript
// src/composition-root.ts

import { config } from "./config";
import { Logger } from "./utils/logger";
import { Database } from "./database";

// Repositories
import { UserRepository } from "./repositories/user.repository";
import { ProductRepository } from "./repositories/product.repository";
import { OrderRepository } from "./repositories/order.repository";

// Services
import { UserService } from "./services/user.service";
import { ProductService } from "./services/product.service";
import { OrderService } from "./services/order.service";
import { EmailService } from "./services/email.service";

// Controllers
import { UserController } from "./controllers/user.controller";
import { ProductController } from "./controllers/product.controller";
import { OrderController } from "./controllers/order.controller";

export interface AppDependencies {
    userController: UserController;
    productController: ProductController;
    orderController: OrderController;
}

export async function createDependencies(): Promise<AppDependencies> {
    // Infrastructure
    const logger = new Logger(config.logLevel);
    const database = new Database(config.databaseUrl);
    await database.connect();
    
    logger.info("Database connected");
    
    // Repositories (data layer)
    const userRepository = new UserRepository(database);
    const productRepository = new ProductRepository(database);
    const orderRepository = new OrderRepository(database);
    
    // External services
    const emailService = new EmailService(config.smtpConfig, logger);
    
    // Business services
    const userService = new UserService(userRepository, emailService, logger);
    const productService = new ProductService(productRepository, logger);
    const orderService = new OrderService(
        orderRepository, 
        userRepository, 
        productRepository, 
        emailService, 
        logger
    );
    
    // Controllers (HTTP layer)
    const userController = new UserController(userService);
    const productController = new ProductController(productService);
    const orderController = new OrderController(orderService);
    
    logger.info("All dependencies initialized");
    
    return {
        userController,
        productController,
        orderController
    };
}
```

```typescript
// src/server.ts

import dotenv from "dotenv";
dotenv.config();

import express from "express";
import { createDependencies } from "./composition-root";
import { createRoutes } from "./routes";
import { errorMiddleware } from "./middleware/error.middleware";
import { logger } from "./utils/logger";
import { config } from "./config";

async function main() {
    // Create all dependencies
    const deps = await createDependencies();
    
    // Create Express app
    const app = express();
    app.use(express.json());
    
    // Wire up routes with controllers
    app.use("/api/users", createRoutes.users(deps.userController));
    app.use("/api/products", createRoutes.products(deps.productController));
    app.use("/api/orders", createRoutes.orders(deps.orderController));
    
    // Error handling
    app.use(errorMiddleware);
    
    // Start server
    app.listen(config.port, () => {
        logger.info("Server started", { port: config.port });
    });
}

main().catch(error => {
    logger.error("Failed to start server", { error: error.message });
    process.exit(1);
});
```

---

## Testing with Dependency Injection

The biggest benefit of DI is testability. You can inject mock implementations:

### Creating Mock Implementations

```typescript
// tests/mocks/user.repository.mock.ts

import { IUserRepository } from "../../src/repositories/user.repository";
import { User } from "../../src/models/user.model";

export class MockUserRepository implements IUserRepository {
    private users: Map<string, User> = new Map();
    
    // Track method calls for assertions
    public calls = {
        findById: [] as string[],
        create: [] as any[],
        update: [] as any[],
        delete: [] as string[]
    };
    
    // Preset data for testing
    public setUsers(users: User[]): void {
        this.users.clear();
        users.forEach(u => this.users.set(u.id, u));
    }
    
    async findById(id: string): Promise<User | null> {
        this.calls.findById.push(id);
        return this.users.get(id) || null;
    }
    
    async findByEmail(email: string): Promise<User | null> {
        for (const user of this.users.values()) {
            if (user.email === email) {
                return user;
            }
        }
        return null;
    }
    
    async create(data: Partial<User>): Promise<User> {
        this.calls.create.push(data);
        const user: User = {
            id: `test-${Date.now()}`,
            email: data.email!,
            name: data.name!,
            passwordHash: data.passwordHash || "",
            role: data.role || "user",
            isActive: true,
            createdAt: new Date(),
            updatedAt: new Date()
        };
        this.users.set(user.id, user);
        return user;
    }
    
    async update(id: string, data: Partial<User>): Promise<User | null> {
        this.calls.update.push({ id, data });
        const user = this.users.get(id);
        if (!user) return null;
        
        const updated = { ...user, ...data, updatedAt: new Date() };
        this.users.set(id, updated);
        return updated;
    }
    
    async delete(id: string): Promise<boolean> {
        this.calls.delete.push(id);
        return this.users.delete(id);
    }
    
    // Reset for next test
    reset(): void {
        this.users.clear();
        this.calls = { findById: [], create: [], update: [], delete: [] };
    }
}
```

```typescript
// tests/mocks/email.service.mock.ts

import { IEmailService } from "../../src/services/email.service";

export class MockEmailService implements IEmailService {
    public sentEmails: Array<{ to: string; subject: string; body: string }> = [];
    public shouldFail = false;
    
    async sendWelcomeEmail(email: string, name: string): Promise<void> {
        if (this.shouldFail) {
            throw new Error("Email service unavailable");
        }
        
        this.sentEmails.push({
            to: email,
            subject: "Welcome!",
            body: `Welcome ${name}!`
        });
    }
    
    async sendPasswordReset(email: string, token: string): Promise<void> {
        if (this.shouldFail) {
            throw new Error("Email service unavailable");
        }
        
        this.sentEmails.push({
            to: email,
            subject: "Password Reset",
            body: `Token: ${token}`
        });
    }
    
    reset(): void {
        this.sentEmails = [];
        this.shouldFail = false;
    }
}
```

```typescript
// tests/mocks/logger.mock.ts

import { ILogger } from "../../src/utils/logger";

export class MockLogger implements ILogger {
    public logs: Array<{ level: string; message: string; context?: object }> = [];
    
    info(message: string, context?: object): void {
        this.logs.push({ level: "info", message, context });
    }
    
    error(message: string, context?: object): void {
        this.logs.push({ level: "error", message, context });
    }
    
    warn(message: string, context?: object): void {
        this.logs.push({ level: "warn", message, context });
    }
    
    debug(message: string, context?: object): void {
        this.logs.push({ level: "debug", message, context });
    }
    
    reset(): void {
        this.logs = [];
    }
}
```

### Unit Testing Services with Mocks

```typescript
// tests/services/user.service.test.ts

import { describe, it, expect, beforeEach } from "vitest";  // or jest
import { UserService } from "../../src/services/user.service";
import { MockUserRepository } from "../mocks/user.repository.mock";
import { MockEmailService } from "../mocks/email.service.mock";
import { MockLogger } from "../mocks/logger.mock";
import { ConflictError } from "../../src/errors/conflict.error";
import { NotFoundError } from "../../src/errors/not-found.error";

describe("UserService", () => {
    let userService: UserService;
    let mockUserRepo: MockUserRepository;
    let mockEmailService: MockEmailService;
    let mockLogger: MockLogger;
    
    beforeEach(() => {
        // Create fresh mocks for each test
        mockUserRepo = new MockUserRepository();
        mockEmailService = new MockEmailService();
        mockLogger = new MockLogger();
        
        // Inject mocks into service
        userService = new UserService(
            mockUserRepo,
            mockEmailService,
            mockLogger
        );
    });
    
    describe("createUser", () => {
        it("should create a user and send welcome email", async () => {
            // Act
            const user = await userService.createUser({
                email: "test@example.com",
                name: "Test User",
                password: "password123"
            });
            
            // Assert - user created
            expect(user.email).toBe("test@example.com");
            expect(user.name).toBe("Test User");
            
            // Assert - repository was called
            expect(mockUserRepo.calls.create).toHaveLength(1);
            
            // Assert - welcome email was sent
            expect(mockEmailService.sentEmails).toHaveLength(1);
            expect(mockEmailService.sentEmails[0].to).toBe("test@example.com");
            
            // Assert - events were logged
            expect(mockLogger.logs.some(l => l.message.includes("Creating user"))).toBe(true);
        });
        
        it("should throw ConflictError if email already exists", async () => {
            // Arrange - add existing user
            mockUserRepo.setUsers([{
                id: "1",
                email: "existing@example.com",
                name: "Existing",
                passwordHash: "hash",
                role: "user",
                isActive: true,
                createdAt: new Date(),
                updatedAt: new Date()
            }]);
            
            // Act & Assert
            await expect(
                userService.createUser({
                    email: "existing@example.com",
                    name: "New User",
                    password: "password123"
                })
            ).rejects.toThrow(ConflictError);
            
            // Assert - no email sent
            expect(mockEmailService.sentEmails).toHaveLength(0);
        });
        
        it("should handle email service failure gracefully", async () => {
            // Arrange
            mockEmailService.shouldFail = true;
            
            // Act & Assert - should throw or handle based on your design
            await expect(
                userService.createUser({
                    email: "test@example.com",
                    name: "Test",
                    password: "password123"
                })
            ).rejects.toThrow("Email service unavailable");
        });
    });
    
    describe("getUser", () => {
        it("should return user by id", async () => {
            // Arrange
            mockUserRepo.setUsers([{
                id: "123",
                email: "test@example.com",
                name: "Test User",
                passwordHash: "hash",
                role: "user",
                isActive: true,
                createdAt: new Date(),
                updatedAt: new Date()
            }]);
            
            // Act
            const user = await userService.getUser("123");
            
            // Assert
            expect(user.id).toBe("123");
            expect(user.email).toBe("test@example.com");
        });
        
        it("should throw NotFoundError if user doesn't exist", async () => {
            // Act & Assert
            await expect(
                userService.getUser("nonexistent")
            ).rejects.toThrow(NotFoundError);
        });
    });
});
```

---

## Interface Segregation

Don't depend on interfaces you don't need. Create focused interfaces:

```typescript
// BAD: Large interface forces implementing unused methods
interface IUserRepository {
    findById(id: string): Promise<User>;
    findByEmail(email: string): Promise<User>;
    findAll(): Promise<User[]>;
    findByRole(role: string): Promise<User[]>;
    findActive(): Promise<User[]>;
    findInactive(): Promise<User[]>;
    create(data: CreateUser): Promise<User>;
    update(id: string, data: UpdateUser): Promise<User>;
    delete(id: string): Promise<void>;
    softDelete(id: string): Promise<void>;
    restore(id: string): Promise<void>;
    count(): Promise<number>;
    countByRole(role: string): Promise<number>;
}

// GOOD: Segregated interfaces
interface IUserReader {
    findById(id: string): Promise<User | null>;
    findByEmail(email: string): Promise<User | null>;
}

interface IUserWriter {
    create(data: CreateUser): Promise<User>;
    update(id: string, data: UpdateUser): Promise<User | null>;
    delete(id: string): Promise<boolean>;
}

interface IUserQuery {
    findAll(filter?: UserFilter): Promise<User[]>;
    count(filter?: UserFilter): Promise<number>;
}

// Combine what you need
interface IUserRepository extends IUserReader, IUserWriter {}

// Service only depends on what it uses
class UserAuthService {
    constructor(private userReader: IUserReader) {}  // Only needs reading
}

class UserAdminService {
    constructor(private userRepo: IUserRepository) {}  // Needs read + write
}

class UserReportService {
    constructor(private userQuery: IUserQuery) {}  // Only needs queries
}
```

---

## Cheat Sheet: Dependency Injection

### DI Patterns

| Pattern | When to Use |
|---------|-------------|
| Constructor Injection | Default choice, required dependencies |
| Property Injection | Optional dependencies |
| Method Injection | Dependency varies per call |

### Testing Pattern

```typescript
// 1. Create mocks implementing interfaces
const mockRepo = new MockUserRepository();
const mockEmail = new MockEmailService();
const mockLogger = new MockLogger();

// 2. Inject mocks
const service = new UserService(mockRepo, mockEmail, mockLogger);

// 3. Configure mock behavior
mockRepo.setUsers([...]);
mockEmail.shouldFail = true;

// 4. Call method under test
const result = await service.createUser(dto);

// 5. Assert results and mock interactions
expect(result.id).toBe("123");
expect(mockEmail.sentEmails).toHaveLength(1);
```

### Composition Root Structure

```
src/
├── composition-root.ts    ← All wiring happens here
├── server.ts              ← Entry point, calls composition root
├── interfaces/            ← All interfaces (contracts)
├── repositories/          ← Concrete implementations
├── services/              ← Concrete implementations
└── controllers/           ← Concrete implementations

tests/
├── mocks/                 ← Mock implementations of interfaces
└── services/              ← Tests that inject mocks
```

### Key Principles

```
1. Depend on abstractions (interfaces), not concretions (classes)
2. Accept dependencies through constructor
3. Wire everything in one place (composition root)
4. Keep the composition root close to the entry point
5. Classes should not know about the container
```

---

## Authentication and Authorization

Authentication and authorization are critical for enterprise backends. They answer two different questions:

**Visual: Authentication vs Authorization:**

```
    AUTHENTICATION (AuthN)                AUTHORIZATION (AuthZ)
    ──────────────────────                ─────────────────────
    
    "WHO are you?"                        "WHAT can you do?"
    
    ┌─────────────────────┐               ┌─────────────────────┐
    │  User provides:     │               │  System checks:     │
    │  - Email + Password │               │  - User's role      │
    │  - API Key          │               │  - User's permissions│
    │  - OAuth token      │               │  - Resource ownership│
    └─────────────────────┘               └─────────────────────┘
            │                                     │
            ▼                                     ▼
    ┌─────────────────────┐               ┌─────────────────────┐
    │  Result:            │               │  Result:            │
    │  Valid identity     │               │  Access granted or  │
    │  (or rejection)     │               │  denied             │
    └─────────────────────┘               └─────────────────────┘
    
    Example:                              Example:
    "This is John, verified"              "John can edit posts"
                                          "John cannot delete users"
```

---

## JWT Authentication

JSON Web Tokens (JWT) are the standard for stateless authentication in APIs.

**Visual: How JWT Works:**

```
    1. LOGIN
    ────────
    
    Client                              Server
    ──────                              ──────
       │                                   │
       │  POST /auth/login                 │
       │  { email, password }              │
       │──────────────────────────────────>│
       │                                   │
       │                                   │ Verify credentials
       │                                   │ Create JWT with user info
       │                                   │
       │     { token: "eyJhbG..." }        │
       │<──────────────────────────────────│
       │                                   │
    Store token                            │
    (memory/localStorage)                  │
    
    
    2. AUTHENTICATED REQUEST
    ────────────────────────
    
    Client                              Server
    ──────                              ──────
       │                                   │
       │  GET /api/users/me                │
       │  Authorization: Bearer eyJhbG...  │
       │──────────────────────────────────>│
       │                                   │
       │                                   │ Verify JWT signature
       │                                   │ Extract user from token
       │                                   │ Process request
       │                                   │
       │     { id: "1", name: "John" }     │
       │<──────────────────────────────────│
```

### JWT Structure

A JWT has three parts separated by dots:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiIxMjMiLCJlbWFpbCI6ImpvaG5AZXhhbXBsZS5jb20iLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE3MDUzMTIwMDAsImV4cCI6MTcwNTM5ODQwMH0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

┌────────────────────┐ ┌──────────────────────────────────────┐ ┌──────────────────────┐
│      HEADER        │ │               PAYLOAD                │ │      SIGNATURE       │
│  (Algorithm info)  │ │            (User data)               │ │    (Verification)    │
└────────────────────┘ └──────────────────────────────────────┘ └──────────────────────┘

Header (decoded):
{
  "alg": "HS256",
  "typ": "JWT"
}

Payload (decoded):
{
  "userId": "123",
  "email": "john@example.com",
  "role": "admin",
  "iat": 1705312000,      // Issued at
  "exp": 1705398400       // Expires at
}

Signature:
HMACSHA256(base64(header) + "." + base64(payload), secret)
```

### JWT Service Implementation

```typescript
// src/services/auth.service.ts

import jwt from "jsonwebtoken";
import bcrypt from "bcrypt";
import { config } from "../config";
import { IUserRepository } from "../repositories/user.repository";
import { UnauthorizedError } from "../errors/unauthorized.error";
import { logger } from "../utils/logger";

// What we store in the JWT
export interface TokenPayload {
    userId: string;
    email: string;
    role: string;
}

// What we return after login
export interface AuthResult {
    accessToken: string;
    expiresIn: number;
    tokenType: "Bearer";
    user: {
        id: string;
        email: string;
        name: string;
        role: string;
    };
}

export interface IAuthService {
    login(email: string, password: string): Promise<AuthResult>;
    verifyToken(token: string): TokenPayload;
    hashPassword(password: string): Promise<string>;
    comparePassword(password: string, hash: string): Promise<boolean>;
}

export class AuthService implements IAuthService {
    private readonly jwtSecret: string;
    private readonly jwtExpiresIn: string;
    private readonly saltRounds = 12;
    
    constructor(private userRepository: IUserRepository) {
        this.jwtSecret = config.jwtSecret;
        this.jwtExpiresIn = config.jwtExpiresIn;
    }
    
    async login(email: string, password: string): Promise<AuthResult> {
        logger.info("Login attempt", { email });
        
        // Find user
        const user = await this.userRepository.findByEmail(email);
        if (!user) {
            logger.warn("Login failed - user not found", { email });
            throw new UnauthorizedError("Invalid email or password");
        }
        
        // Check if active
        if (!user.isActive) {
            logger.warn("Login failed - user inactive", { email });
            throw new UnauthorizedError("Account is deactivated");
        }
        
        // Verify password
        const passwordValid = await this.comparePassword(password, user.passwordHash);
        if (!passwordValid) {
            logger.warn("Login failed - invalid password", { email });
            throw new UnauthorizedError("Invalid email or password");
        }
        
        // Create token
        const payload: TokenPayload = {
            userId: user.id,
            email: user.email,
            role: user.role
        };
        
        const accessToken = jwt.sign(payload, this.jwtSecret, {
            expiresIn: this.jwtExpiresIn
        });
        
        // Calculate expiry in seconds
        const decoded = jwt.decode(accessToken) as { exp: number; iat: number };
        const expiresIn = decoded.exp - decoded.iat;
        
        logger.info("Login successful", { userId: user.id, email });
        
        return {
            accessToken,
            expiresIn,
            tokenType: "Bearer",
            user: {
                id: user.id,
                email: user.email,
                name: user.name,
                role: user.role
            }
        };
    }
    
    verifyToken(token: string): TokenPayload {
        try {
            const payload = jwt.verify(token, this.jwtSecret) as TokenPayload;
            return payload;
        } catch (error) {
            if (error instanceof jwt.TokenExpiredError) {
                throw new UnauthorizedError("Token has expired");
            }
            if (error instanceof jwt.JsonWebTokenError) {
                throw new UnauthorizedError("Invalid token");
            }
            throw new UnauthorizedError("Token verification failed");
        }
    }
    
    async hashPassword(password: string): Promise<string> {
        return bcrypt.hash(password, this.saltRounds);
    }
    
    async comparePassword(password: string, hash: string): Promise<boolean> {
        return bcrypt.compare(password, hash);
    }
}
```

### Auth Controller

```typescript
// src/controllers/auth.controller.ts

import { Request, Response } from "express";
import { IAuthService } from "../services/auth.service";
import { sendSuccess } from "../utils/response";
import { ValidationError } from "../errors/validation.error";

export class AuthController {
    constructor(private authService: IAuthService) {}
    
    // POST /auth/login
    async login(req: Request, res: Response): Promise<void> {
        const { email, password } = req.body;
        
        // Validate input
        const issues = [];
        if (!email) {
            issues.push({ field: "email", message: "Email is required" });
        }
        if (!password) {
            issues.push({ field: "password", message: "Password is required" });
        }
        if (issues.length > 0) {
            throw new ValidationError(issues);
        }
        
        const result = await this.authService.login(email, password);
        
        sendSuccess(res, result, 200, "Login successful");
    }
    
    // POST /auth/logout (optional - for token blacklisting)
    async logout(req: Request, res: Response): Promise<void> {
        // With JWT, logout is typically handled client-side
        // by removing the token. For server-side logout,
        // you'd implement token blacklisting.
        
        sendSuccess(res, null, 200, "Logged out successfully");
    }
    
    // GET /auth/me - Get current user
    async me(req: Request, res: Response): Promise<void> {
        // req.user is set by auth middleware
        const user = (req as any).user;
        
        sendSuccess(res, {
            id: user.userId,
            email: user.email,
            role: user.role
        });
    }
}
```

---

## Authentication Middleware

The auth middleware verifies JWT tokens on protected routes:

```typescript
// src/middleware/auth.middleware.ts

import { Request, Response, NextFunction } from "express";
import { IAuthService, TokenPayload } from "../services/auth.service";
import { UnauthorizedError } from "../errors/unauthorized.error";

// Extend Express Request to include user
declare global {
    namespace Express {
        interface Request {
            user?: TokenPayload;
        }
    }
}

export function createAuthMiddleware(authService: IAuthService) {
    return function authMiddleware(
        req: Request,
        res: Response,
        next: NextFunction
    ): void {
        try {
            // Get token from header
            const authHeader = req.headers.authorization;
            
            if (!authHeader) {
                throw new UnauthorizedError("No authorization header");
            }
            
            // Check Bearer format
            const parts = authHeader.split(" ");
            if (parts.length !== 2 || parts[0] !== "Bearer") {
                throw new UnauthorizedError("Invalid authorization format. Use: Bearer <token>");
            }
            
            const token = parts[1];
            
            // Verify and decode token
            const payload = authService.verifyToken(token);
            
            // Attach user to request
            req.user = payload;
            
            next();
        } catch (error) {
            next(error);
        }
    };
}
```

### Optional Auth Middleware

Sometimes you want auth to be optional (public routes that show more data if logged in):

```typescript
// src/middleware/optional-auth.middleware.ts

import { Request, Response, NextFunction } from "express";
import { IAuthService } from "../services/auth.service";

export function createOptionalAuthMiddleware(authService: IAuthService) {
    return function optionalAuthMiddleware(
        req: Request,
        res: Response,
        next: NextFunction
    ): void {
        const authHeader = req.headers.authorization;
        
        if (!authHeader) {
            // No token - continue without user
            next();
            return;
        }
        
        try {
            const parts = authHeader.split(" ");
            if (parts.length === 2 && parts[0] === "Bearer") {
                const payload = authService.verifyToken(parts[1]);
                req.user = payload;
            }
        } catch {
            // Invalid token - continue without user (don't throw)
        }
        
        next();
    };
}
```

---

## Authorization (Role-Based Access Control)

Once authenticated, you need to check if the user is **authorized** to perform an action.

**Visual: RBAC Model:**

```
    USER                    ROLE                    PERMISSIONS
    ────                    ────                    ───────────
    
    John ──────────────────> admin ─────────────────> users:read
                                                      users:create
                                                      users:update
                                                      users:delete
                                                      posts:*
                                                      settings:*
    
    Jane ──────────────────> editor ────────────────> posts:read
                                                      posts:create
                                                      posts:update
                                                      posts:delete
    
    Bob ───────────────────> viewer ────────────────> posts:read
                                                      users:read
```

### Roles and Permissions Definition

```typescript
// src/auth/permissions.ts

// Define all permissions in your system
export const Permissions = {
    // User management
    USERS_READ: "users:read",
    USERS_CREATE: "users:create",
    USERS_UPDATE: "users:update",
    USERS_DELETE: "users:delete",
    
    // Content management
    POSTS_READ: "posts:read",
    POSTS_CREATE: "posts:create",
    POSTS_UPDATE: "posts:update",
    POSTS_DELETE: "posts:delete",
    
    // System
    SETTINGS_READ: "settings:read",
    SETTINGS_UPDATE: "settings:update",
} as const;

export type Permission = typeof Permissions[keyof typeof Permissions];

// Define roles and their permissions
export const RolePermissions: Record<string, Permission[]> = {
    admin: [
        Permissions.USERS_READ,
        Permissions.USERS_CREATE,
        Permissions.USERS_UPDATE,
        Permissions.USERS_DELETE,
        Permissions.POSTS_READ,
        Permissions.POSTS_CREATE,
        Permissions.POSTS_UPDATE,
        Permissions.POSTS_DELETE,
        Permissions.SETTINGS_READ,
        Permissions.SETTINGS_UPDATE,
    ],
    
    editor: [
        Permissions.USERS_READ,
        Permissions.POSTS_READ,
        Permissions.POSTS_CREATE,
        Permissions.POSTS_UPDATE,
        Permissions.POSTS_DELETE,
    ],
    
    viewer: [
        Permissions.USERS_READ,
        Permissions.POSTS_READ,
    ],
    
    guest: [
        Permissions.POSTS_READ,
    ]
};

// Helper to check if role has permission
export function hasPermission(role: string, permission: Permission): boolean {
    const permissions = RolePermissions[role] || [];
    return permissions.includes(permission);
}

// Helper to check if role has any of the permissions
export function hasAnyPermission(role: string, permissions: Permission[]): boolean {
    return permissions.some(p => hasPermission(role, p));
}

// Helper to check if role has all permissions
export function hasAllPermissions(role: string, permissions: Permission[]): boolean {
    return permissions.every(p => hasPermission(role, p));
}
```

### Authorization Middleware

```typescript
// src/middleware/authorize.middleware.ts

import { Request, Response, NextFunction } from "express";
import { ForbiddenError } from "../errors/forbidden.error";
import { UnauthorizedError } from "../errors/unauthorized.error";
import { Permission, hasPermission, hasAnyPermission } from "../auth/permissions";

// Require specific role(s)
export function requireRole(...allowedRoles: string[]) {
    return function(req: Request, res: Response, next: NextFunction): void {
        if (!req.user) {
            throw new UnauthorizedError("Authentication required");
        }
        
        if (!allowedRoles.includes(req.user.role)) {
            throw new ForbiddenError(
                `This action requires one of these roles: ${allowedRoles.join(", ")}`
            );
        }
        
        next();
    };
}

// Require specific permission(s)
export function requirePermission(...permissions: Permission[]) {
    return function(req: Request, res: Response, next: NextFunction): void {
        if (!req.user) {
            throw new UnauthorizedError("Authentication required");
        }
        
        if (!hasAnyPermission(req.user.role, permissions)) {
            throw new ForbiddenError("You don't have permission to perform this action");
        }
        
        next();
    };
}

// Require ALL specified permissions
export function requireAllPermissions(...permissions: Permission[]) {
    return function(req: Request, res: Response, next: NextFunction): void {
        if (!req.user) {
            throw new UnauthorizedError("Authentication required");
        }
        
        const missingPermissions = permissions.filter(
            p => !hasPermission(req.user!.role, p)
        );
        
        if (missingPermissions.length > 0) {
            throw new ForbiddenError(
                `Missing permissions: ${missingPermissions.join(", ")}`
            );
        }
        
        next();
    };
}
```

### Resource Ownership Check

Sometimes authorization depends on who owns the resource:

```typescript
// src/middleware/ownership.middleware.ts

import { Request, Response, NextFunction } from "express";
import { ForbiddenError } from "../errors/forbidden.error";
import { NotFoundError } from "../errors/not-found.error";

type ResourceFetcher<T> = (id: string) => Promise<T | null>;
type OwnerExtractor<T> = (resource: T) => string;

// Check if user owns the resource (or is admin)
export function requireOwnership<T>(
    getResource: ResourceFetcher<T>,
    getOwnerId: OwnerExtractor<T>,
    paramName: string = "id"
) {
    return async function(req: Request, res: Response, next: NextFunction): Promise<void> {
        try {
            const resourceId = req.params[paramName];
            
            if (!resourceId) {
                throw new ForbiddenError("Resource ID not provided");
            }
            
            const resource = await getResource(resourceId);
            
            if (!resource) {
                throw new NotFoundError("Resource", resourceId);
            }
            
            const ownerId = getOwnerId(resource);
            const userId = req.user?.userId;
            const userRole = req.user?.role;
            
            // Admins can access anything
            if (userRole === "admin") {
                (req as any).resource = resource;
                next();
                return;
            }
            
            // Check ownership
            if (ownerId !== userId) {
                throw new ForbiddenError("You can only access your own resources");
            }
            
            // Attach resource to request for handler to use
            (req as any).resource = resource;
            next();
        } catch (error) {
            next(error);
        }
    };
}

// Usage example:
// router.put(
//     "/posts/:id",
//     authMiddleware,
//     requireOwnership(
//         (id) => postRepository.findById(id),
//         (post) => post.authorId
//     ),
//     postController.updatePost
// );
```

---

## Protecting Routes

Combine authentication and authorization middleware:

```typescript
// src/routes/user.routes.ts

import { Router } from "express";
import { asyncHandler } from "../utils/async-handler";
import { createAuthMiddleware } from "../middleware/auth.middleware";
import { requireRole, requirePermission } from "../middleware/authorize.middleware";
import { Permissions } from "../auth/permissions";
import { UserController } from "../controllers/user.controller";
import { AuthService } from "../services/auth.service";

export function createUserRoutes(
    userController: UserController,
    authService: AuthService
): Router {
    const router = Router();
    const auth = createAuthMiddleware(authService);
    
    // Public routes (no auth required)
    // None for users
    
    // Protected routes (auth required)
    
    // GET /users - List all users (admin, editor, viewer)
    router.get(
        "/",
        auth,
        requirePermission(Permissions.USERS_READ),
        asyncHandler(userController.getAllUsers.bind(userController))
    );
    
    // GET /users/:id - Get single user
    router.get(
        "/:id",
        auth,
        requirePermission(Permissions.USERS_READ),
        asyncHandler(userController.getUser.bind(userController))
    );
    
    // POST /users - Create user (admin only)
    router.post(
        "/",
        auth,
        requirePermission(Permissions.USERS_CREATE),
        asyncHandler(userController.createUser.bind(userController))
    );
    
    // PUT /users/:id - Update user (admin only)
    router.put(
        "/:id",
        auth,
        requirePermission(Permissions.USERS_UPDATE),
        asyncHandler(userController.updateUser.bind(userController))
    );
    
    // DELETE /users/:id - Delete user (admin only)
    router.delete(
        "/:id",
        auth,
        requireRole("admin"),  // Extra strict - admin role only
        asyncHandler(userController.deleteUser.bind(userController))
    );
    
    return router;
}
```

```typescript
// src/routes/post.routes.ts

import { Router } from "express";
import { asyncHandler } from "../utils/async-handler";
import { createAuthMiddleware, createOptionalAuthMiddleware } from "../middleware/auth.middleware";
import { requirePermission } from "../middleware/authorize.middleware";
import { requireOwnership } from "../middleware/ownership.middleware";
import { Permissions } from "../auth/permissions";
import { PostController } from "../controllers/post.controller";
import { PostRepository } from "../repositories/post.repository";

export function createPostRoutes(
    postController: PostController,
    postRepository: PostRepository,
    authService: AuthService
): Router {
    const router = Router();
    const auth = createAuthMiddleware(authService);
    const optionalAuth = createOptionalAuthMiddleware(authService);
    
    // Public routes
    
    // GET /posts - List posts (public, but shows more if logged in)
    router.get(
        "/",
        optionalAuth,
        asyncHandler(postController.getAllPosts.bind(postController))
    );
    
    // GET /posts/:id - Get single post (public)
    router.get(
        "/:id",
        optionalAuth,
        asyncHandler(postController.getPost.bind(postController))
    );
    
    // Protected routes
    
    // POST /posts - Create post
    router.post(
        "/",
        auth,
        requirePermission(Permissions.POSTS_CREATE),
        asyncHandler(postController.createPost.bind(postController))
    );
    
    // PUT /posts/:id - Update post (owner or admin only)
    router.put(
        "/:id",
        auth,
        requirePermission(Permissions.POSTS_UPDATE),
        requireOwnership(
            (id) => postRepository.findById(id),
            (post) => post.authorId
        ),
        asyncHandler(postController.updatePost.bind(postController))
    );
    
    // DELETE /posts/:id - Delete post (owner or admin only)
    router.delete(
        "/:id",
        auth,
        requirePermission(Permissions.POSTS_DELETE),
        requireOwnership(
            (id) => postRepository.findById(id),
            (post) => post.authorId
        ),
        asyncHandler(postController.deletePost.bind(postController))
    );
    
    return router;
}
```

---

## Refresh Tokens (Production Pattern)

Short-lived access tokens with refresh tokens are more secure:

**Visual: Token Refresh Flow:**

```
    Access Token: Lives 15 minutes (used for API calls)
    Refresh Token: Lives 7 days (used only to get new access token)
    
    
    1. INITIAL LOGIN
    ────────────────
    
    Client                              Server
       │  POST /auth/login                 │
       │  { email, password }              │
       │──────────────────────────────────>│
       │                                   │
       │  {                                │
       │    accessToken: "...",            │
       │    refreshToken: "...",           │
       │    expiresIn: 900                 │
       │  }                                │
       │<──────────────────────────────────│
    
    
    2. ACCESS TOKEN EXPIRES
    ───────────────────────
    
    Client                              Server
       │  GET /api/users                   │
       │  Authorization: Bearer <expired>  │
       │──────────────────────────────────>│
       │                                   │
       │  401 Token expired                │
       │<──────────────────────────────────│
       │                                   │
       │  POST /auth/refresh               │
       │  { refreshToken: "..." }          │
       │──────────────────────────────────>│
       │                                   │
       │  {                                │
       │    accessToken: "NEW...",         │
       │    expiresIn: 900                 │
       │  }                                │
       │<──────────────────────────────────│
       │                                   │
       │  (retry original request)         │
```

```typescript
// src/services/auth.service.ts (extended)

interface RefreshToken {
    token: string;
    userId: string;
    expiresAt: Date;
    isRevoked: boolean;
}

export class AuthService {
    // ... previous methods ...
    
    async loginWithRefresh(email: string, password: string): Promise<{
        accessToken: string;
        refreshToken: string;
        expiresIn: number;
    }> {
        // Verify credentials (same as before)
        const user = await this.userRepository.findByEmail(email);
        if (!user || !await this.comparePassword(password, user.passwordHash)) {
            throw new UnauthorizedError("Invalid credentials");
        }
        
        // Create short-lived access token (15 minutes)
        const accessToken = jwt.sign(
            { userId: user.id, email: user.email, role: user.role },
            this.jwtSecret,
            { expiresIn: "15m" }
        );
        
        // Create long-lived refresh token (7 days)
        const refreshToken = this.generateRefreshToken();
        
        // Store refresh token in database
        await this.refreshTokenRepository.create({
            token: refreshToken,
            userId: user.id,
            expiresAt: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
            isRevoked: false
        });
        
        return {
            accessToken,
            refreshToken,
            expiresIn: 900  // 15 minutes in seconds
        };
    }
    
    async refresh(refreshToken: string): Promise<{
        accessToken: string;
        expiresIn: number;
    }> {
        // Find token in database
        const stored = await this.refreshTokenRepository.findByToken(refreshToken);
        
        if (!stored) {
            throw new UnauthorizedError("Invalid refresh token");
        }
        
        if (stored.isRevoked) {
            throw new UnauthorizedError("Refresh token has been revoked");
        }
        
        if (stored.expiresAt < new Date()) {
            throw new UnauthorizedError("Refresh token has expired");
        }
        
        // Get user
        const user = await this.userRepository.findById(stored.userId);
        if (!user || !user.isActive) {
            throw new UnauthorizedError("User not found or inactive");
        }
        
        // Create new access token
        const accessToken = jwt.sign(
            { userId: user.id, email: user.email, role: user.role },
            this.jwtSecret,
            { expiresIn: "15m" }
        );
        
        return {
            accessToken,
            expiresIn: 900
        };
    }
    
    async revokeRefreshToken(refreshToken: string): Promise<void> {
        await this.refreshTokenRepository.revoke(refreshToken);
    }
    
    async revokeAllUserTokens(userId: string): Promise<void> {
        await this.refreshTokenRepository.revokeAllForUser(userId);
    }
    
    private generateRefreshToken(): string {
        // Generate secure random token
        const crypto = require("crypto");
        return crypto.randomBytes(64).toString("hex");
    }
}
```

---

## Cheat Sheet: Authentication and Authorization

### JWT Quick Reference

```typescript
// Create token
const token = jwt.sign(payload, secret, { expiresIn: "24h" });

// Verify token
const payload = jwt.verify(token, secret);

// Decode without verification (for debugging)
const decoded = jwt.decode(token);
```

### Middleware Stack for Protected Routes

```
auth           →  Verifies JWT, sets req.user
requireRole    →  Checks if user has required role
requirePermission  →  Checks if role has permission
requireOwnership   →  Checks if user owns resource
```

### Common HTTP Status Codes for Auth

| Status | Meaning | Use When |
|--------|---------|----------|
| 401 | Unauthorized | No token, expired token, invalid token |
| 403 | Forbidden | Valid token, but no permission |

### Security Best Practices

```
[ ] Use HTTPS in production
[ ] Store JWT secret securely (env var, secret manager)
[ ] Use short expiry for access tokens (15-60 minutes)
[ ] Implement refresh tokens for long sessions
[ ] Hash passwords with bcrypt (12+ rounds)
[ ] Never log tokens or passwords
[ ] Validate all input before processing
[ ] Use parameterized queries (prevent SQL injection)
[ ] Rate limit auth endpoints
[ ] Lock accounts after failed attempts
```

### Password Hashing

```typescript
import bcrypt from "bcrypt";

// Hash password (on registration/password change)
const hash = await bcrypt.hash(password, 12);

// Compare (on login)
const isValid = await bcrypt.compare(password, hash);
```

---

## Summary: Enterprise Patterns Covered

This document covered the core patterns for building enterprise TypeScript backends:

### Architecture Patterns

| Pattern | Purpose | Key Benefit |
|---------|---------|-------------|
| Layered Architecture | Separate concerns (Controller/Service/Repository) | Maintainability |
| Dependency Injection | Pass dependencies through constructors | Testability |
| Composition Root | Wire all dependencies in one place | Clarity |
| Repository Pattern | Abstract database access | Flexibility |

### Error Handling

| Pattern | Purpose |
|---------|---------|
| Custom Error Classes | Type-safe, consistent errors |
| Error Middleware | Centralized error handling |
| Consistent Responses | Predictable API responses |

### Security

| Pattern | Purpose |
|---------|---------|
| JWT Authentication | Stateless user identity |
| RBAC Authorization | Role-based permissions |
| Refresh Tokens | Long sessions without long-lived tokens |

### Configuration

| Pattern | Purpose |
|---------|---------|
| Environment Variables | External configuration |
| Type-Safe Config | Validated, typed config object |
| Feature Flags | Toggle features without deploys |

### What's Next

For database patterns including:
- Connection pooling
- Transactions
- Query builders
- Migrations
- ORM patterns

See: [28. Database Patterns](./28-database-patterns.md)

---

## Quick Reference: Project Structure

```
src/
├── config/                 # Configuration loading
│   └── index.ts
├── controllers/            # HTTP handlers
│   └── user.controller.ts
├── services/               # Business logic
│   └── user.service.ts
├── repositories/           # Data access
│   └── user.repository.ts
├── models/                 # Domain entities
│   └── user.model.ts
├── dtos/                   # Request/response shapes
│   └── user.dto.ts
├── errors/                 # Custom error classes
│   ├── base.error.ts
│   └── not-found.error.ts
├── middleware/             # Express middleware
│   ├── auth.middleware.ts
│   └── error.middleware.ts
├── auth/                   # Auth utilities
│   └── permissions.ts
├── utils/                  # Helpers
│   ├── logger.ts
│   └── response.ts
├── routes/                 # Route definitions
│   └── user.routes.ts
├── composition-root.ts     # Dependency wiring
├── app.ts                  # Express setup
└── server.ts               # Entry point
```

---

[<- Previous: tsconfig](./26-tsconfig.md) | [Next: Database Patterns ->](./28-database-patterns.md)
