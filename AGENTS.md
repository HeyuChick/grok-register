# Repository Guidelines

## Project Structure & Module Organization
This repository is a small Python desktop automation tool centered on [`main.py`](/D:/Liujx/Python/register/main.py). The Tkinter GUI, browser automation, API clients, and persistence logic currently live in that file. Runtime configuration is stored in [`config.json`](/D:/Liujx/Python/register/config.json). The app also looks for an optional `turnstilePatch/` directory at runtime to load a browser extension for Chromium-based automation. Result files are written to the repo root using a timestamped pattern like `2026.04.08_17.30_1.txt`.

## Build, Test, and Development Commands
Use a local virtual environment and run the app directly:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install DrissionPage curl_cffi
py main.py
```

`py main.py` launches the Tkinter GUI. Prefer Python 3.12 or 3.13; the code contains a runtime fallback because Python 3.14 can be unstable with some TLS-dependent flows. For a quick syntax check before committing, run:

```powershell
py -m py_compile main.py
```

## Coding Style & Naming Conventions
Follow PEP 8 with 4-space indentation. Use `snake_case` for functions and variables, `UPPER_SNAKE_CASE` for constants, and `PascalCase` for classes and exceptions. Keep helper functions focused and avoid introducing more global state than the existing `config`, `browser`, and `page` flow already requires. When adding UI actions, keep logging messages explicit so batch runs remain debuggable.

## Testing Guidelines
There is no formal test suite yet. For changes to pure helper logic, add targeted unit tests under a future `tests/` directory using `pytest` and name files `test_*.py`. For GUI or browser-flow changes, verify manually by launching the app, exercising one registration run, and confirming config load/save plus result-file output.

## Commit & Pull Request Guidelines
This workspace does not include Git history, so use clear, imperative commit messages such as `feat: add YYDS token validation` or `fix: handle browser restart after cancellation`. Keep commits scoped to one change. Pull requests should include a short summary, manual test notes, config or dependency changes, and screenshots when the Tkinter UI is affected.

## Security & Configuration Tips
`config.json` stores API keys, proxy settings, and provider choices. Do not commit real credentials. Prefer placeholder values in examples and sanitize any exported logs or result files before sharing them.
