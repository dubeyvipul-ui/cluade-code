# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**cluade-code** is a personal playground and examples repository for experimenting with Claude Code. It contains prompts, snippets, and small demo projects exploring Anthropic's Claude Code CLI and related tooling.

- **Purpose**: Experimentation, learning, and demonstration — not a production application
- **Primary Language**: Python (configured via `.gitignore`; individual projects may use other languages)
- **Repository Type**: Monorepo-style playground with independent sub-projects

## Repository Structure

```
cluade-code/
├── CLAUDE.md          # This file — AI assistant guidance
├── README.md          # Project description
└── .gitignore         # Python-focused ignore patterns
```

As this is a playground repository, new projects and experiments are added over time. Each sub-directory typically represents an independent demo or experiment.

## Development Conventions

### Python Projects

When creating or working with Python projects in this repository:

- **Package manager**: Prefer `uv` for speed; `pip` is acceptable for simple scripts
- **Virtual environments**: Use `.venv/` (already in `.gitignore`)
- **Linting/formatting**: Use `ruff` for linting and formatting
- **Type checking**: Use `mypy` for static type analysis
- **Testing**: Use `pytest` for tests; place tests in `tests/` directories or as `test_*.py` files

#### Common Commands

```bash
# Create a virtual environment
uv venv

# Install dependencies
uv pip install -r requirements.txt
# or with pyproject.toml
uv pip install -e .

# Run linter
ruff check .

# Format code
ruff format .

# Type check
mypy .

# Run tests
pytest
```

### Code Style

- Follow PEP 8 for Python
- Use type hints for all function signatures
- Keep scripts focused and minimal — this is a playground, not production code
- Prefer clarity over cleverness in examples

## Git Workflow

### Branch Naming

- `master` — the default stable branch
- `claude/<description>-<session-id>` — branches created by Claude Code for specific tasks

### Commit Messages

Use clear, descriptive commit messages:
- `Add example: <description>` for new demos/experiments
- `Fix: <description>` for bug fixes
- `Update: <description>` for modifications to existing content
- `Docs: <description>` for documentation-only changes

### Pushing Changes

Always push with upstream tracking:
```bash
git push -u origin <branch-name>
```

## Working with Claude Code

This repository is designed around Claude Code experimentation. Key things to know:

- **Claude Code CLI**: Anthropic's official CLI for Claude (`claude` command)
- **CLAUDE.md files**: Claude Code reads these files for project-specific instructions — you're reading one now
- **Slash commands**: Claude Code supports custom `/command` shortcuts defined in project settings
- **Hooks**: Shell commands that run automatically on Claude Code events (e.g., `SessionStart`, `PostToolUse`)

### Anthropic SDK

If creating Python examples that use the Anthropic API:

```python
import anthropic

client = anthropic.Anthropic()  # Uses ANTHROPIC_API_KEY env var

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}]
)
```

Latest Claude models (as of early 2026):
- `claude-opus-4-6` — most capable
- `claude-sonnet-4-6` — balanced (default for most tasks)
- `claude-haiku-4-5-20251001` — fastest/cheapest

## Environment Variables

Sensitive values should never be committed. Use `.env` files (already in `.gitignore`):

```bash
ANTHROPIC_API_KEY=sk-ant-...
```

Load with `python-dotenv` or shell `source .env`.

## Adding New Experiments

When adding a new demo or snippet to this repo:

1. Create a descriptive sub-directory (e.g., `streaming-example/`, `tool-use-demo/`)
2. Include a short `README.md` within the sub-directory explaining what it demonstrates
3. Keep dependencies minimal and document them in a `requirements.txt` or `pyproject.toml`
4. Add a working example that can be run directly

## What to Avoid

- Do not commit API keys, tokens, or credentials
- Do not add large binary files or model weights
- Do not create deeply nested abstractions — keep examples simple and readable
- Do not add production-grade error handling where it obscures the demonstration point
