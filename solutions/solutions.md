# Solutions — Give Your Python Project Some Space

**PyLadies Amsterdam · Participant reference · 26 January 2027**

Use these solutions **after attempting the exercises** or when you want to finish them at your own pace. The exercise files contain the full instructions; this page shows the expected observations, answers to the checkpoint questions, and why they matter.

Your Python versions, executable paths, available kernels, and installed package versions may differ from the examples. **A different path is not automatically wrong.** Pay attention to _which environment_ it points into.

## Exercise 1 — Python virtual environments

### Part 1 — Find and isolate your Python

[Return to Part 1 instructions](../workshop/01-venv-basics/01-find-and-isolate.md)

#### Before starting — Which Python are you using?

**macOS/Linux:**

```bash
python3 --version
which python3
python3 -c "import sys; print(sys.executable)"
```

**Windows PowerShell:**

```powershell
py --version
py -c "import sys; print(sys.executable)"
```

**Expected observations:** The version command reports the selected Python release; `sys.executable` reports the interpreter running that particular command. The workshop uses Python 3.10 or newer for this exercise. If the default is older, the instructions ask you to select another installed supported interpreter consistently.

**Checkpoint answer:** Two different executables may report the same Python version. A version number alone does not tell us where Python is located or which installed packages it can use. On macOS/Linux, `which python3` identifies the command found through the shell search path; it does not list every Python installed on the computer.

#### Steps 1–2 — Run the application and inspect Python

Before creating an environment, run `app.py` and `inspect_environment.py` using your chosen Python command.

A common result from the application is:

```text
ModuleNotFoundError: No module named 'emoji'
```

**This error is not guaranteed.** If `emoji` is already available in the chosen Python environment, the application may run successfully. In both cases, record the executable reported by `inspect_environment.py` for comparison later.

**Why:** An import error means the _currently running interpreter_ cannot import the package. It does not prove that the package is absent from every Python environment on the computer.

#### Steps 3–4 — Create, activate and inspect `.venv`

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell:**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If you selected a different supported Python command at the beginning, substitute it when creating `.venv`. Confirm that the `.venv` directory is inside `01-venv-basics`.

Then, on either platform:

```bash
python inspect_environment.py
python -m pip install --upgrade pip
python app.py
```

**Expected observations:** `sys.executable` now points inside the project's `.venv` directory. The Python version normally stays the same as the interpreter used to create the environment, but the executable _location_ changes. `app.py` will commonly still fail because creating and activating the environment does not automatically install `emoji`.

**Checkpoint answer:** Creating an environment, activating it, and installing application dependencies are three separate actions. Updating pip does not upgrade the Python interpreter.

#### Steps 5–6 — Install and verify `emoji`

With `.venv` activated:

```bash
python -m pip install emoji
python app.py
python -m pip show emoji
python inspect_environment.py
```

The application should print:

```text
Python environments are 👍
```

Look for `Version` and `Location` in the output of `pip show emoji`. The package **Location** should be inside `01-venv-basics/.venv`, and the interpreter reported by `inspect_environment.py` should also be inside that `.venv`.

**Checkpoint answers:**

- **What changed after activation?** The executable path, not normally the Python version.
- **Why did the new environment fail to import `emoji` initially?** The dependency was not yet installed there.
- **How do we know the installation went into the intended environment?** Inspect both `sys.executable` and `pip show emoji` rather than trusting the terminal prompt alone.

Record the actual installed `emoji` version. You will need it in Part 2.

---

### Part 2 — Recreate and recover

[Return to Part 2 instructions](../workshop/01-venv-basics/02-recreate-and-recover.md)

#### Step 7 — Declare the dependency

Create a file named `requirements.txt` inside `01-venv-basics`, **beside `app.py`**, not inside `.venv`. It should contain the version you just observed, for example:

```text
emoji==2.16.0
```

Your version may be different. The important part is recording the observed version.

**Checkpoint answer:** `.venv` holds installed packages, while `requirements.txt` records what the project needs to install when the environment is recreated. We keep the dependency file even if we delete `.venv`.

#### Step 8 — Recreate the environment

The full instructions show how to deactivate, delete, recreate and activate `.venv`. **Before deleting anything, check that your terminal is inside `01-venv-basics` and that the target is exactly its `.venv` directory.** Recreate it with the same supported Python interpreter you used in Part 1.

After activating the _new_ environment, you typically see the same missing-package error again:

```bash
python app.py
```

Then restore the declared dependency:

```bash
python -m pip install -r requirements.txt
python app.py
```

**Expected result:** `Python environments are 👍`.

**Checkpoint answer:** We did not need to remember and install the package by name again. The retained requirements file provided the dependency information. Rebuilding an environment does not restore packages until the requirements are installed.

#### Steps 9–11 — Cause, investigate and fix an interpreter mismatch

Deactivate `.venv` and run the application through the **outside-environment** Python chosen at the beginning of Part 1. You may see `ModuleNotFoundError` again.

Run `inspect_environment.py` with that same outside-environment interpreter. Its executable path should now differ from the `.venv` path recorded earlier.

**Diagnosis:** We did not uninstall `emoji` when we deactivated `.venv`. We changed which Python runs the program. The outside interpreter might not have `emoji` installed.

**Important alternative:** If the outside interpreter _does_ have `emoji`, the program may still run. The path comparison demonstrates the change even without an import failure.

Activate `.venv` again:

**macOS/Linux:**

```bash
source .venv/bin/activate
```

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

On either platform:

```bash
python inspect_environment.py
python app.py
```

**Expected result:** The interpreter path points back into `.venv` and the application runs **without reinstalling `emoji`**.

