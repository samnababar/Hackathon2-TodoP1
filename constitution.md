<!--
SYNC IMPACT REPORT
==================
Version Change: 1.0.0 (Initial ratification)
Modified Principles: N/A (Initial creation)
Added Sections:
  - Core Principles (6 principles)
  - Reusable Intelligence Assets
  - Development Workflow
  - Governance

Templates Requiring Updates:
  ✅ plan-template.md - Constitution Check section aligns with principles
  ✅ spec-template.md - User stories align with user focus principle
  ✅ tasks-template.md - Task organization supports TDD and modularity principles

Follow-up TODOs: None - All placeholders filled
-->

# Evolution of Todo - Phase I Constitution

## Core Principles

### I. Spec-Driven Development Only

**MUST** generate all code exclusively through spec-driven development using Claude Code. No manual coding permitted.

**Rationale**: Ensures reproducibility, traceability, and alignment with architectural intent. All code changes originate from refined specifications, creating a complete audit trail from requirements to implementation.

**Enforcement**:
- Reject any manual code submissions
- All features begin with `/sp.specify` command
- Refine specifications when output deviates from requirements
- Document all spec iterations in PHRs (Prompt History Records)

### II. Clean Code Standards (PEP 8 Compliance)

**MUST** adhere strictly to PEP 8 style guide with comprehensive type hints and modular class design.

**Requirements**:
- Type hints for all function signatures: `def add_task(title: str, description: str) -> int`
- Docstrings (Google style) for all public functions and classes
- Maximum line length: 88 characters (Black formatter standard)
- Modular classes with single responsibility (e.g., `TodoManager`, `CLIParser`, `DisplayFormatter`)
- Descriptive variable names: `task_id` not `tid`, `completed_tasks` not `ct`

**Rationale**: Maintains code readability, enables static type checking with mypy, and ensures consistency across the evolving codebase from Phase I (console) to Phase II (cloud-native AI).

**Enforcement**:
- Pre-commit hooks run Black, isort, mypy
- CI/CD pipeline fails on type errors or formatting violations
- Code reviews verify docstring completeness

### III. Reusable Intelligence Architecture

**MUST** leverage reusable skills and subagents for all operations to maximize modularity and earn bonus points.

**Required Skills** (reference these in all specs):
- `@scales/task-crud-skill.md` - All CRUD operations (add, delete, update, view, mark complete)
- `@scales/cli-parser-skill.md` - Command parsing and input routing
- `@scales/error-validation-skill.md` - Input validation and error handling
- `@scales/display-formatter-skill.md` - Console output formatting

**Required Subagents**:
- `@agents/domain-expert.md` - Logic review and domain modeling validation
- `@agents/reviewer.md` - Constitution compliance checks and code quality review

**Rationale**: Shifts role to system architect. Reusable intelligence components accelerate Phase II evolution and unlock +200 bonus points. Each skill encapsulates domain logic that can be adapted for API/web/mobile without rewriting.

**Enforcement**:
- All feature specs **MUST** reference applicable skills in Requirements section
- Reviewer subagent validates skill usage before implementation
- ADRs document architectural decisions about skill composition

### IV. User-Centric CLI Design

**MUST** prioritize intuitive user experience with clear prompts, helpful error messages, and progressive enhancement.

**Requirements**:
- Interactive prompts guide users: "Enter task title (or 'quit' to exit):"
- Error messages include actionable guidance: "Task ID 10 not found. Current tasks: 1-5. Use 'view' to see all."
- Command format examples shown on startup
- Consistent command structure: `<verb> <noun> [options]`
- **Bonus Preparation**: Design string literals for easy Urdu localization (+100 points)

**Examples**:
- Add: `add Buy milk - From grocery store`
- View: `view` or `view all` or `view completed`
- Complete: `complete 3`
- Quit: `quit` or `exit`

**Rationale**: Non-technical users should succeed on first attempt. Clear UX reduces support burden and enables future voice interface integration.

