
---
name: display-formatter
description: Formats task lists and outputs for clean console display. Use for all view operations.
---

# Display Formatter Skill

## Purpose
Provide consistent, readable output formatting for tasks.

## When to Use
- After view, add, update, delete, complete.
- Show ID, status ([ ] or [X]), title, description.

## Guidelines (Strictly Follow)
- Table-like format or numbered list.
- Handle empty list: "No tasks yet! Add one with 'add <title> - <desc>'"
- Truncate long descriptions if needed.

## Example Output
- Buy milk - From store
- Call mom - Wish happy birthday


## Adherence to Constitution
- User-friendly indicators.
- Prep for voice bonus: Generate text suitable for reading aloud.
- Reusable for web UI tables in Phase II.