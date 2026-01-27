# Phase 21: Documentation

**Technical Docs, API Reference, and User Guides**

---

## Overview

Create comprehensive documentation for developers, users, and stakeholders. Good documentation reduces support burden and accelerates adoption.

---

## Prerequisites

- [ ] Phase 20 (Monitoring) completed
- [ ] Core features stable
- [ ] API finalized
- [ ] UI patterns established

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 6, Section 6.3

**Key Principles:**
- "Documentation is a product"
- "Write for your audience"
- "Keep docs close to code"
- "Automate where possible"

---

## Step-by-Step Execution

### Step 1: Documentation Structure

```
docs/
├── getting-started/
│   ├── quickstart.md
│   ├── installation.md
│   └── first-steps.md
├── guides/
│   ├── authentication.md
│   ├── workspaces.md
│   ├── tasks.md
│   └── billing.md
├── api/
│   ├── overview.md
│   ├── authentication.md
│   ├── workspaces.md
│   ├── tasks.md
│   └── webhooks.md
├── reference/
│   ├── environment-variables.md
│   ├── error-codes.md
│   └── rate-limits.md
├── contributing/
│   ├── development.md
│   ├── code-style.md
│   └── testing.md
└── changelog.md
```

### Step 2: API Documentation with OpenAPI

```yaml
# openapi.yaml
openapi: 3.0.3
info:
  title: Your SaaS API
  description: API documentation for Your SaaS
  version: 1.0.0
  contact:
    email: api@yourapp.com
servers:
  - url: https://api.yourapp.com/v1
    description: Production server
  - url: https://api.staging.yourapp.com/v1
    description: Staging server

security:
  - BearerAuth: []

paths:
  /workspaces:
    get:
      summary: List workspaces
      tags: [Workspaces]
      responses:
        '200':
          description: List of workspaces
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Workspace'
    post:
      summary: Create workspace
      tags: [Workspaces]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateWorkspaceInput'
      responses:
        '201':
          description: Workspace created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Workspace'

  /tasks:
    get:
      summary: List tasks
      tags: [Tasks]
      parameters:
        - name: workspace_id
          in: query
          required: true
          schema:
            type: string
            format: uuid
        - name: status
          in: query
          schema:
            type: string
            enum: [todo, in_progress, done]
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
      responses:
        '200':
          description: List of tasks
          content:
            application/json:
              schema:
                type: object
                properties:
                  tasks:
                    type: array
                    items:
                      $ref: '#/components/schemas/Task'
                  total:
                    type: integer

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    Workspace:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        slug:
          type: string
        created_at:
          type: string
          format: date-time

    CreateWorkspaceInput:
      type: object
      required: [name]
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 100
        description:
          type: string

    Task:
      type: object
      properties:
        id:
          type: string
          format: uuid
        title:
          type: string
        status:
          type: string
          enum: [todo, in_progress, done]
        priority:
          type: string
          enum: [low, medium, high]
        created_at:
          type: string
          format: date-time

    Error:
      type: object
      properties:
        error:
          type: string
        message:
          type: string
        code:
          type: string
```

**Verification:**
- [ ] OpenAPI spec created
- [ ] All endpoints documented
- [ ] Schemas defined

---

### Step 3: Code Documentation

```typescript
// src/services/tasks.ts
/**
 * Task Service
 *
 * Handles all task-related operations including CRUD operations,
 * status management, and assignment.
 *
 * @example
 * ```typescript
 * // Create a new task
 * const task = await TaskService.create({
 *   workspace_id: 'ws-123',
 *   title: 'My Task',
 *   priority: 'high',
 * })
 *
 * // List tasks with filters
 * const { tasks } = await TaskService.list('ws-123', {
 *   status: 'todo',
 *   limit: 20,
 * })
 * ```
 */
export class TaskService {
  /**
   * Creates a new task in the specified workspace.
   *
   * @param input - The task creation input
   * @param input.workspace_id - UUID of the workspace
   * @param input.title - Task title (1-200 characters)
   * @param input.description - Optional task description
   * @param input.priority - Task priority (low, medium, high)
   * @param input.due_date - Optional due date
   *
   * @returns The created task object
   *
   * @throws {ValidationError} If input is invalid
   * @throws {AuthorizationError} If user lacks workspace access
   *
   * @example
   * ```typescript
   * const task = await TaskService.create({
   *   workspace_id: '550e8400-e29b-41d4-a716-446655440000',
   *   title: 'Implement feature X',
   *   priority: 'high',
   * })
   * ```
   */
  static async create(input: CreateTaskInput): Promise<Task> {
    // Implementation
  }

  /**
   * Lists tasks in a workspace with optional filters.
   *
   * @param workspaceId - UUID of the workspace
   * @param options - Optional filter and pagination options
   * @param options.status - Filter by status
   * @param options.assignedTo - Filter by assignee
   * @param options.limit - Number of tasks to return (max 100)
   * @param options.offset - Number of tasks to skip
   *
   * @returns Object containing tasks array and total count
   */
  static async list(
    workspaceId: string,
    options?: ListTasksOptions
  ): Promise<{ tasks: Task[]; total: number }> {
    // Implementation
  }
}
```

