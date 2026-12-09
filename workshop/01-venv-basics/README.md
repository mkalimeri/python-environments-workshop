# Exercise 1 — Python Virtual Environments

## Which Python is running?

In this exercise, you will get a small Python application working in its own isolated environment.

By the end, you will be able to identify which Python is running your code, install a missing package into the intended environment, recreate the environment from a dependency file, and select the correct interpreter in VS Code and Jupyter.

## Follow the workshop in three parts

Each part contains hands-on instructions and ends with a **Stop here** checkpoint. **Do not move to the next part until the instructor asks you to continue.**

1. [Part 1 — Find and isolate your Python](01-find-and-isolate.md) — discover Python, create `.venv`, install and verify `emoji` (original Steps 1–6).
2. [Part 2 — Recreate and recover](02-recreate-and-recover.md) — create `requirements.txt`, rebuild the environment, break and recover (original Steps 7–11).
3. [Part 3 — VS Code and Jupyter](03-vscode-and-jupyter.md) — select the Python interpreter and notebook kernel (original Step 12 and notebook activity).

### How to follow this exercise

We will use an external terminal (not the VS Code integrated terminal) for the hands-on steps.

**Set up your workspace:**

1. Open VS Code.
2. Select **File → Open Folder...**
3. Navigate to the workshop starter files and open the `01-venv-basics` folder directly.
4. Keep an external terminal open alongside VS Code.

We will use VS Code to inspect and edit project files and to run Python code later in the exercise. We will use the external terminal for the environment and package installation commands.

Make sure your external terminal is also in the `01-venv-basics` directory before continuing.

- **Terminal:** Run commands in your terminal.
- **File:** Create or edit files in your code editor.
- **Checkpoint:** Check your results before moving to the next step.

All terminal commands should be run from the `01-venv-basics` directory unless stated otherwise.

Before starting, make sure you have a supported Python version installed and working, as described in the pre-workshop setup instructions.

For this exercise, use the same Python interpreter consistently when creating and recreating your virtual environment.

When commands differ between operating systems, follow the instructions for your platform. Commands shown only once work on both macOS/Linux and Windows PowerShell, unless otherwise stated.

## Starter files

- `app.py` — the application you will run
- `inspect_environment.py` — prints the Python version and executable path
- `environment_check.ipynb` — notebook for Part 3

The starter intentionally does **not** contain `requirements.txt`; you will create it in Part 2. Do not create the project's `.venv` before starting Part 1.

**Begin:** [Part 1 — Find and isolate your Python](01-find-and-isolate.md).
