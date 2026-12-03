# Database Naming Conventions

## Rule

- **Database Schema (`snake_case`):** Use lowercase `snake_case` for all database table names, column names, foreign keys, indexes, and constraints (e.g., `account_membership`, `first_name`, `created_at`).
- **Application Code (Language-Idiomatic):** Keep application code in each language's standard conventions (e.g., `PascalCase` for classes/models like `AccountMembership` and `camelCase` for JS/TS properties like `firstName`).
- **Explicit Mapping:** Map between application-code names and `snake_case` database names at the ORM, schema, or query layer (e.g., Prisma `@@map` / `@map`, Drizzle column name strings, TypeORM `@Entity` / `@Column({ name })`, EF Core `[Table]` / `[Column]`, or SQL `AS` aliases).

## Practical Boundaries

- **Existing Schemas:** When editing an existing database that already uses a different naming convention, match the existing schema for small changes unless migrating or creating new tables.
