---
name: conflict-check
description: After modifying Python files, run a full conflict check — imports, call chains, signatures, and dry-run. Use when you change a Python script and want to verify nothing is broken downstream.
version: 1.0.0
---

# Conflict Check

## Overview

Runs a structured 6-step verification after any Python file change. Catches broken imports, mismatched function signatures, duplicate logic, and runtime errors before they become production bugs.

Each step must pass before the change is considered safe.

## Setup Instructions

No setup required. Works with any Python project.

## Usage

Invoke after modifying any Python file:

```
/conflict-check path/to/changed_file.py
```

Or without arguments to check files changed since the last git commit.

## What It Does

### Step 1 — Import test
Runs all `.py` files through Python's import system to catch syntax errors and broken dependencies.

### Step 2 — Call chain verification
Searches for every caller of modified functions using grep. Verifies argument counts and types match the new signature.

### Step 3 — Signature compatibility
Compares old and new function signatures via `git diff`. Flags any caller that passes wrong arguments.

### Step 4 — Duplicate pattern detection
Checks for the same logic in dispatcher scripts, routing configs, or registry files to catch conflicting behavior.

### Step 5 — sys.path / PYTHONPATH
Verifies any `sys.path.insert` calls use absolute paths that still exist in the current environment.

### Step 6 — Dry-run
Executes the changed script with `--dry-run` or `--test` flag to confirm it runs end-to-end without errors.

## Constraints

- Requires Python 3.8+
- Step 6 assumes the script supports `--dry-run`. If not, adapt with safe test input.
- For non-Python projects, Steps 1 and 5 do not apply — skip them.
