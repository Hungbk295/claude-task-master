# Claude Code Instructions for Task Master AI

> **Version**: 0.40.1 | **Last Updated**: January 2026
>
> This document provides comprehensive guidance for AI assistants (Claude, Cursor, etc.) working on the Task Master AI codebase.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Architecture](#codebase-architecture)
3. [Development Guidelines](#development-guidelines)
4. [Testing Strategy](#testing-strategy)
5. [Common Workflows](#common-workflows)
6. [Task Master Usage](#task-master-usage)

---

## Project Overview

**Task Master AI** is a sophisticated task management system designed for AI-driven development. It helps developers and AI assistants break down complex projects into manageable tasks, track progress, and maintain context across development sessions.

### Key Features

- **PRD Parsing**: Convert Product Requirements Documents into structured task hierarchies
- **AI-Powered Task Management**: Intelligent task breakdown and complexity analysis
- **Multiple Interfaces**: CLI, MCP Server, VS Code Extension (future)
- **Workflow Automation**: TDD autopilot, git integration, test execution
- **Cloud Sync**: Optional Supabase integration for team collaboration

### Technology Stack

- **Language**: TypeScript (strict mode, ES2022+)
- **Module System**: ESM (ES Modules)
- **Monorepo**: Turborepo + npm workspaces
- **Testing**: Vitest (packages), Jest (legacy root)
- **Build Tool**: tsdown
- **Package Manager**: npm 10.9.2+
- **Node Version**: 20.0.0+

---

## Codebase Architecture

### Monorepo Structure

```
claude-task-master/
├── packages/               # Internal packages
│   ├── tm-core/           # 🎯 Core business logic (THE SOURCE OF TRUTH)
│   ├── tm-bridge/         # API bridge for cloud sync
│   ├── tm-profiles/       # User profile management
│   ├── build-config/      # Shared build configuration
│   ├── ai-sdk-provider-grok-cli/  # xAI Grok provider
│   └── claude-code-plugin/# Claude Code plugin
├── apps/                  # Applications (thin presentation layers)
│   ├── cli/              # Command-line interface
│   ├── mcp/              # MCP server for AI integration
│   ├── docs/             # Mintlify documentation site
│   └── extension/        # VS Code extension (in development)
├── src/                  # Legacy code (being migrated to packages/)
├── scripts/              # Build and utility scripts
├── tests/                # Root-level integration tests
├── .taskmaster/          # Task Master's own task management
├── .changeset/           # Changesets for versioning
└── .github/              # CI/CD workflows
```

### Architecture Principles

**1. Domain-Driven Design (DDD)**

The codebase follows DDD principles with clear domain boundaries:

- **Core Domain** (`@tm/core`): All business logic, domain models, services
- **Application Layer** (`@tm/cli`, `@tm/mcp`): Thin presentation/orchestration
- **Infrastructure**: Storage adapters, API clients, external integrations

**2. Clean Architecture Layers**

```
┌─────────────────────────────────────────┐
│   Presentation Layer (CLI, MCP, UI)    │  ← Thin, no business logic
├─────────────────────────────────────────┤
│   Domain Layer (@tm/core)               │  ← Business logic, domain models
│   - Domains (Tasks, Auth, Workflow)     │
│   - Services (Business operations)      │
│   - Validators (Business rules)         │
├─────────────────────────────────────────┤
│   Infrastructure Layer                  │  ← External dependencies
│   - Storage adapters (FileStorage)      │
│   - API clients (Supabase, AI)          │
│   - External services                   │
└─────────────────────────────────────────┘
```

**3. Key Design Patterns**

- **Facade Pattern**: `TmCore` provides unified access to all domains
- **Repository Pattern**: Storage adapters abstract data persistence
- **Strategy Pattern**: AI provider registry, storage adapters
- **Command Pattern**: CLI commands, MCP tools
- **Factory Pattern**: Domain creation, AI provider instantiation

---

## Package Details

### @tm/core (packages/tm-core/)

**The single source of truth for ALL business logic.**

#### Structure

```
tm-core/src/
├── common/                # Shared utilities, types, errors
│   ├── constants/        # System-wide constants
│   ├── errors/           # Custom error classes
│   ├── interfaces/       # Core interfaces
│   ├── schemas/          # Zod validation schemas
│   ├── types/            # TypeScript types
│   └── utils/            # Utility functions
├── modules/              # Domain modules
│   ├── tasks/           # Task management domain
│   ├── auth/            # Authentication domain
│   ├── workflow/        # TDD workflow domain
│   ├── git/             # Git operations domain
│   ├── config/          # Configuration domain
│   ├── briefs/          # Brief/PRD management
│   ├── storage/         # Storage abstraction
│   ├── ai/              # AI provider integration
│   ├── execution/       # Command execution
│   ├── integration/     # External integrations
│   ├── reports/         # Reporting and analytics
│   ├── prompts/         # Prompt management
│   ├── commands/        # Command definitions
│   ├── dependencies/    # Dependency management
│   └── ui/              # UI utilities
├── utils/               # Core utilities
├── testing/             # Test fixtures and helpers
├── tm-core.ts          # Main TmCore facade
└── index.ts            # Public API exports
```

#### Domain Architecture

Each domain follows this structure:

```
modules/<domain>/
├── <domain>-domain.ts        # Main domain facade
├── types.ts                  # Domain-specific types
├── services/                 # Business logic services
│   ├── <domain>.service.ts
│   └── *.spec.ts            # Unit tests
├── managers/                 # State management
├── adapters/                 # External adapters
├── validation/              # Validation schemas
└── index.ts                 # Public exports
```

#### TmCore Facade

The **ONLY** way to use `@tm/core` is through the `TmCore` facade:

```typescript
import { createTmCore } from '@tm/core';

// Create instance
const tmCore = await createTmCore({
  projectPath: process.cwd()
});

// Access domains through facade
const tasks = await tmCore.tasks.list();
const task = await tmCore.tasks.get('1.2');
await tmCore.tasks.updateStatus('1.2', 'done');

await tmCore.auth.login({ email, password });
await tmCore.workflow.start({ taskId: '1' });
await tmCore.git.commit('feat: add feature');

const config = tmCore.config.get('models.main');
```

**Key Domains:**

- **tasks**: Task CRUD, preflight checks, task execution
- **auth**: Authentication, session management
- **workflow**: TDD autopilot, workflow orchestration
- **git**: Git operations, commit generation, branch naming
- **config**: Configuration management
- **briefs**: PRD parsing, brief generation
- **storage**: File storage abstraction
- **ai**: AI provider management
- **execution**: Command execution
- **integration**: Export/import, cloud sync

---

### @tm/cli (apps/cli/)

**Thin presentation layer** that provides the command-line interface.

#### Responsibilities

- ✅ Parse CLI arguments (Commander.js)
- ✅ Format output (chalk, boxen, cli-table3)
- ✅ Handle user prompts (inquirer)
- ✅ Display progress indicators (ora)
- ✅ Call `@tm/core` methods
- ❌ NO business logic
- ❌ NO data transformations
- ❌ NO validation logic

#### Structure

```
apps/cli/src/
├── commands/              # CLI command implementations
│   ├── tasks/            # Task-related commands
│   ├── workflow/         # Workflow commands
│   ├── auth/             # Auth commands
│   └── config/           # Config commands
├── ui/                   # UI components (tables, spinners)
├── utils/                # CLI utilities
└── command-registry.ts   # Command registration
```

---

### @tm/mcp (apps/mcp/)

**Thin presentation layer** that provides MCP (Model Context Protocol) server.

#### Responsibilities

- ✅ Define MCP tool schemas (fastmcp)
- ✅ Validate MCP tool parameters (Zod)
- ✅ Format MCP responses
- ✅ Call `@tm/core` methods
- ❌ NO business logic
- ❌ NO data transformations
- ❌ NO validation logic beyond schema validation

#### Structure

```
apps/mcp/src/
├── tools/                # MCP tool definitions
│   ├── tasks/           # Task tools
│   │   ├── get-tasks.tool.ts
│   │   ├── get-task.tool.ts
│   │   └── set-task-status.tool.ts
│   └── autopilot/       # Workflow tools
│       ├── start.tool.ts
│       ├── next.tool.ts
│       └── complete.tool.ts
├── shared/              # Shared MCP utilities
└── index.ts            # MCP server entry point
```

#### Tool Tiers

MCP tools are organized into tiers to optimize context window usage:

- **Core (7 tools)**: Essential daily workflow
- **Standard (14 tools)**: Common task management
- **All (44+ tools)**: Full feature set

---

### Other Packages

#### @tm/bridge (packages/tm-bridge/)
API client for cloud sync via Supabase.

#### @tm/profiles (packages/tm-profiles/)
User profile management and preferences.

#### @tm/build-config (packages/build-config/)
Shared build configuration for TypeScript compilation.

#### @tm/ai-sdk-provider-grok-cli (packages/ai-sdk-provider-grok-cli/)
AI SDK provider for xAI's Grok models.

#### @tm/claude-code-plugin (packages/claude-code-plugin/)
Claude Code plugin integration.

---

## Development Guidelines

### Architecture Guidelines

#### Business Logic Separation

**CRITICAL RULE**: ALL business logic must live in `@tm/core`, NOT in presentation layers.

**Examples of violations to avoid:**

- ❌ Creating helper functions in CLI/MCP to parse task IDs → Move to tm-core
- ❌ Data transformation logic in CLI/MCP → Move to tm-core
- ❌ Validation logic in CLI/MCP → Move to tm-core
- ❌ Duplicating logic across CLI and MCP → Implement once in tm-core

**Correct approach:**

- ✅ Add method to domain in `@tm/core`
- ✅ CLI calls `tmCore.domain.method()`
- ✅ MCP calls `tmCore.domain.method()`
- ✅ Single source of truth in tm-core

#### Code Quality Principles

- **DRY (Don't Repeat Yourself)**: Extract patterns that appear 2+ times
- **YAGNI (You Aren't Gonna Need It)**: Don't over-engineer
- **SOLID**: Single responsibility, open/closed, dependency inversion
- **Clean Code**: Clear naming, small functions, minimal comments
- **Type Safety**: Leverage TypeScript's type system

### TypeScript Guidelines

- **Strict Mode**: All packages use `strict: true`
- **Module System**: ESM only (`type: "module"`)
- **Import Extensions**: Use `.js` for imports (even for `.ts` files)
- **Path Aliases**: Use `@tm/*` for cross-package imports
- **Type Exports**: Export types separately from implementations

**Example:**

```typescript
// ✅ CORRECT
import type { Task } from '@tm/core';
import { TaskService } from './task.service.js';

export type { TaskResult };

// ❌ INCORRECT
import { Task } from '@tm/core'; // Missing type-only import
import { TaskService } from './task.service'; // Missing .js extension
```

### File Naming Conventions

- **TypeScript Source**: `kebab-case.ts`
- **Test Files**: `kebab-case.spec.ts` (unit), `kebab-case.test.ts` (integration)
- **Type Files**: `kebab-case.types.ts` or `types.ts`
- **Index Files**: `index.ts` (barrel exports)
- **Domains**: `<domain>-domain.ts`
- **Services**: `<service>.service.ts`

### Import/Export Guidelines

**Barrel Exports (index.ts)**

Each module should have an `index.ts` that exports its public API:

```typescript
// ✅ CORRECT - Clean barrel export
export { TaskService } from './task.service.js';
export { TaskValidator } from './task-validator.js';
export type * from './types.js';

// ❌ INCORRECT - Re-exporting everything
export * from './task.service.js'; // Pollutes namespace
```

**Import Order**

1. External dependencies
2. Internal package imports (`@tm/*`)
3. Relative imports
4. Type imports (at the end)

```typescript
import { z } from 'zod';
import { readFile } from 'fs/promises';

import { createTmCore } from '@tm/core';

import { formatTask } from './format.js';
import { parseTaskId } from './parse.js';

import type { Task, TaskStatus } from '@tm/core';
```

### Error Handling

**Custom Errors**

Use custom error classes from `@tm/core/errors`:

```typescript
import { ValidationError, NotFoundError } from '@tm/core';

// ✅ CORRECT
if (!task) {
  throw new NotFoundError(`Task ${taskId} not found`);
}

if (!isValidStatus(status)) {
  throw new ValidationError(`Invalid status: ${status}`);
}

// ❌ INCORRECT
if (!task) {
  throw new Error('Task not found'); // Generic error
}
```

**Error Boundaries**

- Presentation layers (CLI/MCP) should catch and format errors
- Core domain should throw semantic errors
- Never swallow errors silently

### Documentation Guidelines

- **JSDoc Comments**: Required for public APIs
- **Type Documentation**: Use TSDoc syntax
- **Examples**: Provide usage examples in JSDoc
- **Docs Site**: Documentation lives in `apps/docs/` (Mintlify)
- **Reference URLs**: Use `https://docs.task-master.dev`, not local paths

**Example:**

```typescript
/**
 * Retrieves a task by ID, supporting both task and subtask IDs.
 *
 * @param taskId - Task ID (e.g., "1", "1.2", "HAM-123", "HAM-123.2")
 * @returns Task with optional subtask information
 * @throws {NotFoundError} If task is not found
 *
 * @example
 * ```typescript
 * const task = await tmCore.tasks.get('1.2');
 * console.log(task.title, task.subtask?.title);
 * ```
 */
async get(taskId: string): Promise<TaskWithSubtaskResult>
```

### Code Quality & Reusability

- **Single Responsibility**: Each function/class does one thing well
- **Composition Over Inheritance**: Favor composition and interfaces
- **Immutability**: Prefer immutable data structures
- **Pure Functions**: Minimize side effects
- **Dependency Injection**: Pass dependencies explicitly

---

## Testing Strategy

### Test Philosophy

- **Principles**: FIRST (Fast, Independent, Repeatable, Self-validating, Timely)
- **Structure**: AAA (Arrange, Act, Assert)
- **Coverage**: Right-BICEP (Right results, Boundary, Inverse, Cross-check, Error conditions, Performance)

### Test Types

#### Unit Tests (`.spec.ts`)

- Test single units in isolation
- Mock external dependencies (APIs, filesystem, database)
- Fast execution (< 100ms per test)
- Located alongside source: `src/<module>/<file>.spec.ts`

#### Integration Tests (`.test.ts`)

- Test multiple units together
- Mock only external boundaries
- Located in: `packages/<pkg>/tests/integration/` or `apps/<app>/tests/integration/`

#### E2E Tests

- Test complete workflows
- Minimal mocking
- Located in: `tests/e2e/`

### Test File Placement

- **Package unit tests**: `packages/<package>/src/<module>/<file>.spec.ts` (alongside source)
- **Package integration tests**: `packages/<package>/tests/integration/<module>/<file>.test.ts`
- **App unit tests**: `apps/<app>/src/<module>/<file>.spec.ts` (alongside source)
- **App integration tests**: `apps/<app>/tests/integration/<module>/<file>.test.ts`
- **Isolated tests**: `tests/unit/packages/<package>/` (only when parallel placement isn't possible)
- **Test extension**: Always `.ts`, never `.js`

### What to Mock

**Unit Tests** (`.spec.ts` - test single unit in isolation):

- **@tm/core**: Mock only external I/O (Supabase, APIs, filesystem). Use real internal services.
- **apps/cli**: Mock `@tm/core` responses. Use real Commander/chalk/inquirer/npm packages.
- **apps/mcp**: Mock `@tm/core` responses. Use real MCP framework (fastmcp).

**Integration Tests** (`tests/integration/` - test multiple units together):

- **All packages**: Use real `@tm/core`, mock only external boundaries (APIs, DB, filesystem).

**Never Mock:**

- Internal utilities/helpers in the same package
- Standard frameworks (Commander, Express, Vitest)
- Standard library (fs, path, etc.)

**Rule of Thumb**: Mock what you're NOT testing.

- CLI unit tests test display → mock `@tm/core`
- Core unit tests test logic → mock I/O
- Integration tests test full flow → mock only external APIs

**Red Flag**: Mocking 3+ dependencies in a unit test means code is doing too much or is in the wrong layer.

### When to Write Tests

**ALWAYS write tests for:**

- ✅ **Bug fixes**: Add a regression test that would have caught the bug
- ✅ **Business logic**: Complex calculations, validations, transformations
- ✅ **Edge cases**: Boundary conditions, error handling, null/undefined cases
- ✅ **Public APIs**: Methods other code depends on
- ✅ **Integration points**: Database, file system, external APIs

**SKIP tests for:**

- ❌ Simple getters/setters: `getX() { return this.x; }`
- ❌ Trivial pass-through functions with no logic
- ❌ Pure configuration objects
- ❌ Code that just delegates to another tested function

**Examples:**

```typescript
// ✅ WRITE A TEST - Bug fix with regression prevention
it('should use correct baseURL from defaultBaseURL config', () => {
  const provider = new ZAIProvider();
  expect(provider.defaultBaseURL).toBe('https://api.z.ai/api/paas/v4/');
});

// ✅ WRITE A TEST - Business logic with edge cases
it('should parse subtask IDs correctly', () => {
  expect(parseTaskId('1.2.3')).toEqual({ taskId: 1, subtaskId: 2, subSubtaskId: 3 });
  expect(parseTaskId('invalid')).toBeNull();
});

// ❌ SKIP TEST - Trivial getter
class Task {
  get id() { return this._id; } // No test needed
}

// ❌ SKIP TEST - Pure delegation
function getTasks() {
  return taskManager.getTasks(); // Already tested in taskManager
}
```

### Synchronous Tests

- **NEVER use async/await in test functions** unless testing actual asynchronous operations
- Use synchronous top-level imports instead of dynamic `await import()`
- Test bodies should be synchronous whenever possible

```typescript
// ✅ CORRECT - Synchronous test
import { MyClass } from '../src/my-class.js';

it('should verify behavior', () => {
  expect(new MyClass().property).toBe(value);
});

// ❌ INCORRECT - Unnecessary async
it('should verify behavior', async () => {
  const { MyClass } = await import('../src/my-class.js');
  expect(new MyClass().property).toBe(value);
});
```

### Running Tests

```bash
# Root-level (Jest - legacy)
npm test                     # Run all tests
npm run test:unit           # Unit tests only
npm run test:integration    # Integration tests only
npm run test:watch          # Watch mode
npm run test:coverage       # With coverage

# Package-specific (Vitest)
npm run test -w @tm/core           # Test core package
npm run test:watch -w @tm/core     # Core watch mode
npm run test:coverage -w @tm/core  # Core coverage

# Turbo (all packages)
npm run turbo:test          # Test all packages in parallel
```

---

## Common Workflows

### Adding a New Feature

1. **Plan the feature** (use Task Master!)
   ```bash
   task-master add-task --prompt="Add support for X"
   task-master expand --id=<new-task-id> --research
   ```

2. **Identify the layer**
   - Business logic? → `@tm/core` domain/service
   - CLI command? → `@tm/cli` commands
   - MCP tool? → `@tm/mcp` tools
   - Both CLI & MCP? → Start with `@tm/core`, then add interfaces

3. **Write the implementation**
   - Start in `@tm/core` (domain/service)
   - Add types and validation schemas
   - Write unit tests alongside code

4. **Add presentation layer**
   - CLI: Add command in `apps/cli/src/commands/`
   - MCP: Add tool in `apps/mcp/src/tools/`

5. **Test thoroughly**
   ```bash
   npm run test -w @tm/core
   npm run test -w @tm/cli
   npm run turbo:typecheck
   ```

6. **Create changeset**
   ```bash
   npm run changeset
   # Select affected packages
   # Write user-facing summary
   ```

7. **Commit and push**
   ```bash
   git add .
   git commit -m "feat: add X feature"
   git push
   ```

### Fixing a Bug

**Bug Fix Workflow:**

1. **Write a failing test** that reproduces the bug
2. **Fix the bug** in the appropriate layer
3. **Verify the test passes**
4. **Add changeset** (patch version)
5. **Commit both fix and test together**

```bash
# Example: Fix task ID parsing bug
# 1. Write failing test in packages/tm-core/src/modules/tasks/services/task-id-parser.spec.ts
# 2. Fix in packages/tm-core/src/modules/tasks/services/task-id-parser.ts
# 3. Run test
npm run test -w @tm/core -- task-id-parser

# 4. Create changeset
npm run changeset

# 5. Commit
git add .
git commit -m "fix: correct task ID parsing for edge case X"
```

### Refactoring Code

1. **Ensure tests exist** for the code being refactored
2. **Run tests** to establish baseline
3. **Refactor** while keeping tests green
4. **Add new tests** if behavior changed
5. **Update documentation** if API changed
6. **Create changeset** only if user-facing changes

### Adding a New Domain to @tm/core

1. **Create domain structure**
   ```bash
   mkdir -p packages/tm-core/src/modules/<domain>
   cd packages/tm-core/src/modules/<domain>
   touch <domain>-domain.ts types.ts index.ts
   mkdir services managers validation
   ```

2. **Implement domain facade**
   ```typescript
   // <domain>-domain.ts
   export class <Domain>Domain {
     constructor(private readonly storage: IStorage) {}

     async someMethod(): Promise<Result> {
       // Delegate to services
     }
   }
   ```

3. **Add to TmCore**
   ```typescript
   // tm-core.ts
   export class TmCore {
     public readonly <domain>: <Domain>Domain;

     constructor(options: TmCoreOptions) {
       this.<domain> = new <Domain>Domain(this.storage);
     }
   }
   ```

4. **Export from index.ts**
   ```typescript
   // index.ts
   export { <Domain>Domain } from './modules/<domain>/<domain>-domain.js';
   export type * from './modules/<domain>/types.js';
   ```

5. **Add tests**
   ```bash
   touch services/<domain>.service.spec.ts
   ```

### Adding a CLI Command

1. **Implement logic in @tm/core** (if not already present)

2. **Create command file**
   ```typescript
   // apps/cli/src/commands/<category>/<command>.ts
   import { createTmCore } from '@tm/core';

   export async function handleCommand(options: Options) {
     const tmCore = await createTmCore({ projectPath: process.cwd() });
     const result = await tmCore.<domain>.<method>(options);

     // Format and display result
     console.log(formatResult(result));
   }
   ```

3. **Register command**
   ```typescript
   // apps/cli/src/command-registry.ts
   program
     .command('<name>')
     .description('...')
     .option('--option', 'description')
     .action(handleCommand);
   ```

4. **Add tests**
   ```typescript
   // apps/cli/src/commands/<category>/<command>.spec.ts
   ```

### Adding an MCP Tool

1. **Implement logic in @tm/core** (if not already present)

2. **Create tool file**
   ```typescript
   // apps/mcp/src/tools/<category>/<name>.tool.ts
   import { z } from 'zod';
   import { createTmCore } from '@tm/core';

   export const schema = z.object({
     param: z.string().describe('Description')
   });

   export async function handler(params: z.infer<typeof schema>) {
     const tmCore = await createTmCore({ projectPath: process.cwd() });
     const result = await tmCore.<domain>.<method>(params);

     return {
       content: [{ type: 'text', text: JSON.stringify(result, null, 2) }]
     };
   }
   ```

3. **Register tool**
   ```typescript
   // apps/mcp/src/tools/<category>/index.ts
   export { schema as <name>Schema, handler as <name>Handler } from './<name>.tool.js';
   ```

4. **Add to MCP server**
   ```typescript
   // apps/mcp/src/index.ts
   server.addTool({
     name: '<name>',
     description: '...',
     schema: <name>Schema,
     handler: <name>Handler
   });
   ```

---

## Changeset Guidelines

We use [Changesets](https://github.com/changesets/changesets) for versioning and changelog generation.

### When to Create a Changeset

**Always create a changeset for:**

- ✅ New features
- ✅ Bug fixes
- ✅ Breaking changes
- ✅ Performance improvements
- ✅ User-facing documentation updates
- ✅ Dependency updates that affect functionality

**Skip changesets for:**

- ❌ Internal documentation only
- ❌ Test-only changes
- ❌ Code formatting/linting
- ❌ Development tooling that doesn't affect users

### How to Create a Changeset

```bash
# After making code changes
npm run changeset

# Choose bump type:
# - Major: Breaking changes
# - Minor: New features
# - Patch: Bug fixes, docs, performance

# Write clear, user-facing summary
# Commit the changeset file with your changes
git add .changeset/*.md
git commit -m "feat: add X feature"
```

### Changeset Message Guidelines

- **User-facing**: Describe what the user gets, not implementation details
- **Clear**: Be specific about what changed
- **Concise**: Keep it to 1-2 sentences

**Examples:**

```markdown
<!-- ✅ GOOD -->
Add support for custom Ollama models in configuration

<!-- ❌ BAD -->
Refactor model validation logic to support custom endpoints
```

---

## Build & Release

### Build System

- **Build Tool**: tsdown (for root), turbo (for packages)
- **Build Command**: `npm run build` (root), `npm run turbo:build` (all packages)
- **Type Checking**: `npm run turbo:typecheck`
- **Output**: `dist/` directories

### Scripts

```bash
# Development
npm run dev                    # Watch mode (root)
npm run turbo:dev             # Watch all packages

# Building
npm run build                  # Build root
npm run turbo:build           # Build all packages

# Testing
npm test                       # Test root (Jest)
npm run turbo:test            # Test all packages (Vitest)
npm run test:e2e              # E2E tests

# Quality Checks
npm run format                 # Format code (Biome)
npm run format-check          # Check formatting
npm run turbo:typecheck       # Type check all packages
npm run deps:check            # Check workspace dependencies

# Release
npm run changeset             # Create changeset
npm run version               # Bump versions
npm run release               # Publish packages
```

### CI/CD

GitHub Actions workflows:

- **CI** (`.github/workflows/ci.yml`): Runs on every push/PR
  - Install dependencies
  - Format check
  - Type check
  - Run tests
  - E2E tests (on main/next)

### Release Process

1. **Merge PRs to `next` branch**
2. **CI validates all changes**
3. **Changesets bot creates version PR**
4. **Merge version PR triggers release**
5. **Packages published to npm**

---

## Task Master Usage

**Import Task Master's development workflow commands and guidelines:**

@./.taskmaster/CLAUDE.md

For comprehensive Task Master commands and workflows, see [.taskmaster/CLAUDE.md](./.taskmaster/CLAUDE.md).

---

## Additional Resources

- **Documentation**: https://docs.task-master.dev
- **Repository**: https://github.com/eyaltoledano/claude-task-master
- **Discord**: https://discord.gg/taskmasterai
- **Contributing**: [CONTRIBUTING.md](CONTRIBUTING.md)
- **License**: MIT with Commons Clause

---

## Quick Reference

### Key Commands

```bash
# Setup
npm install
task-master init

# Development
npm run turbo:dev              # Watch all packages
npm run test -w @tm/core       # Test core package
npm run turbo:typecheck        # Type check

# Quality
npm run format                 # Format code
npm run changeset              # Create changeset

# Release
npm run build                  # Build all
npm run turbo:build           # Build packages
npm run release               # Publish
```

### Key Files

- `packages/tm-core/src/tm-core.ts` - Main TmCore facade
- `packages/tm-core/src/index.ts` - Public API exports
- `apps/cli/src/command-registry.ts` - CLI commands
- `apps/mcp/src/index.ts` - MCP server
- `.changeset/` - Version changesets
- `turbo.json` - Turborepo configuration
- `tsconfig.json` - TypeScript configuration

---

**Last Updated**: January 2026 | **Version**: 0.40.1
