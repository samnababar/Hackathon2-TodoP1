---
name: task-crud
description: Handles create, read, update, delete, and completion operations for Todo tasks in a modular, reusable way. Use for all task data logic in Phase I and beyond.
---

# Task CRUD Skill

## Purpose
This skill provides reusable functions/classes for managing Todo tasks. It ensures consistent data handling (e.g., auto-ID, validation) and is designed to evolve (in-memory now, persistent later).

## When to Use
- Always for adding, deleting, updating, viewing, or marking tasks complete.
- Reference in all feature specs to enforce modularity and earn reusable intelligence bonus.

## Guidelines (Strictly Follow)
- Use a list of dictionaries for storage: [{'id': int, 'title': str, 'description': str, 'completed': bool}].
- Auto-increment IDs starting from 1.
- Include type hints and docstrings in generated code.
- Handle edge cases: invalid ID → raise ValueError with clear message; empty list on view → "No tasks".

## Core Functions to Implement
- `add_task(title: str, description: str) -> int`: Append task, return new ID.
- `delete_task(task_id: int) -> None`: Remove by ID.
- `update_task(task_id: int, title: str | None, description: str | None) -> None`: Update fields if provided.
- `mark_complete(task_id: int, completed: bool = True) -> None`: Toggle status.
- `get_all_tasks() -> list[dict]`: Return full list.
- `get_task(task_id: int) -> dict`: Return single task or raise error.

## Examples
**Add Task**:
Input: title="Buy milk", description="From store"
Output: Appends {'id': 1, 'title': 'Buy milk', 'description': 'From store', 'completed': False}, returns 1

**View Tasks**:
Output: Formatted list with ID, title, description, [X] if completed.

## Adherence to Constitution
- Follow clean code: PEP 8, type hints.
- No manual deviations—refine spec if output wrong.
- Prepare for Phase II: Design storage as swappable (e.g., via class attribute).