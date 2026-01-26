# 28. Database Patterns for Backend Development

## What This Chapter Covers

This chapter covers enterprise database patterns for TypeScript backend applications:
- Repository pattern with real databases
- Connection pooling
- Transactions
- Query builders
- Migrations
- Common ORM patterns

---

## Database Connection Patterns

**Visual: Connection Architecture:**

```
    APPLICATION                         DATABASE SERVER
    ───────────                         ───────────────
    
    ┌─────────────────────────┐         ┌─────────────────────────┐
    │  Request 1              │         │                         │
    │  Request 2              │         │                         │
    │  Request 3              │ ──────> │    PostgreSQL           │
    │  ...                    │         │    MySQL                │
    │  Request N              │         │    MongoDB              │
    └─────────────────────────┘         │                         │
                                        └─────────────────────────┘
    
    PROBLEM: Creating a new connection for each request is SLOW
    
    
    SOLUTION: Connection Pool
    ─────────────────────────
    
    ┌─────────────────────────────────────────────────────────────┐
    │  CONNECTION POOL                                            │
    │  ────────────────                                           │
    │                                                             │
    │  ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐                        │
    │  │Conn│ │Conn│ │Conn│ │Conn│ │Conn│  ← Pre-created         │
    │  │ 1  │ │ 2  │ │ 3  │ │ 4  │ │ 5  │    connections         │
    │  └────┘ └────┘ └────┘ └────┘ └────┘                        │
    │    │      │      │                                          │
    │    ▼      ▼      ▼                                          │
    │  Req 1  Req 2  Req 3   (requests borrow connections)        │
    │                                                             │
    └─────────────────────────────────────────────────────────────┘
    
    - Connections are reused
    - No connection creation overhead per request
    - Pool size limits concurrent database access
```

### Database Client Setup (PostgreSQL Example)

```typescript
// src/database/client.ts

import { Pool, PoolClient, QueryResult } from "pg";
import { config } from "../config";
import { logger } from "../utils/logger";

class Database {
    private pool: Pool | null = null;
    
    async connect(): Promise<void> {
        if (this.pool) {
            logger.warn("Database already connected");
            return;
        }
        
        this.pool = new Pool({
            connectionString: config.databaseUrl,
            max: config.databasePoolSize,        // Max connections in pool
            idleTimeoutMillis: 30000,            // Close idle connections after 30s
            connectionTimeoutMillis: 5000,       // Fail if can't connect in 5s
        });
        
        // Test connection
        const client = await this.pool.connect();
        await client.query("SELECT 1");
        client.release();
        
        logger.info("Database connected", { 
            poolSize: config.databasePoolSize 
        });
        
        // Handle pool errors
        this.pool.on("error", (err) => {
            logger.error("Database pool error", { error: err.message });
        });
    }
    
    async disconnect(): Promise<void> {
        if (this.pool) {
            await this.pool.end();
            this.pool = null;
            logger.info("Database disconnected");
        }
    }
    
    // Execute a query
    async query<T = any>(
        text: string, 
        params?: any[]
    ): Promise<QueryResult<T>> {
        if (!this.pool) {
            throw new Error("Database not connected");
        }
        
        const start = Date.now();
        
        try {
            const result = await this.pool.query<T>(text, params);
            
            const duration = Date.now() - start;
            logger.debug("Query executed", { 
                text: text.substring(0, 100),
                duration: `${duration}ms`,
                rowCount: result.rowCount 
            });
            
            return result;
        } catch (error) {
            logger.error("Query failed", { 
                text: text.substring(0, 100),
                error: (error as Error).message 
            });
            throw error;
        }
    }
    
    // Get a client for transactions
    async getClient(): Promise<PoolClient> {
        if (!this.pool) {
            throw new Error("Database not connected");
        }
        return this.pool.connect();
    }
    
    // Health check
    async isHealthy(): Promise<boolean> {
        try {
            await this.query("SELECT 1");
            return true;
        } catch {
            return false;
        }
    }
}

// Singleton export
export const database = new Database();
```

