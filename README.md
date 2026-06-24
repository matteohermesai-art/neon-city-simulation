# Neon City Simulation Engine

A cyberpunk-themed city simulation engine built with Python, AsyncIO, FastAPI, and PostgreSQL.

## Features

- **Grid-based city simulation** with configurable dimensions
- **Autonomous agents**: citizens, hackers, corporations, and police
- **Virtual economy** with currency, markets, and transactions
- **Event system** with real-time event generation and propagation
- **Replay system** to record and replay simulation runs
- **REST API** for controlling and monitoring the simulation
- **Background worker** for scheduled simulation ticks

## Tech Stack

- Python 3.11+ with AsyncIO
- FastAPI for the REST API
- SQLAlchemy 2.0 + asyncpg for async database access
- PostgreSQL 16
- Alembic for database migrations
- structlog for structured logging
- Docker & Docker Compose for containerization

## Quick Start

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Start the services:
   ```bash
   make up
   ```

3. Initialize the database:
   ```bash
   make init-db
   ```

4. (Optional) Seed the database:
   ```bash
   make seed
   ```

5. Open the API docs:
   ```
   http://localhost:8000/docs
   ```

## Available Make Targets

| Target      | Description                              |
|-------------|------------------------------------------|
| `up`        | Start all Docker services                |
| `down`      | Stop all Docker services                 |
| `init-db`  | Initialize DB and run migrations         |
| `migrate`   | Run database migrations                  |
| `seed`      | Seed the database with initial data      |
| `test`      | Run the test suite                       |
| `test-cov`  | Run tests with coverage report           |
| `lint`      | Lint source and test code                |
| `replay`    | Run the replay CLI                       |
| `run`       | Run the API locally (without Docker)     |

## Project Structure

```
neon-city/
├── src/
│   ├── engine/       # Simulation engine (grid, world, tick, replay)
│   ├── agents/       # Agent types (citizen, hacker, corporation, police)
│   ├── economy/      # Economy (market, currency, transactions)
│   ├── events/       # Event system (bus, types, generators)
│   ├── persistence/  # Database models and repositories
│   ├── api/          # FastAPI app and routes
│   ├── worker/       # Background scheduler
│   └── logging/      # Structured logging
├── tests/            # Test suite
├── scripts/          # Utility scripts
├── alembic/          # Database migrations
└── docker-compose.yml
```

## Configuration

All configuration is done via environment variables (see `.env.example`):

| Variable                | Default                          | Description                |
|-------------------------|----------------------------------|----------------------------|
| `DATABASE_URL`          | postgresql+asyncpg://neon:neon@db:5432/neoncity | PostgreSQL connection URL |
| `GRID_WIDTH`            | 100                              | City grid width            |
| `GRID_HEIGHT`           | 100                              | City grid height           |
| `TICK_INTERVAL_SECONDS` | 1.0                              | Simulation tick interval   |
| `LOG_LEVEL`             | info                             | Logging level              |
| `SEED`                  | 42                               | Random seed for reproducibility |
