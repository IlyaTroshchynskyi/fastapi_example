# Imports

Put every import at the top of the file, after the module docstring. An import inside a function hides the dependency from the reader, and it usually covers up a circular import: fix that by moving the shared code to `app/core/`.

One exception: `tests/conftest.py` imports `app.main` inside the `app` fixture. Importing it reads `Settings`, and `pytest_configure` has to set the test environment first. With that import at the top of the file, the tests take `DATABASE_URL` from `.env` and run `alembic downgrade base` on the development database.

Ruff sorts the imports: run `uv run make lint`.
