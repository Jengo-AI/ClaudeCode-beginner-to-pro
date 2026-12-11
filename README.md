# Claude Code: From Beginner to Pro
## A Comprehensive Course for AI-Powered Development

**Version:** 1.0  
**Last Updated:** February 2026
**Estimated Time:** 15-20 hours  
**Prerequisites:** Basic command line knowledge, familiarity with any programming language

---

## Course Overview

Claude Code is Anthropic's agentic coding tool that transforms how developers write, refactor, and maintain code. This course takes you from absolute beginner to power user through hands-on lessons, real-world projects, and advanced techniques used by professional developers.

### What You'll Learn
- ✅ Install and configure Claude Code across all platforms
- ✅ Master the agentic coding workflow
- ✅ Build complete applications with AI assistance
- ✅ Create custom tools and extensions
- ✅ Integrate with external systems via MCP
- ✅ Deploy production-ready solutions

### Course Navigation

**New to Claude Code?** Start with [installation](#lesson-12-installation), then do the [setup check](#exercise-11-setup-check) before moving to Module 2.

**Already set up?** Jump to [the first practice workflow](#module-3-basic-workflows), or [choose a project](#exercise-71-choose-your-project).

Use the module list below for the full course.

1. [Introduction & Setup](#module-1-introduction--setup)
2. [Core Concepts & CLI](#module-2-core-concepts--cli)
3. [Basic Workflows](#module-3-basic-workflows)
4. [Configuration & Customization](#module-4-configuration--customization)
5. [Advanced Features](#module-5-advanced-features)
6. [Extension Systems](#module-6-extension-systems)
7. [Real-World Projects](#module-7-real-world-projects)
8. [Pro Tips & Best Practices](#module-8-pro-tips--best-practices)

[Quick reference](#appendix-a-quick-reference-cheatsheet) · [Troubleshooting](#appendix-b-troubleshooting) · [Completion checklist](#course-completion-checklist)

---

## Module 1: Introduction & Setup

### Lesson 1.1: What is Claude Code?

Claude Code is an **agentic coding assistant** that goes beyond simple code completion. Unlike traditional AI tools that suggest the next few lines, Claude Code can:

- **Understand entire codebases** and make cross-file changes
- **Execute commands** in your terminal
- **Plan and implement** multi-step features
- **Learn from feedback** and adapt its approach
- **Work autonomously** or collaboratively with you

#### The Agentic Difference

| Traditional AI | Claude Code |
|---------------|-------------|
| Suggests completions | Plans and executes entire features |
| Single file context | Full codebase understanding |
| Passive assistance | Active problem-solving |
| Requires constant prompting | Can work autonomously with approval |

### Lesson 1.2: Installation

#### macOS / Linux / WSL

**Option 1: Native Binary (Recommended)**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Option 2: npm (Good for CI/CD)**
```bash
npm install -g @anthropic-ai/claude-code
```

**Option 3: Homebrew**
```bash
brew install claude-code
```

#### Windows

**PowerShell (Admin)**
```powershell
irm https://claude.ai/install.ps1 | iex
```

**Windows Subsystem for Linux (WSL)**
```bash
# In WSL terminal
curl -fsSL https://claude.ai/install.sh | bash
```

#### Verification

```bash
claude --version
# Output: claude-code 0.2.x
```

### Lesson 1.3: First Login & Authentication

1. Run `claude` in any project directory
2. You'll see a prompt to authenticate
3. Visit the provided URL in your browser
4. Enter the verification code
5. Grant permissions for your IDE (optional)

```bash
$ claude
╭────────────────────────────────────────╮
│ Welcome to Claude Code!                │
│                                        │
│ Please visit: https://claude.ai/login  │
│ Enter code: XXXX-XXXX                  │
╰────────────────────────────────────────╯
```

### Lesson 1.4: Your First Conversation

Navigate to a project and start Claude:

```bash
cd my-project
claude
```

Try these beginner prompts:

```
> Explain the structure of this codebase

> What does the main function do?

> Find all TODO comments in this project

> Show me the dependencies in package.json
```

### Exercise 1.1: Setup Check

1. Install Claude Code using your preferred method
2. Navigate to an existing project (or create a test folder)
3. Run `claude` and authenticate
4. Ask Claude to explain the project structure
5. Take note of what files Claude identifies as important

---

## Module 2: Core Concepts & CLI

### Lesson 2.1: Understanding the Agent Loop

Claude Code operates on a continuous loop:

```
┌─────────────────────────────────────────┐
│  1. You provide context or a task       │
│     (natural language prompt)           │
├─────────────────────────────────────────┤
│  2. Claude analyzes and plans           │
│     (reads files, understands context)  │
├─────────────────────────────────────────┤
│  3. Claude proposes actions             │
│     (file edits, command execution)     │
├─────────────────────────────────────────┤
│  4. You approve or modify               │
│     (accept, reject, or iterate)        │
├─────────────────────────────────────────┤
│  5. Loop continues                      │
│     (builds on previous context)        │
└─────────────────────────────────────────┘
```

### Lesson 2.2: Command-Line Interface

#### Basic Invocation Patterns

```bash
# Interactive mode (default)
claude

# One-time task
claude "refactor the auth module"

# Query mode (non-interactive)
claude -p "what's in the README?"

# Continue recent conversation
claude -c

# Resume specific conversation
claude -r <conversation-id>
```

#### Permission Flags

```bash
# Skip all permission prompts (use with caution!)
claude --dangerously-skip-permissions

# Allow specific tools
claude --allowedTools "Bash,Edit,Read"

# Budget control
claude --max-cost 5.00  # $5 limit
```

### Lesson 2.3: Permission System

Claude Code has a tiered permission system for security:

| Level | Description | Examples |
|-------|-------------|----------|
| **Read** | View files and directories | `Read`, `Glob`, `Grep` |
| **Edit** | Modify existing files | `Edit`, `MultiEdit` |
| **Create** | Create new files/directories | `Write`, `CreateFile` |
| **Execute** | Run commands | `Bash` |
| **Network** | External API calls | `FetchURL` |
| **Dangerous** | Destructive operations | `Delete`, `RM`, `MV` |

#### Permission Prompts

When Claude wants to take action, you'll see:

```
Claude wants to:
• Read: src/main.js
• Edit: src/utils.js (replace function X with Y)
• Bash: npm test

Allow? (Y/n/d/a)
```

**Options:**
- `Y` - Yes, proceed with this action
- `n` - No, skip this action
- `d` - Don't ask again for this session
- `a` - Always allow this specific action type

### Lesson 2.4: Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel current operation |
| `Ctrl+D` | Exit Claude Code |
| `Tab` | Autocomplete file paths |
| `↑/↓` | Navigate command history |
| `Shift+Tab` | Toggle Plan Mode |

### Lesson 2.5: Built-in Slash Commands

| Command | Purpose |
|---------|---------|
| `/clear` | Clear conversation history |
| `/help` | Show available commands |
| `/cost` | Show session cost |
| `/compact` | Summarize conversation (reduce tokens) |
| `/exit` | Exit Claude Code |

### Exercise 2.1: CLI Exploration

1. Create a test directory with some files
2. Try each invocation pattern:
   - `claude -p "list all files"`
   - `claude "create a hello.js file"`
   - `claude -c` (after a conversation)
3. Practice responding to permission prompts
4. Try `/cost` to see your usage

---

## Module 3: Basic Workflows

### Lesson 3.1: Code Analysis & Exploration

#### Understanding a New Codebase

```
> Explain this codebase to me. What are the main components?

> Find all functions that handle user authentication

> Show me the data flow from API request to database

> What design patterns are used in this project?
```

#### Finding Code

```
> Search for all uses of "fetchUser" in the codebase

> Find files that import the "auth" module

> Show me where the database connection is configured

> List all React components in the src/components folder
```

### Lesson 3.2: Code Refactoring

#### Simple Refactoring

```
> Rename the variable "x" to "userCount" in src/utils.js

> Extract this logic into a separate function

> Convert this callback to use async/await

> Add error handling to this function
```

#### Multi-File Refactoring

```
> Rename the User class to Customer across the entire codebase

> Update all imports from "old-module" to "new-module"

> Change the API endpoint from /api/v1 to /api/v2 everywhere

> Migrate all console.log statements to use a logger utility
```

### Lesson 3.3: Feature Implementation

#### Adding New Features

```
> Add a new endpoint for user password reset

> Create a React component for a search bar with autocomplete

> Implement pagination for the user list API

> Add input validation to the registration form
```

#### Working with Tests

```
> Write unit tests for the calculateTotal function

> Fix the failing tests in auth.test.js

> Add integration tests for the payment flow

> Generate test cases for edge cases in validateEmail
```

### Lesson 3.4: Debugging & Problem Solving

#### Finding Bugs

```
> This function returns undefined. What's wrong?

> The app crashes when I click this button. Find the issue.

> Why is this API call returning 404?

> There's a memory leak in this component. Help me find it.
```

#### Log Analysis

```
> Analyze these error logs and suggest fixes

> Why is the build failing? Here's the error output.

> This test is flaky. Help me understand why.

> The database query is slow. How can I optimize it?
```

### Lesson 3.5: Documentation

```
> Write JSDoc comments for all functions in this file

> Create a README.md for this project

> Document the API endpoints in this file

> Add inline comments explaining this complex algorithm
```

### Exercise 3.1: Refactoring Challenge

Given this messy code:

```javascript
// messy.js
function x(a, b) {
  if(a > 0) {
    if(b > 0) {
      return a + b;
    } else {
      return a - b;
    }
  } else {
    return 0;
  }
}

function y(arr) {
  let z = 0;
  for(let i = 0; i < arr.length; i++) {
    z += arr[i];
  }
  return z;
}
```

Use Claude Code to:
1. Rename functions to be descriptive
2. Simplify the nested conditionals
3. Convert to modern JavaScript (arrow functions, reduce)
4. Add proper JSDoc comments
5. Write unit tests

---

## Module 4: Configuration & Customization

### Lesson 4.1: Understanding CLAUDE.md

`CLAUDE.md` is a special file that provides context to Claude about your project. It works at multiple levels:

```
~/.claude/CLAUDE.md          # Global (applies to all projects)
~/my-project/CLAUDE.md       # Project-specific
~/my-project/src/CLAUDE.md   # Folder-specific (overrides parent)
```

#### What to Include in CLAUDE.md

```markdown
# Project Context

## Overview
Brief description of what this project does.

## Tech Stack
- Frontend: React 18, TypeScript, Tailwind CSS
- Backend: Node.js, Express, PostgreSQL
- Testing: Jest, React Testing Library

## Architecture
- MVC pattern for backend
- Component-based frontend
- Database migrations in /migrations

## Coding Standards
- Use TypeScript strict mode
- Prefer functional components
- Follow existing naming conventions
- Always handle errors explicitly

## Common Commands
- `npm run dev` - Start development server
- `npm test` - Run tests
- `npm run migrate` - Run database migrations

## Important Files
- `src/config/` - Configuration
- `src/utils/` - Shared utilities
- `src/types/` - TypeScript definitions

## Notes
- Never commit .env files
- Always run tests before pushing
- Database schema is managed via migrations
```

### Lesson 4.2: Creating Custom Slash Commands

Custom commands live in `.claude/commands/` as Markdown files.

#### Example: `/test` Command

Create `.claude/commands/test.md`:

```markdown
---
name: test
description: Run the test suite and analyze results
---

Run the test suite using the appropriate command for this project. 
If tests fail, analyze the failures and suggest fixes.
Show a summary of passed/failed tests.
```

#### Example: `/commit` Command

Create `.claude/commands/commit.md`:

```markdown
---
name: commit
description: Generate a commit message and commit changes
---

Analyze the current git diff and staged changes. 
Generate a conventional commit message following these rules:
- Use format: type(scope): description
- Types: feat, fix, docs, style, refactor, test, chore
- Keep description under 50 characters
- Use present tense

Then commit the changes with the generated message.
```

#### Using Custom Commands

```
> /test

> /commit

> /docs  # Your custom documentation command
```

### Lesson 4.3: Settings Configuration

Claude Code settings can be configured via:

1. **Interactive**: Type `/settings` in Claude
2. **Config File**: `~/.claude/settings.json`

#### Common Settings

```json
{
  "theme": "dark",
  "autoUpdate": true,
  "defaultModel": "claude-sonnet-4-20250514",
  "thinking": "think",
  "permissions": {
    "autoApprove": ["Read", "Glob"],
    "requireApproval": ["Edit", "Bash", "Write"]
  },
  "costLimit": {
    "daily": 10.00,
    "monthly": 100.00
  }
}
```

### Lesson 4.4: Environment Variables

Claude Code can access environment variables for configuration:

```bash
# In your shell
export ANTHROPIC_API_KEY="your-key"
export CLAUDE_CODE_THEME="light"
export CLAUDE_CODE_MODEL="claude-opus-4-20250514"
```

Or in a `.env` file (Claude will read it):

```
ANTHROPIC_API_KEY=your-key
DATABASE_URL=postgresql://localhost/mydb
```

### Exercise 4.1: Build Your Configuration

1. Create a `CLAUDE.md` for a fictional project with:
   - Tech stack description
   - Coding standards
   - Common commands
   - Architecture overview

2. Create two custom slash commands:
   - `/lint` - Run linter and fix issues
   - `/deploy` - Deploy to staging

3. Configure your settings.json with:
   - Preferred theme
   - Auto-approve for Read operations
   - Daily cost limit of $5

---

## Module 5: Advanced Features

### Lesson 5.1: Plan Mode

Plan Mode forces Claude to analyze and plan before executing. This leads to better, more consistent results.

#### Activating Plan Mode

Press `Shift+Tab` twice or type:

```
> /plan
```

#### When to Use Plan Mode

| Scenario | Benefit |
|----------|---------|
| Complex feature | Ensures thorough planning |
| Refactoring | Prevents breaking changes |
| New architecture | Considers all implications |
| Learning | Understands the approach before coding |

#### Example: Plan Mode in Action

```
> /plan

[PLAN MODE ACTIVE]

> Add user authentication to this Express app

Claude: I'll analyze the codebase and create a plan for adding 
authentication. Let me first understand the current structure...

[Analysis phase - Claude reads relevant files]

Plan:
1. Install required dependencies (bcrypt, jsonwebtoken, express-session)
2. Create auth middleware in src/middleware/auth.js
3. Add login/register routes in src/routes/auth.js
4. Update User model with password hashing
5. Protect existing routes with auth middleware
6. Add tests for auth functionality

Does this plan look good? (Y/n/modify)
```

### Lesson 5.2: Thinking Levels

Control how deeply Claude thinks about problems:

| Level | Use Case | Token Cost |
|-------|----------|------------|
| `think` | Simple tasks, clear requirements | Low |
| `think hard` | Complex logic, multiple considerations | Medium |
| `think harder` | Performance-critical, security-sensitive | High |
| `ultrathink` | Legacy integration, complex algorithms | Very High |

#### Setting Thinking Level

```bash
# Command line
claude --thinking ultrathink

# In conversation
> Set thinking level to hard

# In settings.json
{
  "thinking": "think hard"
}
```

### Lesson 5.3: Git Integration

Claude Code has built-in Git awareness:

```
> Show me what changed in the last commit

> Create a branch for the new feature

> Generate a commit message for these changes

> Explain the merge conflict in src/app.js

> Revert the changes to package.json
```

#### Git Workflows with Claude

```
# Feature branch workflow
> Create a branch called "feature/user-auth"
> Implement JWT authentication
> Run tests
> Commit with message "feat: add JWT authentication"
> Push to origin

# Code review
> Review the changes in the last 3 commits
> Suggest improvements
> Check for security issues
```

### Lesson 5.4: Working with Large Codebases

#### Context Management Strategies

```
> Focus on the src/auth directory only

> Ignore node_modules and build folders

> Show me only the public API of this module

> Create a summary of the database schema
```

#### Using `/compact`

When conversations get long:

```
> /compact

[Conversation summarized - previous context condensed]
```

This reduces token usage while preserving important context.

### Lesson 5.5: Cost Management

#### Monitoring Usage

```
> /cost

Session cost: $2.34
Today's total: $8.92
This month: $45.67
```

#### Cost-Saving Strategies

1. **Use `-p` for simple queries** (non-interactive, cheaper)
2. **Clear history often** (`/clear` reduces context tokens)
3. **Be specific in prompts** (reduces back-and-forth)
4. **Use appropriate thinking level** (don't overthink simple tasks)
5. **Set budget limits** in settings

### Exercise 5.1: Advanced Workflow

1. Enable Plan Mode and ask Claude to design a caching system
2. Set thinking level to "hard" for a complex refactoring
3. Use `/cost` to track your spending
4. Practice the `/compact` command after a long conversation
5. Generate a detailed commit message for your changes

---

## Module 6: Extension Systems

### Lesson 6.1: Model Context Protocol (MCP)

MCP allows Claude to connect to external tools and services.

#### What MCP Enables

- **Database queries** directly from Claude
- **Jira/Linear** ticket creation and updates
- **Slack** notifications
- **GitHub** PR management
- **Custom APIs** and internal tools

#### Installing an MCP Server

```bash
# Example: PostgreSQL MCP
npm install -g @modelcontextprotocol/server-postgres

# Add to Claude Code configuration
claude mcp add postgres node @modelcontextprotocol/server-postgres
```

#### Using MCP in Claude

```
> Query the users table for active accounts

> Create a Jira ticket for this bug

> Send a Slack message to the team channel

> Check the status of GitHub PR #123
```

#### Popular MCP Servers

| Server | Purpose |
|--------|---------|
| `@modelcontextprotocol/server-postgres` | PostgreSQL database access |
| `@modelcontextprotocol/server-sqlite` | SQLite database access |
| `@modelcontextprotocol/server-github` | GitHub integration |
| `@modelcontextprotocol/server-slack` | Slack messaging |
| `@modelcontextprotocol/server-puppeteer` | Browser automation |

### Lesson 6.2: Hooks System

Hooks let you automate actions at specific events.

#### Hook Types

| Hook | When Triggered | Use Case |
|------|----------------|----------|
| `PreToolUse` | Before any tool executes | Logging, validation |
| `PostToolUse` | After tool execution | Cleanup, notifications |
| `SessionStart` | When Claude starts | Setup, context loading |
| `SessionEnd` | When Claude exits | Summary, cleanup |

#### Creating a Hook

Create `.claude/hooks/log-tools.js`:

```javascript
// PreToolUse hook - logs all tool usage
module.exports = {
  type: 'PreToolUse',
  handler: async (context, toolName, params) => {
    console.log(`[${new Date().toISOString()}] Tool: ${toolName}`);
    console.log(`  Params:`, params);
    
    // Return true to allow, false to block
    return true;
  }
};
```

#### Registering Hooks

In `.claude/hooks/index.js`:

```javascript
module.exports = [
  require('./log-tools'),
  require('./notify-slack'),
  require('./cost-tracker')
];
```

### Lesson 6.3: Subagents

Subagents are specialized AI instances for specific tasks.

#### Creating a Subagent

Create `.claude/agents/code-reviewer.md`:

```markdown
---
name: code-reviewer
description: Expert code reviewer focusing on best practices
---

You are an expert code reviewer. When reviewing code:

1. Check for:
   - Security vulnerabilities
   - Performance issues
   - Code smells
   - Test coverage
   - Documentation

2. Provide:
   - Specific line-by-line feedback
   - Actionable suggestions
   - Severity ratings (Critical/Warning/Info)

3. Format:
   - Use GitHub-style review comments
   - Include code examples for fixes
   - Prioritize issues by impact
```

#### Using Subagents

```
> @code-reviewer Review the auth module

> @security-audit Check for SQL injection vulnerabilities

> @performance-optimizer Analyze the database queries

> @docs-writer Create API documentation for these endpoints
```

#### Parallel Subagents

```
> Run these subagents in parallel:
> - @test-writer for src/utils.js
> - @docs-writer for src/api.js
> - @security-audit for src/auth.js
```

### Lesson 6.4: Skills System

Skills are reusable capabilities that can be shared across projects.

#### Creating a Skill

Create `.claude/skills/react-component.md`:

```markdown
---
name: react-component
description: Generate React components with best practices
---

When creating React components:

1. Use functional components with hooks
2. Include PropTypes or TypeScript interfaces
3. Add JSDoc comments
4. Follow naming: PascalCase for components
5. Include basic styling with CSS modules or styled-components
6. Add error boundaries where appropriate

Template:
```tsx
import React from 'react';
import styles from './ComponentName.module.css';

interface ComponentNameProps {
  // Define props here
}

/**
 * Component description
 */
export const ComponentName: React.FC<ComponentNameProps> = (props) => {
  // Implementation
};
```
```

#### Using Skills

```
> Use the react-component skill to create a Button component

> Apply the api-endpoint skill for the new user route

> Load the testing skill and write tests for this module
```

### Exercise 6.1: Build an Extension

1. **Create an MCP server** (or use existing) to:
   - Query a SQLite database
   - Return results in a formatted table

2. **Create a subagent** for:
   - Code review with specific focus areas
   - Test case generation

3. **Create a hook** that:
   - Logs all file edits
   - Calculates cost per operation

---

## Module 7: Real-World Projects

### Project 1: Todo App with Authentication

**Objective:** Build a full-stack todo application

#### Requirements
- User registration/login
- Create, read, update, delete todos
- Mark todos as complete
- Filter by status
- Responsive design

#### Tech Stack
- Frontend: React, TypeScript, Tailwind
- Backend: Node.js, Express
- Database: PostgreSQL
- Auth: JWT

#### Claude Prompts to Use

```
# Setup
> Initialize a new React + TypeScript project with Vite
> Set up Express server with TypeScript
> Create PostgreSQL database schema for users and todos

# Features
> Implement JWT authentication middleware
> Create login and register React components
> Build a TodoList component with CRUD operations
> Add filtering by status (all/active/completed)

# Polish
> Style the app with Tailwind CSS
> Add form validation
> Implement error handling
> Write tests for API endpoints
```

### Project 2: API Integration Dashboard

**Objective:** Create a dashboard that fetches and displays data from external APIs

#### Requirements
- Connect to GitHub API
- Display user repositories
- Show commit history
- Visualize language statistics
- Cache data for performance

#### Tech Stack
- Frontend: Next.js
- Styling: Tailwind + Recharts
- API: GitHub REST API
- Caching: Redis

#### Claude Prompts to Use

```
# Setup
> Create a Next.js app with TypeScript
> Set up Redis for caching
> Configure GitHub API authentication

# Features
> Build a page to search GitHub users
> Display repository list with pagination
> Create a commit history component
> Build a language statistics chart

# Optimization
> Implement Redis caching for API calls
> Add loading states and error handling
> Optimize with React Query
> Deploy to Vercel
```

### Project 3: CLI Tool with Claude Code

**Objective:** Build a command-line tool using Claude Code's patterns

#### Requirements
- Parse command-line arguments
- Interactive prompts
- File operations
- Configuration management
- Error handling

#### Tech Stack
- Node.js
- TypeScript
- Commander.js
- Inquirer.js

#### Claude Prompts to Use

```
# Setup
> Initialize a Node.js CLI project with TypeScript
> Set up Commander.js for argument parsing
> Configure Inquirer for interactive prompts

# Features
> Create a file generator command
> Add a configuration management system
> Implement logging with different levels
> Build a template system

# Polish
> Add comprehensive error handling
> Create unit tests
> Write documentation
> Publish to npm
```

### Exercise 7.1: Choose Your Project

Select one project above and:

1. Create a detailed plan with Claude in Plan Mode
2. Implement the core features
3. Add tests and documentation
4. Deploy or publish the project
5. Reflect on what you learned

---

## Module 8: Pro Tips & Best Practices

### Lesson 8.1: Prompt Engineering for Claude Code

#### The 5W1H Framework

| Element | Question | Example |
|---------|----------|---------|
| **What** | What needs to be done? | "Create a login form" |
| **Why** | Why is this needed? | "For user authentication" |
| **Where** | Where should changes go? | "In src/components/Login.tsx" |
| **When** | Any timing constraints? | "Before the next release" |
| **Who** | Who will use this? | "End users" |
| **How** | Any specific approach? | "Use React Hook Form" |

#### Example: Good vs Bad Prompts

**❌ Bad:**
```
> Fix this
```

**✅ Good:**
```
> The login function in src/auth.js returns null instead of a token. 
> It's used by the frontend to authenticate users. 
> Please debug and fix the issue, then verify with a test.
```

### Lesson 8.2: Context Management Strategies

#### Strategy 1: Progressive Disclosure

```
> First, show me the structure of the auth module
> [Review output]
> Now focus on the login function specifically
> [Review output]
> Add error handling for invalid credentials
```

#### Strategy 2: Reference Files

```
> Use the patterns from src/utils/validation.js for the new form
> Follow the same structure as src/components/Button.tsx
> Apply the error handling from src/middleware/error.js
```

#### Strategy 3: Summarize and Continue

```
> Summarize what we've done so far
> [Review summary]
> Now let's add the email verification feature
```

### Lesson 8.3: Debugging with Claude

#### The Debugging Protocol

1. **Describe the symptom**
   ```
   > The app crashes when I submit the login form
   ```

2. **Provide context**
   ```
   > Here's the error message: [paste error]
   > The crash happens in src/components/Login.tsx
   ```

3. **Show relevant code**
   ```
   > Read the Login component and the auth API call
   ```

4. **Iterate on solutions**
   ```
   > Try the first fix you suggested
   > That didn't work. Let's try a different approach
   ```

### Lesson 8.4: Security Best Practices

#### Never Do This

```
> ❌ claude --dangerously-skip-permissions in production
> ❌ Paste API keys directly in prompts
> ❌ Allow unlimited Bash access without review
> ❌ Auto-approve all file deletions
```

#### Always Do This

```
> ✅ Review all code changes before committing
> ✅ Use environment variables for secrets
> ✅ Enable approval for destructive operations
> ✅ Set cost limits for sessions
> ✅ Audit Claude's changes in git diffs
```

### Lesson 8.5: Team Collaboration

#### Sharing CLAUDE.md

```bash
# Add to version control
git add CLAUDE.md
git commit -m "docs: add Claude Code context"

# Share with team
# Everyone gets the same project context
```

#### Code Review Workflow

```
> @code-reviewer Review this PR for security issues
> @performance-optimizer Check for performance bottlenecks
> @test-writer Suggest additional test cases

# Combine with human review
# Human: Focus on architecture and business logic
# Claude: Focus on patterns, security, and consistency
```

### Lesson 8.6: Performance Optimization

#### Claude Code Performance Tips

1. **Use specific file references**
   ```
   > Edit src/utils/helpers.js  # Fast
   > Find and edit all files    # Slow
   ```

2. **Batch related changes**
   ```
   > Rename User to Customer in these 3 files: src/models/User.js, src/routes/user.js, src/controllers/user.js
   ```

3. **Clear history between unrelated tasks**
   ```
   > /clear
   > Now let's work on a different feature
   ```

4. **Use appropriate model**
   ```
   # Simple tasks
   claude --model claude-haiku-3-5-20241022
   
   # Complex tasks
   claude --model claude-opus-4-20250514
   ```

### Exercise 8.1: Pro Challenge

1. **Optimize a slow prompt:**
   - Find a prompt that took many iterations
   - Rewrite it using the 5W1H framework
   - Compare the results

2. **Security audit:**
   - Use `@security-audit` subagent on your project
   - Fix all critical issues
   - Document the changes

3. **Team onboarding:**
   - Create a comprehensive CLAUDE.md
   - Add custom slash commands for your team
   - Document your Claude Code workflow

---

## Appendix A: Quick Reference Cheatsheet

### Essential Commands

```bash
# Installation
curl -fsSL https://claude.ai/install.sh | bash

# Basic usage
claude                          # Interactive mode
claude "task description"       # One-time task
claude -p "query"              # Non-interactive query
claude -c                      # Continue conversation
claude -r <id>                 # Resume specific conversation

# Flags
claude --dangerously-skip-permissions  # Skip all prompts
claude --max-cost 5.00        # Budget limit
claude --thinking hard        # Set thinking level
claude --model <model-name>   # Specify model
```

### Slash Commands

| Command | Description |
|---------|-------------|
| `/clear` | Clear conversation history |
| `/help` | Show available commands |
| `/cost` | Show session cost |
| `/compact` | Summarize conversation |
| `/exit` | Exit Claude Code |
| `/plan` | Toggle Plan Mode |

### File Structure

```
project/
├── .claude/
│   ├── CLAUDE.md           # Project context
│   ├── commands/           # Custom slash commands
│   │   ├── test.md
│   │   └── commit.md
│   ├── agents/             # Subagent definitions
│   │   └── code-reviewer.md
│   ├── hooks/              # Automation hooks
│   │   └── log-tools.js
│   └── skills/             # Reusable skills
│       └── react-component.md
└── src/
    └── ...
```

### Thinking Levels

| Level | Command | Use For |
|-------|---------|---------|
| Default | (none) | Simple, clear tasks |
| Think | `--thinking think` | Standard development |
| Hard | `--thinking hard` | Complex logic |
| Harder | `--thinking harder` | Performance/security |
| Ultrathink | `--thinking ultrathink` | Complex algorithms |

---

## Appendix B: Troubleshooting

### Common Issues

#### Issue: "Claude is not responding"
**Solution:**
- Check internet connection
- Try `Ctrl+C` to cancel and retry
- Clear conversation with `/clear`
- Restart Claude Code

#### Issue: "Permission denied for Bash"
**Solution:**
- Review the command before approving
- Use `--allowedTools` flag for specific permissions
- Check if command is safe to run

#### Issue: "Cost is too high"
**Solution:**
- Use `/compact` to reduce context
- Clear history with `/clear`
- Use `-p` for simple queries
- Set `--max-cost` limit

#### Issue: "Changes are not what I wanted"
**Solution:**
- Use Plan Mode for complex tasks
- Be more specific in prompts
- Review changes with `git diff` before committing
- Use `git checkout` to revert if needed

---

## Appendix C: Additional Resources

### Official Documentation
- [Claude Code Docs](https://code.claude.com/docs)
- [Anthropic API Docs](https://docs.anthropic.com)

### Community Resources
- [Claude Code GitHub](https://github.com/anthropics/claude-code)
- [MCP Servers Registry](https://github.com/modelcontextprotocol/servers)
- [Community Discord](https://discord.gg/anthropic)

### Learning Paths
- **Beginner:** Modules 1-3
- **Intermediate:** Modules 4-5
- **Advanced:** Modules 6-8
- **Expert:** All modules + custom extensions

---

## Course Completion Checklist

- [ ] Installed and configured Claude Code
- [ ] Completed all exercises in Modules 1-3
- [ ] Created custom CLAUDE.md and slash commands
- [ ] Used Plan Mode and thinking levels
- [ ] Built at least one real-world project
- [ ] Created custom subagent or MCP integration
- [ ] Optimized prompts using best practices
- [ ] Shared knowledge with your team
- [ ] Stayed within budget while learning
- [ ] Feel confident using Claude Code daily

---

**Congratulations!** You've completed the Claude Code: From Beginner to Pro course. Keep practicing, stay curious, and happy coding! 🚀

---

*This course is a living document. Check for updates at [course repository URL].*