**Verification:**
- [ ] JSDoc comments added
- [ ] Examples included
- [ ] Types documented

---

### Step 4: User Documentation

```markdown
<!-- docs/guides/getting-started.md -->
# Getting Started

Welcome to YourApp! This guide will help you set up your first workspace
and create your first task.

## Prerequisites

- A YourApp account ([sign up here](/auth/signup))
- A modern web browser (Chrome, Firefox, Safari, Edge)

## Quick Start

### 1. Create Your First Workspace

After signing in, you'll see the dashboard. Click **"Create Workspace"** to
get started.

![Create Workspace Button](/docs/images/create-workspace.png)

Enter a name for your workspace and click **Create**.

### 2. Invite Team Members

Navigate to **Settings → Members** to invite your team:

1. Click **"Invite Member"**
2. Enter their email address
3. Select their role (Admin, Member, or Viewer)
4. Click **Send Invite**

### 3. Create Your First Task

1. Click **"New Task"** or press `N`
2. Enter a title and optional description
3. Set priority and due date
4. Click **Create**

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `N` | New task |
| `⌘K` | Quick search |
| `⌘/` | Show shortcuts |
| `Esc` | Close modal |

## Next Steps

- [Organizing Tasks](/guides/tasks)
- [Collaboration Features](/guides/collaboration)
- [Integrations](/guides/integrations)
```

**Verification:**
- [ ] User guides written
- [ ] Screenshots included
- [ ] Step-by-step instructions

---

### Step 5: README Template

```markdown
<!-- README.md -->
# Your SaaS Name

Brief description of what your SaaS does.

[![CI](https://github.com/yourorg/yourapp/actions/workflows/ci.yml/badge.svg)](https://github.com/yourorg/yourapp/actions)
[![Coverage](https://codecov.io/gh/yourorg/yourapp/branch/main/graph/badge.svg)](https://codecov.io/gh/yourorg/yourapp)

## Features

- ✅ Feature 1
- ✅ Feature 2
- ✅ Feature 3

## Tech Stack

- **Frontend**: Next.js 14, React, TypeScript, Tailwind CSS
- **Backend**: Supabase (PostgreSQL, Auth, Storage)
- **Payments**: Stripe
- **Email**: Resend
- **Deployment**: Vercel

## Getting Started

### Prerequisites

- Node.js 18+
- npm or pnpm
- Supabase account
- Stripe account

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/yourorg/yourapp.git
   cd yourapp
   ```

2. Install dependencies
   ```bash
   npm install
   ```

3. Set up environment variables
   ```bash
   cp .env.example .env.local
   # Edit .env.local with your values
   ```

4. Start the development server
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000)

## Project Structure

```
src/
├── app/              # Next.js app router pages
├── components/       # React components
│   ├── ui/          # Base UI components
│   └── features/    # Feature-specific components
├── hooks/           # Custom React hooks
├── lib/             # Utility libraries
├── services/        # API service layer
├── stores/          # Zustand stores
└── types/           # TypeScript types
```

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run test` | Run tests |
| `npm run lint` | Run linter |
| `npm run type-check` | Check TypeScript |

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## License

MIT License - see [LICENSE](./LICENSE) for details.
```

**Verification:**
- [ ] README complete
- [ ] Setup instructions clear
- [ ] Project structure documented

---

### Step 6: Changelog Management

```markdown
<!-- CHANGELOG.md -->
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New feature description

### Changed
- Changed behavior description

### Fixed
- Bug fix description

## [1.0.0] - 2024-01-15

### Added
- Initial release
- User authentication (email, Google, GitHub)
- Workspace management
- Task creation and management
- Team collaboration
- Subscription billing with Stripe
- Email notifications

### Security
- Implemented Row Level Security
- Added rate limiting
- CSRF protection

[Unreleased]: https://github.com/yourorg/yourapp/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/yourorg/yourapp/releases/tag/v1.0.0
```

**Verification:**
- [ ] Changelog started
- [ ] Semantic versioning followed
- [ ] Links to releases

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] API documentation complete
- [ ] User guides written
- [ ] README comprehensive
- [ ] Code documented
- [ ] Changelog maintained

### Documentation Checklist

| Document | Audience | Status |
|----------|----------|--------|
| API Reference | Developers | ⬜ |
| User Guides | End Users | ⬜ |
| README | Contributors | ⬜ |
| Code Comments | Developers | ⬜ |
| Changelog | All | ⬜ |

---

## Files Created/Modified

- `openapi.yaml` - API specification
- `docs/` - Documentation directory
- `README.md` - Project README
- `CHANGELOG.md` - Version history
- `CONTRIBUTING.md` - Contribution guide

---

## Next Phase

→ [Phase 22: Marketing Site](./phase-22-marketing.md)

---

*Phase 21 makes your SaaS understandable and accessible.*
