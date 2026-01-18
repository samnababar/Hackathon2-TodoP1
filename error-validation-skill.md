---
name: error-validation
description: Validates inputs and handles errors gracefully across all Todo operations. Use to prevent crashes and provide feedback.
---

# Error Validation Skill

## Purpose
Centralize validation and error handling for robustness.

## When to Use
- Wrap around all CRUD and parsing operations.
- Enforce constitution's error handling principle.

## Guidelines (Strictly Follow)
- Raise custom exceptions or return error messages.
- User-friendly: "Task ID 999 not found. Current tasks: 1-5."
- Validate: title not empty, ID exists and int.

## Functions
- `validate_task_id(task_id: int, tasks: list) -> None`: Raise ValueError if invalid.
- `validate_title(title: str) -> None`: Raise if empty/None.

## Examples
**Invalid ID**: "Error: Task with ID 10 does not exist."
**Empty Title**: "Error: Task title cannot be empty."

## Adherence to Constitution
- No unhandled exceptions.
- Clean, readable messages.
- Reusable for API validation in Phase II.