---

## Repository Pattern with Real Database

The repository pattern abstracts database operations behind an interface:

**Visual: Repository Architecture:**

```
    SERVICE LAYER                    REPOSITORY                    DATABASE
    ─────────────                    ──────────                    ────────
    
    UserService                      UserRepository                PostgreSQL
         │                                │                            │
         │  findById("123")               │                            │
         │───────────────────────────────>│                            │
         │                                │  SELECT * FROM users       │
         │                                │  WHERE id = $1             │
         │                                │───────────────────────────>│
         │                                │                            │
         │                                │      { id, name, ... }     │
         │                                │<───────────────────────────│
         │                                │                            │
         │        User object             │  Map row to User object    │
         │<───────────────────────────────│                            │
    
    Benefits:
    - Service doesn't know about SQL
    - Easy to swap databases
    - Easy to test with mock repository
```

### Repository Interface and Implementation

```typescript
// src/repositories/interfaces/user.repository.interface.ts

import { User } from "../../models/user.model";

export interface CreateUserData {
    email: string;
    name: string;
    passwordHash: string;
    role?: string;
}

export interface UpdateUserData {
    email?: string;
    name?: string;
    role?: string;
    isActive?: boolean;
}

export interface UserFilter {
    role?: string;
    isActive?: boolean;
    search?: string;
}

export interface PaginationOptions {
    page: number;
    limit: number;
}

export interface PaginatedResult<T> {
    items: T[];
    total: number;
    page: number;
    limit: number;
    totalPages: number;
}

export interface IUserRepository {
    findById(id: string): Promise<User | null>;
    findByEmail(email: string): Promise<User | null>;
    findAll(filter?: UserFilter): Promise<User[]>;
    findPaginated(
        filter: UserFilter, 
        pagination: PaginationOptions
    ): Promise<PaginatedResult<User>>;
    create(data: CreateUserData): Promise<User>;
    update(id: string, data: UpdateUserData): Promise<User | null>;
    delete(id: string): Promise<boolean>;
    count(filter?: UserFilter): Promise<number>;
}
```