**Enforcement**:
- User acceptance testing scenarios in spec.md verify intuitive flows
- Error messages reviewed for clarity before implementation
- CLI prompts follow consistent tone (friendly, concise, action-oriented)

### V. Comprehensive Error Handling (Zero Crashes)

**MUST** validate all inputs and handle errors gracefully using `error-validation-skill.md`. No unhandled exceptions permitted.

**Requirements**:
- Validate task IDs exist before operations: `validate_task_id(task_id, tasks)`
- Validate titles non-empty: `validate_title(title)`
- Catch and convert exceptions to user-friendly messages
- Use try/except blocks with specific exception types (avoid bare `except:`)
- Log errors for debugging but show simplified messages to users

**Error Response Format**:
```
❌ Error: <What went wrong>
💡 Tip: <How to fix it>
```

**Rationale**: Maintains trust through reliability. Robustness in Phase I establishes patterns for API error handling in Phase II (HTTP status codes, error response schemas).

**Enforcement**:
- Integration tests verify error paths (invalid IDs, empty inputs, edge cases)
- Code reviews check for unhandled exceptions
- Error validation skill referenced in all CRUD operations

### VI. Test-Driven Development Discipline

**MUST** follow Red-Green-Refactor cycle when tests are explicitly requested in specifications.

**TDD Flow** (only when specs include test requirements):
1. **Red**: Write failing tests first (contract, integration, unit as specified)
2. **User Approval**: Confirm tests accurately reflect acceptance criteria
3. **Verify Failure**: Run tests, ensure they fail for the right reasons
4. **Green**: Implement minimum code to pass tests
5. **Refactor**: Clean up while maintaining green tests

**Test Organization**:
```
tests/
├── contract/       # API/CLI contract tests (interfaces)
├── integration/    # Multi-component workflows
└── unit/           # Individual function tests
```

**Rationale**: TDD prevents regression, documents expected behavior, and enables confident refactoring during Phase II evolution (database migration, API layer addition).

**Note**: Tests are **OPTIONAL** - only include when feature specifications explicitly request them. Many console apps may skip formal tests in favor of manual validation.

**Enforcement**:
- Tasks.md includes test tasks only if spec.md requests testing
- CI/CD runs test suite on every commit (when tests exist)
- Coverage reports identify untested critical paths (when tests exist)

## Reusable Intelligence Assets

All skills are located in `.claude/skills/` and **MUST** be referenced in specifications to enforce modularity and qualify for +200 bonus points.

### Task CRUD Skill
- **File**: `.claude/skills/task-crud/task-crud-skill.md`
- **Responsibility**: In-memory task storage (list of dicts), CRUD operations, auto-incrementing IDs
- **Functions**: `add_task()`, `delete_task()`, `update_task()`, `mark_complete()`, `get_all_tasks()`, `get_task()`
- **Phase II Evolution**: Swap storage backend to PostgreSQL/Firestore without changing interfaces

### CLI Parser Skill
- **File**: `.claude/skills/cli-parser/cli-parser-skill.md`
- **Responsibility**: Parse raw input into structured commands
- **Format**: Returns `{'command': str, 'args': dict}`
- **Phase II Evolution**: Add REST API endpoints while maintaining CLI parity

### Error Validation Skill
- **File**: `.claude/skills/error-validation/error-validation-skill.md`
- **Responsibility**: Input validation, user-friendly error messages
- **Functions**: `validate_task_id()`, `validate_title()`
- **Phase II Evolution**: Extend to API request validation (JSON schemas, auth checks)

### Display Formatter Skill
- **File**: `.claude/skills/display-formatter/display-formatter-skill.md`
- **Responsibility**: Format task lists for console output
- **Format**: Checkbox-style `[X]` or `[ ]`, ID, title, description
- **Phase II Evolution**: Generate JSON/HTML responses for web UI

## Scope

### In Scope (Phase I - Console Todo App)

