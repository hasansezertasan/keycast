<!--
🤖 AI-RULEZ :: GENERATED FILE — DO NOT EDIT
Project: keycast
Source: .ai-rulez/config.toml

NEVER edit this file - modify .ai-rulez/ content instead
Regenerate: ai-rulez generate

Docs: https://github.com/Goldziher/ai-rulez
Content-Hash: blake3:5c4874f46a11376084c85083eac3dba8a0e67ecc581ef34c544281b83f49cc32
Source-Hash: blake3:b25277b626145e4405cd37c751917f52f27f9e9ffccec7b536534e7e44358451
-->

# keycast

Keycast is a cross-platform keystroke and mouse click visualizer built in Python.

## Context

### commands

- Use **uv**. Install dependencies with `uv sync`.

| Task | Command |
| ---- | ------- |
| Run the app | `uv run keycast` |
| CLI subcommands | `uv run keycast version` · `uv run keycast info` |
| Run all tests | `uv run python -m pytest` |
| Run one module | `uv run python -m pytest tests/test_settings.py` |
| Run one test | `uv run python -m pytest -k test_rotation_defaults` |
| Coverage (config in `pyproject.toml`) | `uv run coverage run -m pytest && uv run coverage combine && uv run coverage report` |
| Full test matrix | `uv run --locked tox run` |
| Lint + type-check | `uv run --locked tox run -e style` |
| Git hooks | `uv run --locked tox run -e prek` |
| Build package | `uv build` |

### references

| Need | File |
| ---- | ---- |
| Contributor setup & workflow | `.github/CONTRIBUTING.md` |
| Getting help | `.github/SUPPORT.md` |
| Security policy | `.github/SECURITY.md` |
| Changelog (owned by release-please) | `CHANGELOG.md` |
| User documentation | `README.md`, `docs/` (API, ARCHITECTURE, DESIGN_DECISIONS, COMPARISON, PROJECT_OVERVIEW, `adr/`) |
| Published docs site (Sphinx, versioned) | `docs/index.rst` + `usage.rst`, `installation.rst`, `configuration.rst`, `modules.rst`, `cli-reference.md` |
| Repository one-time setup | `REPOSITORY_SETUP.rst` |

## Worktrees

After git or your host creates a linked worktree, run `ai-rulez worktree setup <path>` from this checkout to provision it, or `ai-rulez worktree create <path> --branch <branch>` when you create the worktree yourself. Carrying machine-local files into the worktree is opt-in with `--copy-local`; consent is explicit, never a default.