```typescript
// src/repositories/user.repository.ts

import { IUserRepository, CreateUserData, UpdateUserData, UserFilter, PaginationOptions, PaginatedResult } from "./interfaces/user.repository.interface";
import { User } from "../models/user.model";
import { database } from "../database/client";
import { logger } from "../utils/logger";

export class UserRepository implements IUserRepository {
    
    async findById(id: string): Promise<User | null> {
        const result = await database.query<User>(
            `SELECT id, email, name, password_hash, role, is_active, created_at, updated_at
             FROM users 
             WHERE id = $1`,
            [id]
        );
        
        if (result.rows.length === 0) {
            return null;
        }
        
        return this.mapRowToUser(result.rows[0]);
    }
    
    async findByEmail(email: string): Promise<User | null> {
        const result = await database.query<User>(
            `SELECT id, email, name, password_hash, role, is_active, created_at, updated_at
             FROM users 
             WHERE email = $1`,
            [email.toLowerCase()]
        );
        
        if (result.rows.length === 0) {
            return null;
        }
        
        return this.mapRowToUser(result.rows[0]);
    }
    
    async findAll(filter?: UserFilter): Promise<User[]> {
        const { whereClause, params } = this.buildWhereClause(filter);
        
        const result = await database.query<User>(
            `SELECT id, email, name, password_hash, role, is_active, created_at, updated_at
             FROM users
             ${whereClause}
             ORDER BY created_at DESC`,
            params
        );
        
        return result.rows.map(row => this.mapRowToUser(row));
    }
    
    async findPaginated(
        filter: UserFilter,
        pagination: PaginationOptions
    ): Promise<PaginatedResult<User>> {
        const { page, limit } = pagination;
        const offset = (page - 1) * limit;
        
        const { whereClause, params } = this.buildWhereClause(filter);
        
        // Get total count
        const countResult = await database.query<{ count: string }>(
            `SELECT COUNT(*) as count FROM users ${whereClause}`,
            params
        );
        const total = parseInt(countResult.rows[0].count, 10);
        
        // Get paginated results
        const result = await database.query<User>(
            `SELECT id, email, name, password_hash, role, is_active, created_at, updated_at
             FROM users
             ${whereClause}
             ORDER BY created_at DESC
             LIMIT $${params.length + 1} OFFSET $${params.length + 2}`,
            [...params, limit, offset]
        );
        
        return {
            items: result.rows.map(row => this.mapRowToUser(row)),
            total,
            page,
            limit,
            totalPages: Math.ceil(total / limit)
        };
    }
    
    async create(data: CreateUserData): Promise<User> {
        const result = await database.query<User>(
            `INSERT INTO users (email, name, password_hash, role, is_active, created_at, updated_at)
             VALUES ($1, $2, $3, $4, true, NOW(), NOW())
             RETURNING id, email, name, password_hash, role, is_active, created_at, updated_at`,
            [
                data.email.toLowerCase(),
                data.name,
                data.passwordHash,
                data.role || "user"
            ]
        );
        
        logger.info("User created in database", { id: result.rows[0].id });
        
        return this.mapRowToUser(result.rows[0]);
    }
    
    async update(id: string, data: UpdateUserData): Promise<User | null> {
        // Build dynamic UPDATE query
        const updates: string[] = [];
        const params: any[] = [];
        let paramIndex = 1;
        
        if (data.email !== undefined) {
            updates.push(`email = $${paramIndex++}`);
            params.push(data.email.toLowerCase());
        }
        if (data.name !== undefined) {
            updates.push(`name = $${paramIndex++}`);
            params.push(data.name);
        }
        if (data.role !== undefined) {
            updates.push(`role = $${paramIndex++}`);
            params.push(data.role);
        }
        if (data.isActive !== undefined) {
            updates.push(`is_active = $${paramIndex++}`);
            params.push(data.isActive);
        }
        
        if (updates.length === 0) {
            return this.findById(id);
        }
        
        updates.push(`updated_at = NOW()`);
        params.push(id);
        
        const result = await database.query<User>(
            `UPDATE users 
             SET ${updates.join(", ")}
             WHERE id = $${paramIndex}
             RETURNING id, email, name, password_hash, role, is_active, created_at, updated_at`,
            params
        );
        
        if (result.rows.length === 0) {
            return null;
        }
        
        logger.info("User updated in database", { id });
        
        return this.mapRowToUser(result.rows[0]);
    }
    
    async delete(id: string): Promise<boolean> {
        const result = await database.query(
            `DELETE FROM users WHERE id = $1`,
            [id]
        );
        
        if (result.rowCount && result.rowCount > 0) {
            logger.info("User deleted from database", { id });
            return true;
        }
        
        return false;
    }
    
    async count(filter?: UserFilter): Promise<number> {
        const { whereClause, params } = this.buildWhereClause(filter);
        
        const result = await database.query<{ count: string }>(
            `SELECT COUNT(*) as count FROM users ${whereClause}`,
            params
        );
        
        return parseInt(result.rows[0].count, 10);
    }
    
    // Helper: Build WHERE clause from filter
    private buildWhereClause(filter?: UserFilter): { 
        whereClause: string; 
        params: any[] 
    } {
        if (!filter) {
            return { whereClause: "", params: [] };
        }
        
        const conditions: string[] = [];
        const params: any[] = [];
        let paramIndex = 1;
        
        if (filter.role !== undefined) {
            conditions.push(`role = $${paramIndex++}`);
            params.push(filter.role);
        }
        
        if (filter.isActive !== undefined) {
            conditions.push(`is_active = $${paramIndex++}`);
            params.push(filter.isActive);
        }
        
        if (filter.search) {
            conditions.push(`(name ILIKE $${paramIndex} OR email ILIKE $${paramIndex})`);
            params.push(`%${filter.search}%`);
            paramIndex++;
        }
        
        if (conditions.length === 0) {
            return { whereClause: "", params: [] };
        }
        
        return {
            whereClause: `WHERE ${conditions.join(" AND ")}`,
            params
        };
    }
    
    // Helper: Map database row to User model
    private mapRowToUser(row: any): User {
        return {
            id: row.id,
            email: row.email,
            name: row.name,
            passwordHash: row.password_hash,
            role: row.role,
            isActive: row.is_active,
            createdAt: row.created_at,
            updatedAt: row.updated_at
        };
    }
}
```

