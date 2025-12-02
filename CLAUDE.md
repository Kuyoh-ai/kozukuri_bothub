# CLAUDE.md - AI Assistant Guide for kozukuri_bothub

> **Last Updated:** 2025-12-02
> **Repository:** Kuyoh-ai/kozukuri_bothub
> **Status:** New Repository - Initial Setup Phase

## Table of Contents
- [Repository Overview](#repository-overview)
  - [Project Philosophy: WHY, WHAT, HOW](#project-philosophy-why-what-how)
  - [Key Technologies](#key-technologies)
- [Current State](#current-state)
- [Development Workflow](#development-workflow)
  - [Branch Strategy](#branch-strategy)
  - [Commit Guidelines](#commit-guidelines)
  - [Pull Request Process](#pull-request-process)
- [Codebase Structure](#codebase-structure)
- [Coding Conventions](#coding-conventions)
  - [General Principles](#general-principles)
  - [Language-Specific Conventions (Python)](#language-specific-conventions-python)
- [Git Practices](#git-practices)
- [Testing Strategy](#testing-strategy)
- [Configuration Management](#configuration-management)
  - [Environment Variables (.env)](#environment-variables-env)
  - [Bot-Specific Configuration (YAML)](#bot-specific-configuration-yaml)
- [Common Tasks](#common-tasks)
- [Important Notes for AI Assistants](#important-notes-for-ai-assistants)
- [Project Evolution](#project-evolution)

---

## Repository Overview

**Project Name:** kozukuri_bothub
**Purpose:** All-in-one Discord bot management hub for running multiple bots with shared codebase on GCP

This repository provides a centralized platform for managing and operating multiple Discord bots. The name "kozukuri" (Japanese: 子作り) means "creation/making," combined with "bothub" to represent a hub for creating and managing Discord bots efficiently.

### Project Philosophy: WHY, WHAT, HOW

#### WHY (Purpose & Motivation)
1. **Efficient Multi-Bot Management** - Operate multiple Discord bots from a single codebase
2. **Code Reusability** - Share common functionality (cogs, utilities) across all bots
3. **Standardized GCP Deployment** - Streamline cloud infrastructure and operations
4. **Simplified Setup & Operations** - Enable clone-to-production workflow with minimal configuration
5. **Maintainability** - Centralize updates and improvements for all bots simultaneously

#### WHAT (Deliverables)
1. **Discord Bot Management Platform** - Python-based hub for multiple Discord bots
2. **Shared Cogs Library** - Reusable Discord.py cogs for common bot functionality
3. **Configuration Management System** - Environment variables (.env) + bot-specific settings (YAML)
4. **Automation Scripts** - Batch scripts for setup, service registration, and bot execution
5. **Cross-Platform Support** - Linux (production on GCP) and Windows (development)
6. **All-in-One Repository** - Complete solution from git clone to running bots

#### HOW (Technical Implementation)
1. **Core Technology** - Python 3.x with discord.py framework
2. **Shared Components** - Centralized cogs directory for reusable bot modules
3. **Configuration Strategy**
   - `.env` file for environment variables (tokens, credentials)
   - Individual `<bot_name>.yaml` files for bot-specific settings
   - Runtime configuration loading during bot startup
4. **Deployment Architecture** - GCP-based infrastructure with systemd service management
5. **Bot Capabilities**
   - React to @mentions and replies from users
   - Monitor specific channels for trigger phrases
   - Perform custom actions based on configured conditions

### Key Technologies

- **Language:** Python 3.9+
- **Framework:** discord.py (Discord API wrapper)
- **Configuration:** python-dotenv (.env), PyYAML (bot configs)
- **Infrastructure:** Google Cloud Platform (GCP)
- **Service Management:** systemd (Linux), manual execution (Windows)
- **Version Control:** Git

---

## Current State

**⚠️ IMPORTANT:** This is a newly initialized repository. The architecture and requirements have been documented, and implementation is ready to begin.

### What Exists
- Git repository initialized with proper branch structure
- Comprehensive CLAUDE.md documentation with:
  - WHY/WHAT/HOW project philosophy clearly defined
  - Complete directory structure specification
  - Configuration management strategy (.env + YAML)
  - Python coding conventions and best practices
  - Testing strategy with pytest
  - Detailed common tasks and workflows

### What Needs to Be Created

**Phase 1: Foundation**
- [ ] Directory structure (bots/, cogs/, config/, scripts/, tests/)
- [ ] Python package files (requirements.txt, requirements-dev.txt, setup.py)
- [ ] .gitignore file (exclude .env, __pycache__, etc.)
- [ ] .env.example template

**Phase 2: Core Components**
- [ ] Base bot template (bots/bot_template.py)
- [ ] Configuration loader module
- [ ] Shared cogs:
  - [ ] mention_responder.py
  - [ ] channel_monitor.py
  - [ ] common_utils.py
- [ ] Example bot implementation

**Phase 3: Automation Scripts**
- [ ] Linux setup script (scripts/linux/setup.sh)
- [ ] Linux service registration script (scripts/linux/register_service.sh)
- [ ] Linux bot startup script (scripts/linux/start_bot.sh)
- [ ] Windows setup script (scripts/windows/setup.bat)
- [ ] Windows bot startup script (scripts/windows/start_bot.bat)

**Phase 4: Testing & Documentation**
- [ ] Test framework setup (pytest configuration)
- [ ] Test fixtures (conftest.py)
- [ ] Unit tests for cogs
- [ ] Integration tests for bots
- [ ] README.md with quick start guide
- [ ] Deployment guide (docs/deployment.md)
- [ ] Bot creation guide (docs/bot_creation.md)

**Phase 5: CI/CD**
- [ ] GitHub Actions workflow for testing
- [ ] Code quality checks (linting, type checking)
- [ ] Automated deployment scripts (optional)

---

## Development Workflow

### Branch Strategy

This project uses feature branches prefixed with `claude/` for AI-assisted development.

**Current Development Branch:** `claude/create-bot-hub-docs-01HQJBXmj7d7yCZioeJR2qcB`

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

### Directory Structure

```
kozukuri_bothub/
├── bots/                       # Individual bot implementations
│   ├── __init__.py
│   ├── bot_template.py        # Base template for creating new bots
│   └── example_bot.py         # Example bot implementation
│
├── cogs/                       # Shared cogs (reusable bot modules)
│   ├── __init__.py
│   ├── mention_responder.py   # Cog for handling @mentions and replies
│   ├── channel_monitor.py     # Cog for monitoring specific channels
│   └── common_utils.py        # Shared utility functions for cogs
│
├── config/                     # Bot configuration files
│   ├── .env.example           # Example environment variables template
│   └── example_bot.yaml       # Example bot-specific configuration
│
├── scripts/                    # Automation scripts
│   ├── linux/                 # Linux/GCP scripts
│   │   ├── setup.sh          # Environment setup script
│   │   ├── register_service.sh  # Systemd service registration
│   │   └── start_bot.sh      # Bot startup script
│   └── windows/               # Windows development scripts
│       ├── setup.bat         # Environment setup script
│       └── start_bot.bat     # Bot startup script
│
├── tests/                      # Test files
│   ├── __init__.py
│   ├── test_cogs/             # Cog unit tests
│   ├── test_bots/             # Bot integration tests
│   └── conftest.py            # Pytest configuration
│
├── docs/                       # Documentation
│   ├── setup_guide.md         # Setup and installation guide
│   ├── bot_creation.md        # Guide for creating new bots
│   └── deployment.md          # GCP deployment guide
│
├── .github/                    # GitHub workflows
│   └── workflows/
│       └── ci.yml             # CI/CD pipeline
│
├── .env                        # Environment variables (NOT committed)
├── .env.example                # Template for .env file
├── .gitignore                  # Git ignore rules
├── requirements.txt            # Python dependencies
├── requirements-dev.txt        # Development dependencies
├── setup.py                    # Package setup (optional)
├── CLAUDE.md                   # This file - AI assistant guide
└── README.md                   # Project README
```

### Key Directories Explained

#### `bots/`
Contains individual bot implementations. Each bot:
- Inherits from discord.py's `Bot` or `commands.Bot` class
- Loads shared cogs from the `cogs/` directory
- Reads its configuration from a corresponding YAML file in `config/`
- Can be run independently via startup scripts

#### `cogs/`
Shared, reusable Discord.py cogs that provide common functionality:
- **mention_responder.py** - Handles @mentions and reply detection
- **channel_monitor.py** - Monitors specific channels for trigger phrases
- **common_utils.py** - Shared utility functions used across cogs

Cogs are loaded by bots at runtime, enabling code reuse across multiple bots.

#### `config/`
Configuration management:
- **`.env`** - Environment variables (tokens, API keys, secrets) - NEVER commit this file
- **`<bot_name>.yaml`** - Bot-specific settings (channel IDs, trigger phrases, behavior configs)

#### `scripts/`
Automation scripts for setup and operation:
- **`linux/`** - Production scripts for GCP deployment
  - `setup.sh` - Installs dependencies, sets up Python environment
  - `register_service.sh` - Creates systemd service for a bot
  - `start_bot.sh` - Starts a specific bot
- **`windows/`** - Development scripts for Windows
  - `setup.bat` - Installs dependencies on Windows
  - `start_bot.bat` - Starts bot on Windows for testing

#### `tests/`
Test suite for ensuring code quality and functionality:
- Unit tests for individual cogs
- Integration tests for bot behavior
- Use pytest as the testing framework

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

### Language-Specific Conventions (Python)

1. **Code Style**
   - Follow PEP 8 style guidelines
   - Use 4 spaces for indentation (no tabs)
   - Maximum line length: 120 characters (flexible for readability)
   - Use type hints for function signatures
   - Use docstrings for modules, classes, and public functions

2. **Naming Conventions**
   - `snake_case` for functions, variables, and module names
   - `PascalCase` for class names
   - `UPPER_CASE` for constants
   - Prefix private methods/attributes with single underscore `_`

3. **Import Organization**
   ```python
   # Standard library imports
   import os
   import sys

   # Third-party imports
   import discord
   from discord.ext import commands

   # Local application imports
   from cogs.mention_responder import MentionResponder
   from config.loader import load_config
   ```

4. **Async/Await**
   - Use `async def` for all Discord.py event handlers and commands
   - Properly await all async functions
   - Handle exceptions in async contexts appropriately

5. **Error Handling**
   - Use specific exception types rather than bare `except:`
   - Log errors with proper context
   - Provide meaningful error messages to users when appropriate

6. **Discord.py Best Practices**
   - Use cogs for organizing bot functionality
   - Implement proper cleanup in `cog_unload` if needed
   - Use command checks and error handlers
   - Leverage discord.py's built-in rate limiting and error handling

7. **Configuration Handling**
   - Never hardcode tokens, API keys, or secrets
   - Load configuration at bot startup
   - Validate configuration before use
   - Provide clear error messages for missing/invalid config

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

### Testing Framework
- **Primary:** pytest
- **Coverage:** pytest-cov
- **Async Testing:** pytest-asyncio (for Discord.py async code)
- **Mocking:** unittest.mock / pytest-mock

### Testing Principles

1. **Test Coverage:**
   - Aim for meaningful coverage, not just high percentages
   - Focus on critical paths and edge cases
   - Test public APIs, not implementation details
   - Priority: Cogs > Bot initialization > Utility functions

2. **Test Types:**
   - **Unit Tests** - Individual cog methods, utility functions
   - **Integration Tests** - Cog interactions with Discord API (mocked)
   - **Configuration Tests** - YAML loading, environment variable validation

3. **Test Organization:**
   ```
   tests/
   ├── test_cogs/
   │   ├── test_mention_responder.py
   │   └── test_channel_monitor.py
   ├── test_bots/
   │   └── test_bot_initialization.py
   └── conftest.py  # Shared fixtures
   ```

4. **Testing Best Practices:**
   - Mock Discord API calls (don't hit real Discord servers in tests)
   - Use fixtures for common setup (bot instances, mock messages, etc.)
   - Test error conditions and edge cases
   - Keep tests isolated and independent
   - Name tests descriptively: `test_mention_responder_ignores_bot_messages`

### Running Tests
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=bots --cov=cogs --cov-report=html

# Run specific test file
pytest tests/test_cogs/test_mention_responder.py

# Run with verbose output
pytest -v
```

---

## Configuration Management

This project uses a two-tier configuration system: environment variables for secrets and YAML files for bot-specific settings.

### Environment Variables (.env)

The `.env` file stores sensitive information and should **NEVER** be committed to version control.

**Template (.env.example):**
```bash
# Discord Bot Tokens
# Add one token per bot, using the bot name as the key
EXAMPLE_BOT_TOKEN=your_discord_bot_token_here
ANOTHER_BOT_TOKEN=another_token_here

# Optional: API Keys for external services
OPENAI_API_KEY=your_openai_key_here
GOOGLE_API_KEY=your_google_key_here

# Optional: Database connection (if needed)
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# Optional: Logging level
LOG_LEVEL=INFO
```

**Loading in Python:**
```python
import os
from dotenv import load_dotenv

load_dotenv()  # Load .env file

bot_token = os.getenv('EXAMPLE_BOT_TOKEN')
if not bot_token:
    raise ValueError("EXAMPLE_BOT_TOKEN not found in environment variables")
```

### Bot-Specific Configuration (YAML)

Each bot has a corresponding YAML file in `config/<bot_name>.yaml` that defines its behavior and settings.

**Example: config/example_bot.yaml**
```yaml
# Bot basic settings
bot_name: "ExampleBot"
command_prefix: "!"
description: "An example Discord bot for demonstration purposes"

# Features to enable
features:
  mention_responder: true
  channel_monitor: true
  custom_commands: false

# Mention Responder Configuration
mention_responder:
  enabled: true
  response_message: "Hello! You mentioned me. How can I help?"
  ignore_bots: true
  allowed_channels: []  # Empty = all channels, or list channel IDs

# Channel Monitor Configuration
channel_monitor:
  enabled: true
  monitored_channels:
    - channel_id: 123456789012345678
      triggers:
        - keyword: "hello"
          response: "Hi there! Welcome to the server!"
          case_sensitive: false
        - keyword: "help"
          response: "Need assistance? Ask away!"
          case_sensitive: false
    - channel_id: 987654321098765432
      triggers:
        - keyword: "!alert"
          response: "Alert received! Notifying moderators..."
          case_sensitive: true

# Logging settings
logging:
  level: "INFO"  # DEBUG, INFO, WARNING, ERROR, CRITICAL
  format: "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
  file: "logs/example_bot.log"
```

**Loading in Python:**
```python
import yaml

def load_bot_config(bot_name: str) -> dict:
    """Load bot configuration from YAML file."""
    config_path = f"config/{bot_name}.yaml"
    try:
        with open(config_path, 'r', encoding='utf-8') as f:
            config = yaml.safe_load(f)
        return config
    except FileNotFoundError:
        raise FileNotFoundError(f"Configuration file not found: {config_path}")
    except yaml.YAMLError as e:
        raise ValueError(f"Invalid YAML in {config_path}: {e}")
```

### Configuration Best Practices

1. **Security**
   - NEVER commit `.env` files
   - Always use `.env.example` as a template
   - Rotate tokens/keys if accidentally committed
   - Use environment-specific .env files if needed (`.env.production`, `.env.development`)

2. **Validation**
   - Validate all configuration at bot startup
   - Provide clear error messages for missing/invalid config
   - Use type hints and validation libraries (e.g., pydantic) for complex configs

3. **Documentation**
   - Document all configuration options in YAML comments
   - Keep `.env.example` up to date
   - Include example values that are safe and descriptive

4. **Organization**
   - Group related settings together in YAML
   - Use consistent naming conventions
   - Keep configuration files focused and readable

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

### Creating a New Bot

1. Copy `bots/bot_template.py` to `bots/<new_bot_name>.py`
2. Create `config/<new_bot_name>.yaml` with bot-specific settings
3. Add bot token to `.env` as `<NEW_BOT_NAME>_TOKEN`
4. Update the bot script to load the correct config
5. Test locally before deploying to GCP
6. Create systemd service using `scripts/linux/register_service.sh`

### Adding a New Cog

1. Create new file in `cogs/<cog_name>.py`
2. Inherit from `commands.Cog`
3. Implement required functionality
4. Add configuration options to bot YAML files as needed
5. Write tests in `tests/test_cogs/test_<cog_name>.py`
6. Load the cog in relevant bots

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

As this repository grows, update this document to reflect:

### Technical Evolution
- **Dependency Updates** - Keep requirements.txt and library versions current
- **New Cogs** - Document newly added shared cogs and their purposes
- **API Changes** - Track discord.py version upgrades and breaking changes
- **Performance Optimizations** - Document any caching, rate limiting, or optimization strategies

### Operational Evolution
- **Deployment Patterns** - GCP infrastructure decisions and configurations
- **Monitoring & Logging** - Tools and strategies for production monitoring
- **Scaling Considerations** - Multi-instance deployment, load balancing
- **Backup & Recovery** - Database backups, configuration backups

### Development Practices
- **Linting Rules** - Specific flake8, pylint, mypy configurations
- **Code Review Standards** - Pull request review guidelines
- **Testing Coverage Goals** - Target coverage percentages and critical paths
- **Documentation Standards** - Docstring formats, API documentation

### Known Issues & Gotchas
- **Discord.py Quirks** - Common pitfalls and solutions
- **Rate Limiting** - Discord API rate limit handling strategies
- **GCP-Specific Issues** - Cloud platform gotchas and workarounds
- **Environment Differences** - Linux vs Windows development considerations

### Architecture Decisions
Document major decisions using ADR (Architecture Decision Record) format:
- Why certain patterns were chosen
- Trade-offs considered
- Alternatives rejected and why
- Impact on future development

**Example ADR Template:**
```markdown
## ADR-001: Use YAML for Bot Configuration

**Date:** 2025-12-02
**Status:** Accepted

**Context:** Need flexible, human-readable configuration for multiple bots

**Decision:** Use YAML files for bot-specific configuration, .env for secrets

**Consequences:**
- Pros: Easy to edit, supports complex nested structures, widely understood
- Cons: Requires PyYAML dependency, potential for formatting errors
- Alternatives considered: JSON (less human-friendly), TOML (less widely known)
```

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
