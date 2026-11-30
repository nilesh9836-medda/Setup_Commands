# FastAPI Backend Setup

## Linux

- Step 1 :

```bash
mkdir backend && cd backend
```

- Step 2 :

```bash
uv init --bare
```

- Step 3 :

```bash
uv venv
```

- Step 4 :

```bash
uv add "fastapi[standard]" sqlalchemy asyncpg alembic pydantic-settings
```

- Step 5 :

```bash
mkdir -p app/{api,core,db,models,schemas}
```

- Step 6 :

```bash
touch app/__init__.py
touch app/api/__init__.py
touch app/core/__init__.py
touch app/db/__init__.py
touch app/models/__init__.py
touch app/schemas/__init__.py
```

- Step 7 : Check Folder Structure

```bash
backend/
│
├── .venv/
├── app/
│   ├── __init__.py
│   ├── api/
│   │   └── __init__.py
│   ├── core/
│   │   └── __init__.py
│   ├── db/
│   │   └── __init__.py
│   ├── models/
│   │   └── __init__.py
│   └── schemas/
│       └── __init__.py
│
├── main.py
├── pyproject.toml
└── uv.lock
```

- Step 1 :

```bash
tree -L 3
```
