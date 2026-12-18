# TechConnect Monorepo

A workspace monorepo for the TechConnect biomedical research application, including the Angular frontend, FastAPI backend, and shared SQLModel schema package.

## Structure

```text
.
├── frontend/         # Angular frontend application
├── packages/
│   ├── schemas/      # Python - SQLModel schemas & SQL export
│   └── api/      # Python - FastAPI backend
└── pyproject.toml    # UV workspace root
```

## Prerequisites

- **[uv](https://github.com/astral-sh/uv)** - Python package manager (only requirement!)

> **Note**: You don't even need Python installed! uv can download and manage Python versions for you automatically.

### Install uv

```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Or with pip
pip install uv

# Or with Homebrew
brew install uv
```

## Quick Start

```bash
# Install the Python workspace
uv sync --all-packages

# Run the API from the workspace root
uv run --package techconnect-api fastapi dev packages/api/app/main.py

# Run the Angular frontend (frontend scripts regenerate TypeScript models automatically)
cd frontend && npm install && npm start

# Optional: run the Spanish-only localized build in dev mode
cd frontend && npm run start:es

# Export SQL schema
uv run --package techconnect-schemas export-schema --dialect postgresql

# Initialize database tables
uv run --package techconnect-schemas init-db
```

## Frontend at a Glance

- **Framework**: Angular 21 with standalone components and signal-based state
- **UI stack**: Angular Material, Tailwind CSS 4, Chart.js via `ng2-charts`
- **Localization**: localized builds for `/en/` and `/es/`
- **Feature areas**: login, dashboard, patients, tumors, biomodels, passages, samples, and admin data transfer
- **Testing**: Vitest for unit tests and Playwright for end-to-end coverage
- **Shared models**: frontend TypeScript interfaces are generated from `packages/schemas`

## Authentication

The application now requires authentication for the domain API routes and the Angular workspace UI.

- Local SQLite development automatically bootstraps a default administrator account:
   - Email: `admin@techconnect.local`
   - Password: `techconnect-dev-password`
- Non-SQLite environments should define bootstrap credentials explicitly before first start:
   - `AUTH_BOOTSTRAP_EMAIL`
   - `AUTH_BOOTSTRAP_PASSWORD`
   - Optional: `AUTH_BOOTSTRAP_FULL_NAME`
- Session cookies are HTTP-only and issued by the API at `POST /api/auth/login`.

Example environment values for a deployed environment:

```bash
AUTH_BOOTSTRAP_EMAIL=admin@example.com
AUTH_BOOTSTRAP_PASSWORD=change-me-now
AUTH_BOOTSTRAP_FULL_NAME="TechConnect Administrator"
AUTH_COOKIE_SECURE=true
```

## Common Commands

### Installation

```bash
# Sync all workspace packages
uv sync --all-packages

# Sync a specific package
uv sync --package techconnect-api
uv sync --package techconnect-schemas
```

### Development

```bash
# Run FastAPI backend (development mode with auto-reload)
uv run --package techconnect-api fastapi dev packages/api/app/main.py

# Or from the package directory (simpler)
cd packages/api
uv run fastapi dev app/main.py

# Production mode
uv run --package techconnect-api fastapi run packages/api/app/main.py

# Using uvicorn directly (alternative)
uv run --package techconnect-api uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Backend will be available at:
# - API: http://localhost:8000
# - Docs: http://localhost:8000/docs
```

### Frontend

```bash
# From the frontend directory
cd frontend
npm install

# English + Spanish localized dev build
npm start

# Spanish-only localized dev build
npm run start:es

# Production build
npm run build

# Unit tests
npm run test

# End-to-end tests (keep the API running on port 8000 with a test database)
npx playwright install chromium
npm run test:e2e

# Extract translation source files
npm run extract-i18n

# Frontend scripts regenerate TypeScript models from packages/schemas automatically.
```

### Schema Export

```bash
# Export SQLite schema (default)
uv run --package techconnect-schemas export-schema

# Export PostgreSQL schema
uv run --package techconnect-schemas export-schema --dialect postgresql

# Export MySQL schema
uv run --package techconnect-schemas export-schema --dialect mysql

# Export generated TypeScript models for the Angular frontend
uv run --package techconnect-schemas export-schema --format typescript --output frontend/src/app/generated/models.ts
```

### Database Initialization

```bash
# Initialize tables directly in the database (uses DATABASE_URL in the root .env)
uv run --package techconnect-schemas init-db
```

### Building

```bash
# Build all packages
uv build --all-packages

# Build specific package
uv build --package techconnect-api
uv build --package techconnect-schemas
```

### Linting & Formatting (Ruff)

Ruff is used for linting and formatting Python code. It's included in the dev dependencies.

```bash
# Install dev dependencies (includes ruff)
uv sync --all-packages --extra dev

# Check for linting errors
uv run ruff check packages/schemas packages/api

# Check and auto-fix linting errors
uv run ruff check --fix packages/schemas packages/api

# Format Python code
uv run ruff format packages/schemas packages/api

# Check formatting without making changes
uv run ruff format --check packages/schemas packages/api
```

### Type Checking (Pyrefly)

Pyrefly is a fast type checker for Python. It's included in the dev dependencies.

```bash
# Install dev dependencies (includes pyrefly)
uv sync --all-packages --extra dev

# Type check the schemas package
uv run --directory packages/schemas pyrefly check .

# Type check the api package
uv run --directory packages/api pyrefly check .

# Type check from workspace root (run in each package directory)
cd packages/schemas && uv run pyrefly check . && cd ../..
cd packages/api && uv run pyrefly check . && cd ../..
```

### Testing

```bash
# Run API tests
uv run --package techconnect-api pytest

# Run tests with coverage
uv run --package techconnect-api pytest --cov

# Run frontend unit tests
cd frontend && npm run test

# Run frontend end-to-end tests
cd frontend && npm run test:e2e
```

## Packages

### `packages/schemas`

SQLModel schemas for the TechConnect application. Can be used standalone to generate SQL DDL.

```bash
# Export schema to stdout
uv run --package techconnect-schemas export-schema --dialect postgresql

# Initialize database tables
uv run --package techconnect-schemas init-db
```

### `packages/api`

FastAPI API that uses the schemas package.

```bash
# Start development server (with auto-reload)
cd packages/api
uv run fastapi dev app/main.py

# Or from workspace root
uv run --package techconnect-api fastapi dev packages/api/app/main.py
```

## Docker Compose Deployment

A production-oriented Docker Compose stack is available for VPS deployments with multiple services running on the host. It builds the Angular frontend into an Nginx container, runs the FastAPI backend in a separate container, and persists PostgreSQL data in a named volume.

The web container is published on `127.0.0.1:${TECHCONNECT_HTTP_PORT}` so a host-level Nginx instance can front it without exposing the container port directly.

See [docs/docker-compose-deployment.md](docs/docker-compose-deployment.md) for setup and operations on a public VPS.

The production deployment at Hospital Ramón y Cajal (server HRCBIOMODELOS: access, users, backups, upgrades, certificate and how the server was set up) is documented in Spanish in [docs/despliegue-produccion-hospital.md](docs/despliegue-produccion-hospital.md).

## Development Workflow

1. **Make schema changes** in `packages/schemas/models/`
2. **Regenerate frontend types** with `uv run --package techconnect-schemas export-schema --format typescript --output frontend/src/app/generated/models.ts` or by running any frontend npm script
3. **Update the API** in `packages/api/app/` for CRUD, auth, or import/data-transfer workflows
4. **Export and apply** DDL to your database or run `uv run --package techconnect-schemas init-db`
5. **Validate both apps** with targeted API tests and frontend unit/e2e checks

## Adding a New Workspace Package

1. Create the package directory: `packages/my-package/`
2. Add a `pyproject.toml` with the package metadata
3. Update the root `pyproject.toml` to include it in members:

   ```toml
   [tool.uv.workspace]
   members = ["packages/api", "packages/schemas", "packages/my-package"]
   ```

4. Run `uv sync --all-packages`