**Basic Features** (Minimum Viable Product):
1. **Add Task**: Title (required) + Description (optional)
2. **Delete Task**: By ID
3. **Update Task**: Modify title and/or description by ID
4. **View Tasks**: List all with status indicators `[X]` completed, `[ ]` pending
5. **Mark Complete**: Toggle completion status by ID
6. **Quit**: Graceful exit

**Technical Constraints**:
- **Storage**: In-memory (Python list of dictionaries), no persistence
- **Interface**: Console/terminal only (stdin/stdout)
- **Data Structure**: `[{'id': int, 'title': str, 'description': str, 'completed': bool}]`
- **Dependency Management**: UV (fast Python package installer/resolver)

### Out of Scope (Deferred to Phase II+)

**Explicitly Excluded** (design must support future addition):
- Persistent storage (database, file system)
- Web interface or REST API
- User authentication/multi-user support
- Task categories, tags, priorities, due dates
- Search or filtering beyond view all
- Undo/redo functionality
- Cloud deployment or CI/CD pipelines

**Rationale**: Maintain focus on core functionality and architectural patterns. Modular design with skills ensures Phase II features integrate cleanly without rewrites.

### Technology Stack

- **Language**: Python 3.13+
- **Package Manager**: UV (replaces pip/poetry for speed)
- **Development Tool**: Claude Code with Spec-Kit Plus
- **Specification Framework**: Spec-Driven Development (SDD-RI)
- **Platform**: Cross-platform (Linux/macOS/WSL 2 on Windows)
- **Version Control**: Git with feature branches (`###-feature-name`)

**WSL 2 Note**: Windows users must use Windows Subsystem for Linux 2 for UV and Python environment consistency.

## Development Workflow

All development follows the Spec-Driven Development workflow enforced by Spec-Kit Plus commands.

### Feature Development Lifecycle

1. **Specify** (`/sp.specify`): Create `specs/<feature>/spec.md` with user stories, acceptance criteria, requirements
2. **Plan** (`/sp.plan`): Generate `specs/<feature>/plan.md` with architecture, technical decisions, project structure
3. **Task Breakdown** (`/sp.tasks`): Produce `specs/<feature>/tasks.md` with dependency-ordered, testable tasks
4. **Implement** (`/sp.implement`): Execute tasks, referencing skills and running tests (if specified)
5. **Review** (Reviewer subagent): Verify constitution compliance, skill usage, code quality
6. **Document** (`/sp.adr`): Record architectural decisions if significance criteria met
7. **Record** (`/sp.phr`): Create Prompt History Record for learning and traceability

### Branching Strategy

- **Main Branch**: `main` - Production-ready code only
- **Feature Branches**: `###-feature-name` - Numbered (e.g., `001-add-task`, `002-view-tasks`)
- **Commits**: Small, atomic, referencing task IDs (`T001: Initialize project structure`)

### Constitution Check Gates

Every feature plan (`plan.md`) **MUST** pass Constitution Check before implementation:

**Pre-Research Gate** (before Phase 0):
- [ ] Feature references applicable skills (task-crud, cli-parser, error-validation, display-formatter)
- [ ] User stories are independently testable
- [ ] Requirements specify error handling expectations

**Pre-Implementation Gate** (after Phase 1 design):
- [ ] Code structure follows PEP 8 and type hints specified
- [ ] Error validation skill integrated for all inputs
- [ ] No manual coding planned (all via spec refinement)
- [ ] Modular classes designed (e.g., TodoManager, CLIParser)

**Failure Handling**: If gates fail, refine spec.md and regenerate plan.md. Do not proceed to implementation.

## Governance

### Amendment Procedure

1. **Proposal**: Identify constitutional conflict or missing principle
2. **Documentation**: Create ADR documenting need, options, tradeoffs
3. **Approval**: User (project owner) must explicitly consent
4. **Migration**: Update constitution, propagate to templates (plan, spec, tasks)
5. **Version Bump**: Increment `CONSTITUTION_VERSION` per semantic versioning
   - **MAJOR**: Principle removal or redefinition (breaking change)
   - **MINOR**: New principle added or material expansion
   - **PATCH**: Clarifications, wording fixes, typo corrections

