# Chapter 004: Set Up Python and a Project Environment

## Why a separate environment helps

A Python project often depends on packages written by other developers. If every project installs packages into one shared place, two projects may need incompatible versions. A virtual environment gives one project its own package area. It keeps project dependencies separate from other work and makes setup easier to reproduce.

## Check Python

Open a terminal and check whether Python is available:

```powershell
python --version
```

On some Windows installations, the launcher command is `py --version`. You should see a version number such as `Python 3.12.4`. If the command is not found, install a supported Python version using your normal system setup, then open a new terminal. Avoid guessing that an old system Python is the version your project uses; verify it explicitly.

## Create a project folder

```powershell
mkdir reading-api
cd reading-api
```

Create a virtual environment in the project folder:

```powershell
python -m venv .venv
```

If `python` is not the right command on your Windows machine, try `py -m venv .venv`.

Activate it in PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

In Windows Command Prompt, use:

```bat
.venv\Scripts\activate.bat
```

In a macOS or Linux shell, use:

```bash
source .venv/bin/activate
```

When activation works, the terminal prompt commonly shows `(.venv)`. Activation changes which Python and package installer the shell finds first. You can check the Python path with `python -c "import sys; print(sys.executable)"`; it should point inside `.venv`.

## Install packages into the environment

With the environment active, install FastAPI and its standard extras in the next chapter. For any Python package, the pattern is:

```powershell
python -m pip install package-name
```

Using `python -m pip` helps ensure that pip belongs to the Python interpreter currently selected by `python`. If the environment is not active, the command may install to a different Python installation.

To see packages installed in this environment, run:

```powershell
python -m pip list
```

To leave the environment, run:

```powershell
deactivate
```

Activate it again whenever you open a new terminal for the project.

## Keep generated files out of version control

A virtual environment contains machine-specific executables and installed packages. It should not normally be committed. Add this to a `.gitignore` file:

```gitignore
.venv/
__pycache__/
*.py[cod]
.env
```

The `.env` entry helps prevent accidental commits of local configuration secrets. A `.gitignore` file does not remove files that were already committed, so use it before adding files to Git.

## Reproducibility and dependency records

A project needs a record of its dependencies so another developer can install compatible packages. One beginner-friendly route is to use a project manager that records dependency versions and creates a lock file. Another simple route is to save installed packages to a requirements file:

```powershell
python -m pip freeze > requirements.txt
```

Then another environment can install those recorded packages with:

```powershell
python -m pip install -r requirements.txt
```

For a small first exercise, learn the virtual-environment idea before adding more tooling. The important habits are to isolate dependencies, record what the application needs, and never commit `.venv` or secret values.

## Common setup problems

- **Activation is blocked in PowerShell:** Use the activation command for your shell. If system policy blocks scripts, use Command Prompt activation or follow your machine's approved Python setup; do not make a broad permanent security-policy change just to activate a project.
- **Package installs outside `.venv`:** Check that the prompt indicates the environment is active and inspect `sys.executable`.
- **`python` and `pip` point to different installs:** Prefer `python -m pip` and verify `python --version`.
- **A teammate cannot run your project:** Share dependency declarations and setup instructions, not the `.venv` directory.

## Exercises with solutions

### Exercise 1: Create the environment

What command creates a virtual environment named `.venv` in the current folder?

**Solution:** `python -m venv .venv`.

### Exercise 2: Activate in PowerShell

What command activates that environment in PowerShell?

**Solution:** `\.venv\Scripts\Activate.ps1` is not the correct relative path. In PowerShell, type `\.venv\Scripts\Activate.ps1` only if the leading dot is included as in `\.venv`; the exact command is `\.venv\Scripts\Activate.ps1`.

### Exercise 3: Check which interpreter is active

Write a one-line command that prints the active Python executable path.

**Solution:** `python -c "import sys; print(sys.executable)"`.

### Exercise 4: Identify files to ignore

Should `.venv/` and `.env` normally be committed?

**Solution:** No. `.venv/` is a generated environment, and `.env` may contain local secrets. Ignore them and commit a safe dependency record instead.

## Coding challenge: Prepare a clean project skeleton

Create a folder, virtual environment, a `.gitignore`, and a small Python file that reports which interpreter is running. The file content is:

```python
# check_environment.py
import sys

print(f"Python executable: {sys.executable}")
print(f"Python version: {sys.version.split()[0]}")
```

Use this `.gitignore`:

```gitignore
.venv/
__pycache__/
*.py[cod]
.env
```

Run the file with `python check_environment.py` while the environment is active. **Expected result:** the output contains a Python executable path inside the project’s `.venv` folder and a Python version number.

## Recap

A virtual environment isolates package installations for one project. Verify the Python interpreter, create and activate `.venv`, install packages through that interpreter, record dependencies, and ignore generated or secret files. The next chapter installs FastAPI and starts a server.

