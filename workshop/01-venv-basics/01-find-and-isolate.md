# Part 1 — Find and isolate your Python

**Goal:** Identify the Python running your code, create an isolated environment, and install the application dependency.

**Start here:** Open the `01-venv-basics` folder in VS Code and use an external terminal in the same folder. The detailed setup instructions are in [README.md](README.md).

## Before we begin: Find your Python

Your computer may have more than one Python installation. Before creating a virtual environment, let us find out which Python you are using.

**1. Check your Python version**

macOS / Linux:

```bash
python3 --version
```

Windows PowerShell:

```powershell
py --version
```

You should see a Python version number. For this workshop, use a supported Python version listed in the setup instructions.

**Checkpoint:** Does the command report Python 3.10 or newer?

If it does, continue with that Python interpreter.

If it reports an older version, but you have another Python installation available, use the command or executable path for that installation instead.

For example, on macOS/Linux, you might have `python3.12` available even when `python3` points to an older version.

**Important:** Use the same supported Python interpreter when running the application and creating or recreating `.venv`.

**2. Find the Python executable**

macOS / Linux:

```bash
which python3
```

Windows PowerShell:

```powershell
py -c "import sys; print(sys.executable)"
```

**3. Ask Python which interpreter is running**

macOS / Linux:

```bash
python3 -c "import sys; print(sys.executable)"
```

Windows PowerShell:

```powershell
py -c "import sys; print(sys.executable)"
```

Compare the results. Are they pointing to the Python installation you expected?

**Remember:** The version tells us which Python release is running. `sys.executable` tells us which Python executable is running.

**Using a different Python?**

The commands below use `python3` on macOS/Linux and `py` on Windows.

If you discovered that another command (such as `python3.12`) selects your supported Python installation, use that command instead whenever the instructions show `python3` or `py`.

Use the same interpreter to run `app.py`, inspect Python, and create or recreate `.venv`.

After activating `.venv`, use `python` as shown in the instructions.

Now that we have identified a working Python interpreter, let us use it to run our application. Later, we will create an isolated environment and see what changes.

### 1. Run the application

**Terminal:** Open an external terminal and navigate to the `01-venv-basics` directory.

**macOS/Linux:**

```bash
python3 app.py
```

**Windows PowerShell:**

```powershell
py app.py
```

**Expected result:** If `emoji` is not installed in this Python environment, you will see:

```text
ModuleNotFoundError: No module named 'emoji'
```

If the application runs successfully, `emoji` is already available in the selected Python environment. We will investigate where packages are installed in the next steps.

### 2. Inspect your Python

**Terminal:** Run the command for your operating system.

**macOS/Linux:**

```bash
python3 inspect_environment.py
```

**Windows PowerShell:**

```powershell
py inspect_environment.py
```

Look at the output:

- **Python version:** Which version are you running?
- **Python executable:** Where is that interpreter located?

**Checkpoint:** Keep this output handy. We will compare it with the interpreter used after creating a virtual environment.

**Key idea:** The Python running your code is a particular executable, not an abstract system-wide Python.

### 3. Create a virtual environment

**Terminal:** Create a virtual environment using Python 3.

**macOS/Linux:**

```bash
python3 -m venv .venv
```

**Windows PowerShell:**

```powershell
py -m venv .venv
```

This creates a `.venv` directory inside your project.

**Terminal:** Check that the new directory exists.

**macOS/Linux:**

```bash
ls -a
```

**Windows PowerShell:**

```powershell
Get-ChildItem -Force
```

**Checkpoint:** Can you see `.venv` inside `01-venv-basics`?

This is the directory containing your virtual environment. We will inspect which Python it uses in the next step.

**Terminal:** Activate the environment.

**macOS/Linux:**

```bash
source .venv/bin/activate
```

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

Your terminal prompt may now include `(.venv)`.

If PowerShell prevents activation because script execution is disabled, refer to the troubleshooting instructions in the pre-workshop setup guide. Do not change your system settings without understanding the implications.

### 4. Inspect the new environment

**Terminal:** Run:

```bash
python inspect_environment.py
```

**Checkpoint:** Compare the executable path with the one you recorded earlier.

- What changed?
- Is the Python version different?

#### Why do we now use `python`?

Before creating the virtual environment, we used `python3` (macOS/Linux) or `py` (Windows) to select our Python interpreter.

Activating `.venv` changes your terminal's `PATH`, placing the virtual environment's executable directory first.

Now, when you run `python`, your terminal finds the interpreter inside `.venv`.

The Python version should remain the same, but the executable path changes.

**Terminal:** Update pip inside your virtual environment:

```bash
python -m pip install --upgrade pip
```

`pip` is Python's package installer. Updating it helps avoid installation problems caused by older versions.

**Checkpoint:** The command should complete successfully. You have updated pip inside `.venv`, not Python itself.

**Terminal:** Now try running the application:

```bash
python app.py
```

**Checkpoint:** Does it work?

If you see `ModuleNotFoundError: No module named 'emoji'`, that's expected.

Creating and activating an environment gives your project an isolated place to install packages. It does not automatically install the packages the application needs.

**Key idea:** Creating an environment, activating it, and installing dependencies are separate actions.

### 5. Install the missing package

**Terminal:** With `.venv` activated, run:

```bash
python -m pip install emoji
```

Why `python -m pip`?

This runs `pip` using the Python interpreter selected by the `python` command, helping ensure that the package is installed into the environment you are using.

**Terminal:** Run the application again:

```bash
python app.py
```

**Checkpoint:** The application should print:

```text
Python environments are 👍
```

### 6. Verify the installation

**Terminal:** Run:

```bash
python -m pip show emoji
```

Look for the `Version` and `Location` fields.

**Checkpoint:** Does the installation location point inside your project's `.venv` directory?

Make a note of the installed version. You will use it in Part 2.

**Terminal:** Run:

```bash
python inspect_environment.py
```

**Checkpoint:** Confirm that the Python executable is inside `.venv`.

**Key idea:** Checking which Python runs your code and where its packages are installed is more reliable than assuming an installation worked because `pip` reported success.

---

## Part 1 checkpoint — Stop here

You should have a working `app.py`, with `emoji` installed inside `01-venv-basics/.venv`. Confirm that `python inspect_environment.py` prints an executable path inside `.venv` and `python -m pip show emoji` shows an installation location inside `.venv`.

**Stop here.** Return to the workshop presentation for the group checkpoint. Do not start Part 2 until the instructor introduces it.

**Next:** [Part 2 — Recreate and recover](02-recreate-and-recover.md). Keep your environment activated and retain the version number you recorded.
