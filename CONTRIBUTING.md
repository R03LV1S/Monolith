# Contributing to Monolith

Thank you for your interest in contributing to Monolith! This document outlines how to set up a development environment, run tests, and submit changes.

## Development Setup

### Prerequisites
- Python 3.10+ (3.11 recommended)
- Git

### Setup
```bash
# Clone the repository
git clone https://github.com/R03LV1S/Monolith.git
cd Monolith

# Create a virtual environment
python -m venv .venv
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # Linux/macOS

# Install in editable mode with test dependencies
pip install -e ".[test]"

# Install ruff for linting
pip install ruff
```

## Running Tests
```bash
# Run all tests
pytest

# Run a specific test file
pytest tests/unit/test_state_hub.py

# Run with coverage
pytest --cov=monolith
```

## Code Style
This project uses [ruff](https://docs.astral.sh/ruff/) for linting and formatting.

```bash
# Check
ruff check .

# Fix auto-fixable issues
ruff check --fix .
```

## Commit Conventions
Use conventional commit messages:
- `feat:` — new feature
- `fix:` — bug fix
- `docs:` — documentation
- `refactor:` — code refactor
- `test:` — test changes
- `chore:` — maintenance

Example: `feat(voice): add Kokoro TTS engine support`

## Pull Request Process
1. Fork the repository and create a feature branch
2. Make your changes with tests
3. Ensure all tests pass and ruff is clean
4. Submit a PR with a clear description
5. Address review feedback

## License
This project uses a custom non-commercial license. See [LICENSE](LICENSE) for details. Commercial use requires a separate license — contact Support@monolith-ai.store.