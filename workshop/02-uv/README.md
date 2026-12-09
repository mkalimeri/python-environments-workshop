# Exercise 2 — Managing Python Environments with uv

## Can we make environment setup easier?

In Exercise 1, you created a virtual environment, installed a package, recorded its version, and recreated the environment manually.

Now we will use **uv**, a tool that can manage Python versions, environments, and project dependencies.

### 1. Explore the project

**Set up your workspace:**

1. In VS Code, select **File → Open Folder...**
2. Navigate to the workshop starter files and open the `02-uv` folder directly.
3. Keep your external terminal open alongside VS Code.

**Terminal:** If you are continuing from Exercise 1, deactivate its virtual environment first:

```bash
deactivate
```

Then, from inside `01-venv-basics`, move to the next exercise:

```bash
cd ../02-uv
```

If you have opened a fresh terminal instead, navigate directly to the `02-uv` folder.

**Checkpoint:** Confirm that your terminal is inside `02-uv`.

macOS/Linux:

```bash
pwd
```

Windows PowerShell:

```powershell
Get-Location
```

We will use VS Code to inspect the project files and the external terminal to run uv commands.

Open `pyproject.toml` and `uv.lock` in your editor.

Look at `pyproject.toml`:

- Which Python versions does this project support?
- Which dependency does it declare?

`pyproject.toml` describes what the project needs. `uv.lock` records the resolved dependency versions for reproducible installation.

### 2. Explore available Python versions

This exercise starts without a virtual environment inside `02-uv`.

**Terminal:** Check that uv is installed:

```bash
uv --version
```

List the Python versions already installed on your computer that uv can discover:

```bash
uv python list --only-installed
```

**Checkpoint:**

- Which Python versions are available?
- Can you find Python 3.12 in the list?

If Python 3.12 is not listed, that is fine. You do not need to install it manually.

**Key idea:** Unlike the `venv` module, uv can download and manage a compatible Python version when one is not already installed.

In the next step, you will use `uv sync` to create the project environment with Python 3.12.

### 3. Create and synchronize the environment

**Terminal:** Run:

```bash
uv sync --python 3.12
```

This creates or updates the project's `.venv` using Python 3.12 and installs the declared dependencies. If a compatible Python version is not available, uv can download one automatically.

**Checkpoint:** In VS Code, look at the Explorer panel.

- Can you find the `.venv` directory inside `02-uv`, alongside `app.py` and `pyproject.toml`?
- Did you need to activate the virtual environment manually?
- Did uv install the dependencies declared in `pyproject.toml`?

**Key idea:** `uv sync` creates or updates the virtual environment inside the current project. It also installs the dependencies described by the project files.

### 4. Run the application

**Terminal:** Run:

```bash
uv run python app.py
```

**Expected result:**

```text
Python environments are 👍
```

Inspect the Python used by the project:

```bash
uv run python -c "import sys; print(sys.executable)"
```

**Checkpoint:** Does the path point inside this project's `.venv`?

**Key idea:** `uv run` executes commands in the project's managed environment. You do not need to activate `.venv` yourself.

### 5. Recreate the environment

Let's test whether the project can be recreated.

**Terminal:** Check that you are in `02-uv`.

Delete `.venv`.

macOS/Linux:

```bash
rm -rf .venv
```

Windows PowerShell:

```powershell
Remove-Item -Recurse -Force .venv
```

**Warning:** Only delete the `.venv` directory inside `02-uv`.

Now recreate the environment:

```bash
uv sync --python 3.12
```

Run the application again:

```bash
uv run python app.py
```

**Checkpoint:** Does the application work again?

### 6. Compare the approaches

In Exercise 1, you used:

- `venv` to create the environment.
- `pip` to install dependencies.
- `requirements.txt` to record the dependency.

With uv, you used:

- `pyproject.toml` to declare project requirements.
- `uv.lock` to record resolved dependencies.
- `uv sync` to create and synchronize the environment.
- `uv run` to execute the application.

Both approaches use isolated Python environments.

**Key takeaway:** uv coordinates several tasks that we performed manually in Exercise 1. The underlying question remains the same:

**Which Python is running my code, and where are its packages installed?**

---

## Exercise 2 checkpoint — Stop here

You should have successfully run the application using uv, inspected the Python executable, and recreated the project environment.

**Stop here.** Return to the workshop presentation for the group checkpoint.