---

## Transactions

Transactions ensure multiple database operations succeed or fail together.

**Visual: Why Transactions Matter:**

```
    SCENARIO: Transfer $100 from Account A to Account B
    ─────────────────────────────────────────────────
    
    WITHOUT TRANSACTION                 WITH TRANSACTION
    ───────────────────                 ────────────────
    
    1. Subtract from A  ✓              BEGIN TRANSACTION
    2. System crashes!  ✗              1. Subtract from A  ✓
    3. Add to B         (never runs)   2. Add to B         ✓
                                       COMMIT
    Result:                            
    $100 DISAPPEARED!                  Result:
                                       Transfer complete OR
                                       Both operations rolled back
    
    
    TRANSACTION STATES:
    
    BEGIN ──────> Operations ──────> COMMIT (save all)
                      │
                      └──────────> ROLLBACK (undo all)
```

### Transaction Helper

```typescript
// src/database/transaction.ts

import { PoolClient } from "pg";
import { database } from "./client";
import { logger } from "../utils/logger";

export type TransactionCallback<T> = (client: PoolClient) => Promise<T>;

// Execute operations in a transaction
export async function withTransaction<T>(
    callback: TransactionCallback<T>
): Promise<T> {
    const client = await database.getClient();
    
    try {
        await client.query("BEGIN");
        logger.debug("Transaction started");
        
        const result = await callback(client);
        
        await client.query("COMMIT");
        logger.debug("Transaction committed");
        
        return result;
    } catch (error) {
        await client.query("ROLLBACK");
        logger.warn("Transaction rolled back", { 
            error: (error as Error).message 
        });
        throw error;
    } finally {
        client.release();
    }
}
```

### Using Transactions in Services

```typescript
// src/services/order.service.ts

import { withTransaction } from "../database/transaction";
import { IOrderRepository } from "../repositories/order.repository";
import { IProductRepository } from "../repositories/product.repository";
import { IPaymentService } from "./payment.service";
import { BadRequestError } from "../errors/bad-request.error";
import { logger } from "../utils/logger";

interface CreateOrderDto {
    userId: string;
    items: Array<{
        productId: string;
        quantity: number;
    }>;
}

export class OrderService {
    constructor(
        private orderRepository: IOrderRepository,
        private productRepository: IProductRepository,
        private paymentService: IPaymentService
    ) {}
    
    async createOrder(dto: CreateOrderDto): Promise<Order> {
        logger.info("Creating order", { userId: dto.userId });
        
        // All these operations must succeed or fail together
        return withTransaction(async (client) => {
            // 1. Validate and calculate total
            let total = 0;
            const orderItems: OrderItem[] = [];
            
            for (const item of dto.items) {
                const product = await this.productRepository.findById(
                    item.productId, 
                    client  // Pass transaction client
                );
                
                if (!product) {
                    throw new BadRequestError(`Product ${item.productId} not found`);
                }
                
                if (product.stock < item.quantity) {
                    throw new BadRequestError(
                        `Insufficient stock for ${product.name}`
                    );
                }
                
                total += product.price * item.quantity;
                orderItems.push({
                    productId: product.id,
                    quantity: item.quantity,
                    priceAtTime: product.price
                });
            }
            
            // 2. Create order
            const order = await this.orderRepository.create({
                userId: dto.userId,
                items: orderItems,
                total,
                status: "pending"
            }, client);
            
            // 3. Reduce product stock
            for (const item of dto.items) {
                await this.productRepository.reduceStock(
                    item.productId,
                    item.quantity,
                    client
                );
            }
            
            // 4. Process payment
            await this.paymentService.charge(dto.userId, total, client);
            
            // 5. Update order status
            await this.orderRepository.updateStatus(
                order.id, 
                "confirmed",
                client
            );
            
            logger.info("Order created successfully", { 
                orderId: order.id, 
                total 
            });
            
            return order;
        });
        
        // If ANY step fails, the entire transaction is rolled back:
        // - Order is not created
        // - Stock is not reduced
        // - Payment is not charged
    }
}
```

