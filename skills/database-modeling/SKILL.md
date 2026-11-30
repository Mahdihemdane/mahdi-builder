---
name: database-modeling
description: >-
  Designs relational schemas, ORMs, and migrations for PostgreSQL, Supabase, SQLite, Prisma, Drizzle, and SQLAlchemy.
  Use this skill when designing database models, writing migrations, or setting up data persistence layers.
---

# Database & Migrations Workflow

## Stack Selection

- **TypeScript / Next.js**: **Prisma** or **Drizzle ORM** with PostgreSQL / Supabase (or SQLite for lightweight local tools).
- **Python / FastAPI**: **SQLAlchemy 2.0** (typed `Mapped` models) + **Alembic** migrations, or Supabase client with typed Pydantic boundaries.

## Design Rules

1. **Schema & Integrity**:
   - Define explicit primary keys, foreign key constraints, `ON DELETE` behavior, and `NOT NULL` defaults.
   - Add indexes on foreign keys, lookup columns, and sort/filter fields used by queries.
   - Store timestamps in UTC (`created_at`, `updated_at`).
2. **Migrations**:
   - Never modify production schemas manually; always generate versioned migration files (`prisma migrate dev`, `alembic revision --autogenerate`).
   - Review generated migrations before applying them.
3. **Security & Queries**:
   - Use parameterized queries or ORM builders only—never string-concatenate user input into SQL.
   - Keep database connection pools and repositories isolated from HTTP/UI handlers.
   - When using Supabase, define explicit Row Level Security (RLS) policies for user-owned tables.
4. **Testing**:
   - Use an isolated test database (or ephemeral SQLite/Docker PostgreSQL instance) with transaction rollback or clean teardown between tests.