**Checkpoint answers:**

- **How could we recreate the environment?** We retained `requirements.txt` and the project source files, and used a compatible Python interpreter.
- **Did deactivating the environment uninstall anything?** No.
- **Why did activation fix the second problem?** We selected the Python environment where the dependency was already installed.

**Two similar errors, two different fixes:**

| Situation                                         | What to investigate                     | Appropriate fix                 |
| ------------------------------------------------- | --------------------------------------- | ------------------------------- |
| New `.venv`, package not installed                | Correct interpreter, missing dependency | Install from `requirements.txt` |
| Package installed in `.venv`, code runs elsewhere | Wrong interpreter selected              | Select or activate `.venv`      |

---

### Part 3 — VS Code and Jupyter

[Return to Part 3 instructions](../workshop/01-venv-basics/01-venv-basics/03-vscode-and-jupyter.md)

#### VS Code — Select the interpreter

With `01-venv-basics` opened directly as the VS Code workspace, use **Python: Select Interpreter** and choose the project's `.venv`. Open `app.py` and use **Run Python File** (the Python extension action).

**Expected result:**

```text
Python environments are 👍
```

**Checkpoint answer:** The Python interpreter VS Code selects for running a file can differ from the Python selected in an external terminal. If the script works in the terminal but fails in VS Code, check **Python: Select Interpreter** before reinstalling packages. Do not confuse **Run Python File** with a separate **Run Code** extension action.

#### Jupyter — Inspect the notebook kernel

With the project environment activated in the external terminal, the exercise installs notebook kernel support:

```bash
python -m pip install ipykernel
```

Open `environment_check.ipynb`. The notebook kernel picker controls which Python environment runs notebook cells.

If you select another kernel, `sys.executable` may show a path outside the project's `.venv`. An `emoji` import may fail **or succeed**, depending on packages installed there. Either way, inspect the path.

Select the kernel associated with `01-venv-basics/.venv` and run the notebook again.

**Expected observations:** The reported executable points inside the project `.venv`, and the `emoji` import succeeds without another installation.

If another kernel is not available on your computer, use the instructor's mismatch demonstration and verify that the notebook works with your own `.venv`.

**Checkpoint answer:** A terminal, VS Code script, and Jupyter notebook can each select Python differently. The notebook runs code using its **selected kernel**. Check the kernel and `sys.executable` when notebook behavior disagrees with the terminal.

---

## Exercise 2 — uv

[Return to uv instructions](../workshop/02-uv/README.md)

### Section 1 — Explore the project

`pyproject.toml` declares project requirements. In the workshop project it specifies Python **3.12** (`>=3.12,<3.13`) and `emoji==2.16.0` as a dependency.

`uv.lock` records resolved dependencies and versions used to synchronize the project. It is not simply a list of the packages installed on the current computer, and it does not normally pin one exact Python executable installation.

**Checkpoint answers:** The project requires Python 3.12 and uses the `emoji` package.

### Section 2 — Explore available Python versions

```bash
uv --version
uv python list --only-installed
```

**Expected observations:** The first command shows the installed uv version. The second lists Python installations that uv can discover as installed. The list depends on the computer.

**Checkpoint answers:**

- Python 3.12 **may or may not** be in the list. Both are valid observations.
- If Python 3.12 is not present, you do not have to install it manually before trying `uv sync`. Under its usual configuration, uv can download a compatible Python version if network and device policy allow it.

### Section 3 — Synchronize the environment

```bash
uv sync --python 3.12
```

**Expected observations:** A `.venv` directory is created inside `02-uv`, and uv synchronizes the project's dependencies. **You did not have to activate `.venv` manually.** An automatic Python download is possible but may be blocked by network or machine restrictions.

### Section 4 — Run and inspect

```bash
uv run python app.py
uv run python -c "import sys; print(sys.executable)"
```

**Expected observations:** The application prints `Python environments are 👍`, and `sys.executable` points inside `02-uv/.venv`.

**Checkpoint answer:** `uv run` runs a command in the project's managed environment without requiring manual shell activation.

### Section 5 — Recreate

From the `02-uv` directory, carefully delete **only** that project's `.venv`, following the operating-system-specific command in the exercise. Then run:

```bash
uv sync --python 3.12
uv run python app.py
```

**Expected result:** The application works again. The project declaration and lockfile remained when `.venv` was deleted, allowing uv to recreate the environment.

### Section 6 — Compare the two approaches

| In Exercise 1, you…                                 | With uv, you…                                                              |
| --------------------------------------------------- | -------------------------------------------------------------------------- |
| Created `.venv` with Python's `venv` module         | Used `uv sync` to create or update `.venv`                                 |
| Installed dependencies using pip                    | Used `uv sync` to install or synchronize dependencies                      |
| Recorded the required package in `requirements.txt` | Used `pyproject.toml` for requirements and `uv.lock` for resolved versions |
| Activated the environment before running `python`   | Used `uv run` to run in the managed environment                            |

**Checkpoint answers:**

- **Did you activate `.venv` manually?** No.
- **How do you know which Python uv uses?** Inspect `sys.executable` through `uv run` and look for the project's `.venv` in its path.
- **Does uv remove the need for isolated environments?** No. It manages the same underlying idea, coordinating several setup tasks.

---

## One last debugging question

**Your Python script works in your terminal, but an import fails in a Jupyter notebook. Where should you look first?**

Check the notebook's selected kernel and inspect `sys.executable` inside the notebook. Compare that interpreter with the environment where the package was installed. If they differ, select the correct environment before installing anything new.

**Remember: Inspect → Change → Inspect.**