### Repository with Transaction Support

```typescript
// src/repositories/product.repository.ts

import { PoolClient } from "pg";
import { database } from "../database/client";

export class ProductRepository {
    
    // Accept optional client for transaction support
    async findById(id: string, client?: PoolClient): Promise<Product | null> {
        const queryFn = client || database;
        
        const result = await queryFn.query<Product>(
            `SELECT * FROM products WHERE id = $1`,
            [id]
        );
        
        return result.rows[0] || null;
    }
    
    async reduceStock(
        productId: string, 
        quantity: number,
        client?: PoolClient
    ): Promise<void> {
        const queryFn = client || database;
        
        // Use FOR UPDATE to lock the row during transaction
        const result = await queryFn.query(
            `UPDATE products 
             SET stock = stock - $1, updated_at = NOW()
             WHERE id = $2 AND stock >= $1
             RETURNING id`,
            [quantity, productId]
        );
        
        if (result.rowCount === 0) {
            throw new Error(`Could not reduce stock for product ${productId}`);
        }
    }
}
```

---

## Query Builder Pattern

For complex queries, use a query builder instead of string concatenation:

```typescript
// src/database/query-builder.ts

export class QueryBuilder {
    private selectColumns: string[] = ["*"];
    private fromTable: string = "";
    private whereConditions: string[] = [];
    private orderByColumns: string[] = [];
    private limitValue: number | null = null;
    private offsetValue: number | null = null;
    private params: any[] = [];
    private paramIndex = 1;
    
    select(...columns: string[]): this {
        this.selectColumns = columns;
        return this;
    }
    
    from(table: string): this {
        this.fromTable = table;
        return this;
    }
    
    where(column: string, operator: string, value: any): this {
        this.whereConditions.push(`${column} ${operator} $${this.paramIndex++}`);
        this.params.push(value);
        return this;
    }
    
    whereIn(column: string, values: any[]): this {
        const placeholders = values.map(() => `$${this.paramIndex++}`).join(", ");
        this.whereConditions.push(`${column} IN (${placeholders})`);
        this.params.push(...values);
        return this;
    }
    
    whereLike(column: string, pattern: string): this {
        this.whereConditions.push(`${column} ILIKE $${this.paramIndex++}`);
        this.params.push(`%${pattern}%`);
        return this;
    }
    
    whereNull(column: string): this {
        this.whereConditions.push(`${column} IS NULL`);
        return this;
    }
    
    whereNotNull(column: string): this {
        this.whereConditions.push(`${column} IS NOT NULL`);
        return this;
    }
    
    orderBy(column: string, direction: "ASC" | "DESC" = "ASC"): this {
        this.orderByColumns.push(`${column} ${direction}`);
        return this;
    }
    
    limit(value: number): this {
        this.limitValue = value;
        return this;
    }
    
    offset(value: number): this {
        this.offsetValue = value;
        return this;
    }
    
    build(): { sql: string; params: any[] } {
        let sql = `SELECT ${this.selectColumns.join(", ")} FROM ${this.fromTable}`;
        
        if (this.whereConditions.length > 0) {
            sql += ` WHERE ${this.whereConditions.join(" AND ")}`;
        }
        
        if (this.orderByColumns.length > 0) {
            sql += ` ORDER BY ${this.orderByColumns.join(", ")}`;
        }
        
        if (this.limitValue !== null) {
            sql += ` LIMIT $${this.paramIndex++}`;
            this.params.push(this.limitValue);
        }
        
        if (this.offsetValue !== null) {
            sql += ` OFFSET $${this.paramIndex++}`;
            this.params.push(this.offsetValue);
        }
        
        return { sql, params: this.params };
    }
}

// Factory function
export function query(): QueryBuilder {
    return new QueryBuilder();
}
```

