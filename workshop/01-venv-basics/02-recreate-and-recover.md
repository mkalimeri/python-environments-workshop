# Part 2 — Recreate and recover

**Goal:** Record the dependency, rebuild a disposable environment, deliberately cause an interpreter mismatch, and recover without reinstalling anything.

**Before you begin:** Complete [Part 1](01-find-and-isolate.md). Your `01-venv-basics/.venv` should be activated and `emoji` installed. Work from the `01-venv-basics` directory in your external terminal. Keep VS Code open to the same folder.

### 7. Declare the project dependency

Your application works, but the package you installed lives inside `.venv`.

If you delete that environment or share the project with someone else, how will they know which packages to install?

**File:** Create your dependency file in VS Code.

1. In the **Explorer** panel, locate the `01-venv-basics` folder.
2. Right-click the folder and select **New File**.
3. Name the file `requirements.txt`.
4. Enter the following line, replacing `2.16.0` with the version you identified in Step 6 (if necessary):

   ```text
   emoji==2.16.0
   ```

5. Save the file (`Cmd+S` on macOS, `Ctrl+S` on Windows/Linux).

This declares the package and the version needed to install it.

**Checkpoint:** In VS Code's Explorer, confirm that `requirements.txt` appears alongside `app.py` and the exercise files, not inside `.venv`.

Your project should now contain:

```text
01-venv-basics/
├── .venv/
├── app.py
├── inspect_environment.py
├── README.md
├── 01-find-and-isolate.md
├── 02-recreate-and-recover.md
├── 03-vscode-and-jupyter.md
└── requirements.txt
```

**Key idea:** `.venv` contains the installed environment; `requirements.txt` records the dependency needed to recreate it. The environment can be deleted and rebuilt without losing the project's dependency declaration.

### 8. Recreate the environment

Your project is working. Now let us see whether you can rebuild its environment from scratch.

**Terminal:** First, deactivate the virtual environment (same command on all platforms):

```bash
deactivate
```

**Terminal:** Check that you are in the `01-venv-basics` directory.

**macOS/Linux:**

```bash
pwd
```

**Windows PowerShell:**

```powershell
Get-Location
```

**Terminal:** Now delete `.venv`.

**Warning:** This permanently removes the `.venv` directory. Make sure you are in the correct directory before running the command.

**macOS/Linux:**

```bash
rm -rf .venv
```

**Windows PowerShell:**

```powershell
Remove-Item -Recurse -Force .venv
```

**Terminal:** Create a fresh virtual environment using the same Python interpreter you selected earlier.

**macOS/Linux:**

```bash
python3 -m venv .venv
```

**Windows PowerShell:**

```powershell
py -m venv .venv
```

**Terminal:** Activate the new environment.

**macOS/Linux:**

```bash
source .venv/bin/activate
```

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Terminal:** Try running the application (same command on all platforms):

```bash
python app.py
```

**Checkpoint:** Why does the import fail again?

The new environment does not contain your project's installed dependencies.

**Terminal:** Restore the dependencies using `requirements.txt`:

```bash
python -m pip install -r requirements.txt
```

**Terminal:** Run the application again:

```bash
python app.py
```

**Checkpoint:** Does the application work without manually installing `emoji` by name?

**Key idea:** The virtual environment is disposable. Your project files provide the information needed to recreate it.

### 9. Break the environment — deliberately!

Your application is working again. Let us introduce a common problem:

_“It worked a moment ago. Why can Python not find my package anymore?”_

**Terminal:** Deactivate the virtual environment (same command on all platforms):

```bash
deactivate
```

Now run the application using the Python command you used before creating `.venv`.

**macOS/Linux:**

```bash
python3 app.py
```

**Windows PowerShell:**

```powershell
py app.py
```

**Checkpoint:** Does the application still work, or do you see `ModuleNotFoundError`?

Do not reinstall anything yet!

### 10. Diagnose the problem

**Terminal:** Inspect the Python that is currently running.

**macOS/Linux:**

```bash
python3 inspect_environment.py
```

**Windows PowerShell:**

```powershell
py inspect_environment.py
```

**Checkpoint:** Compare the executable path with the one you recorded when `.venv` was active.

- Which Python is running now?
- Where did you previously install `emoji`?
- Has the package disappeared, or are you running a different Python?

### 11. Recover

**Terminal:** Activate the project environment again.

**macOS/Linux:**

```bash
source .venv/bin/activate
```

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

Verify which Python is running (same command on all platforms):

```bash
python inspect_environment.py
```

Then run the application:

```bash
python app.py
```

**Checkpoint:** The application should work again, without reinstalling anything.

**Key idea:** The package did not disappear. A different Python was running.

---

## Part 2 checkpoint — Stop here

The application should work again after Step 11, and `python inspect_environment.py` should point inside `.venv`. You should have created `requirements.txt` and successfully used it to rebuild the environment.

**Stop here.** Return to the workshop presentation for the group checkpoint. Do not start Part 3 until the instructor introduces it.

**Next:** [Part 3 — VS Code and Jupyter](03-vscode-and-jupyter.md). Leave `.venv` activated in your external terminal.
