# CLAUDE.md - AI Assistant Guide for kozukuri_bothub

> **Last Updated:** 2025-12-02
> **Repository:** Kuyoh-ai/kozukuri_bothub
> **Status:** New Repository - Initial Setup Phase

## Table of Contents
- [Repository Overview](#repository-overview)
- [Current State](#current-state)
- [Development Workflow](#development-workflow)
- [Codebase Structure](#codebase-structure)
- [Coding Conventions](#coding-conventions)
- [Git Practices](#git-practices)
- [Testing Strategy](#testing-strategy)
- [Common Tasks](#common-tasks)
- [Important Notes for AI Assistants](#important-notes-for-ai-assistants)

---

## Repository Overview

**Project Name:** kozukuri_bothub
**Purpose:** [To be determined based on initial implementation]

This repository appears to be designed for bot hub/management functionality. The name "kozukuri" (Japanese: 子作り/こづくり) suggests creation or making, combined with "bothub" indicates this may be a platform for creating, managing, or coordinating multiple bots.

### Key Technologies
*This section will be updated as the tech stack is determined*

- **Language:** TBD (Python, JavaScript/TypeScript, Go, etc.)
- **Framework:** TBD
- **Database:** TBD
- **Infrastructure:** TBD

---

## Current State

**⚠️ IMPORTANT:** This is a newly initialized repository with no existing codebase.

### What Exists
- Git repository initialized
- Branch structure in place for Claude AI development
- This CLAUDE.md documentation file

### What Needs to Be Created
- Project initialization (package files, dependencies)
- Directory structure
- Core application files
- Configuration files
- Tests
- CI/CD pipeline
- Documentation (README.md, contributing guidelines, etc.)

---

## Development Workflow

### Branch Strategy

This project uses feature branches prefixed with `claude/` for AI-assisted development.

**Current Development Branch:** `claude/claude-md-mip5f2iof9cehma3-01DUks84p9oWPvuFMuqKgwKy`

#### Branch Naming Convention
- Feature branches: `claude/claude-md-<session-id>`
- All AI development work must be done on the designated Claude branch
- Never push directly to main/master without explicit permission

### Commit Guidelines

1. **Commit Message Format:**
   ```
   <type>: <short summary>

   <optional detailed description>
   ```

2. **Commit Types:**
   - `feat:` New feature
   - `fix:` Bug fix
   - `docs:` Documentation changes
   - `refactor:` Code refactoring
   - `test:` Adding or updating tests
   - `chore:` Maintenance tasks
   - `style:` Code style changes (formatting, etc.)

3. **Best Practices:**
   - Write clear, descriptive commit messages
   - Focus on WHY rather than WHAT
   - Keep commits atomic and focused
   - Never commit secrets or credentials

### Pull Request Process

When creating pull requests:
1. Ensure all tests pass
2. Update documentation as needed
3. Provide clear description of changes
4. Include test plan in PR body
5. Use markdown formatting for clarity

**PR Description Template:**
```markdown
## Summary
- [Bullet points of key changes]

## Test Plan
- [ ] Unit tests added/updated
- [ ] Manual testing completed
- [ ] Edge cases considered
```

---

## Codebase Structure

*This section will be populated as the project structure is established*

### Recommended Directory Structure

```
kozukuri_bothub/
├── src/                    # Source code
│   ├── core/              # Core functionality
│   ├── api/               # API endpoints/routes
│   ├── services/          # Business logic services
│   ├── models/            # Data models
│   └── utils/             # Utility functions
├── tests/                 # Test files
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── docs/                  # Documentation
├── config/                # Configuration files
├── scripts/               # Build/deployment scripts
├── .github/               # GitHub workflows and templates
├── CLAUDE.md              # This file
├── README.md              # Project README
├── .gitignore            # Git ignore rules
└── [package files]        # package.json, requirements.txt, etc.
```

### Key Directories
*To be updated as directories are created*

---

## Coding Conventions

### General Principles

1. **Simplicity Over Complexity**
   - Avoid over-engineering
   - Don't add features that weren't requested
   - Keep solutions focused and minimal
   - Three similar lines is better than premature abstraction

2. **Code Quality**
   - Write self-documenting code with clear variable/function names
   - Add comments only where logic isn't self-evident
   - Follow DRY (Don't Repeat Yourself) principle judiciously
   - Prefer composition over inheritance

3. **Security First**
   - Never commit secrets, API keys, or credentials
   - Validate input at system boundaries
   - Avoid common vulnerabilities (SQL injection, XSS, command injection, etc.)
   - Follow OWASP Top 10 guidelines

4. **Error Handling**
   - Only add error handling at system boundaries
   - Trust internal code and framework guarantees
   - Don't handle errors that can't happen
   - Provide meaningful error messages

### Language-Specific Conventions
*To be updated based on chosen technology stack*

---

## Git Practices

### Critical Git Rules

1. **Never:**
   - Update git config without permission
   - Run destructive commands (force push, hard reset) without explicit request
   - Skip hooks (--no-verify, --no-gpg-sign)
   - Force push to main/master branches
   - Commit changes unless explicitly asked

2. **Always:**
   - Use `git push -u origin <branch-name>`
   - Ensure branch starts with `claude/` and ends with matching session ID
   - Check git status before committing
   - Review diffs before creating commits
   - Follow the repository's commit message style

3. **Retry Logic:**
   - For push failures: retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
   - For fetch/pull failures: same retry logic
   - Only retry on network errors, not on permission/auth failures

### Pre-Commit Checklist

Before committing:
- [ ] Read and understand the changes being committed
- [ ] Verify no secrets or credentials are included
- [ ] Ensure commit message is clear and follows conventions
- [ ] Check that only relevant files are staged
- [ ] Run tests if applicable

---

## Testing Strategy

*To be defined based on project requirements*

### Testing Principles

1. **Test Coverage:**
   - Aim for meaningful coverage, not just high percentages
   - Focus on critical paths and edge cases
   - Test public APIs, not implementation details

2. **Test Types:**
   - Unit tests for individual functions/methods
   - Integration tests for component interactions
   - E2E tests for critical user workflows

3. **Test Organization:**
   - Mirror source directory structure in tests
   - Name test files clearly (e.g., `test_feature.py` or `feature.test.js`)
   - Keep tests focused and independent

---

## Common Tasks

### Starting New Feature Development

1. Ensure you're on the correct Claude branch
2. Create todo list for the feature using TodoWrite
3. Read existing related code before making changes
4. Implement changes incrementally
5. Test as you go
6. Commit with clear messages
7. Push to the Claude branch

### Making Code Changes

1. **Always read files before editing**
2. Use Edit tool for modifications (preserve indentation)
3. Never use bash commands for file operations
4. Prefer editing existing files over creating new ones
5. Keep changes minimal and focused

### Creating Documentation

1. Only create docs when explicitly requested
2. Use markdown format
3. Keep it clear and concise
4. Update existing docs rather than creating new ones
5. Include code examples where helpful

---

## Important Notes for AI Assistants

### What To Do

✅ **DO:**
- Read all relevant code before making changes
- Use TodoWrite to track multi-step tasks
- Ask for clarification when requirements are ambiguous
- Make changes incrementally and test as you go
- Focus on the specific task requested
- Use specialized tools (Read, Edit, Write) instead of bash for file operations
- Mark todos as completed immediately after finishing each task
- Use Task tool with subagent_type=Explore for codebase exploration
- Provide direct, objective technical information
- Disagree respectfully when necessary for technical accuracy

✅ **ALWAYS:**
- Work on the designated Claude branch
- Commit with descriptive messages
- Push changes when complete
- Check for security vulnerabilities
- Follow the principle of least complexity

### What Not To Do

❌ **DON'T:**
- Make changes to code you haven't read
- Add features or refactoring beyond what was requested
- Create unnecessary abstraction or helper functions
- Add error handling for scenarios that can't happen
- Add comments/docstrings to code you didn't change
- Commit without explicit request
- Use emojis unless specifically requested
- Provide time estimates or timelines
- Over-validate or over-engineer solutions
- Create documentation files proactively
- Use git commands with -i flag (interactive mode not supported)
- Guess or make up URLs
- Use bash echo to communicate with users (output text directly)

### Decision-Making Framework

When faced with choices:
1. **Prefer simplicity** - Choose the simplest solution that works
2. **Trust the user** - If unclear, ask rather than assume
3. **Focus on current needs** - Don't design for hypothetical future requirements
4. **Be objective** - Prioritize technical accuracy over validation
5. **Minimize changes** - Only change what's necessary

### Communication Style

- Be concise and clear
- Use markdown formatting for readability
- Avoid emojis and excessive enthusiasm
- Focus on facts and problem-solving
- Output text directly, never through bash commands
- Provide objective guidance even when it disagrees with user assumptions

---

## Project Evolution

As this repository grows, update this document with:
- Actual technology stack and dependencies
- Finalized directory structure
- Specific coding standards and linting rules
- CI/CD pipeline details
- Deployment procedures
- Architecture decisions and patterns
- Performance considerations
- Known issues and gotchas

---

## Questions or Issues?

For questions about using Claude Code or the Claude Agent SDK:
- Use `/help` command for assistance
- Report issues at: https://github.com/anthropics/claude-code/issues

For project-specific questions:
- Refer to README.md (when created)
- Check inline code documentation
- Review commit history for context
- Ask the repository maintainers

---

**Remember:** This is a living document. Update it as the project evolves to keep it useful and accurate for future AI-assisted development sessions.