### Using the Query Builder

```typescript
// src/repositories/user.repository.ts

import { query } from "../database/query-builder";
import { database } from "../database/client";

export class UserRepository {
    
    async findWithFilters(filters: {
        role?: string;
        isActive?: boolean;
        search?: string;
        page?: number;
        limit?: number;
    }): Promise<User[]> {
        
        const qb = query()
            .select("id", "email", "name", "role", "is_active", "created_at")
            .from("users");
        
        // Add conditions based on filters
        if (filters.role) {
            qb.where("role", "=", filters.role);
        }
        
        if (filters.isActive !== undefined) {
            qb.where("is_active", "=", filters.isActive);
        }
        
        if (filters.search) {
            qb.whereLike("name", filters.search);
        }
        
        // Add ordering
        qb.orderBy("created_at", "DESC");
        
        // Add pagination
        if (filters.limit) {
            qb.limit(filters.limit);
            
            if (filters.page && filters.page > 1) {
                qb.offset((filters.page - 1) * filters.limit);
            }
        }
        
        const { sql, params } = qb.build();
        
        // Generated SQL example:
        // SELECT id, email, name, role, is_active, created_at
        // FROM users
        // WHERE role = $1 AND is_active = $2 AND name ILIKE $3
        // ORDER BY created_at DESC
        // LIMIT $4 OFFSET $5
        
        const result = await database.query<User>(sql, params);
        return result.rows.map(this.mapRowToUser);
    }
}
```

---

## Database Migrations

Migrations track and apply database schema changes over time.

**Visual: How Migrations Work:**

```
    MIGRATION FILES                     DATABASE STATE
    ───────────────                     ──────────────
    
    001_create_users.sql                ┌──────────────────┐
    ────────────────────                │  migrations      │
    CREATE TABLE users (                │  ─────────────   │
      id, email, name...                │  001 ✓ applied   │
    )                                   │  002 ✓ applied   │
                                        │  003 ✓ applied   │
    002_add_user_role.sql               │  004   pending   │
    ────────────────────                │                  │
    ALTER TABLE users                   │                  │
    ADD COLUMN role...                  │  users           │
                                        │  products        │
    003_create_products.sql             │  orders          │
    ─────────────────────               └──────────────────┘
    CREATE TABLE products...
    
    004_add_product_stock.sql  ← New migration (not yet applied)
    ─────────────────────────
    ALTER TABLE products
    ADD COLUMN stock...
    
    
    Command: npm run migrate
    
    Result: Applies migration 004, marks it as done
```

### Simple Migration System

