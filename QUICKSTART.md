# 🚀 Quick Start - Console Todo App (Phase I)

## Status: ✅ PHASE I COMPLETE

---

## 📦 Installation (Windows with WSL 2)

```bash
# Step 1: Open WSL Ubuntu terminal
wsl

# Step 2: Navigate to project
cd ~/TODO-HACKATHONE-PHASE-1-main

# Step 3: Create virtual environment (optional)
python3 -m venv .venv
source .venv/bin/activate

# Step 4: Run the app
python3 src/main.py
```

---

## ⌨️ Commands Quick Reference

| Command | Format | Example |
|---------|--------|---------|
| **Add** | `add <title> - <desc>` | `add Buy milk - From store` |
| **View** | `view` | `view` |
| **Complete** | `complete <id>` | `complete 1` |
| **Update** | `update <id> <title> - <desc>` | `update 1 Buy milk - From market` |
| **Delete** | `delete <id>` | `delete 1` |
| **Quit** | `quit` or `exit` | `quit` |

---

## 🎯 Features Implemented

✅ **Add Tasks** - Create tasks with title + optional description  
✅ **View Tasks** - List all tasks with checkbox status  
✅ **Mark Complete** - Toggle task completion  
✅ **Update Tasks** - Modify title and description  
✅ **Delete Tasks** - Remove tasks permanently  
✅ **Exit Gracefully** - Quit with farewell message  

---

## 📊 Project Structure

```
src/
├── main.py              # CLI orchestration
├── todo_manager.py      # Task CRUD operations
├── cli_parser.py        # Command parsing
├── error_validator.py   # Input validation
├── display_formatter.py # Output formatting
└── constants.py         # Message strings

specs/
└── 001-todo-phase-i/
    ├── spec.md          # Feature specification
    ├── plan.md          # Implementation plan
    └── tasks.md         # Task breakdown

history/prompts/        # Development records
```

---

## 🧪 Example Session

```
Welcome to Todo CLI!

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

> update 2 Call dentist - Next Tuesday
✅ Task 2 updated: Call dentist

> delete 1
✅ Task 1 deleted

> view
[ ] 2. Call dentist - Next Tuesday

> quit
Goodbye! Your tasks are cleared (in-memory only).
```

---

## ⚙️ System Requirements

- **Python**: 3.13+
- **OS**: Linux, macOS, or WSL 2 on Windows
- **Dependencies**: None (standard library only)
- **Storage**: In-memory (no persistence)

---

## 🏗️ Architecture

**Modular Skills-Based Design** (4 Wrapper Classes):

1. **TodoManager** - Task CRUD operations
2. **CLIParser** - Command parsing logic
3. **ErrorValidator** - Input validation
4. **DisplayFormatter** - Output formatting
5. **main.py** - Orchestration only (no business logic)

---

## 📚 Documentation

- **README.md** - Full setup guide and features
- **CLAUDE.md** - AI development workflow
- **VERIFICATION_REPORT.md** - Complete compliance report
- **specs/001-todo-phase-i/** - Technical specifications
- **history/prompts/** - Development decision records

---

## ❓ Troubleshooting

**Q: Command not recognized**  
A: Commands are case-insensitive. Try lowercase: `add`, `view`, `complete`, etc.

**Q: Task ID not found**  
A: Use `view` to see all current task IDs. IDs are never reused after deletion.

**Q: Data lost after exit**  
A: Tasks are stored in-memory only. Data is cleared when the app closes.

**Q: Unicode characters not displaying**  
A: Set encoding: `export PYTHONIOENCODING=utf-8`

---

## 📝 Compliance

✅ Follows Constitution Principles (I-VI)  
✅ Spec-Driven Development (no manual coding)  
✅ Clean Code Standards (PEP 8, type hints)  
✅ Reusable Intelligence (4 skills integrated)  
✅ User-Centric CLI Design  
✅ Comprehensive Error Handling  

---

## 🎓 Project Info

**Created**: December 31, 2025  
**Version**: 0.1.0 (Phase I)  
**Python**: 3.13+  
**Status**: ✅ Phase I Complete  

---

**For full details, see**: `VERIFICATION_REPORT.md`
