# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

The tools live in the project virtualenv. Unless it is active, prefix every `make` and `pytest` command with `uv run`: `uv run make lint`, `uv run pytest tests/api/test_users.py::TestCreateUsers::test_user_registered`.

```bash
uv sync --all-groups          # install all dependencies
docker compose up -d          # start Postgres (5436), test Postgres (5437), RabbitMQ (5672)

make run_app                  # uvicorn on port 8005 with reload
make migrate                  # alembic upgrade head
make migration MSG='...'      # autogenerate an Alembic revision (never write migrations by hand)

make lint                     # ruff format + ruff check --fix
make lint-no-format           # ruff check (no write) + mypy
make typecheck                # mypy only

make test                     # pytest with coverage (requires docker compose up -d)
pytest tests/api/test_users.py::TestCreateUsers::test_user_registered   # run a single test

uv run pre-commit install     # install hooks once per clone
```

Tests expect Postgres on `localhost:5437`, RabbitMQ on `localhost:5672`, and spin up a MinIO Testcontainer for S3.

## Architecture

Features live in `app/apps/<domain>/`, shared code in `app/core/`. Copy the shape from `app/apps/genres/` (plain CRUD) or `app/apps/users/` (with a use case). The rules for each layer are in the `fastapi-service` and `create-repository` skills.

- A route that coordinates several services goes through `use_cases/` (create a user, send an email, publish a message). Otherwise it calls the service directly.
- Settings come from the `get_settings()` dependency; never read `.env` directly.
- Services raise the domain exceptions from `app/core/exceptions.py`, and routes turn them into `HTTPException`. There is no global handler.
- Routes get the broker from the `get_rabbit_broker` dependency.
- RabbitMQ consumers live in `app/apps/consumers/` and are registered in `app/main.py` as routers.

## Tests

The patterns are in the `testing-rules-styles` skill.

- Tests use the real Postgres on port 5437: never mock the database. Alembic migrates it up and down once per session, and the `session` fixture rolls back every test.
- `mock_broker` replaces RabbitMQ; S3 is a real MinIO container.
- Inherit `TestBaseDBClass`, `TestBaseClientClass` or `TestBaseClientDBClass` from `tests/conftest.py`.
- `tests/factory_models/factories.py` builds objects in memory, `tests/factory_helpers/factories_creators.py` inserts rows.
- Assert both the status code and the body of error responses.

## How much to check

- Run the tests for what you changed, once. Run the whole suite (`uv run make test`) once, at the very end.
- Do not benchmark, compare old and new behaviour, or rerun tests that passed unless I ask.
- Do what I asked. If you notice something else worth doing, list it at the end and leave it alone.
- If a bug is hard to reproduce or the change is risky, such as a data migration, check as much as it takes.

## Code conventions

- Python 3.12+; no `from __future__ import annotations` unless actually needed.
- `StrEnum` for all enums; keep them in `app/core/enums.py` or the domain's `enums.py`.
- Pydantic v2: `ConfigDict`, `model_config` after fields. Optional fields: `field: str | None = Field(default=None)`. Required constrained fields: `field: str = Field(max_length=64)`. Never use `...` as a positional default. Use `| None` not `Optional`.
- `list[T]` not `List[T]` in type hints.
- `String(n)` column lengths must be a multiple of 2.
- No module-level clients, connections or other shared mutable state: create them in an `@lru_cache` factory and inject it with `Depends`, so tests can override them. Module-level constants are fine.
- Protected methods at the end of the class.
- f-strings for all string formatting.
- Always validate payload data and filters; ask if scope is unclear.
- Line length 120; single-quoted strings (enforced by Ruff).