```typescript
// src/database/migrator.ts

import * as fs from "fs";
import * as path from "path";
import { database } from "./client";
import { logger } from "../utils/logger";

interface Migration {
    id: number;
    name: string;
    appliedAt: Date;
}

export class Migrator {
    private migrationsDir: string;
    
    constructor(migrationsDir: string = "./migrations") {
        this.migrationsDir = migrationsDir;
    }
    
    async initialize(): Promise<void> {
        // Create migrations tracking table if not exists
        await database.query(`
            CREATE TABLE IF NOT EXISTS migrations (
                id SERIAL PRIMARY KEY,
                name VARCHAR(255) NOT NULL UNIQUE,
                applied_at TIMESTAMP DEFAULT NOW()
            )
        `);
    }
    
    async getAppliedMigrations(): Promise<string[]> {
        const result = await database.query<{ name: string }>(
            `SELECT name FROM migrations ORDER BY id`
        );
        return result.rows.map(row => row.name);
    }
    
    async getPendingMigrations(): Promise<string[]> {
        const applied = await this.getAppliedMigrations();
        
        const files = fs.readdirSync(this.migrationsDir)
            .filter(f => f.endsWith(".sql"))
            .sort();
        
        return files.filter(f => !applied.includes(f));
    }
    
    async runMigration(filename: string): Promise<void> {
        const filePath = path.join(this.migrationsDir, filename);
        const sql = fs.readFileSync(filePath, "utf-8");
        
        const client = await database.getClient();
        
        try {
            await client.query("BEGIN");
            
            // Run migration SQL
            await client.query(sql);
            
            // Record migration
            await client.query(
                `INSERT INTO migrations (name) VALUES ($1)`,
                [filename]
            );
            
            await client.query("COMMIT");
            
            logger.info("Migration applied", { name: filename });
        } catch (error) {
            await client.query("ROLLBACK");
            logger.error("Migration failed", { 
                name: filename, 
                error: (error as Error).message 
            });
            throw error;
        } finally {
            client.release();
        }
    }
    
    async runAllPending(): Promise<void> {
        await this.initialize();
        
        const pending = await this.getPendingMigrations();
        
        if (pending.length === 0) {
            logger.info("No pending migrations");
            return;
        }
        
        logger.info(`Found ${pending.length} pending migrations`);
        
        for (const migration of pending) {
            await this.runMigration(migration);
        }
        
        logger.info("All migrations applied");
    }
}
```

### Migration Files

```sql
-- migrations/001_create_users.sql

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(50) DEFAULT 'user',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

```sql
-- migrations/002_create_products.sql

CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    stock INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_products_name ON products(name);
```

```sql
-- migrations/003_create_orders.sql

CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    status VARCHAR(50) DEFAULT 'pending',
    total DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE order_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id UUID NOT NULL REFERENCES products(id),
    quantity INTEGER NOT NULL,
    price_at_time DECIMAL(10, 2) NOT NULL
);

CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
```

### Running Migrations

```typescript
// scripts/migrate.ts

import dotenv from "dotenv";
dotenv.config();

import { database } from "../src/database/client";
import { Migrator } from "../src/database/migrator";

async function main() {
    await database.connect();
    
    const migrator = new Migrator("./migrations");
    await migrator.runAllPending();
    
    await database.disconnect();
}

main().catch(error => {
    console.error("Migration failed:", error);
    process.exit(1);
});
```

```json
// package.json
{
    "scripts": {
        "migrate": "ts-node scripts/migrate.ts",
        "migrate:create": "ts-node scripts/create-migration.ts"
    }
}
```

---

## Working with ORMs (TypeORM Example)

While raw SQL gives you control, ORMs can speed up development:

**Visual: ORM vs Raw SQL:**

```
    RAW SQL                              ORM (TypeORM/Prisma)
    ───────                              ────────────────────
    
    More control                         Less boilerplate
    More verbose                         More abstraction
    Manual mapping                       Automatic mapping
    Flexible queries                     Type-safe queries
    
    Best for:                            Best for:
    - Complex queries                    - CRUD operations
    - Performance-critical               - Rapid development
    - Legacy databases                   - New projects
```

### TypeORM Entity Example

```typescript
// src/entities/user.entity.ts

import { 
    Entity, 
    PrimaryGeneratedColumn, 
    Column, 
    CreateDateColumn,
    UpdateDateColumn,
    OneToMany
} from "typeorm";
import { Order } from "./order.entity";

@Entity("users")
export class User {
    @PrimaryGeneratedColumn("uuid")
    id: string;
    
    @Column({ unique: true })
    email: string;
    
    @Column()
    name: string;
    
    @Column({ name: "password_hash" })
    passwordHash: string;
    
    @Column({ default: "user" })
    role: string;
    
