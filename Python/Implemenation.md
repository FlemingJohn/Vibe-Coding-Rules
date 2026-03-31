# Implementation Rules — Python

Paste this at the top of every AI prompt session.
All names are under my control — follow these rules exactly, no exceptions.

---

## What You Must Show Me Before Writing Any Code

Output the plan **file by file**. Every file is one complete block.
Show everything that lives in that file together — imports, classes, attributes,
`__init__`, functions, local variables inside each function, logic, and loggers.

If the project uses a database, show the schema first.
If the project uses environment variables, show them first.

---

## Plan Format

---

### STEP 0 — Environment Variables (if any)

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ENV VARIABLES (.env)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  - VAR_NAME   : type  → what it holds, where it is used
  - VAR_NAME   : type  → what it holds, where it is used
```

---

### STEP 1 — Database Schema (if any)

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DATABASE SCHEMA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  TABLE: table_name
    - column_name : SQL_TYPE  PK / NOT NULL / DEFAULT x  → what it stores
    - column_name : SQL_TYPE  NOT NULL                   → what it stores
```

---

### STEP 2 — File by File

Use this exact block for every file:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FILE: filename.py
PURPOSE: what this file is responsible for
IMPORTS:
  - stdlib   : module, module
  - internal : .other_module.ClassName
  - third    : package
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  CLASS: ClassName
  PURPOSE: what this class represents
  CLASS ATTRIBUTES:
    - attribute_name : type  → what it holds

    ├── __init__(self, arg: type, arg: type) -> None
    │   PURPOSE: constructs the class, sets all instance attributes
    │   LOCAL VARIABLES:
    │     none (args assigned directly to self)
    │   LOGIC FLOW:
    │     1. self._attribute = arg
    │     2. self._attribute = arg
    │   LOGGER:
    │     - logger.debug(...) → "ClassName initialised with %s", arg   on init
    │   RETURNS:
    │     - None

    ├── FUNCTION: method_name(arg: type) -> return_type
    │   PURPOSE: one line description
    │   LOCAL VARIABLES:
    │     - variable_name : type  → what it holds, where it comes from
    │   LOGIC FLOW:
    │     1. what happens first
    │     2. what is checked or computed
    │     3. what is returned or raised
    │   LOGGER:
    │     - logger.info(...)      → "message"   when this fires
    │     - logger.warning(...)   → "message"   when this fires
    │     - logger.exception(...) → "message"   in except block
    │   RETURNS:
    │     - success → what value or object
    │     - failure → what exception is raised
```

---

### STEP 3 — Overall Codebase Flow

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
OVERALL CODEBASE FLOW
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [entry]   filename.py
       ↓ calls
  [layer]   ClassName.method_name(args)
       ↓ calls
  ...

  LOGGER TRAIL — happy path in execution order:
    1. filename.py  → logger.level  "message"
    2. filename.py  → logger.level  "message"

  ERROR TRAIL:
    - ErrorType → which file catches → what it logs → what it returns

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WAITING — reply OK to generate code, RENAME X or CHANGE X to adjust.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

---

---

# Naming Rules

## File names
- `snake_case` — `user_service.py`, `invoice_parser.py`
- Never: `utils.py` `helpers.py` `misc.py` `common.py`
- Tests: `test_task_service.py` — Config: `db_config.py`

## Class names — PascalCase with role suffix

| Suffix | Role |
|---|---|
| `Service` | business logic |
| `Repository` | DB access |
| `Handler` | request / event handling |
| `Parser` | input parsing |
| `Validator` | input validation |
| `Builder` | object construction |
| `Manager` | lifecycle |
| `Client` | external API wrapper |
| `Config` | configuration |
| `Error` | custom exceptions |

## Function names — snake_case, starts with a verb

| Action | Verb |
|---|---|
| Read one | `get_` |
| Read many | `list_` |
| Create | `create_` |
| Save to DB | `save_` |
| Modify | `update_` |
| Remove | `delete_` |
| Send | `send_` |
| Convert | `parse_` |
| Check bool | `is_` `has_` `can_` |
| Validate | `validate_` |

## Variable names
- `snake_case`, full words — `user_id`, `retry_count`, `clean_title`
- Constants: `UPPER_SNAKE_CASE` — `MAX_RETRIES`, `BASE_URL`
- Booleans: `is_active`, `has_error`, `should_retry`
- Collections: plurals — `users`, `task_ids`, `task_dicts`
- Private: `self._cache`, `self._db_path`
- No single letters except loop counters
- No type suffixes: ❌ `user_list` ✅ `users`

## Imports — always grouped in this order
```python
# 1. stdlib
import logging
import sqlite3
from datetime import datetime

# 2. third party
from dotenv import load_dotenv

# 3. internal
from .task_model import Task
from .errors import NotFoundError, DatabaseError
```

## __init__ — always explicit
- Every class has an explicit `__init__`
- All injected dependencies assigned to `self._name` (private)
- Always logged with `logger.debug` on init

## Logger — always this, nothing else
```python
import logging
logger = logging.getLogger(__name__)
```
- Named `logger` — never `log` `LOG` `LOGGER` `l`
- Always `__name__` — never a hardcoded string
- Module level — never inside a function or class
- Never `print()` for runtime output
- Always `%` formatting — never f-strings
- Always `logger.exception()` inside `except` blocks

## DB schema rules
- Column names: `snake_case`
- Booleans stored as `INTEGER` (0/1) in SQLite
- Timestamps stored as `TEXT` in ISO format
- Always `AUTOINCREMENT` on primary keys
- Always `NOT NULL` unless explicitly nullable
