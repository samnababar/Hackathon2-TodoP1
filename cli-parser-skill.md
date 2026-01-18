---
name: cli-parser
description: Parses user console input into structured commands and arguments for Todo operations. Use for all CLI interactions.
---

# CLI Parser Skill

## Purpose
Parse raw user input (e.g., "add Buy milk - Groceries") into actionable commands, ensuring robust, user-friendly CLI.

## When to Use
- In main loop for routing user commands.
- Supports basic commands: add, delete, update, complete, view, quit.

## Guidelines (Strictly Follow)
- Commands are case-insensitive.
- Format: "add <title> - <description>" (description optional).
- "delete <id>", "update <id> <new_title> - <new_desc>", "complete <id>", "view".
- Validate: Missing args → helpful error prompt.
- Return dict: {'command': str, 'args': dict}.

## Parsing Rules
- Split on spaces; first word = command.
- For add/update: Everything before " - " = title; after = description.
- IDs as int.

## Examples
**Input**: "add Meeting with team - Discuss project at 2 PM"
**Output**: {'command': 'add', 'args': {'title': 'Meeting with team', 'description': 'Discuss project at 2 PM'}}

**Input**: "complete 3"
**Output**: {'command': 'complete', 'args': {'id': 3}}

**Invalid**: "add" → Error: "Please provide title and optional description."

## Adherence to Constitution
- Intuitive UX: Clear prompts/errors.
- Prep for bonuses: Add Urdu command aliases later (e.g., "kar lo" for complete).