    @Column({ name: "is_active", default: true })
    isActive: boolean;
    
    @CreateDateColumn({ name: "created_at" })
    createdAt: Date;
    
    @UpdateDateColumn({ name: "updated_at" })
    updatedAt: Date;
    
    @OneToMany(() => Order, order => order.user)
    orders: Order[];
}
```

### TypeORM Repository

```typescript
// src/repositories/user.repository.ts

import { Repository, DataSource } from "typeorm";
import { User } from "../entities/user.entity";

export class UserRepository {
    private repo: Repository<User>;
    
    constructor(dataSource: DataSource) {
        this.repo = dataSource.getRepository(User);
    }
    
    async findById(id: string): Promise<User | null> {
        return this.repo.findOne({ where: { id } });
    }
    
    async findByEmail(email: string): Promise<User | null> {
        return this.repo.findOne({ where: { email } });
    }
    
    async findAll(filter?: { role?: string; isActive?: boolean }): Promise<User[]> {
        const query = this.repo.createQueryBuilder("user");
        
        if (filter?.role) {
            query.andWhere("user.role = :role", { role: filter.role });
        }
        
        if (filter?.isActive !== undefined) {
            query.andWhere("user.isActive = :isActive", { isActive: filter.isActive });
        }
        
        return query.orderBy("user.createdAt", "DESC").getMany();
    }
    
    async create(data: Partial<User>): Promise<User> {
        const user = this.repo.create(data);
        return this.repo.save(user);
    }
    
    async update(id: string, data: Partial<User>): Promise<User | null> {
        await this.repo.update(id, data);
        return this.findById(id);
    }
    
    async delete(id: string): Promise<boolean> {
        const result = await this.repo.delete(id);
        return (result.affected ?? 0) > 0;
    }
}
```

---

## Cheat Sheet: Database Patterns

### Connection Pool Settings

| Setting | Dev Value | Prod Value | Purpose |
|---------|-----------|------------|---------|
| `max` | 5 | 20-50 | Max connections |
| `idleTimeoutMillis` | 30000 | 10000 | Close idle connections |
| `connectionTimeoutMillis` | 5000 | 3000 | Fail fast |

### Transaction Pattern

```typescript
await withTransaction(async (client) => {
    await repo1.operation(data, client);
    await repo2.operation(data, client);
    // All succeed or all rollback
});
```

### SQL Injection Prevention

```typescript
// NEVER do this (SQL injection risk)
const sql = `SELECT * FROM users WHERE name = '${name}'`;

// ALWAYS use parameterized queries
const sql = `SELECT * FROM users WHERE name = $1`;
const result = await db.query(sql, [name]);
```

### Index Guidelines

```sql
-- Index columns used in WHERE clauses
CREATE INDEX idx_users_email ON users(email);

-- Index columns used in ORDER BY
CREATE INDEX idx_users_created_at ON users(created_at);

-- Index foreign keys
CREATE INDEX idx_orders_user_id ON orders(user_id);

-- Composite index for common query patterns
CREATE INDEX idx_users_role_active ON users(role, is_active);
```

### Migration Naming Convention

```
{number}_{action}_{table}.sql

Examples:
001_create_users.sql
002_create_products.sql
003_add_user_role.sql
004_create_orders.sql
005_add_product_stock.sql
```

---

## Summary

| Pattern | When to Use |
|---------|-------------|
| Connection Pool | Always (never create connections per request) |
| Repository Pattern | Abstraction over database access |
| Transactions | Multiple operations that must succeed/fail together |
| Query Builder | Complex dynamic queries |
| Migrations | All schema changes |
| ORM | Rapid development, simple CRUD |
| Raw SQL | Complex queries, performance-critical |

**Key Principles:**
1. Always use parameterized queries (prevent SQL injection)
2. Always use connection pooling
3. Use transactions for related operations
4. Keep database logic in repositories
5. Services should not contain SQL
6. Track all schema changes with migrations
