# FastAPI

## Installation

```bash
uv add "fastapi[standard]"
```

## Example

### Create it

Create a file main.py with:

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"Hello": "World"}


@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "q": q}

```

### Run it

Run the server with:

```bash
uv run fastapi dev
```

### Check it

Open your browser at [http://127.0.0.1:8000/items/5?q=somequery](http://127.0.0.1:8000/items/5?q=somequery)

You will see the JSON response as:

```json
{"item_id": 5, "q": "somequery"}
```
