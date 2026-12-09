# Before the Workshop — Setup Checklist

Please complete these checks before attending _Give Your Python Project Some Space_.

## What you will need

- Python 3.10 or newer (Python 3.12 recommended)
- A terminal (Terminal on macOS/Linux or PowerShell on Windows)
- VS Code with the Python and Jupyter extensions installed
- uv, installed and available from your terminal
- An internet connection
- The workshop starter files (link to follow) *TODO*

## 1. Check your Python

For this workshop, you need Python 3.10 or newer. Python 3.12 is recommended.

Open your terminal.

**macOS/Linux:**

```bash
python3 --version
python3 -c "import sys; print(sys.executable)"
```

**Windows PowerShell:**

```powershell
py --version
py -c "import sys; print(sys.executable)"
```

Check that the Python version meets the workshop requirement.

If your computer has an older version, install a newer Python release before the workshop. After installation, reopen your terminal and repeat these commands.

If you have multiple Python installations, make sure the commands you use select a supported version.

We'll explore interpreter discovery in more detail during the workshop.

## 2. Don't have a supported Python version?

If your installed python version is older than 3.10, we suggest you download and install Python 3.12 from the official website:

[Python 3.12 downloads](https://www.python.org/downloads/release/python-3120/)

Choose the appropriate the installer for your operating system and follow the installation instructions.

After installation, close and reopen your terminal, then repeat the checks in Step 1 to confirm that you're using a supported Python version.

## 3. Check uv

We will use uv in Exercise 2 to manage Python environments and project dependencies.

**Terminal:** Check that uv is installed:

```bash
uv --version
```

You should see a uv version number.

If the command is not recognized, install uv using the official instructions for your operating system:

[uv installation instructions](https://docs.astral.sh/uv/getting-started/installation/)

After installation, close and reopen your terminal, then run `uv --version` again.

**Important:** Do not run `uv sync` or install project dependencies before the workshop. We will do this during the exercises.

## 4. Check that you can create a virtual environment

**macOS/Linux:**

```bash
python3 -m venv test-env
```

**Windows PowerShell:**

```powershell
py -m venv test-env
```

A directory called `test-env` should appear.

## 5. Check virtual environment activation

**macOS/Linux:**

```bash
source test-env/bin/activate
```

**Windows PowerShell:**

```powershell
.\test-env\Scripts\Activate.ps1
```

Your terminal prompt may now begin with `(test-env)`.

Verify the active Python (same command on all platforms):

```bash
python -c "import sys; print(sys.executable)"
```

The executable path should point inside `test-env`:

- **macOS/Linux:** `test-env/bin/python`
- **Windows:** `test-env\Scripts\python.exe`

The exact path will depend on your computer.

Deactivate the environment:

```bash
deactivate
```

### Windows PowerShell — If activation is blocked

If PowerShell reports that running scripts is disabled, you can try allowing locally created scripts for the current terminal session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

Then try activating the environment again:

```powershell
.\test-env\Scripts\Activate.ps1
```

This setting applies only to the current PowerShell session. It does not permanently change your execution policy.

If you're using a computer managed by your employer or school, follow its security policies. Do not attempt to override organizational restrictions.

**If activation still fails**, you can run the environment's Python directly:

```powershell
.\test-env\Scripts\python.exe -c "import sys; print(sys.executable)"
```

This should display a path ending in `test-env\Scripts\python.exe`.

Activation is convenient, but it is not required to use a virtual environment.

If activation remains blocked, save the error message and inform the workshop organizers before the event. You can still attend and follow along, even if you cannot complete every hands-on step.

## 6. Clean up the test environment

If you activated the environment, make sure you have deactivated it before continuing.

You can now delete `test-env`.

**macOS/Linux:**

```bash
rm -rf test-env
```

**Windows PowerShell:**

```powershell
Remove-Item -Recurse -Force test-env
```

**Warning:** These commands permanently delete the `test-env` directory. Make sure you're in the directory where you created it.

## Ready!

Before the workshop, confirm that:

- Python 3.10 or newer runs successfully.
- You can create and activate a temporary virtual environment.
- VS Code has the Python and Jupyter extensions installed.
- `uv --version` works.
- You have downloaded the workshop starter files.

If virtual environment activation is blocked, follow the troubleshooting instructions above and inform the organizers before the workshop.

**Important:** Do not install `emoji` or `ipykernel`, create the workshop's `.venv`, run `uv sync`, or install project dependencies beforehand. We will do these steps together during the workshop.
