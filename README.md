# Console Todo Application - Phase I

**Adhering to Constitution Principles** (`.specify/memory/constitution.md` v1.0.0):
- Spec-Driven Development Only (Principle I)
- Clean Code Standards - PEP 8, Type Hints (Principle II)
- Reusable Intelligence - 4 Skills Integration (Principle III)
- User-Centric CLI Design (Principle IV)
- Comprehensive Error Handling (Principle V)
- Test-Driven Development (Principle VI - Manual validation)

---

## Overview

In-memory Python 3.13+ console Todo application with 5 basic operations:
- **Add** task with title and optional description
- **View** all tasks with completion status
- **Complete** tasks by ID (toggle)
- **Update** task title/description
- **Delete** tasks permanently

Plus graceful **Exit** functionality.

---

## Prerequisites

- **Python 3.13+** installed
- **UV** package manager (optional, recommended)
- **Platform**: Linux, macOS, or WSL 2 on Windows

---

## Installation

```bash
# Clone the repository
git clone <repository-url>
cd todo-hacthone

# No external dependencies needed (standard library only)
# Optional: Install dev tools for code quality
pip install black isort mypy
```

---

## Running the Application

```bash
# Run directly with Python
python src/main.py

# Or with UV (if configured)
uv run python src/main.py
```

---

## Available Commands

| Command | Format | Description |
|---------|--------|-------------|
| `add` | `add <title> - <description>` | Add new task (description optional) |
| `view` | `view` | Display all tasks with checkbox status |
| `complete` | `complete <id>` | Toggle task completion status |
| `update` | `update <id> <title> - <desc>` | Update task details |
| `delete` | `delete <id>` | Permanently remove task |
| `quit` / `exit` | `quit` or `exit` | Gracefully exit application |

**Note**: Commands are case-insensitive. IDs are never reused after deletion.

---

## Example Session

```
Welcome to Todo CLI! Available commands: add, view, complete, update, delete, quit
Commands: add <title> - <desc> | view | complete <id> | update <id> <title> - <desc> | delete <id> | quit

> add Buy milk - From grocery store
✅ Task 1 added: Buy milk

> add Call dentist
✅ Task 2 added: Call dentist

> view
[ ] 1. Buy milk - From grocery store
[ ] 2. Call dentist

> complete 1
✅ Task 1 marked complete!

> view
[X] 1. Buy milk - From grocery store
[ ] 2. Call dentist

> update 2 Call dentist for appointment - Schedule for next week
✅ Task 2 updated: Call dentist for appointment

> delete 1
✅ Task 1 deleted

> view
[ ] 2. Call dentist for appointment - Schedule for next week

> quit
Goodbye! Your tasks are cleared (in-memory only).
```

---

## Error Handling

All errors use the format: `❌ Error: <issue>` followed by `💡 Tip: <guidance>`

Examples:
```
> add
❌ Error: Task title cannot be empty.
💡 Tip: Use format 'add <title> - <description>'

> complete 99
❌ Error: Task ID 99 not found. Current tasks: 1-5.
💡 Tip: Use 'view' to see all tasks

> unknown_command
❌ Error: Unknown command.
💡 Tip: Available: add, view, complete, update, delete, quit
```

---

## Architecture

**Modular Skills-Based Design** (Constitution Principle III):

- `src/constants.py` - String literals (Urdu localization prep)
- `src/error_validator.py` - Wraps `@scales/error-validation-skill.md`
- `src/display_formatter.py` - Wraps `@scales/display-formatter-skill.md`
- `src/todo_manager.py` - Wraps `@scales/task-crud-skill.md`
- `src/cli_parser.py` - Wraps `@scales/cli-parser-skill.md`
- `src/main.py` - Orchestration only (NO business logic)

---

## Data Model

```python
Task = {
    "id": int,              # Auto-increment, never reused
    "title": str,           # 1-500 chars, required
    "description": str,     # 0-1000 chars, optional
    "completed": bool       # Defaults to False
}

# Storage: In-memory list (cleared on exit)
tasks: list[dict] = []
```

---

## Limitations (Phase I - In-Memory Only)

- ❌ No persistent storage (tasks lost on exit)
- ❌ Single-user, single-session only
- ❌ No web interface or API
- ❌ No categories, tags, priorities, due dates
- ❌ No search/filtering beyond view all
- ❌ No undo/redo

**Phase II Evolution Path** (Future): Database persistence, REST API, multi-user support, Urdu localization.

---

## Code Quality

**PEP 8 Compliance** (Constitution Principle II):
```bash
# Format code
black src/

# Sort imports
isort src/

# Type check
mypy src/
```

All files must pass with 0 errors.

---

## Troubleshooting

**Issue**: `ModuleNotFoundError: No module named 'src'`
**Solution**: Run from project root: `python src/main.py` (not `cd src && python main.py`)

**Issue**: Unicode/Urdu characters not displaying
**Solution**: Ensure terminal supports UTF-8. Windows users: Use WSL 2 or Windows Terminal.

**Issue**: Tasks disappear after closing
**Solution**: Expected behavior (in-memory only). Phase II will add persistence.

---

## Constitution Reference

Full project governance: `.specify/memory/constitution.md`

**Bonus Qualifications**:
- ✅ +200 points: Reusable Intelligence (all 4 skills integrated)
- ✅ +100 points: Urdu Support Prep (constants structure, future localization)

---

## Project Structure

```
todo-hacthone/
├── src/
│   ├── __init__.py
│   ├── main.py                    # CLI loop orchestration
│   ├── constants.py               # String literals (Urdu prep)
│   ├── todo_manager.py            # Task CRUD operations
│   ├── cli_parser.py              # Command parsing
│   ├── error_validator.py         # Input validation
│   └── display_formatter.py       # Output formatting
├── specs/
│   └── 001-todo-phase-i/
│       ├── spec.md                # Feature specification
│       ├── plan.md                # Implementation plan
│       └── tasks.md               # Task breakdown
├── .specify/
│   └── memory/
│       └── constitution.md        # Project constitution v1.0.0
├── .gitignore
├── pyproject.toml                 # Project config (Black, isort, mypy)
└── README.md                      # This file
```

---

## License

Educational project for Governor Sindh IT Course Q4 - Hackathon submission.

---

## Contributing

This is a Phase I educational project. Contributions deferred to Phase II.

For issues or questions, refer to project constitution and specifications in `specs/001-todo-phase-i/`.
