# alembic-sql-first

SQL-first migrations for data projects using Alembic as an orchestrator only.

- SQL files under `sql/` are the source of truth.
- Alembic revisions are small wrappers that call `run_sql_file(...)`.
- SQL blocks can be gated by dialect and environment directives.

## Why this package

`alembic-sql-first` helps teams running migrations across engines (Postgres, SQL Server, Snowflake, Databricks) while keeping migration logic in raw SQL.

## Install

```bash
pip install alembic-sql-first
```

Install dialect extras as needed:

```bash
pip install "alembic-sql-first[postgres]"
pip install "alembic-sql-first[mssql]"
pip install "alembic-sql-first[snowflake]"
pip install "alembic-sql-first[databricks]"
# or everything
pip install "alembic-sql-first[all]"
```

## Quick start

Initialize a project directory:

```bash
alembic-sql-init --project-root .
```

This creates:

- `alembic.ini`
- `migrations/env.py`
- `migrations/sqlrunner.py` (compatibility wrapper)
- `migrations/versions/`
- `sql/`
- `tools/new_sql_migration.py`

Create a new SQL-first migration:

```bash
alembic-sql-new "create base tables" "20260224_1200__init"
# or
python tools/new_sql_migration.py "create base tables" "20260224_1200__init"
```

Run migrations:

```bash
alembic upgrade head
alembic current
alembic history
```

## SQL directives

Directives are comment lines and are never executed.

```sql
-- @dialect:any
CREATE TABLE demo(id INT);

-- @dialect:postgres
CREATE INDEX IF NOT EXISTS idx_demo_id ON demo(id);

-- @dialect:mssql
CREATE INDEX idx_demo_id ON demo(id);
GO

-- @env:DEV
INSERT INTO demo(id) VALUES (1);
```

Rules:

- `-- @dialect:<values>` applies until the next `@dialect` directive.
- `-- @env:<values>` applies until the next `@env` directive.
- Supported examples: `any`, `postgres`, `mssql`, `snowflake`, `databricks`.
- If no directive is set for a category, statements run for all values in that category.
- Statement splitting supports semicolons and standalone `GO` lines.

## Runtime configuration

`alembic.ini` defaults:

- `sqlalchemy.url = sqlite+pysqlite:///./alembic_local.db`
- `env = DEV`

Environment variable overrides:

- `DATABASE_URL` overrides `sqlalchemy.url`
- `ALEMBIC_TRANSACTIONAL_DDL=true|false` controls `transactional_ddl` (default `true`)

Examples:

```bash
export DATABASE_URL='postgresql+psycopg://user:pass@localhost:5432/db'
export ALEMBIC_TRANSACTIONAL_DDL=true
alembic upgrade head
```

```bash
export DATABASE_URL='mssql+pyodbc://user:pass@host:1433/db?driver=ODBC+Driver+18+for+SQL+Server'
alembic upgrade head
```

```bash
export DATABASE_URL='snowflake://user:pass@account/db/schema?warehouse=WH&role=ROLE'
alembic upgrade head
```

```bash
export DATABASE_URL='databricks://token:<TOKEN>@<HOST>?http_path=<HTTP_PATH>&catalog=<CATALOG>&schema=<SCHEMA>'
alembic upgrade head
```

If you see `NoSuchModuleError: Can't load plugin: sqlalchemy.dialects:...`,
install the matching dialect package:

```bash
pip install "alembic-sql-first[databricks]"
# or direct
pip install databricks-sqlalchemy
```

## Target compatibility notes

- Postgres: typically `dialect.name == "postgresql"`; use `-- @dialect:postgresql` or `-- @dialect:any`.
- SQL Server: typically `dialect.name == "mssql"`; use `-- @dialect:mssql`.
- Snowflake: typically `dialect.name == "snowflake"`; use `-- @dialect:snowflake`.
- Databricks: dialect name depends on the SQLAlchemy dialect package; commonly `databricks`.

Tip: confirm active dialect by running one migration and checking logs from `alembic_sql.sqlrunner`.

## Publishing to PyPI

Build distributions:

```bash
python -m pip install --upgrade build twine
python -m build
```

Upload:

```bash
twine check dist/*
twine upload dist/*
```

Recommended before publish:

- Update `version` in `pyproject.toml`.
- Replace project URLs and author metadata.
- Test install from built wheel in a clean virtualenv.

## Development

Local editable install:

```bash
pip install -e .
```

CLI commands become available:

- `alembic-sql-init`
- `alembic-sql-new`
