# CLAUDE.md

## Project Overview

**Work Timer** is a lightweight floating desktop timer widget built with Python and PyQt5. It allows users to run multiple simultaneous timers with an exclusive execution model (only one timer runs at a time). The window is frameless, always-on-top, and uses a Nord color theme.

- **Language**: Python 3.11+
- **GUI Framework**: PyQt5
- **Build Tool**: PyInstaller (produces standalone `.exe`)
- **License**: MIT

## Repository Structure

```
work_timer.py        # Main application (single-class FloatingTimer)
convert_ico.py       # PNG-to-ICO conversion utility (uses Pillow)
WorkTimer.spec       # PyInstaller build configuration
icon.png / icon.ico  # Application icon assets
README.md            # User-facing documentation
dist/                # Built executable output
build/               # PyInstaller build artifacts
venv/                # Python virtual environment (not committed ideally)
```

## Running and Building

```bash
# Run from source
pip install PyQt5
python work_timer.py

# Build standalone executable
pip install pyinstaller
pyinstaller WorkTimer.spec
# Output: dist/WorkTimer.exe

# Convert icon
pip install Pillow
python convert_ico.py icon.png icon.ico
```

There is no `requirements.txt`, `setup.py`, or `pyproject.toml`. Dependencies are installed manually.

## Architecture

The entire application lives in `work_timer.py` (~295 lines) in a single class:

- **`FloatingTimer(QWidget)`** — manages all UI, state, and timer logic
  - Timer state stored in `self.timer_data` dict: `{name: {"seconds": int, "running": bool}}`
  - Maximum 10 simultaneous timers
  - Exclusive execution: starting one timer pauses all others
  - 1-second `QTimer` drives `update_time()` for all running timers

### Key Methods

| Method | Purpose |
|--------|---------|
| `add_timer()` | Create a new named timer with optional initial time |
| `toggle_timer()` | Start/pause a timer (pauses others) |
| `reset_timer()` | Reset timer back to 00:00:00 |
| `prompt_add_time()` | Dialog to add/subtract time from a timer |
| `parse_time_input()` | Parse `HH:MM:SS` or `MM:SS` strings to seconds |
| `parse_duration_input()` | Parse duration strings (`5`, `10m`, `1h`, `30s`) |
| `update_time()` | Tick handler called every 1000ms |
| `update_label()` | Format seconds as `HH:MM:SS` display |

## Coding Conventions

- **No type hints** — the codebase does not use type annotations
- **f-strings** for all string formatting
- **camelCase** for Qt override methods (e.g., `mousePressEvent`), **snake_case** for custom methods
- **Lambda functions** for signal connections: `clicked.connect(lambda _, n=name: self.method(n))`
- **Colors** managed via `self.colors` dictionary (Nord palette)
- **Minimal comments** — method names are self-descriptive
- **No logging** — uses `QMessageBox` for user-facing errors

## Nord Color Palette

| Key | Hex | Usage |
|-----|-----|-------|
| bg | `#2E3440` | Window background |
| fg | `#D8DEE9` | Text foreground |
| accent | `#88C0D0` | Accent elements |
| success | `#A3BE8C` | Play button |
| warning | `#EBCB8B` | Reset button |
| danger | `#BF616A` | Close button |
| highlight | `#4C566A` | Hover states |

## Testing

There are currently no tests, test framework, or test configuration in this project.

## CI/CD

There is no CI/CD pipeline configured (no GitHub Actions, etc.).

## Git Conventions

- Main branch: `master`
- Commit messages use conventional format: `feat:`, `fix:`, etc.
- 4 commits total as of initial development