### Versioning Policy

- **Version Format**: MAJOR.MINOR.PATCH (e.g., 1.0.0, 1.1.0, 1.1.1)
- **Ratification Date**: Date of initial approval (below)
- **Last Amended Date**: Date of most recent approved change
- **Template Sync**: All amendments trigger template consistency checks

### Compliance Review

**Every Specification** must begin with:
```
Adhering to Constitution Principles:
- Spec-Driven Development Only (Principle I)
- Clean Code Standards (Principle II)
- Reusable Intelligence (Principle III)
- [... list applicable principles]
```

**Reviewer Subagent** (`@agents/reviewer.md`) checks for:
- Ignored skills (e.g., manual CRUD instead of task-crud-skill)
- PEP 8 violations or missing type hints
- Unhandled errors or missing validation
- Constitution principle deviations

**Enforcement Escalation**:
1. Automated checks (linting, type checking) fail CI/CD
2. Reviewer subagent flags violations in code review
3. Non-compliant specs rejected before implementation
4. Repeated violations trigger constitution amendment discussion

### Architectural Decision Records (ADRs)

**When to Create**: Decisions meeting **all three criteria**:
1. **Impact**: Long-term consequences (framework choice, data model, security approach)
2. **Alternatives**: Multiple viable options considered
3. **Scope**: Cross-cutting, influences system design

**Suggestion Format** (never auto-create):
```
📋 Architectural decision detected: [Brief description]
   Document reasoning and tradeoffs? Run `/sp.adr [decision-title]`
```

**Examples Requiring ADRs**:
- Choosing in-memory list vs. SQLite for Phase I storage
- CLI parser design (regex vs. split-based vs. library like `argparse`)
- Error handling strategy (exceptions vs. result types)

**Storage**: `history/adr/###-decision-title.md`

### Prompt History Records (PHRs)

**Mandatory Creation**: After every user prompt/command execution

**Routing** (all under `history/prompts/`):
- Constitution updates → `history/prompts/constitution/`
- Feature-specific → `history/prompts/<feature-name>/`
- General queries → `history/prompts/general/`

**Contents**: Full verbatim user input (no truncation), key assistant output, metadata (stage, date, model, files changed, tests run)

**Purpose**: Learning, traceability, debugging spec iterations

### Bonus Integration Strategy

**Reusable Intelligence Bonus** (+200 points):
- Use all four skills (task-crud, cli-parser, error-validation, display-formatter) from start
- Reference skills explicitly in every spec.md Requirements section
- Document skill interactions in plan.md Architecture section

**Urdu Support Bonus** (+100 points - Phase II):
- Design string literals in constants/config for easy translation
- CLI parser supports Urdu command aliases (`view` → `دیکھیں`)
- Display formatter handles RTL (right-to-left) text rendering

**Voice Interface Bonus** (Phase III):
- Display formatter generates speech-friendly text (e.g., "Task 1: Buy milk. Status: Not completed.")
- CLI parser extends to natural language ("remind me to call mom")

### Success Metrics

**Constitution Adherence**:
- ✅ 100% of code generated via spec-driven development (no manual edits)
- ✅ 0 unhandled exceptions in production usage
- ✅ All 4 reusable skills referenced in feature specs
- ✅ PEP 8 compliance: 100% (verified by Black + mypy)

**User Experience**:
- ✅ 90%+ users complete add/view/complete tasks on first attempt (acceptance testing)
- ✅ Error messages provide actionable guidance (manual review)

**Documentation**:
- ✅ PHR created for every user interaction
- ✅ ADRs capture all significant decisions (3-criteria test)

---

**Version**: 1.0.0 | **Ratified**: 2025-12-31 | **Last Amended**: 2025-12-31

**Guidance File**: `.claude/CLAUDE.md` for runtime development instructions with Claude Code.
