# CLAUDE.md - AI Assistant Guide

> **Status**: This is a new project repository. This document will be updated as the codebase develops.
> **Last Updated**: 2026-01-22

## Purpose

This document serves as a comprehensive guide for AI assistants (like Claude) working on this repository. It explains the codebase structure, development workflows, coding conventions, and best practices to ensure consistent, high-quality contributions.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflow](#development-workflow)
4. [Coding Conventions](#coding-conventions)
5. [Git Practices](#git-practices)
6. [Testing Guidelines](#testing-guidelines)
7. [AI Assistant Best Practices](#ai-assistant-best-practices)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)

---

## Project Overview

### Current State
- **Status**: New project, initial setup phase
- **Tech Stack**: To be determined
- **Primary Language**: To be determined
- **Framework**: To be determined

### Project Goals
*To be documented as project requirements are established*

### Key Dependencies
*To be documented when dependencies are added*

---

## Repository Structure

### Current Structure
```
/
├── .git/              # Git repository metadata
└── CLAUDE.md          # This file - AI assistant guide
```

### Planned Structure
*This section should be updated as the project structure is established. Include:*
- Source code directories
- Test directories
- Configuration files
- Documentation
- Build artifacts
- Assets/resources

### Key Entry Points
*To be documented when codebase is established*

---

## Development Workflow

### Branch Strategy

**Main Branches**:
- `main` (or `master`): Production-ready code
- Feature branches: Use `claude/` prefix for AI-generated work (e.g., `claude/add-feature-XYZ`)

**Workflow**:
1. Create feature branch from main
2. Develop and test changes
3. Commit with clear, descriptive messages
4. Push to remote
5. Create pull request for review
6. Merge after approval

### Setting Up Development Environment

*To be documented when project dependencies are established*

```bash
# Steps to be added:
# 1. Clone repository
# 2. Install dependencies
# 3. Configure environment
# 4. Run initial build/setup
```

### Running the Project

*To be documented when build/run commands are established*

---

## Coding Conventions

### General Principles

1. **Simplicity First**: Write simple, readable code. Avoid over-engineering.
2. **Consistency**: Follow existing patterns in the codebase.
3. **Documentation**: Comment complex logic, but prefer self-documenting code.
4. **Error Handling**: Handle errors at appropriate boundaries (user input, external APIs).
5. **Security**: Never introduce common vulnerabilities (XSS, SQL injection, command injection, etc.).

### Language-Specific Conventions

*To be updated based on chosen programming language(s)*

#### Naming Conventions
- **Files**: TBD
- **Functions**: TBD
- **Variables**: TBD
- **Classes**: TBD
- **Constants**: TBD

#### Code Style
- **Indentation**: TBD
- **Line Length**: TBD
- **Imports**: TBD

### Documentation Standards

- **Comments**: Explain "why", not "what" (code should be self-explanatory)
- **Function Documentation**: TBD (JSDoc, docstrings, etc.)
- **README Files**: Each major module should have clear documentation

---

## Git Practices

### Commit Messages

Follow conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples**:
```
feat(auth): add user authentication system

Implement JWT-based authentication with login, logout, and token refresh.

- Add authentication middleware
- Create user session management
- Implement token validation
```

```
fix(api): resolve race condition in data fetch

Handle concurrent requests properly by implementing request queuing.
```

### Git Operations

**Pushing Changes**:
```bash
# Always use -u flag for new branches
git push -u origin <branch-name>

# Branch names for AI work should start with 'claude/'
# Example: claude/add-feature-ABC123
```

**Fetching/Pulling**:
```bash
# Prefer specific branch fetches
git fetch origin <branch-name>

# For pulls
git pull origin <branch-name>
```

**Network Reliability**:
- If push/fetch/pull fails due to network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

### What NOT to Commit

- Secrets, API keys, credentials (.env files with sensitive data)
- Build artifacts (unless explicitly required)
- Dependencies (node_modules, venv, etc.)
- IDE-specific files (.vscode, .idea, unless agreed upon)
- Large binary files (without Git LFS)
- Personal configuration files

---

## Testing Guidelines

### Test Structure
*To be documented when testing framework is chosen*

### Running Tests
```bash
# Commands to be added
```

### Test Coverage
*Define coverage requirements when established*

### Writing Tests
- Test behavior, not implementation
- Use descriptive test names
- Follow AAA pattern: Arrange, Act, Assert
- Keep tests independent and isolated

---

## AI Assistant Best Practices

### Before Making Changes

1. **Read First**: Always read files before modifying them
2. **Understand Context**: Review related code and dependencies
3. **Check Existing Patterns**: Follow established conventions in the codebase
4. **Ask Questions**: Use AskUserQuestion tool when unclear about requirements

### Making Changes

1. **Minimize Scope**: Only change what's necessary for the task
2. **Avoid Over-Engineering**:
   - Don't add features not requested
   - Don't create abstractions for single-use code
   - Don't add error handling for impossible scenarios
   - Don't refactor unrelated code
3. **Security First**: Always check for security vulnerabilities
4. **Test Changes**: Verify changes work as expected

### Code Quality

1. **No Premature Optimization**: Write clear code first
2. **No Unnecessary Comments**: Code should be self-documenting
3. **No Dead Code**: Remove unused code completely (no commented code, no `_unused` variables)
4. **No Backwards Compatibility Hacks**: Delete cleanly, don't leave artifacts

### Communication

1. **Be Concise**: Keep responses short and focused
2. **Be Precise**: Reference specific files and line numbers (e.g., `src/app.js:42`)
3. **Be Proactive**: Use TodoWrite to track complex tasks
4. **Be Honest**: If uncertain, investigate rather than guess

### Task Management

1. **Use TodoWrite**: For complex tasks with 3+ steps
2. **Update Progress**: Mark todos in_progress before starting
3. **Complete Immediately**: Mark todos complete as soon as finished
4. **One Task at a Time**: Only one task should be in_progress

### Tools Usage

1. **Prefer Specialized Tools**: Use Read/Edit/Write instead of bash cat/sed/echo
2. **Parallel Execution**: Run independent tools in parallel when possible
3. **Use Task Tool**: For exploration and complex searches
4. **Search Efficiently**:
   - Use Glob for file patterns
   - Use Grep for content search
   - Use Task+Explore for broad codebase questions

---

## Common Tasks

### Adding a New Feature

1. Read relevant existing code
2. Plan implementation (use TodoWrite for complex features)
3. Implement following conventions
4. Write/update tests
5. Update documentation
6. Commit and push

### Fixing a Bug

1. Reproduce the issue (if possible)
2. Identify root cause
3. Implement minimal fix
4. Add test to prevent regression
5. Commit with clear message

### Refactoring

1. Ensure tests exist before refactoring
2. Make small, incremental changes
3. Run tests after each change
4. Keep commits atomic and focused

### Updating Documentation

1. Keep documentation close to code
2. Update as changes are made (not separately)
3. Ensure examples are tested/verified
4. Use clear, simple language

---

## Troubleshooting

### Common Issues

*This section will be populated with common issues and solutions as they arise*

### Getting Help

*To be updated with project-specific help resources*

- Check existing documentation
- Review similar code in the codebase
- Ask user for clarification when needed

---

## Updating This Document

This document should be updated:

1. **When project structure changes**: Update Repository Structure section
2. **When conventions are established**: Update Coding Conventions
3. **When workflows change**: Update Development Workflow
4. **When new patterns emerge**: Add to Best Practices
5. **When issues are resolved**: Add to Troubleshooting

**Process for Updates**:
1. Make changes directly in this file
2. Commit with descriptive message
3. Ensure changes are clear and helpful
4. Remove "TBD" markers as information is added

---

## Quick Reference

### Essential Commands

```bash
# To be added as project develops
```

### Important Files

*To be documented as key files are created*

### Key Conventions Summary

- **Simplicity**: Minimal changes, no over-engineering
- **Security**: Always consider OWASP Top 10
- **Testing**: Test behavior, maintain coverage
- **Git**: Clear commits, feature branches, no secrets
- **AI Work**: Read first, minimize scope, track progress

---

## Notes for Future Development

As this project grows, ensure this document:

- Reflects actual codebase structure
- Documents established patterns
- Remains concise and actionable
- Is kept up-to-date with changes
- Serves as single source of truth for AI collaboration

**Remember**: This document exists to make AI assistance more effective. Keep it practical, accurate, and useful.
